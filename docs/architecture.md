# Architecture in more detail

This page goes deeper than the [README](../README.md). It describes the design at the level of the published thesis and has no source code.

## Design principles

Planning and execution are kept apart. The LLM side only deals with language and structured data. The robot side deals with sensor streams, coordinate frames and motor commands, and knows nothing about the conversation. When something breaks, it's usually obvious which side to look at.

Reasoning runs in the cloud and execution runs locally. A hosted LLM handles the planning and language understanding, so the robot doesn't need a big onboard GPU. Perception, navigation and motor control run locally, so a slow network doesn't make the robot slow to react.

The product memory fills itself as the robot moves. Stock in a store changes every day, and keeping a catalogue up to date by hand would be expensive.

MCP sits between the agent and the robot, so the LLM, the detector, the embedding model and the vision model can each be swapped without touching the others.

## The five layers

![Five-layer architecture](images/architecture.png)

| Layer | What it does |
|---|---|
| Browser frontend | A development and debugging interface (the plan is to replace it with customer voice input). Chat with text and images (button, drag-and-drop or paste), a live status indicator, the robot camera feed and telemetry, and a log of discovered products |
| FastAPI backend | The chat endpoint, a per-session SSE event stream with keep-alives, and proxies for robot state and the camera, so the browser only talks to one origin |
| Retail agent | Gemini 2.5 Flash chat sessions, MCP tool discovery and filtering, the tool-use loop, the auto-chain and the arrival watcher |
| Robot stack (dimOS) | The MCP skill server, retail skills, passive discovery, perception, the product memory and A* navigation |
| Hardware | Unitree Go2 Pro with a front RGB camera (1280×720, about 120° field of view), L1 LiDAR and IMU/odometry, connected over WebRTC |

## Request lifecycle

<p align="center">
  <img src="images/request_sequence.png" alt="Sequence diagram for 'Where is the olive oil?': chat request, product lookup, server-side auto-chain to navigation, first reply, arrival watcher, visual close-in, arrival reply over SSE" width="760">
</p>

Solid arrows are synchronous calls, dashed arrows are returns, and grey dashed arrows are SSE events sent asynchronously. The green box is the server-side auto-chain. The chat request returns once the lookup is done and navigation has been dispatched. Everything after that comes over SSE, and the watcher gives up after 180 s.

## Agent details

The agent asks the MCP server for its tool list and caches it for 30 s, so a newly registered skill appears without restarting the backend.

Two control tools are hidden from the LLM: the one-shot arrival flag and the close-in manoeuvre. If the model called the arrival flag during a normal turn, for example, it would quietly use up the "navigation finished" signal and the watcher would never see it.

Each model turn either returns text, which ends the loop, or function calls. The calls run concurrently, and all their results go back to the model on the next turn.

When a lookup returns a product, the prototype's backend sends the navigation goal straight away (the auto-chain in the diagram). The model gets both results at once and writes a single confirmation. This was a shortcut for the prototype. A better design is for the agent to reply with the top 3 matches and let the customer pick before the robot moves, which also covers products that don't exist but have a close substitute.

Each session has at most one watcher. A new navigation goal cancels the old watcher, so changing your mind halfway through works properly.

Gemini 2.5 Flash runs the conversation because it's fast and cheap and handles tool calls well. Scanning uses a stronger Gemini Flash vision model, since extraction quality matters more there than response time.

## Product memory

![Passive discovery pipeline](images/discovery_pipeline.png)

A record has three kinds of fields:

- what the product is: name, brand, category, a short visual description, how many times each name was seen, the number of observations, when it was last seen, extraction confidence, whether the name is generic, and a crop quality score
- where it is: the robot's pose when it saw the product, which is used as the navigation goal because the product is visible from there, and the product's own ray-cast position, which is used for deduplication
- vectors: a SigLIP 2 image embedding of the crop, which production searches, and a text embedding of name plus brand, kept for future re-ranking

There are aisle and shelf fields for a real store. In the lab they just hold rough labels derived from coordinates, and prices weren't extracted.

### Deduplication

Using the product name as the key fails in two ways. The same object gets different names in different frames, and two different objects can rightly share a name (a "water bottle" at each end of the store). So the merge rule looks at several kinds of evidence:

1. The candidate has to be within 1.5 m of the new detection's ray-cast position. That radius is generous because the streamed point cloud is sparse at first and fills in over time.
2. It has to be in the same category.
3. Either the image embeddings are similar enough, or at least 75% of the name tokens match (ignoring accents). The image threshold depends on whether the names are generic: 0.75 when both are specific, 0.70 when both are generic, and 0.50 when one is generic and the other specific.
4. Specific names beat generic ones. A generic record gets upgraded when a specific name arrives. Otherwise the record takes whichever name has been seen most often, and it keeps the sharper crop.

Text-embedding similarity isn't used for merging. For short product names it lands between 0.93 and 0.99 for almost any pair, so it can't tell products apart.

## Visual close-in

Once A* navigation reaches the stored pose, the robot runs one detect-and-approach step:

1. Falcon Perception looks for the product using its name as the prompt. If it finds nothing, it tries again with the stored visual description.
2. The centre of the bounding box is turned into a ray and moved into the world frame using odometry. The distance is the median of the LiDAR points inside a ±2° cone around that ray.
3. The robot stops if the product is within 1.0 m and roughly centred (within 10% of the image width), or if getting closer would push it out of frame.
4. Otherwise it moves forward by the remaining distance, limited to between 0.2 and 1.2 m, and turns to centre the product.

<p align="center">
  <img src="images/close_in_flow.png" alt="Close-in control flow: capture frame, Falcon detect by name then by stored visual descriptor, LiDAR ray-cast, stop when centred and within 1 m or when the box would leave the frame, otherwise relative move" width="560">
  <br><em>One detect-and-approach step of the visual close-in.</em>
</p>

<p align="center">
  <img src="images/lidar_raycast.png" alt="LiDAR ray-cast: the bounding-box centre is back-projected from the camera frame into a world-frame ray, and the distance is taken from LiDAR points inside a small cone around it" width="640">
  <br><em>Distance estimation: the box centre becomes a ray in the world frame, and the distance comes from the LiDAR points within ±2° of it.</em>
</p>

Because of the 1.2 m limit, the robot stops short of the target whenever it arrives more than about 2.2 m away. That's where the 1.33 m average in the evaluation comes from.

## Future work

These come from the thesis:

- replace the auto-chain with the agent offering the top 3 matches and letting the customer choose
- re-rank results using text and brand matches alongside the image score
- measure what larger or multilingual SigLIP models would gain against the extra GPU memory
- trigger discovery when a likely product comes into view, instead of every 0.5 m
- load the models at startup to get rid of the cold start
- test in a real store with real customers, crowds and changing light
