# AI Crime Scene Investigation Simulator

**UNSW final-year capstone (COMP3900) · Grade: 98 (High Distinction) · Team of 5 · May – Aug 2026**

A 3D detective game in Unreal Engine 5.7 where Google Gemini, called through a Python FastAPI backend, writes a new murder case for every playthrough. The player walks the scene, collects evidence, asks an in-world AI companion for hints, then writes a free-text conclusion that the AI grades.

> This repository is a project write-up. The source code lives in the course's private GitHub Classroom repository, which UNSW owns, so it is not published here.

| Case briefing | AI hint companion |
|---|---|
| ![Detective's notebook showing a generated case](screenshots/1-case-briefing.jpg) | ![In-world AI companion answering questions](screenshots/2-ai-hint-companion.jpg) |
| **Evidence inspection** | **Graded conclusion** |
| ![Evidence detail with forensic departments](screenshots/3-evidence.jpg) | ![Score breakdown for the player's conclusion](screenshots/4-graded-conclusion.jpg) |

## The problem

A UNSW academic client wanted a crime-scene training game. Our twist was to have AI write a fresh case every time, so the game never runs out of content.

The risk: a language model will happily invent a knife that isn't in the room. A generated case is only useful if every clue it mentions exists as a real object in the 3D level, and the player can never see the solution.

## How it works

```mermaid
flowchart LR
    P[Player picks a theme] --> UE[Unreal Engine 5.7<br/>C++ + Blueprints]
    UE -- request with allowed objects --> API[FastAPI backend<br/>Python]
    API --> G[Google Gemini<br/>writes the case]
    G --> V{Deterministic<br/>validation}
    V -- fails --> R[Bounded retry]
    R --> G
    V -- passes --> S[Player-safe case<br/>solution kept server-side]
    S --> UE
    UE --> SP[Spawn evidence into the scene<br/>from scenario JSON]
    UE -- hints and final answer --> API
```

- **Closed object catalogue:** 13 collectible objects across 4 rooms and 9 locations. Gemini can only use objects that exist in the level, which stops it inventing evidence.
- **Deterministic validation with bounded retry:** every generated case is checked by code, not by asking the model to check itself. Faulty output is retried a limited number of times, and invalid IDs are handled safely, so every case stays playable when Gemini returns faulty data.
- **Player-safe response:** the API contract keeps the solution on the server. The game only receives what the player is allowed to see.
- **3 case themes,** an AI hint companion, and graded free-text conclusions (culprit, supporting evidence, reasoning chain).

## My role

**Scrum Master** for the five-person team, plus hands-on development.

- Ran 3 Jira sprints (115 tickets completed by the team). When a member left mid-project, I re-split the sprint work and took over most of their tickets.
- **Built the pipeline that turns Gemini-written cases into physical evidence in the 3D scene:** loading scenario JSON, validating it before spawning, and handling invalid object or spawn-point IDs without crashing. Every accepted case passed validation with zero errors and zero warnings.
- **Designed the object ID registry and hidden-clue spawn points** that limit Gemini to objects that really exist in the level.
- **Connected the in-game hint panel and final-answer submission to the AI backend.**
- **Wrote the client–server API contract** used by 6 gameplay systems.
- **Set up the shared GitHub repository and team workflow.**
- Drafted and reviewed client updates after each sprint demo. One result of that feedback: the chat panel became an in-world AI companion after Sprint 2.

Unreal Engine was new to me at the start, with no prior game development experience.

## Results

- **98 (High Distinction)**
- 7 of 9 evaluation criteria met in full; 2 partly met (graceful fallback when Gemini is down, and two navigation issues found in playtesting)
- Evaluated through structured self-testing and feedback from the client, tutor and peers at each demo. There was no formal user study.

## Stack

Unreal Engine 5.7 (C++, Blueprints) · Python 3.10+ · FastAPI + Uvicorn · Google Gemini · Jira · GitHub · Diversion (binary asset version control)

## Team

Five students in fixed roles: Product Owner, Scrum Master (me), AI/Backend, Gameplay/Systems, Frontend/Unreal. The Gemini prompting and backend were led by the AI/Backend developer. My build work is listed above.
