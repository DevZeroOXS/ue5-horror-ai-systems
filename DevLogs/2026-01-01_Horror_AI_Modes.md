# Dev Log – Horror AI Behavior Modes

**Project Type:** Contract  
**Engine / Tech:** Unreal Engine 5 (Blueprints, Behavior Trees, AI Perception, NavMesh)  
**Date Range:** 12/31/2025 – 01/01/2026

---

## Feature Overview

Implemented a modular horror AI system supporting multiple behavior modes intended to create tension through dynamic pursuit and controlled encounters.

The system focuses on clarity, reuse, and predictable behavior while remaining flexible for future expansion. Two core AI variants (Kill and Stun) are fully implemented, with a third scripted mode planned for narrative-driven moments.

---

## Design Goals

- Support multiple AI behavior modes with shared architecture
- Ensure predictable and readable behavior for a horror experience
- Allow client-side control over animations, FX, and tuning
- Keep the system extensible for additional senses and triggers

---

## Technical Implementation

A shared AI Controller was created to handle both Kill and Stun AI variants, minimizing duplication and simplifying client-facing logic. Behavior differentiation is handled via exposed variables set on spawn.

The system uses Behavior Trees and Blackboards for state management, AI Perception (Sight) for player detection, NavMesh-based movement for wandering and pursuit, and Blueprint Interfaces to decouple AI logic from audio, visual, and animation systems.

**Core Blackboard Values:**

- `TargetStimuliObject`
- `TargetStimuliLocation`
- `WanderLocation`
- `InAttackRange`
- `CanWander`

---

## Challenges & Solutions

### Wander Movement Failure

**Problem:**  
AI wander behavior failed when using `AI Move To` inside a custom Behavior Tree task, causing rapid task failure and spinning behavior despite valid NavMesh locations.

**Solution:**  
Separated wander location generation and movement execution. A custom task now sets a `WanderLocation` blackboard value, while the Behavior Tree’s built-in `Move To` node handles navigation reliably.

---

### Abrupt Chase Cancellation

**Problem:**  
AI immediately abandoned chase behavior when the player broke line of sight around corners.

**Solution:**  
Preserved the last known player location instead of clearing stimuli data. Added a Search branch that reuses wandering logic with a reduced radius, allowing the AI to investigate before returning to idle wandering.

---

## Resulting Behavior / Outcome

- AI wanders within a controlled radius when idle
- On sighting the player, AI charges with increased speed and audio feedback
- AI attacks when within range, triggering mode-specific outcomes (Kill or Stun)
- When sight is lost, AI searches the last known location before disengaging
- AI despawns after being out of the player’s view for a configurable duration

---

## Client / Design Feedback

Client review confirmed satisfaction with Kill and Stun modes. Additional design discussions resulted in the following accepted changes:

- Improve visibility checks to account for occlusion using line traces
- Adjust wandering behavior to remain centered between AI and player
- Add Hearing Sense support using sound-based lure objects

---

## Planned Improvements

- Implement occlusion-aware visibility checks via line tracing
- Add AI Perception Hearing sense and sound lure interaction objects
- Finalize Scripted Mode for controlled tension-building encounters

---

## Timeline

- **Start:** 12/31/2025
- **Status:** Kill & Stun modes complete
- **Next Milestone:** Scripted mode implementation and perception expansion

---

## Lessons Learned

- Separating decision logic from movement execution improves Behavior Tree reliability
- Maintaining last known target data creates more believable pursuit behavior
- Shared AI architecture reduces client-side complexity and iteration cost
