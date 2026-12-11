# Architecture deep dive

This page goes further than the [README](../README.md). It describes the design at the level of the published thesis and contains no source code.

## Design principles

1. **Separate planning from execution.** The LLM layer only handles language and structured data. The robot stack only handles sensor streams, coordinate frames and motor commands, and knows nothing about the conversation. When something fails, it is clear which side to look at.
2. **Cloud reasoning, local execution.** Planning and language understanding run on a hosted LLM, so the robot doesn't need a large onboard GPU. Perception, navigation and actuation run locally, so physical responsiveness doesn't depend on the network.
3. **Passive knowledge accumulation.** The product memory fills itself as the robot moves. Stock in a store changes daily, so a hand-maintained catalogue would be expensive and quickly out of date.
4. **Model-agnostic boundary.** MCP sits between the agent and the robot. The LLM, detector, embedding model and vision model can each be replaced without changing the others.

## The five layers

| Layer | Responsibility |
|---|---|
| Browser frontend | Chat with text and image input (button, drag-and-drop, paste), live status indicator, robot camera feed and telemetry, log of discovered products |
| FastAPI backend | Chat endpoint, per-session SSE event stream (with keep-alives), proxies for robot state and camera so the browser talks to a single origin |
| Retail agent | Gemini 2.5 Flash chat sessions, MCP tool discovery and filtering, tool-use loop, auto-chain, arrival watcher |
| Robot stack (dimOS) | MCP skill server, retail skills, passive discovery, perception, product memory, A* navigation |
| Hardware | Unitree Go2 Pro: front RGB camera (1280×720, ~120° FOV), L1 LiDAR, IMU/odometry, connected over WebRTC |

## Request lifecycle

```mermaid
sequenceDiagram
    actor C as Customer
    participant F as Web chat
    participant A as Agent (Gemini)
    participant R as Robot skills (MCP)
    participant G as Go2

    C->>F: "Where is the olive oil?"
    F->>A: chat request
    A-->>F: SSE status: Thinking
    A->>R: product lookup("olive oil")
    R-->>A: product record + map pose
    Note over A,R: auto-chain (no LLM turn)
    A->>R: navigate to pose
    R->>G: A* navigation goal
    A-->>F: SSE action: navigating
    A-->>F: reply "Found it, heading there now."
    loop every 0.5 s (max 180 s)
        A->>R: arrived yet?
    end
    G-->>R: goal reached
    A->>R: visual close-in (internal tool)
    R->>G: relative move
    A-->>F: SSE arrival + "Here we are! Anything else?"
```

The chat request returns once the lookup and navigation dispatch are done. Everything after that arrives asynchronously over SSE.

## Agent details

- **Tool discovery:** the agent lists tools from the MCP server and caches the list for 30 s, so skills registered later show up without restarting the backend.
- **Filtered action space:** two control-plane tools (the one-shot arrival flag and the close-in manoeuvre) are removed from what the LLM sees. Calling the arrival flag from a model turn, for example, would silently consume a navigation-complete signal.
- **Loop:** each model turn either returns text (done) or function calls. Calls are dispatched concurrently, and all results go back to the model in the next turn.
- **Auto-chain:** when a lookup returns a product, navigation is dispatched immediately in code, and the model gets both results together so it can write one confirmation message.
- **Watcher per session:** a new navigation goal cancels any watcher already running for that session, so redirections mid-trip work correctly.
- **Model choice:** Gemini 2.5 Flash for the interactive agent, picked for low latency and cost with good tool calling. A stronger Gemini Flash vision model is used for scanning, where extraction quality matters more than per-call latency.

## Product memory

Each record combines three groups of fields:

- **Descriptive:** name, brand, category, short visual descriptor, alias counts, number of observations, last seen, extraction confidence, generic-name flag, crop quality score
- **Spatial:** the robot's pose when it saw the product (used as the navigation goal, since by construction the product is visible from there), and the product's own ray-cast position (used for deduplication)
- **Vectors:** a SigLIP 2 image embedding of the crop (searched in production) and a text embedding of name + brand (stored for future re-ranking)

Aisle and shelf fields exist for a real store deployment. In the lab they were filled with coarse labels derived from coordinates, and price was not extracted.

### Deduplication

Keying records on the product name fails in two ways. The same object gets different names across frames, and two different objects can correctly share a name ("water bottle" at both ends of a store). The merge rule therefore combines several kinds of evidence:

1. **Spatial gate:** candidates must be within 1.5 m of the new detection's ray-cast position. The radius is generous because the streamed point cloud is sparse and fills in over time.
2. **Category gate:** different categories never merge.
3. **Either** image-embedding cosine above a threshold that depends on genericity (0.75 when both names are specific, 0.70 when both are generic, 0.50 when one is generic and the other specific), **or** at least 75% token overlap between names (accent-insensitive).
4. Specific-name candidates win over generic ones. A generic record is upgraded when a specific name arrives, and otherwise the most frequently seen alias becomes the canonical name. The sharper crop is kept.

Text-embedding similarity was deliberately not used for merging: for short product names it sits at 0.93–0.99 almost regardless of the product, so it can't tell products apart.

## Visual close-in

After A* navigation reaches the stored pose, one detect-and-approach step runs:

1. Detect the product with Falcon Perception using its name as the prompt. If that finds nothing, retry with the stored visual descriptor.
2. Back-project the centre of the bounding box into a ray, transform it into the world frame using odometry, and take the median distance of the LiDAR points inside a ±2° cone around the ray.
3. Stop if the product is within 1.0 m and centred (±10% of image width), or if moving closer would push it out of frame.
4. Otherwise, move forward by the remaining distance clamped to 0.2–1.2 m, and turn to centre the product.

Because of the 1.2 m cap, the robot ends short of the target whenever it arrives more than about 2.2 m away. That is the source of the 1.33 m mean standoff measured in the evaluation.

## Future work (from the thesis)

- Show the top 3 candidates for confirmation when a match is uncertain
- Hybrid re-ranking that combines cross-modal scores with text and brand matches
- Benchmark larger or multilingual SigLIP checkpoints against the VRAM cost
- Trigger discovery from detected product content instead of distance travelled
- Preload models at startup to remove the cold start
- Store-scale trials with real customers, crowds and changing lighting
