# AI-Powered Robotic Dog for In-Store Product Assistance

**A Gemini agent on a Unitree Go2 Pro quadruped that understands what a customer is looking for, finds it in a product memory the robot builds by itself, and walks the customer to it.**

> Code is proprietary (Mindera); this repo documents the project.
> MSc thesis in Informatics Engineering, University of Aveiro, developed as an internship at Mindera (Sep 2025 – Jun 2026).

<!-- IMAGE: robot demo (GIF of the Go2 guiding someone to a product) -->

### At a glance

| | |
|---|---|
| **What** | LLM-as-planner robot assistant: chat or photo in, robot walks to the product |
| **Agent** | Gemini 2.5 Flash with tool calling over a Model Context Protocol (MCP) skill server |
| **Retrieval** | Cross-modal text→image search: SigLIP 2 embeddings in LanceDB, product memory built passively with Gemini Vision |
| **Robot** | Unitree Go2 Pro, dimOS middleware, A* navigation, open-vocabulary detection + LiDAR for the final approach |
| **Key results** | 96% Top-1 retrieval (English queries) · 100% discovery precision · 19/19 instrumented end-to-end runs completed · agent decides where to go in under 2 s |
| **Key lesson** | Query *language* mattered more than any model choice: Portuguese queries hit only 32–40% Top-1 until the agent rewrote them into English |

---

## The problem

Retail service robots tend to be stuck with command menus, hand-maintained product catalogues and detectors that only know a fixed list of classes. Customers don't talk like that. They say *"quero água"* or *"something to charge my phone"*, or they show a photo.

The goal was a prototype assistant that:

1. takes a natural-language request (text, or text plus a photo) in a web chat,
2. figures out which product the customer means,
3. finds where that product is, using a memory the robot built on its own while moving around, with no manual catalogue step,
4. walks the robot to it and does a short visual approach so it ends up about a metre from the product,
5. tells the customer when it has arrived.

## Architecture

The system has five layers. The language model decides *what* to do; the robot stack decides *how* to do it. MCP is the contract between the two.

```mermaid
flowchart TD
    U["Customer<br/>text query / product photo"] --> FE["Web chat<br/>(browser, live camera feed)"]
    FE -- "HTTP request" --> API["FastAPI backend<br/>sessions · SSE event stream · robot state proxy"]
    API --> AG["Retail agent<br/>Gemini 2.5 Flash · tool-use loop"]
    AG -- "tool calls (MCP / JSON-RPC)" --> MCP["MCP skill server<br/>(dimOS)"]

    subgraph SKILLS["Robot-side skills"]
        FIND["Product lookup"]
        NAV["Navigate to pose"]
        CLOSE["Visual close-in"]
        AISLE["List products in area"]
    end
    MCP --> SKILLS

    subgraph RAG["Product memory (retrieval)"]
        EMB["SigLIP 2 text encoder"] --> VDB[("LanceDB<br/>image + text vectors,<br/>map pose per product")]
    end
    FIND --> EMB
    VDB -- "best match + map pose" --> AG

    subgraph INGEST["Passive discovery (runs while the robot moves)"]
        CAM["Robot camera + odometry"] --> GV["Gemini Vision<br/>structured product extraction"]
        GV --> SIG["SigLIP 2 image/text embeddings"]
        SIG --> DEDUP["Spatial + visual deduplication"]
    end
    DEDUP --> VDB

    NAV --> ASTAR["A* replanning navigation<br/>(dimOS)"]
    CLOSE --> DET["Open-vocabulary detection<br/>(Falcon Perception)"]
    DET --> LIDAR["LiDAR ray-cast distance"]
    ASTAR --> GO2["Unitree Go2 Pro<br/>WebRTC link"]
    LIDAR --> GO2

    AG -. "arrival + follow-up reply (SSE)" .-> FE
```

<!-- IMAGE: web chat interface screenshot (chat on the left, robot camera feed and detection log on the right) -->

A typical request, *"Where is the olive oil?"*:

1. The web chat sends the message to the backend, which hands it to the agent. The UI shows live status ("Thinking…") over Server-Sent Events.
2. Gemini calls the **product lookup** tool. The backend runs the cross-modal search and returns the best match with its stored map pose.
3. The backend **auto-chains** the navigation call itself, without waiting for a second LLM turn, and replies: *"Found it, heading there now."*
4. A background watcher waits for the navigation planner to report arrival, runs the **visual close-in**, asks the LLM for a short arrival message and pushes it to the chat: *"Here we are! Anything else?"*

More detail, including the full sequence diagram: [docs/architecture.md](docs/architecture.md).

## How the agent works

- **LLM-as-planner, not end-to-end VLA.** End-to-end vision-language-action models need robot demonstration data that didn't exist for this task, and they are too heavy for an interactive loop on a mobile robot. Instead, Gemini 2.5 Flash plans over a small library of purpose-built skills, and each skill uses a model chosen for its job.
- **Tools over MCP.** The robot exposes its skills through a Model Context Protocol server. The agent discovers them at runtime (the list is cached with a short TTL, so new skills show up without a restart) and turns them into Gemini function declarations. Any MCP-capable agent could drive the same robot.
- **A curated action space.** Low-level control-plane tools (the arrival check and the close-in manoeuvre) are hidden from the LLM and called only by deterministic backend code. The model can't trigger physical motion at an arbitrary point in the conversation, and the timing and safety logic lives in one place.
- **Server-side auto-chain.** A successful product lookup always triggers navigation in code. This removes a whole LLM round-trip per request and stops the model from "forgetting" to move.
- **Asynchronous arrival.** The chat request returns as soon as the robot starts moving. Arrival, close-in and the follow-up message come later over SSE. If the customer changes their mind mid-trip, the old watcher is cancelled so no stale "we're here" message appears.
- **Conversation state.** Per-session history is kept in Gemini's chat sessions, so the backend itself stays stateless.
- **Query normalisation.** The system prompt tells the agent to issue every product lookup as a short English visual description, keeping brand names verbatim. This one rule is the biggest accuracy lever in the system (see [Evaluation](#evaluation)).
- **Photos.** When a customer attaches a photo, the agent describes the product in English and runs the same text→image lookup, so photos and typed requests share one retrieval path.
- **dimOS.** The robot side is built on [dimOS](https://github.com/dimensionalOS/dimos), an open-source reactive robotics framework that provides the Go2 WebRTC integration, the MCP server, mapping and A* navigation. The retail modules run on top of its base Go2 navigation blueprint. Its higher-level "agentic" blueprint was deliberately not used, because its generic CLIP-based memory and skills didn't fit a retail product memory.

## Retrieval (RAG) pipeline

The product memory is the "knowledge base" the agent is grounded in. Nobody fills it by hand: the robot builds it while it moves.

**Ingestion (passive discovery)**

1. **Movement gate.** A camera frame is processed only after the robot has moved at least 0.5 m since the last one, which keeps vision API calls down.
2. **Structured extraction.** Gemini Vision returns JSON for each visible product (name, brand, category, a short visual descriptor, bounding box, confidence, label readability, and whether the name is generic or read from the label).
3. **Quality gate.** A crop is kept only if the model is confident (≥ 0.9), or moderately confident (≥ 0.7) and the label is at least partly readable (≥ 0.5). This replaced an earlier blur filter that turned out to be a poor proxy.
4. **Embedding.** Each crop is embedded with SigLIP 2 (base, 86M params, 768-d, L2-normalised). A text vector of name + brand is stored as well.
5. **Localisation.** Each record stores the robot's pose when it saw the product (the navigation goal) and a LiDAR ray-cast estimate of the product's own position.
6. **Deduplicating upsert.** The vision model names the same object differently from frame to frame (a water bottle was "Water Bottle" in one pass and a hallucinated brand in another), so names can't be the key. A new detection merges into an existing record when it is within 1.5 m, in the same category, and either its image embedding is similar enough (the threshold depends on whether either side is a generic name) or its name tokens largely overlap. Merges keep the sharper crop and the most frequent name.

**Search**

- The query (already rewritten into English by the agent) is embedded with SigLIP 2's **text** encoder and matched against the stored **image** vectors with approximate nearest-neighbour search in LanceDB. Because retrieval never reads the stored name, the vision model's naming noise doesn't affect search results.
- The top match comes back with its descriptor fields and map pose. That pose is what the robot navigates to, and the visual descriptor is the fallback prompt for the detector during close-in.

**Grounding the answer**

- The retrieved record (name, brand, category, location) goes back to the model as the tool result, and the agent writes its reply from that. The navigation goal is taken straight from the record by backend code, never from text the model generates.
- Plain nearest-neighbour search always returns *something*, which is a problem for products that aren't in stock. A distance threshold for "not found" was evaluated (results below): it rejects products from absent categories but not near-twins, which is the main open grounding problem.

## Evaluation

Two separate test setups were used:

- **Live lab:** the physical Go2 Pro in an indoor corridor built from white partition panels, with three objects chosen to stress detection differently: a textbook (dense label), a water bottle (small, reflective) and a suitcase (large, featureless). Constant lighting, no bystanders.
- **Offline retrieval catalogue:** 25 products across 6 categories (beverages, snacks, personal care, stationery, electronics, textbooks), one synthetic shelf image each, generated with GPT-Image-1. It deliberately includes same-brand products, look-alike packaging and overlapping names. Keeping it separate measures retrieval independently of camera quality.

<!-- IMAGE: lab setup photo -->

### Results

| Experiment | Setup | Result |
|---|---|---|
| **Passive discovery** | 3 trials, one pass past 3 objects, DB cleared between trials | **100% precision**: exactly 3 entries per trial, 0 false positives; on average 2.8 raw detections merged per object |
| **Retrieval, English natural queries** | 25 queries, production text→image path, LLM bypassed | **Top-1 0.96 · Top-3 1.00 · MRR 0.980** |
| **Retrieval, Portuguese queries** | 3 × 25 queries (exact name / name + brand / name only) | Top-1 **0.40 / 0.36 / 0.32** · Top-3 0.60 / 0.44 / 0.48 · MRR 0.480 / 0.387 / 0.393 |
| **Retrieval, minimal English (1–3 words)** | 25 queries, e.g. "scissors", "USB-C cable" | Top-1 **24/25 (96%)** |
| **Customer-photo queries** | 25 home-context photos (different images from the index), described by Gemini, then searched | Usable query 25/25 · Top-1 **23/25 (92%)** · Top-3 **24/25 (96%)** |
| **Category-level queries** | 10 vague queries ("a snack", "something to write with") | **9/10** top-1 in an acceptable category |
| **Absent products** | 10 queries for products not in the catalogue, distance threshold τ = 1.78 | **8/10** correctly refused; 23/25 (92%) present products still retained. τ was tuned on the same catalogue, so these numbers are optimistic |
| **Navigation + visual close-in** | 3 lab objects, full chain from stored pose | Arrived **3/3**, re-detected **3/3** (no fallback needed); mean final standoff **1.33 m** (1.1–1.6 m) vs. 1.0 m target |
| **End-to-end** | 19 instrumented runs, chat request → arrival message | **19/19 completed**, none hit the 180 s timeout |

### Latency (19 runs, navigation travel time excluded)

| Phase | Mean | Median | Min | Max |
|---|---|---|---|---|
| First LLM call | 1,685 ms | 1,554 ms | 1,006 ms | 3,038 ms |
| Close-in + arrival reply | 9,295 ms | 9,351 ms | 1,470 ms | 20,161 ms |

- A warm product lookup (embedding + vector search) has a median of **214 ms**, so the agent decides where to go in under two seconds.
- The arrival reply LLM call has a median of 1.1 s (P95 2.9 s).
- The first lookup of a server session takes **15–25 s** because the embedding model is loaded on demand. This is a one-off cost and is excluded above.
- Total task time is dominated by the robot physically moving, not by inference.

### What the numbers say

- **Language alignment beat model choice.** SigLIP 2 was trained mostly on English image–text pairs. Portuguese product names (the catalogue's language) barely activate its visual features, which accounts for the gap of roughly 60 percentage points. Rather than spend scarce GPU memory on a bigger multilingual encoder (the 8 GB GPU had to fit both the embedding model and the detector), the agent rewrites every query into English. That step costs almost nothing, because the LLM already reads every message.
- **Ablation:** taking the category token out of the stored text embedding improved Portuguese text-to-text retrieval by 12–20 pp but hurt cross-lingual queries. This now only affects the text vector, which is kept for future re-ranking.
- **Limits:** the retrieval index and the photo queries are synthetic, and the lab has 3 objects. Real robot-scanned crops are noisier, so real-world retrieval is expected to be lower. Store-scale accuracy, restocking over time, crowds and changing lighting were not tested.

## My contribution

Based on the thesis, the boundary between my work and the frameworks it builds on:

**Built by me (thesis author)**
- The overall five-layer architecture and the decision to use LLM-as-planner over MCP
- The Gemini retail agent: tool discovery and filtering, the tool-use loop, the server-side auto-chain, the arrival watcher, the system prompt including the English query-rewriting rule
- The FastAPI backend (chat, per-session SSE event bus, robot state and camera proxy) and the browser chat interface (text and image input, live status, camera feed)
- The product memory: LanceDB schema, the generic-aware deduplication and merge logic, crop quality scoring
- The passive discovery pipeline: movement-gated sampling, Gemini Vision structured extraction, the confidence-based quality gate, SigLIP 2 embeddings, pose and waypoint recording
- Cross-modal retrieval over SigLIP 2
- The retail skill library on the robot side, including the visual close-in skill (open-vocabulary detection with Falcon Perception, a LiDAR ray-cast distance estimator, approach control)
- The whole evaluation: test design, synthetic catalogue, query sets, lab experiments, latency instrumentation, analysis

**Provided by frameworks and tools I used**
- **dimOS** (open source): Go2 connection over WebRTC, the reactive module system, the MCP server, the robot's built-in motion commands, mapping, A* replanning navigation and frontier exploration
- **Models:** Gemini 2.5 Flash / Gemini Vision (Google), SigLIP 2 (Google), Falcon Perception
- **Hardware:** Unitree Go2 Pro

Academic supervision: Prof. Nuno Lau and Prof. Eurico Pedrosa, with Prof. Cláudio Teixeira (University of Aveiro).

## Challenges and lessons learned

- **Reliability came from taking decisions away from the LLM.** If the model has to issue the navigation call itself after a successful lookup, it can skip it, and the extra round-trip costs time. Moving that step into deterministic code (the auto-chain) and hiding low-level motion tools from the model made the pipeline more predictable and faster.
- **A noisy vision model can still feed a clean memory.** Gemini Vision's product names were inconsistent and sometimes hallucinated. The fix was to stop depending on names at all: spatial and visual evidence for deduplication on the write path, image vectors for search on the read path.
- **Check the embedding model's language before tuning anything else.** The 32–40% vs. 96% gap was the single largest effect in the project, and a rule in the system prompt (rewrite queries into English) was enough to close it.
- **Grounding needs an "I don't know".** Nearest-neighbour search always answers. A distance threshold catches obviously absent products, but not near-twins such as two orange juices from different brands. The planned fix is a confirmation step showing the top 3 when the match is uncertain (the right product was in the top 3 in every failure observed), plus hybrid re-ranking on brand and text.
- **Latency budget: the physical world dominates.** Inference took about 2 s. Walking and the close-in step took far longer. The one computational problem was a 15–25 s cold start from loading the embedding model lazily, which preloading at startup would remove.
- **A small parameter can have a visible physical effect.** The close-in step was capped at 1.2 m per move, so the robot stopped at 1.33 m on average instead of 1.0 m. Raising the cap or allowing a second detect-and-approach iteration fixes it.
- **Hardware constraints shape the design.** With an 8 GB GPU shared by the detector and the embedding model, the smallest SigLIP 2 checkpoint was the only option. Compensating in the LLM layer was cheaper than buying a bigger model.

## Tech stack

- **LLM / agent:** Gemini 2.5 Flash (google-genai SDK), function calling, Model Context Protocol (JSON-RPC)
- **Vision-language:** Gemini Vision (structured JSON output), SigLIP 2 (`siglip2-base-patch16-224`, Hugging Face Transformers), Falcon Perception (open-vocabulary detection)
- **Retrieval:** LanceDB (embedded vector DB, ANN search with scalar filters)
- **Backend:** Python 3.12, FastAPI, Uvicorn, asyncio, Server-Sent Events
- **Frontend:** vanilla JavaScript (ES modules), MJPEG camera stream
- **Robotics:** dimOS, Unitree Go2 Pro, WebRTC, L1 LiDAR, A* replanning navigation, NumPy (camera/LiDAR geometry)
- **Evaluation:** GPT-Image-1 for the synthetic catalogue and customer-photo queries; Top-k accuracy, MRR, latency instrumentation

## Links

- 📄 Thesis: <!-- TODO: University of Aveiro repository link -->
- 💼 LinkedIn: <!-- TODO: LinkedIn profile URL -->
- 🐙 GitHub: [github.com/AfonsoLob](https://github.com/AfonsoLob)
