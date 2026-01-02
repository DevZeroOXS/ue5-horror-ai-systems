# Horror AI Systems (Unreal Engine 5)

A modular horror AI system built in Unreal Engine 5, focused on readable behavior, predictable tension, and extensibility.  
This repository documents the design and implementation of multiple AI behavior modes developed as part of a contract project.

---

## Overview

This project implements a shared AI architecture supporting multiple horror enemy behaviors, including dynamic pursuit, stun interactions, and scripted tension moments.

The system prioritizes:
- clarity of behavior
- reuse of core AI logic
- easy tuning and iteration
- client-facing flexibility for animations, FX, and audio

All AI behaviors are built using Unreal Engine’s Behavior Trees, Blackboards, AI Perception, and NavMesh systems.

---

## Implemented AI Modes

### Kill Mode
- Wanders within a defined radius when idle
- Uses Sight Sense to detect the player
- Charges aggressively when the player is spotted
- Executes a lethal attack when in range
- Despawns after remaining out of the player’s view for a configurable duration

### Stun Mode
- Shares core behavior with Kill Mode
- Shorter despawn time when the player looks away
- Applies a stun effect instead of killing the player
- Used for controlled scare pacing and encounter variety

### Scripted Mode (Planned)
- Moves between predefined waypoints or remains stationary
- Reacts to player sight with retreat or despawn behavior
- Designed for narrative-driven tension rather than dynamic stalking

---

## Technical Highlights

- Shared AI Controller for multiple behavior variants
- Behavior Tree–driven state management
- AI Perception (Sight, with Hearing planned)
- NavMesh-based wandering, searching, and pursuit
- Blueprint Interfaces to decouple AI logic from visuals, audio, and animation
- Configurable despawn logic based on player visibility

---

## Documentation

Detailed technical breakdowns and design decisions are documented in the dev logs:

- 📄 **[Horror AI Behavior Modes – Dev Log](DevLogs/2026-01-01_Horror_AI_Modes.md)**

Each dev log focuses on:
- system architecture
- challenges encountered
- solutions and tradeoffs
- planned improvements

---

## Planned Improvements

- Occlusion-aware visibility checks using line traces
- AI Perception Hearing sense with sound lure interaction objects
- Final implementation of Scripted Mode for authored encounters
- Additional tuning and polish for edge cases

---

## Engine & Tools

- Unreal Engine 5
- Blueprints
- Behavior Trees & Blackboards
- AI Perception
- NavMesh
- Diversion Source Control

---

## Notes

This repository is intended as a **portfolio and documentation project**.  
It focuses on AI system design, behavior clarity, and problem-solving rather than complete gameplay implementation.

---

## Author

Developed by **Ryan Swanzy**  
Gameplay / Systems / AI Development  
