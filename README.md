# AI-Powered Robotic Dog for In-Store Product Assistance

A Unitree Go2 Pro robot dog that helps customers find products. A Gemini agent works out what the customer wants, looks it up in a product memory the robot built on its own while moving around, and walks the customer to it.

> Code is proprietary (Mindera); this repo documents the project.
> MSc thesis in Informatics Engineering at the University of Aveiro, done as an internship at Mindera from September 2025 to June 2026.

### Demo

[![Demo: web chat, robot camera and third-person view side by side](docs/images/demo_poster.jpg)](docs/media/demo.mp4)

*Click to watch the 2.5-minute lab demo. I play the customer and type requests into the development chat: a programming book, a backpack, a suitcase, then something to drink. The robot finds each one and walks to it. On the left is the web chat, in the middle the robot's camera and discovery log, and on the right a third-person view.*

### At a glance

| | |
|---|---|
| What | LLM-as-planner robot assistant. Text or a photo goes in (voice is planned), and the robot walks to the product |
| Agent | Gemini 2.5 Flash calling tools on a Model Context Protocol (MCP) server |
| Retrieval | Text-to-image search with SigLIP 2 embeddings in LanceDB, over a product memory filled by Gemini Vision as the robot moves |
| Robot | Unitree Go2 Pro on dimOS, A* navigation, open-vocabulary detection plus LiDAR for the final approach |
| Results | 96% Top-1 retrieval on English queries, 100% discovery precision, 19 of 19 instrumented end-to-end runs completed, under 2 s to decide where to go |
| Main lesson | The language of the query mattered more than any model choice. Portuguese queries got 32-40% Top-1 until the agent started rewriting them in English |

---

## The problem

Retail service robots are usually built around command menus, product catalogues someone has to maintain by hand, and detectors that only know a fixed list of classes. Customers don't talk like that. They say *"quero água"* or *"something to charge my phone"*, or they hold up a photo.

The goal was a prototype assistant that:

1. takes a request in natural language (text, or text plus a photo, with voice as the next step),
2. figures out which product the customer means,
3. finds where it is, using a memory the robot built itself with no manual catalogue step,
4. walks there and does a short visual approach, stopping about a metre from the product,
5. tells the customer it has arrived.

This is a thesis prototype, not a finished product. The web chat is something I built for development and debugging. The real goal is for customers to just talk to the robot, and the architecture has a place for speech-to-text to plug in.

## Architecture

There are five layers. The language model decides what to do and the robot stack decides how to do it, with MCP as the interface between them.

![Five-layer architecture: chat/image input, browser frontend, FastAPI backend, Gemini retail agent, dimOS stack over MCP, Unitree Go2 Pro over WebRTC](docs/images/architecture.png)

The skills inside the dimOS stack are product lookup, navigating to a pose, visual close-in and listing the products in an area. Under them sit the product memory (SigLIP 2 and LanceDB), the passive discovery pipeline, Falcon Perception and the A* planner.

Here's what happens when someone asks *"Where is the olive oil?"*:

1. The web chat (the development stand-in for voice) sends the message to the backend, which passes it to the agent. The UI shows live status like "Thinking…" over Server-Sent Events.
2. Gemini calls the product lookup tool. The backend runs the text-to-image search and returns the best match together with the map pose where it was seen.
3. The backend sends the robot there right away, without waiting for another LLM turn, and replies *"Found it, heading there now."*
4. A background watcher waits for the planner to report arrival, runs the visual close-in, asks the LLM for a short arrival message and pushes it to the chat: *"Here we are! Anything else?"*

[docs/architecture.md](docs/architecture.md) has the full sequence diagram and more detail.

## How the agent works

<p align="center">
  <img src="docs/images/llm_planner.png" alt="LLM-as-planner: a language goal goes to the LLM, which calls skills from a skill library (find product, navigate, close in) that issue motor commands" width="340">
</p>

I went with an LLM-as-planner design instead of an end-to-end vision-language-action model. VLAs need robot demonstration data, which didn't exist for this task, and they're too heavy for an interactive loop on a mobile robot. Here Gemini 2.5 Flash plans over a small set of skills, and each skill uses whichever model suits it.

The robot exposes those skills through an MCP server. The agent fetches the tool list at runtime and caches it briefly, so a new skill shows up without restarting anything, then converts the tools into Gemini function declarations. Any agent that speaks MCP could drive the same robot.

Not every tool is visible to the model. The arrival check and the close-in manoeuvre are only called from backend code, so the LLM can't start the robot moving at some random point in a conversation, and all the timing and safety logic lives in one place. In the prototype, a successful product lookup also triggers navigation directly in code. That saves an LLM round trip and the model can't forget to move, but the customer never gets a say: the robot heads for the closest match even when the exact product isn't in the store. The next version should have the agent reply with the top 3 matches and let the customer pick one, because when the requested product doesn't exist, a similar one is often what they want.

The chat request returns as soon as the robot sets off. Arrival, close-in and the follow-up message arrive later over SSE. If the customer changes their mind halfway, the old watcher is cancelled, so they never get a "we're here" for the product they abandoned. Conversation history lives in Gemini's chat sessions, so the backend itself is stateless.

One line in the system prompt does a lot of work: every product lookup has to be a short English visual description, with brand names kept exactly as given. It turned out to be the single biggest accuracy factor in the system (see [Evaluation](#evaluation)). Photos go through the same path. The agent describes the product in English and runs the same text-to-image lookup.

The robot side runs on [dimOS](https://github.com/dimensionalOS/dimos), an open-source robotics framework that provides the Go2 WebRTC connection, the MCP server, mapping and A* navigation. My retail modules sit on top of its basic Go2 navigation setup. I didn't use its higher-level agentic setup, because its generic CLIP-based memory and skills weren't a good fit for a product memory.

## Retrieval (RAG) pipeline

The product memory is what the agent's answers are grounded in, and nobody fills it in by hand. The robot builds it as it moves.

### Ingestion

![Passive discovery pipeline: movement-gated camera frames go to Gemini Vision for structured extraction, each product is embedded with SigLIP 2 (text and image), and the result is combined with the odometry waypoint into a deduplicated LanceDB upsert](docs/images/discovery_pipeline.png)

1. A camera frame is only processed once the robot has moved at least 0.5 m since the last one. This keeps the number of vision API calls down.
2. Gemini Vision returns JSON for every product it can see: name, brand, category, a short visual description, a bounding box, how confident it is, how readable the label was, and whether the name was read off the label or guessed from the shape.
3. A crop is kept if the model is very confident (at least 0.9), or fairly confident (at least 0.7) with a label that's at least partly readable (0.5 or more). An earlier version filtered on blur instead, and blur turned out to say very little about whether the extraction was any good.
4. Each crop is embedded with SigLIP 2 (base model, 86M parameters, 768 dimensions, L2-normalised). A text vector of name plus brand is stored alongside it.
5. The record stores the robot's pose when it saw the product, which becomes the navigation goal, plus a LiDAR ray-cast estimate of where the product itself is.
6. The vision model doesn't name things consistently. The same water bottle was "Water Bottle" in one pass and a made-up brand in another, so the name can't be the key. A new detection is merged into an existing record if it's within 1.5 m, in the same category, and either looks similar enough by image embedding (the threshold depends on whether the names are generic) or shares most of its name tokens. A merge keeps the sharper crop and the most common name.

### Search

The agent has already rewritten the query in English. It's embedded with SigLIP 2's text encoder and compared against the stored image vectors using approximate nearest-neighbour search in LanceDB. Search never looks at the stored name, so the vision model's naming mistakes don't affect it.

The top match comes back with its description and map pose. The robot navigates to that pose, and the visual description is the backup prompt for the detector during close-in.

### Grounding

The retrieved record (name, brand, category, location) goes back to the model as the tool result, and the model writes its reply from that. The navigation goal comes straight from the record in backend code, not from anything the model writes.

The weak spot is that nearest-neighbour search always returns something, even for products the store doesn't have. I tested a distance threshold for "not found" (results below). It rejects products from categories that aren't in the catalogue at all, but not near-twins of products that are. Letting the customer choose from the top 3 deals with this better than a threshold, since the near-twin may be exactly what they'd settle for.

## Evaluation

I used two separate setups.

The live lab was a corridor of white partition panels with the real Go2 Pro and three objects, each picked to test detection differently: a textbook with a dense label, a small reflective water bottle, and a large plain suitcase. Lighting was constant and nobody walked through.

For retrieval I used an offline catalogue of 25 products in 6 categories (beverages, snacks, personal care, stationery, electronics, textbooks), with one synthetic shelf image each, generated with GPT-Image-1. It includes products from the same brand, products with similar packaging, and products with overlapping names. Keeping it separate from the lab meant retrieval could be measured without camera quality getting in the way.

<p align="center">
  <img src="docs/images/lab_overview.jpg" alt="Lab overview: the Go2 at rest inside a corridor made of white partition panels" width="38%">
  &nbsp;
  <img src="docs/images/lab_corridor.jpg" alt="Lab corridor with the suitcase against the end wall" width="38%">
</p>

### Results

| Experiment | Setup | Result |
|---|---|---|
| Passive discovery | 3 trials, one pass past 3 objects, database cleared between trials | 100% precision. Exactly 3 entries per trial, no false positives, 2.8 raw detections merged per object on average |
| Retrieval, English queries | 25 natural queries on the text-to-image path, LLM bypassed | Top-1 0.96, Top-3 1.00, MRR 0.980 |
| Retrieval, Portuguese queries | 3 × 25 queries (exact name / name + brand / name only) | Top-1 0.40 / 0.36 / 0.32, Top-3 0.60 / 0.44 / 0.48, MRR 0.480 / 0.387 / 0.393 |
| Retrieval, short English queries | 25 queries of 1-3 words, like "scissors" or "USB-C cable" | Top-1 24/25 (96%) |
| Customer photos | 25 photos of the products at home (not the indexed images), described by Gemini and then searched | Usable query 25/25, Top-1 23/25 (92%), Top-3 24/25 (96%) |
| Vague queries | 10 queries like "a snack" or "something to write with" | 9/10 returned a product from a sensible category |
| Absent products | 10 queries for products not in the catalogue, distance threshold τ = 1.78 | 8/10 correctly refused, and 23/25 (92%) of present products still found. τ was tuned on this same catalogue, so treat these numbers as optimistic |
| Navigation + close-in | 3 lab objects, full chain from the stored pose | Arrived 3/3, re-detected 3/3 without needing the fallback prompt, mean final distance 1.33 m (range 1.1-1.6 m) against a 1.0 m target |
| End-to-end | 19 instrumented runs, from chat request to arrival message | 19/19 completed, none hit the 180 s timeout |

![Top-1 retrieval accuracy by query type: text-to-image (production) reaches 0.96 for English queries but 0.32-0.40 for Portuguese ones; text-to-text-vector shown for comparison](docs/images/retrieval_accuracy.png)

*The orange and green bars are the text-to-image path used in production. "Cross-lingual" means English queries against the catalogue, whose product names are in Portuguese. The blue bars compare against the stored text vectors, which production doesn't use.*

### Latency

These are 19 runs, not counting the time the robot spends walking.

| Phase | Mean | Median | Min | Max |
|---|---|---|---|---|
| First LLM call | 1,685 ms | 1,554 ms | 1,006 ms | 3,038 ms |
| Close-in + arrival reply | 9,295 ms | 9,351 ms | 1,470 ms | 20,161 ms |

![Latency per phase, median and P95: LLM planning 1.55 s / 2.59 s, retrieval 0.21 s / 0.26 s, visual close-in 7.87 s / 18.99 s, arrival reply 1.20 s / 2.94 s](docs/images/latency.png)

A warm product lookup (embedding plus vector search) takes 214 ms at the median, so the agent knows where to go in under two seconds. The arrival-reply LLM call is quick because the prompt is short and no tools are called. The first lookup after the server starts takes 15-25 s because the embedding model loads on demand. That only happens once, so it's left out of the numbers above. Overall, the robot walking takes far longer than any of the inference.

### What the numbers say

The language gap is the biggest finding. SigLIP 2 was trained mostly on English image-text pairs, so Portuguese product names (the language the catalogue is in) barely connect to its visual features, which explains a gap of about 60 percentage points. A bigger multilingual encoder might have helped, but the 8 GB GPU already had to hold both the embedding model and the detector. Having the agent rewrite every query in English was much cheaper, since the LLM reads every message anyway.

I also ran a small ablation on the stored text embedding. Dropping the category word improved Portuguese text-to-text retrieval by 12-20 points but hurt the cross-lingual queries. Production searches image vectors, so this only matters if the text vector gets used for re-ranking later.

There are clear limits. Both the retrieval index and the customer photos are synthetic, and the lab had three objects. Crops scanned by the robot are noisier, so real-world retrieval will probably be lower. I didn't test store-scale catalogues, restocking over time, crowds or changing light.

## My contribution

This is the split between my work and what I built on, as described in the thesis.

What I built:
- the five-layer architecture and the choice of an LLM planner over MCP
- the Gemini agent, with its tool discovery and filtering, the tool-use loop, the auto-chain, the arrival watcher, and the system prompt including the English rewriting rule
- the FastAPI backend (chat, per-session SSE events, robot state and camera proxy) and the browser chat (text and image input, live status, camera feed)
- the product memory: the LanceDB schema, deduplication and merging, and crop quality scoring
- the passive discovery pipeline: movement-gated sampling, Gemini Vision extraction, the confidence-based filter, SigLIP 2 embeddings, and pose recording
- text-to-image retrieval with SigLIP 2
- the retail skills on the robot side, including the visual close-in (Falcon Perception detection, LiDAR ray-cast distance estimation, approach control)
- the whole evaluation: test design, synthetic catalogue, query sets, lab experiments, latency instrumentation and analysis

What I used:
- dimOS (open source), for the Go2 WebRTC connection, the module system, the MCP server, the robot's built-in motion commands, mapping, A* navigation and frontier exploration
- the models: Gemini 2.5 Flash and Gemini Vision, SigLIP 2, and Falcon Perception
- the Unitree Go2 Pro itself

My supervisors were Prof. Nuno Lau and Prof. Eurico Pedrosa, with Prof. Cláudio Teixeira collaborating (University of Aveiro).

## Challenges and lessons learned

Keeping the low-level motion tools away from the LLM made the robot predictable: the model decides what to look for, and code decides when the robot actually moves. I went a step further and made navigation follow every successful lookup automatically. It's fast, but it takes the choice away from the customer.

A noisy vision model can still produce a clean memory. Gemini Vision's product names were inconsistent and sometimes invented, so I stopped relying on names. Deduplication uses position and image similarity, and search uses image vectors.

It's worth checking the embedding model's language coverage before tuning anything else. The difference between 32-40% and 96% was the largest effect in the whole project, and a single system-prompt rule fixed it.

The system needs a way to say "I don't know". Nearest-neighbour search always returns an answer, and a distance threshold only catches products that are clearly absent. It misses near-twins, like two orange juices from different brands. In every failure I saw, the right product was still in the top 3. So instead of navigating straight to the first result, the agent should name the top 3 and let the customer choose. Re-ranking on brand and text would help on top of that.

Inference took about 2 seconds, while walking and the close-in took much longer. The only real computational problem was the 15-25 s cold start from loading the embedding model lazily, and preloading it at startup would remove that.

Small parameters have physical consequences. I capped each close-in step at 1.2 m, so the robot stopped at 1.33 m on average instead of 1.0 m. A higher cap, or a second detect-and-approach step, would fix that.

The hardware shaped a lot of the design. With one 8 GB GPU shared by the detector and the embedding model, the smallest SigLIP 2 checkpoint was the only one that fit, and making up for it in the LLM layer cost much less than a bigger GPU.

## Tech stack

- LLM and agent: Gemini 2.5 Flash (google-genai SDK), function calling, Model Context Protocol (JSON-RPC)
- Vision: Gemini Vision with structured JSON output, SigLIP 2 (`siglip2-base-patch16-224`, Hugging Face Transformers), Falcon Perception for open-vocabulary detection
- Retrieval: LanceDB (embedded vector database, ANN search with scalar filters)
- Backend: Python 3.12, FastAPI, Uvicorn, asyncio, Server-Sent Events
- Frontend: vanilla JavaScript (ES modules), MJPEG camera stream
- Robotics: dimOS, Unitree Go2 Pro, WebRTC, L1 LiDAR, A* navigation, NumPy for the camera and LiDAR geometry
- Evaluation: GPT-Image-1 for the synthetic catalogue and customer photos, Top-k accuracy, MRR, latency instrumentation

## Links

- LinkedIn: [linkedin.com/in/afonso-lob](https://www.linkedin.com/in/afonso-lob)
- GitHub: [github.com/AfonsoLob](https://github.com/AfonsoLob)
