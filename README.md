# Social Engine
> Multi-account social content engine — one input, every platform, fully automated.

---

## What It Does

- **Manages 8+ social accounts simultaneously**, each with a distinct editorial voice and publishing cadence — no cross-contamination, no manual switching.
- **One idea, under 2 minutes of input** → the pipeline produces script, visual, audio, or video assets automatically, matched to the format required by each platform.
- **Zero manual publishing steps** — scheduling, formatting, and distribution are handled end-to-end by the automation layer.
- **New account onboarding in minutes** — a new voice file and config entry is all it takes. Same pipeline, new identity.

---

## Architecture Overview

```
[Idea Input — mobile shortcut or dashboard]
              │
              ▼
     [Voice Engine]
   (per-account character files
    defining tone, format, style)
              │
              ▼
    [Generation Layer]
  AI produces text / image /
     audio / video per format
              │
              ▼
    [Scheduling Engine]
  Slots posts by account type
  (reel vs. non-reel) and timing
              │
              ▼
    [Publishing Layer]
  Automated multi-platform
      distribution
```

---

## Stack

| Layer | Approach |
|---|---|
| Intake | Mobile shortcut + lightweight dashboard |
| Voice Engine | Per-account character files (Markdown) |
| Generation | AI pipeline (text, image, audio, video) |
| Scheduling | Slot-based automation engine |
| Publishing | Multi-platform distribution layer |
| Orchestration | Event-driven workflow automation |
| Storage | Cloud media storage |

---

## Key Decisions

- **Voice-as-config, not code.** Each account's editorial identity is defined in a human-readable character file — not hardcoded in logic. Updating tone, style, or persona requires editing a single file, not touching the pipeline.
- **Unified schema across all accounts.** Every account runs on the same data structure. Adding a new account is an additive config change — the pipeline requires zero modification.
- **Format-aware generation.** The generation layer distinguishes between reel and non-reel formats from the start, routing each piece of content through the right production path rather than reformatting after the fact.

---

## Metrics

| Metric | Value |
|---|---|
| Accounts managed simultaneously | 8+ |
| Average input time per post | ~2 minutes |
| Platforms supported | 6+ |
| Manual publishing steps | 0 |

---

## Status

**Production** — Running daily across all managed accounts.
