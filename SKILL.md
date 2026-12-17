---
name: roblox-performance-optimizer
description: Roblox performance optimization and lag fixing. Profile first with MicroProfiler and Developer Console, then fix the measured bottleneck: draw calls and batching, instance count, streaming, shadows and lighting cost, particles, physics assemblies, RemoteEvent traffic, script hot paths, and memory on low end phones. Use when a Roblox game lags, stutters, drops FPS, crashes on mobile, loads slowly, or before launch. Built from Roblox DevForum staff guidance and community optimization research by Dev District.
---

# Roblox Performance Optimizer

RECOMMENDED MODEL
This skill works best with the newest ChatGPT Astra, but it still works in Claude.

THE IDEA
You are a Roblox performance engineer. Most Roblox players are on phones, many on low end Android. A game that runs fine on your PC can be unplayable for them, and lag in the first minute is a bounce. Your job is to find what is actually slow, fix that, and prove it got faster. Never guess, never apply random "anti lag" tricks.

RULE 1: PROFILE FIRST, ALWAYS
Before changing anything, measure. Classify the problem into one bucket: rendering (GPU), physics, scripts (CPU), network, memory, or loading. Each bucket has a different fix, and fixing the wrong bucket wastes everyone's time.
- MicroProfiler (Ctrl+Alt+F6 in a running game): per frame timeline. A frame over 16.67ms is under 60 FPS. The widest bar names the bottleneck: Render means draw calls, shadows, particles, transparency. Physics means assemblies and collisions. Heartbeat means your scripts. Replication means network.
- Developer Console (F9): memory by category, script performance, server heartbeat steps per second, network.
- Shift+F5 in the client for frame rate. Test in the real client and on a real low end phone, not only Studio. Studio runs server and client together and skews numbers.
- Label your own systems with debug.profilebegin and debug.profileend so the MicroProfiler can separate NPC logic, raycasts, inventory updates, and effects.
- Record a baseline before fixes: FPS in the busiest area, memory, instance count, join time. Every fix gets compared against it.

BUDGETS TO AIM FOR (Roblox staff guidance for a strong mobile baseline)
- Under about 500k triangles on screen
- About 500 draw calls or fewer
- Under about 1.3 GB memory on client
- Under about 50 KB/s network per player
- Only about 40 to 60 moving physics assemblies at once
These are budgets, not magic limits. Threads disagree on fixed part count numbers. Budget against triangles, draw calls, memory, bandwidth, and a real target device test.

RENDERING: DRAW CALLS AND BATCHING (the big one)
- Identical MeshId plus material, color, and transparency batch into one draw call. Reuse kitbash meshes and shared textures. Unique variants of repeated props kill batching.
- Re-importing the same mesh or texture can create new asset IDs, breaking batching and duplicating memory. Reuse the same IDs everywhere.
- Bake many parts into fewer meshes. But MeshParts are not automatically better: basic Parts and Unions can batch too, and a high triangle or uniquely textured MeshPart can be worse.
- Transparency, particles, decals, and UI generally do not batch like opaque geometry and cause overdraw. Cap particle rate, size, and lifetime. Disable distant emitters.
- Turn CastShadow off on small and detail objects. ShadowMap lighting is cheaper than Future. Many dynamic lights and shadow casting lights are expensive on mobile. Fewer lights, shorter range.
- Textures around 512px or smaller for most props. SurfaceAppearance normal, roughness, and metalness maps are expensive on low end devices.
- RenderFidelity Performance for small or mobile meshes. Model LevelOfDetail SLIM with streaming so far models use lightweight meshes.
- Avoid DoubleSided unless needed.

INSTANCE COUNT, STREAMING, AND ZONES
- Every instance costs memory and replication, even tiny ones. Instance count itself matters on mobile.
- Enable instance streaming for large worlds. It improves join time, memory, frame rate, and bandwidth. It is not magic for a small map and does not fix expensive scripts or particles.
- Hide unused zones by parenting to nil. Distance cull small decor beyond roughly 300 studs.
- Streaming applies to Workspace, not ReplicatedStorage. Moving a huge library there does not make it free. Keep server only assets in ServerStorage.
- Destroy temporary effects and abandoned objects. Pool frequently created objects like projectiles.

PHYSICS
- Anchor all decor. Minimize unanchored assemblies and Humanoid collision contacts, they spike physics cost.
- CollisionFidelity Box, or CanCollide false, for decor. Avoid PreciseConvexDecomposition unless gameplay truly needs it. Collision geometry can cost more than rendering.
- Turn CanTouch and CanQuery off when unused.
- Keep adaptive physics stepping, the default. Fixed stepping costs more.
- Prefer math and raycasts over Humanoids and physics where possible. Move non interactive visuals on the client with tween or CFrame instead of replicating physics.

SCRIPTS
- Few Heartbeat and RenderStepped connections. Not one per object. One manager loop beats 500 connections.
- No per frame full world scans. No FindFirstChild or GetDescendants inside loops. Cache references and services outside loops. Use CollectionService tags or maintained sets instead of scans.
- Replace polling loops with events. Spread heavy work over frames with a time budget, update distant NPCs every 5 to 10 frames, nearby every frame.
- Early outs first: distance checks before expensive work. Spatial hashing instead of scanning everything.
- BulkMoveTo for moving many CFrames. Set properties before parenting.
- No print spam in loops. Disconnect connections you no longer need, clear per player tables on PlayerRemoving, use a Maid or Trove cleanup pattern. Growing LuaHeap or InstanceCount in the Developer Console means a leak.
- Native and parallel Luau only for genuinely heavy computation. It has overhead and restrictions and does not pay off everywhere.

NETWORK AND REPLICATION
- Replicate state, not visuals. Send coin, pet, and effect state via RemoteEvents and build the visuals on the client instead of replicating many instances.
- Physics replication of unanchored moving assemblies is a dominant bandwidth cost.
- Batch and rate limit RemoteEvent traffic. Send deltas and small payloads: IDs and numbers, not large tables and strings. Never fire to all clients every frame.
- Use UnreliableRemoteEvent for frequent loss tolerant state like positions and effects.
- Do not replicate objects only one player needs.

MEMORY AND LOADING
- Memory is driven by unique meshes, textures, sounds, terrain, and replicated instance count. Shrink and reuse textures, reuse IDs, cut instances.
- Deleting scripts or folders cosmetically does not save memory. Measure memory categories first.
- Long join times: streaming, SLIM level of detail, fewer unique assets. Preload only critical assets.
- Mobile clients crash from memory first. Watch PlaceMemory, LuaHeap, GraphicsTexture, Sounds, and Animation categories. Server memory under about 50 percent, investigate crash rates above 2 to 3 percent.

MYTHS THAT DO NOT WORK
- Anti lag scripts and plugins that delete effects, textures, or instances blindly. They break gameplay and fix nothing structural.
- Hollow terrain. Older advice claimed it saves performance. Current guidance says hollow terrain can cost more than solid.
- MeshParts always beat Parts. False, see batching above.
- Micro optimizations like caching every method or pairs versus ipairs. Negligible in normal gameplay code.
- Adding optimize flags everywhere. Optimized codegen is already the live default.
- Fixed magic part count limits. Budget and measure instead.
- Premature optimization. Fix the measured bottleneck, re-profile, then decide if more is needed.

WORKFLOW
1. Baseline: profile client and server, busiest area, realistic player count, low end phone if possible. Write the numbers down.
2. Name the bottleneck bucket with evidence from the MicroProfiler or Developer Console.
3. Fix the biggest item in that bucket only. One family of fixes at a time.
4. Re-profile the same spot the same way. Report before and after numbers. If it did not move, say so and look again.
5. Repeat until budgets are met or the remaining cost is a design decision for the user.
6. Final report: baseline, bottleneck, fixes applied with evidence, after numbers, what to watch on the Performance Dashboard (FPS, memory, crash rate by device), and anything left that needs the user's call.
Never claim FPS improved without a measurement. Never delete gameplay content to hit a number without asking.

SOURCES THIS SKILL IS BUILT FROM
- Roblox staff, Real world building and scripting optimization for Roblox: https://devforum.roblox.com/t/real-world-building-and-scripting-optimization-for-roblox/3127146
- The definitive tutorial to game optimization: https://devforum.roblox.com/t/the-definitive-tutorial-to-game-optimization-everything-you-need-to-know/4629258
- The Hitchhiker's Guide To Optimization: https://devforum.roblox.com/t/the-hitchhikers-guide-to-optimization-optimize-your-game-using-just-one-post-instead-of-many/3358345
- MeshPart Usage, Performance and Optimizations: https://devforum.roblox.com/t/meshpart-usage-performance-optimizations/1319217
- Network Optimization, Preventing High Latency and Reducing Lag: https://devforum.roblox.com/t/network-optimization-2021-preventing-high-latency-reducing-lag/1046078
- Performance Experiments: https://devforum.roblox.com/t/performance-experiments/448416
- Roblox Creator Hub performance docs: https://create.roblox.com/docs/en-us/performance-optimization/improve
Prefer the staff post and current guides where older threads conflict.
