<div align="center">

<a href="https://devdistrict.xyz"><img src="assets/dev-district-logo.png" width="420" alt="Dev District" /></a>

# Roblox Performance Optimizer

</div>

Roblox Performance Optimizer is a lag fixing and FPS optimization skill for Roblox games, by [Dev District](https://devdistrict.xyz).

Most of your players are on phones. This skill profiles your game first, finds the real bottleneck, fixes it, and proves it got faster. No anti lag scripts, no guessing, no deleting your game to hit a number.

Built from Roblox DevForum staff guidance and the best community optimization research, with sources linked in the skill.

## What it fixes

- Low FPS and stutter on mobile, crashes on low end phones, slow loading
- Draw calls and batching: reused meshes and textures, fewer unique props
- Instance count, streaming, zone loading, distance culling
- Shadow, lighting, particle, and transparency cost
- Physics assemblies, collision fidelity, Humanoid contact spikes
- Script hot paths: per frame scans, polling loops, memory leaks
- RemoteEvent spam and replication bandwidth: replicate state, not visuals
- Memory: texture sizes, unique assets, server only assets in the right place

## Budgets it aims for

From Roblox staff guidance for a strong mobile baseline: under about 500k triangles, about 500 draw calls, under about 1.3 GB client memory, under about 50 KB/s per player, and only about 40 to 60 moving physics assemblies.

## How it works

1. Baselines your game with the MicroProfiler and Developer Console, busiest area, real device when possible.
2. Names the bottleneck with evidence: rendering, physics, scripts, network, memory, or loading.
3. Fixes the biggest item in that bucket, one family at a time.
4. Re-profiles the same spot and reports before and after numbers.
5. Repeats until budgets are met, then hands you a report and what to watch on the Performance Dashboard.

It also calls out the myths that do not work: anti lag scripts, hollow terrain, MeshParts always beat Parts, and magic part count limits.

## Use it

This skill works best with the newest ChatGPT Astra, but it still works in Claude.

Copy `SKILL.md` into your AI assistant skill folder, open your game, and say "my game lags, optimize it" or "fix my FPS on mobile".

## Credit

Made by Dev District. Tools for Roblox creators.
Website: https://devdistrict.xyz
Discord: https://discord.gg/vb6ccYmbEn
