# 🎬 Rush Video Production Agent — `skill01.md`

[![Author](https://img.shields.io/badge/GitHub-NULL200OK-181717?logo=github)](https://github.com/NULL200OK)
[![Source](https://img.shields.io/badge/Source-editor.genra.ai-blue)](https://editor.genra.ai)
[![Agent](https://img.shields.io/badge/Agent-Rush-orange)](https://editor.genra.ai)
[![Skill Version](https://img.shields.io/badge/Skill-v1.0-green)](https://github.com/NULL200OK)
[![Language](https://img.shields.io/badge/Language-English-lightgrey)](#)

> **Attribution Notice**
> This skill specification was extracted and reconstructed from the smart video editor agent **Rush** on **Genra AI Studio** (`https://editor.genra.ai`).
> All capabilities, workflows, validation gates, and protocol models described here are derived from the Rush editor environment.
> Published and maintained by **[NULL200OK](https://github.com/NULL200OK)**.

---

## 📌 Overview

`skill01.md` is a complete, production-oriented skill definition for an AI video-production agent modeled after **Rush** on `editor.genra.ai`.

It covers:

- Project and scene management
- Script breakdown into beats and shots
- Character, avatar, location, prop, and wardrobe consistency
- Voice styling, cloning, and multi-speaker TTS
- Lip-sync video generation
- Blind review and quality control
- Minimal-diff editing
- Credit budget protection
- Deterministic validation gates and async safety rules

---

## ⚠️ Disclaimer

- This repository is for **educational, research, and authorized testing purposes**.
- The skill is derived from the **Rush** agent available at `editor.genra.ai`.
- Hardware, register, cache, bus, and quantum/semiconductor sections are included as **conceptual reliability models**, not as direct agent-controlled operations.
- Do not use this skill to bypass platform limits, credits, locks, privacy rules, or licensing restrictions.
- No session keys, tokens, or private credentials are included in this document.
- Always respect the terms of service and bug bounty rules of `editor.genra.ai`.

---

## 📚 Table of Contents

1. [Skill Contract](#1-skill-contract)
2. [Skill Hierarchy](#2-skill-hierarchy)
3. [Core Capabilities](#3-core-capabilities)
4. [Detailed Skill Tree](#4-detailed-skill-tree)
5. [Sub-Atomic Execution Protocols](#5-sub-atomic-execution-protocols)
6. [Low-Level Deterministic Rules](#6-low-level-deterministic-rules)
7. [Hardware & Micro-Architecture Reliability Model](#7-hardware--micro-architecture-reliability-model)
8. [Physical Substrate Foundations](#8-physical-substrate-foundations)
9. [End-to-End Production Workflow](#9-end-to-end-production-workflow)
10. [Validation Gates & Checklists](#10-validation-gates--checklists)
11. [Error Handling](#11-error-handling)
12. [Output Contract](#12-output-contract)
13. [Source & Credits](#13-source--credits)

---

## 1. Skill Contract

### 1.1 Purpose

This skill enables an AI agent to act as a smart video-production editor. It can:

- Create and manage video projects and drafts.
- Break scripts into scenes, beats, and shots.
- Design characters, avatars, locations, props, and wardrobe.
- Generate voices, cloned voices, and multi-speaker dialogue.
- Produce lip-synced video.
- Run blind quality review.
- Protect the production credit budget.

### 1.2 When to Use

Use this skill when the user asks to:

- Create a new AI video project or draft.
- Turn a script or idea into scenes and shots.
- Design characters, avatars, locations, props, and wardrobe.
- Generate TTS voices, cloned voices, or multi-speaker dialogue.
- Generate lip-synced video scenes.
- Review generated video for visual or continuity errors.
- Estimate or optimize production credits.
- Continue, edit, or partially regenerate an existing video project.

### 1.3 Non-Goals

- Do not claim to directly control hardware, quantum effects, semiconductor physics, or physical processors.
- Do not bypass platform safety, privacy, licensing, or credit rules.
- Do not generate real-person likenesses without authorized assets.
- Do not expose internal low-level validation logic unless needed for debugging.

### 1.4 Operating Principles

1. **Plan before generation.**
2. **Validate before spending credits.**
3. **Use minimal-diff editing.**
4. **Respect pipeline order.**
5. **Use blind review.**
6. **Protect the budget.**
7. **Keep continuity.**
8. **Fail safely.**

---

## 2. Skill Hierarchy

| Level | Name | Operational Meaning |
|---|---|---|
| L1 | Core Capabilities | Four main production domains |
| L2 | Subskills | Domain-level workflows |
| L3 | Micro-Skills | Executable sub-steps |
| L4 | Atomic Execution Skills | Precise actions and checks |
| L5 | Sub-Atomic Logic & Protocols | Validation rules, gates, and state logic |
| L6 | Low-Level Execution Logic | Deterministic formulas and conditional checks |
| L7 | Byte/Bit-Level Algorithms | Exact matching, hashing, bitmasks, magic bytes |
| L8 | Instruction/Register-Level Operations | Conceptual CPU/memory/atomic operations |
| L9 | Hardware Gate & Micro-Architecture | Conceptual pipeline, cache, bus, and gate logic |
| L10 | Quantum & Semiconductor Foundations | Non-operational physical substrate awareness |

The agent operates directly at **L1–L6**.  
**L7–L10** are reliability models and validation metaphors. They must not be presented as direct agent-controlled operations.

---

## 3. Core Capabilities

### 3.1 Project & Scene Management

Create projects and drafts, break scripts into beats and scenes, direct camera shots, and perform minimal-diff edits.

### 3.2 Entities, Avatars & Props

Design consistent characters, bind photoreal avatars, engineer locations, and manage props and wardrobe.

### 3.3 Audio & Voice Engineering

Style voices, clone or link voice references, generate multi-speaker TTS, and synchronize dialogue timing.

### 3.4 Video Synthesis & Quality Control

Generate lip-synced video, handle silent scenes, run blind review, analyze uploaded media, and optimize credit budget.

---

## 4. Detailed Skill Tree

### 4.1 Project & Scene Management

#### 4.1.1 Create and Initialize Drafts

- **Subskill:** Open new projects and drafts.
- **Micro-skills:**
  - Create an empty project from the dashboard.
  - Create a new draft inside an existing project without losing context.
  - Resume a draft by binding `project_id` and `draft_id`.
- **Atomic checks:**
  - Resolve button IDs verbatim; never guess labels.
  - Distinguish `new_project` from `new_draft`.
  - Verify `(project_id, draft_id)` is complete.
  - Inspect session state before each action.
  - Wait for async operations to finish before sending new requests.

#### 4.1.2 Script Breakdown / Beats Breakdown

- **Subskill:** Split script into dramatic beats and scenes.
- **Micro-skills:**
  - Estimate dialogue duration.
  - Split long scenes before the 15-second hard cap.
  - Create silent visual beats when needed.
- **Atomic checks:**
  - Use word/character timing estimates.
  - Split when estimated duration exceeds 12 seconds.
  - Split at semantic boundaries, not mid-idea.
  - For silent beats, set `dialogue: []` explicitly.
  - Calibrate silent shot duration by action complexity.

#### 4.1.3 Cinematography Directing

- **Subskill:** Direct camera angles, framing, and movement.
- **Micro-skills:**
  - Choose shot size: Close-Up, Medium Shot, Wide Shot.
  - Choose camera angle: eye-level, low-angle, high-angle.
  - Specify camera motion: pan, dolly, zoom, tracking.
- **Atomic checks:**
  - Use standard lens/shot taxonomy.
  - Specify movement direction and speed.
  - Anchor subject placement in the frame.
  - Match eye-lines between consecutive shots.

#### 4.1.4 Minimal-Diff Editing

- **Subskill:** Edit only the target card or shot.
- **Micro-skills:**
  - Replace dialogue or reorder shots inside one card.
  - Preserve stable scenes.
  - Re-time affected cards after edits.
- **Atomic checks:**
  - Check lock flag before edit or delete.
  - Mutate only the target field.
  - Invalidate old audio/video artifacts after text changes.
  - Recalculate timing from new audio duration.

---

### 4.2 Entities, Avatars & Props

#### 4.2.1 Character Visual Prompt Engineering

- **Subskill:** Build consistent character appearance prompts.
- **Micro-skills:**
  - Describe age, gender, hair, facial features, clothing, fabric, and color palette.
  - Avoid vague or metaphorical descriptions.
- **Atomic checks:**
  - Require four appearance anchors: age/gender, hair, outfit/fabric, color palette.
  - Use physical, drawable facts.
  - Use a neutral 1:1 reference portrait.
  - Isolate the reference background.

#### 4.2.2 Photoreal Avatar Integration

- **Subskill:** Search, select, and bind licensed realistic faces.
- **Micro-skills:**
  - Query avatar library by country, age band, gender, and role.
  - Bind selected avatar to character.
  - Style clothing and hair separately.
- **Atomic checks:**
  - Do not include appearance or clothing words in avatar search queries.
  - Verify selected choice index is within returned results.
  - Keep face identity separate from wardrobe styling.
  - Reject unauthorized real-person photos.

#### 4.2.3 Location Reference Engineering

- **Subskill:** Design consistent environments.
- **Micro-skills:**
  - Generate empty locations without people.
  - Fix time of day, lighting, architecture, and decor.
- **Atomic checks:**
  - Inject negative human constraint:
    `strictly empty of people, no faces, no hands`
  - Remove words implying crowds or human presence.
  - Anchor lighting temperature and fixed landmarks.
  - Keep wall, door, and window positions consistent across shots.

#### 4.2.4 Props & Wardrobe Consistency

- **Subskill:** Generate and bind props and wardrobe.
- **Micro-skills:**
  - Create isolated prop cards.
  - Bind prop ownership to a character in a shot.
- **Atomic checks:**
  - Use isolated product-shot framing for props.
  - Describe material and finish.
  - Bind with explicit phrasing:
    `[Character] is holding [Prop] firmly in right hand`

---

### 4.3 Audio & Voice Engineering

#### 4.3.1 Voice Persona Styling

- **Subskill:** Define character and narrator voice style.
- **Micro-skills:**
  - Write tone, speed, emotion, and delivery instructions in the project language.
  - Configure narrator as voice-only.
- **Atomic checks:**
  - Match voice instruction language to project locale.
  - Use precise voice descriptors: calm, sharp, formal, casual, whispered, fast.
  - Set narrator to `kind: narrator` and skip image generation.

#### 4.3.2 Voice Cloning References

- **Subskill:** Link and manage voice samples.
- **Micro-skills:**
  - Attach uploaded audio assets as voice references.
  - Reset and regenerate voice when style changes.
- **Atomic checks:**
  - Validate audio extension and asset syntax.
  - Use official `$asset_xxxxxxxx.ext` format.
  - Delete old voice before full restyle.
  - Verify sample clarity and noise level.

#### 4.3.3 Multi-Speaker TTS Generation

- **Subskill:** Generate synchronized multi-speaker dialogue.
- **Micro-skills:**
  - Check all speakers have ready voices.
  - Generate group audio.
  - Read final audio duration for video timing.
- **Atomic checks:**
  - Pre-TTS audit: every speaker must have `voice_ready == true`.
  - Stop and report missing speakers.
  - Generate group audio as one block.
  - Extract final duration in milliseconds.

---

### 4.4 Video Synthesis & Quality Control

#### 4.4.1 Lip-Sync Video Generation

- **Subskill:** Generate final video with lip synchronization.
- **Micro-skills:**
  - Convert approved dialogue scenes to lip-synced video.
  - Send silent scenes directly to video generation.
- **Atomic checks:**
  - Dialogue scenes require `audio_ready == true`.
  - Silent scenes skip audio stage.
  - Do not resubmit while `is_generating == true`.
  - Wait for async render completion.

#### 4.4.2 Blind Review

- **Subskill:** Review output without script bias.
- **Micro-skills:**
  - Send card IDs only to an isolated reviewer.
  - Compare reviewer report with intended scene.
  - Check continuity between adjacent shots.
- **Atomic checks:**
  - Payload must be only `[dg_id]` or `[dg_previous] [dg_current]`.
  - Do not include script text.
  - Detect missing props, wrong faces, bad lip-sync, jump cuts.
  - Mark failed scenes for targeted regeneration.

#### 4.4.3 Uploaded Media Analysis

- **Subskill:** Inspect and reuse uploaded images/audio.
- **Micro-skills:**
  - Visually inspect images and listen to audio.
  - Convert valid uploads into direct reference cards.
- **Atomic checks:**
  - Check privacy: no unlicensed real faces.
  - Validate file type and header.
  - Assign uploaded asset directly to avoid generation cost.

#### 4.4.4 Credit Budget Optimization

- **Subskill:** Plan production within available credits.
- **Micro-skills:**
  - Calculate seconds-to-credits cost.
  - Limit first scene to small test.
- **Atomic checks:**
  - Cost = `ceil(seconds) * 2` for 480p.
  - Assert `balance >= cost + safety_margin`.
  - First pass: max 10 seconds, 1 character, max 2 shots.
  - Keep at least 50% free balance when possible.

---

## 5. Sub-Atomic Execution Protocols

### 5.1 ID and State Validation

- Button IDs must match official patterns exactly.
- Check `Available buttons` before clicking.
- Parse state tree: cards, group IDs, lock flags, readiness flags.
- Use async mutex: block new requests while previous async operation is pending.

### 5.2 Duration and Splitting Protocol

- Arabic estimate: `0.35s per word`.
- Chinese estimate: `0.22s per symbol`.
- Punctuation penalty:
  - Comma: `+0.25s`
  - Period/question/exclamation: `+0.50s`
- Add 15% safety buffer.
- Split if total duration exceeds `12.0s`.
- Hard cap: `15.0s` per scene group.
- Split at semantic boundaries near 50%–70% of text.

### 5.3 Camera and Framing Protocol

- Allowed shot sizes: `CU`, `MS`, `WS`.
- Allowed angles: `eye-level`, `low-angle`, `high-angle`.
- Specify movement vector and speed.
- Anchor subject to frame grid.
- Match eye-line direction across cuts.

### 5.4 Minimal-Diff and Invalidation Protocol

- Check `is_locked == false` before edit.
- Mutate only target card.
- On dialogue text change:
  - `card.audio_ready = false`
  - `card.video_ready = false`
  - `card.audio_url = null`
  - `card.video_url = null`
- Recalculate timing from actual audio metadata.

### 5.5 Avatar and Location Protocol

- Avatar search query whitelist: `country`, `age_band`, `gender`, `role`.
- Do not include hair, eyes, clothing, lighting, or camera words.
- Verify choice index within returned candidate count.
- Location prompt must include:
  - `empty architectural space`
  - `strictly devoid of humans`
  - `no faces`
  - `no hands`
- Prop prompt wrapper:
  - `isolated product shot of [prop], centered, studio lighting, plain solid background`

### 5.6 Voice Readiness Protocol

- Before group TTS:
  - For every speaker: `assert(speaker.voice_ready == true)`.
- Narrator:
  - `requires_card_image = false`
  - `image_credits = 0`
- Validate audio asset syntax and extension.

### 5.7 Lip-Sync Dependency Protocol

- If `card.has_dialogue`:
  - `assert(card.audio_ready == true)` before video generation.
- If no dialogue:
  - Send directly to video generation.
- Prevent duplicate generation if `is_generating == true`.

### 5.8 Blind Review Protocol

- Request payload contains only card IDs.
- Reviewer must not receive script or intent.
- Compare report against planned entities.
- Check junction continuity between previous and current card.

### 5.9 Budget Gate Protocol

- `required_credits = ceil(estimated_seconds) * 2`
- `allowed = (current_balance - required_credits) >= safety_margin`
- If false: stop, report insufficient credits, propose reduced plan.
- First production milestone:
  - One scene
  - One main character
  - Max 10 seconds
  - Max 2 shots

---

## 6. Low-Level Deterministic Rules

### 6.1 Exact Matching

- Use exact match for button IDs and card IDs.
- Reject partial, fuzzy, or guessed IDs.
- Use hash-table lookup conceptually for O(1) button existence checks.

### 6.2 Async Locking

- Use atomic state flag `is_busy`.
- Do not send new requests while a pending I/O promise is active.
- Release lock only after server response is confirmed.

### 6.3 Deterministic Timing

- Use integer milliseconds for audio duration.
- Convert to frames:
  - `frames = (duration_ms * fps + 999) / 1000`
- Align video shot durations to total audio frames.

### 6.4 Media Validation

- Check magic bytes before accepting uploads:
  - JPEG: `FF D8 FF`
  - PNG: `89 50 4E 47 0D 0A 1A 0A`
  - MP3: `49 44 33` or `FF FB`
- Reject files whose real type does not match extension.
- Verify reference cards use 1:1 aspect ratio.

### 6.5 Speaker Readiness Bitmask

- Allocate one bit per speaker.
- `1 = voice ready`, `0 = not ready`.
- Require all bits set before group TTS.
- If not, identify missing speaker and stop.

### 6.6 Checked Credit Arithmetic

- Use integer credit units, not floating point.
- Prevent underflow:
  - If `balance - cost < safety_margin`, reject generation.
- Never allow a plan that exceeds available balance.

### 6.7 Hash and Token Filtering

- Avatar search query:
  - `query_clean = input_tokens ∩ (countries ∪ age_bands ∪ genders ∪ roles)`
- Remove all non-whitelisted tokens.
- Keep only high-signal search terms.

---

## 7. Hardware & Micro-Architecture Reliability Model

These are conceptual reliability constraints, not direct agent actions.

### 7.1 Pipeline and Cache Awareness

- Prefer aligned, batched state reads.
- Avoid repeated full-state scans when a targeted lookup is sufficient.
- Treat state as a cache-coherent structure: do not act on stale state.

### 7.2 Branch and Predicate Safety

- Prefer explicit conditional gates over ambiguous decisions.
- Validate before mutation.
- Stop on failed gate rather than continuing with uncertain state.

### 7.3 Atomic State Transitions

- Treat `is_busy`, `is_generating`, `is_locked`, `audio_ready`, and `video_ready` as atomic flags.
- Never edit locked cards.
- Never duplicate generation for an active card.

### 7.4 Bus and Signal Metaphor

- Button IDs, card IDs, and asset IDs are exact signals.
- Do not send malformed signals.
- Reject corrupted or mismatched IDs immediately.

### 7.5 Arithmetic Reliability

- Use checked arithmetic for credits.
- Use integer frame conversion for timing.
- Use deterministic rounding upward for frame counts.

---

## 8. Physical Substrate Foundations

This section is included for completeness. The agent does not directly control these phenomena.

### 8.1 Semiconductor Conduction Model

- MOSFET inversion layers and threshold voltage bias are the physical basis of digital switching.
- Ballistic transport and phonon scattering affect signal integrity and heat.
- Operational translation: preserve data integrity and avoid unstable assumptions about processing state.

### 8.2 Quantum Tunneling and Non-Volatile Storage

- Floating-gate charge storage and quantum tunneling are physical foundations of persistent memory.
- Operational translation: treat saved project state as persistent but verify before reuse.

### 8.3 Piezoelectric Clock Model

- Quartz crystal resonance generates stable clock pulses.
- Operational translation: timing-sensitive operations such as lip-sync must use measured audio duration, not estimates.

### 8.4 Electromagnetic Signal Propagation

- TEM wave propagation and impedance matching affect data transmission integrity.
- Operational translation: validate uploaded media and state payloads before use.

### 8.5 Reliability Principle

> Exact IDs, exact timing, exact validation, and exact budget checks are mandatory before generation.

---

## 9. End-to-End Production Workflow

```mermaid
flowchart TD
    A[Intake] --> B[Project Initialization]
    B --> C[Script Breakdown]
    C --> D[Entity Setup]
    D --> E[Voice Setup]
    E --> F[Group Audio]
    F --> G[Video Generation]
    G --> H[Blind Review]
    H --> I{Pass?}
    I -- Yes --> J[Budget Check & Delivery]
    I -- No --> K[Minimal-Diff Regeneration]
    K --> G
