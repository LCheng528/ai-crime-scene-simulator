# AI Crime Scene Investigation Simulator

A 3D detective game in Unreal Engine 5 where Google Gemini writes a new murder case for every playthrough. The player searches the scene, collects evidence, asks an in-world AI companion for hints, then writes a conclusion that the AI grades.

UNSW final-year capstone (COMP3900), May to August 2026. Graded 98 HD. Built by a team of five for a UNSW academic client.

| Case briefing | AI hint companion |
|---|---|
| ![Detective's notebook showing a generated case](screenshots/1-case-briefing.jpg) | ![In-world AI companion answering questions](screenshots/2-ai-hint-companion.jpg) |
| **Evidence inspection** | **Graded conclusion** |
| ![Evidence detail with forensic departments](screenshots/3-evidence.jpg) | ![Score breakdown for the player's conclusion](screenshots/4-graded-conclusion.jpg) |

## The problem

An AI-written case is only useful if every clue it mentions exists as a real object in the 3D level and the player never sees the solution. Left alone, a language model will invent a knife that is not in the room.

## How it works

```mermaid
flowchart LR
    P[Player picks a theme] --> UE[Unreal Engine 5<br/>C++ and Blueprints]
    UE -- request with allowed objects --> API[FastAPI backend]
    API --> G[Gemini writes the case]
    G --> V{Validation in code}
    V -- fails --> R[Bounded retry]
    R --> G
    V -- passes --> S[Player-safe case<br/>solution stays on server]
    S --> UE
    UE --> SP[Evidence spawned<br/>into the scene]
    UE -- hints and final answer --> API
```

The game sends the backend a list of objects that exist in the level. Gemini can only build a case from those objects. Every case is checked by code before play, and the game only ever receives the parts the player is allowed to see.

## My role

Scrum Master and developer.

- Engineered the pipeline turning Gemini-written cases into physical evidence in the 3D scene, achieving zero errors and zero warnings across all accepted cases.
- Designed a closed catalogue of 13 collectible objects across 4 rooms and 9 locations, constraining Gemini to real scene objects and eliminating invented evidence.
- Hardened case loading with validation and safe handling of invalid object and spawn IDs, keeping every case playable when Gemini returned faulty data.
- Integrated the in-game hint panel and answer submission with the AI backend, bridging the game and AI sub-teams to deliver live hints and graded answers.
- Authored the client-server API contract that aligned 6 gameplay systems on one interface, keeping every case solution hidden from players.
- Steered client expectations across 3 sprint reviews, translating demo feedback into agreed features such as the in-world AI companion.
- Rebalanced sprint work when a team member left mid-project, absorbing most of their tickets and keeping the team on course for 98 HD.
- Mastered Unreal Engine 5 with no prior game development experience, growing into the core developer behind the case-to-evidence pipeline.

## Results

- 98 HD.
- 7 of 9 evaluation criteria fully met. The other 2 were partly met: the fallback when Gemini is unavailable, and two navigation issues found in playtesting.
- Tested through structured self-testing and feedback from the client, tutor and peers at each sprint demo.

## Stack

Unreal Engine 5.7 (C++, Blueprints), Python, FastAPI, Google Gemini, Jira, GitHub, Diversion

## About this repository

This is a write-up. The source code is in the course's private GitHub Classroom repository, which belongs to UNSW.
