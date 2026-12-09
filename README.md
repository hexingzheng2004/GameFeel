# GameFeel Interaction Demo

A compact Unity prototype exploring **game feel** — how code, animation, and audio work
together to make player interaction feel responsive.

![Unity](https://img.shields.io/badge/Unity-2022.3-black?logo=unity)
![C#](https://img.shields.io/badge/C%23-100%25-239120?logo=csharp)

## Demo Video
▶ [Watch the 41-second gameplay demo](https://b23.tv/2EtNBqV)

## Overview
This project was built as a personal study of game feel rather than as a full game. The goal
was to isolate the small variables that decide whether an action feels good — input latency,
animation timing, hit feedback, knockback strength — and tune them deliberately.

## Features
- **Player control** — responsive movement and jumping with frame-independent handling
- **Combat loop** — shooting, hit detection, and damage feedback
- **Enemy reaction** — knockback and staggered hit response on impact
- **Animation integration** — state-driven animation transitions tied to gameplay logic
- **Dynamic audio** — an audio system that triggers sound effects from gameplay events
- **Parameter tuning pass** — systematic adjustment of movement and feedback values

## Technical Highlights
| Area | Implementation |
|---|---|
| Input response | Logic-frame vs. animation-frame separation to remove perceived delay |
| Collision | Trigger-based hit detection with layered collision setup |
| Feedback | Combined animation + audio + knockback cues on a single impact event |
| Audio | Centralized audio manager triggering clips by event, not by script |

## Tech Stack
- **Engine:** Unity (2D/3D built-in pipeline)
- **Language:** C#
- **Version control:** Git / GitHub

## Getting Started
1. Clone the repository
   `git clone https://github.com/hexingzheng2004/GameFeel.git`
2. Open the project folder in Unity Hub
3. Open `Assets/Scenes/Main.unity`
4. Press Play

## What I Learned
- Perceived responsiveness comes from **frame timing**, not raw input polling
- A single impact reads as satisfying only when animation, sound, and physics agree
- Tuning parameters is a design activity — the code can be correct while the feel is wrong

## Author
Xingzheng He — Computer Science, Zhejiang Wanli University
Contact: xingzheng_he@outlook.com
