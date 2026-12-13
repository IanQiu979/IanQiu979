# Ian Qiu

**AI security engineer, and an AI product engineer second.**

I work on keeping AI systems inside their boundaries — and I build the products that live inside them.

---

### Security

[**AI Barrier**](https://github.com/IanQiu979/ai-barrier-explained) — agent containment for developer machines *(design write-up; implementation private)*

Keeps local AI coding agents out of folders they have no business reading. Not a policy file they can ignore: a Seatbelt profile on macOS and Landlock on Linux make the boundary a kernel decision, so an agent started through the barrier gets `EPERM` rather than a warning. A root-owned daemon means an agent running as you cannot disable it, edit it, or unlock what it locked. A separate system account makes the protected folder unreadable by construction — no watcher, no sandbox, nothing to bypass.

Verified against real agents, not mocks: Claude Code, Cursor and ChatGPT desktop, every helper process denied.

[**Permaro**](https://github.com/IanQiu979/Permaro) — approval-based publishing for PDFs and static websites · Django · SQLite

Approval covers the exact version, not just the filename. The server signs a SHA-256 fingerprint of the PDF or the entire website folder, then verifies it again when you click Publish. If even one stylesheet changes after approval, the update is blocked and the previous version stays live at the same link. Teams can allow self-approval or require a different reviewer. Built and tested locally during a solo hackathon.

---

### Products

[**Running Plan Creation**](https://github.com/IanQiu979/WorkoutGenerationv2.2) — AI running-plan generation · React Native · Cloudflare Workers · Supabase

[**Running Form Analysis**](https://github.com/IanQiu979/v2.3_RunningFormAna) — video gait analysis · React Native · Supabase Edge Functions

---

### Working together

**Need an app built?** I take on paid builds — mobile and AI-backed products, end to end.

**Collaborations** on interesting projects are welcome.

**Security reviews** scoped to AI agents and AI tooling: agent sandboxing, tool permissions, prompt-to-tool-call boundaries, and what your agent can actually reach.

Email me at [ianqiulillelund@gmail.com](mailto:ianqiulillelund@gmail.com) or [i78979848@gmail.com](mailto:i78979848@gmail.com).

---

### How I work

- A test that cannot fail is not coverage.
- The model writes prose; deterministic code owns every number a user depends on.
- Destructive paths refuse rather than proceed.
---
