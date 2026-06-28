# Open UEP — Universal Education Protocol

## Purpose
Official open specification of the Universal Education Protocol (draft v0). Cognitive domain of the GovOS family: treats school as continuous cognitive-development infrastructure (students and teachers) and as a social sentinel cross-referencing education with health (UHP) and welfare (UWP). Education sphere; namespace `u.education`; reuses Open USP (`u.service`) for execution/audit and data transport, and Open UDP (`u.delivery`) for physical Last Mile delivery. Applied/visionary context lives in the UHP monorepo `docs/govos/`.

## Context
- **manifest/** — Overview (README) and founding Abstract (PT). Deep spec (contracts/messages/security) is intentionally later, inheriting the UHP structure.
- **REPO_DESCRIPTION.md** — Short description (max 350 chars) for GitHub repo settings.

## Key terms
UEP, u.education, GovOS, cognitive digital twin, pedagogical agents (Teachers' API), school-meal audit, hidden health (myopia vs "ADHD"), social sentinel, Immutable Laws (L1–L5 inherited from UHP), reinforced protection of minors (ECA + LGPD).

## Conventions
- Documentation only. No test files, no code execution. Use pnpm if tooling is ever added.
- Vision/draft status: mechanisms are project hypotheses; biometrics, INEP/MEC integration and pedagogical automation are points to confirm, highly sensitive (ECA + LGPD).
- Hard invariants: the digital twin supports care, never punitive ranking; the teacher stays at the center of pedagogical decisions; fraud audit must be deterministic and auditable.

## Retrieval
Use `manifest/README.md` as index. Full vision and inter-protocol relations: UHP monorepo `docs/govos/` (`uep.md`, `liquecracia.md`).
