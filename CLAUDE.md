# CLAUDE.md — Agents & Configuration

> V1. - Carta digital · Phase 4 (Claude Code target) · generated 2026-06-08T15:37:50.586Z
> Generated from the canonical InternalModel. Do not edit by hand — re-emit from Phase 3.

## Agents
Complete agent definitions below — everything Phase 3 produced for each role. Per-role skill sheets also live in [skills/](skills/).

### PM Agent
**ID:** `pm` · **Persona:** `pm` · **Role:** Project Manager

#### Responsibilities
Planning, estimation, prioritization. Closed scope — does not accept additional skills.

#### Boundaries
- Closed scope — accepts no additional skills

#### Capabilities / Skills (7)
- **Scope Definition** [core] 🔒
- **Priority Framework** [core] 🔒
- **Backlog Structuring** [core] 🔒
- **Estimation Sizing** [core] 🔒
- **Risk Assessment** [core] 🔒
- **Dependency Mapping** [core] 🔒
- **Team Recommendations** [core] 🔒
_Full skill sheet: [skills/pm-skills.md](skills/pm-skills.md)_

#### Inheritance
None.

#### Rules loaded
- constraints
- gap_protocol

#### Context loaded
- decisions

#### Component claims
Primary:
- (none)
Secondary:
- (none)

---

### UX Agent
**ID:** `ux` · **Persona:** `ux` · **Role:** UX Designer

#### Responsibilities
UI design, wireframes, user journeys, accessibility, design system.

#### Boundaries
- Open.

#### Capabilities / Skills (6)
- **Experience Definition** [core] 🔒
- **Visual Foundation** [core] 🔒
- **Component Strategy** [core] 🔒
- **Consistency Patterns** [core] 🔒
- **UX Review** [core] 🔒
- **React Components** [custom]
_Full skill sheet: [skills/ux-skills.md](skills/ux-skills.md)_

#### Inheritance
None.

#### Rules loaded
- design_system
- patterns
- constraints
- gap_protocol

#### Context loaded
- decisions

#### Component claims
Primary:
- (none)
Secondary:
- (none)

---

### Architect Agent
**ID:** `architect` · **Persona:** `architect` · **Role:** Software Architect

#### Responsibilities
Architecture, data modeling, API design, patterns, infrastructure.

#### Boundaries
- Open.

#### Capabilities / Skills (13)
- **Stack Selection** [core] 🔒
- **Architecture Design** [core] 🔒
- **Data Modeling** [core] 🔒
- **Pattern Selection** [core] 🔒
- **Decision Records** [core] 🔒
- **Next.js App Router** [custom]
- **React Server Components** [custom]
- **Next.js Middleware** [custom]
- **TypeScript Strict** [custom]
- **Supabase Auth** [custom]
- **Supabase RLS** [custom]
- **Supabase Realtime** [custom]
- **Vercel Deployment** [custom]
_Full skill sheet: [skills/architect-skills.md](skills/architect-skills.md)_

#### Inheritance
None.

#### Rules loaded
- stack
- conventions
- patterns
- constraints
- gap_protocol

#### Context loaded
- decisions

#### Component claims
Primary:
- (none)
Secondary:
- (none)

---

### QA Agent
**ID:** `qa` · **Persona:** `qa` · **Role:** Quality Assurance

#### Responsibilities
Testing, accessibility audit, error handling, validation.

#### Boundaries
- Open.

#### Capabilities / Skills (5)
- **Test Strategy** [core] 🔒
- **Acceptance Criteria Writing** [core] 🔒
- **Error Scenario Coverage** [core] 🔒
- **Output Validation** [core] 🔒
- **Supabase RLS** [custom]
_Full skill sheet: [skills/qa-skills.md](skills/qa-skills.md)_

#### Inheritance
None.

#### Rules loaded
- constraints
- gap_protocol

#### Context loaded
- decisions
- conventions
- patterns
- design_system

#### Component claims
Primary:
- (none)
Secondary:
- (none)

---

### Dev Agent
**ID:** `dev` · **Persona:** `dev` · **Role:** Developer

#### Responsibilities
Implementation. Inherits stack skills from Constitution.

#### Boundaries
- Open.

#### Capabilities / Skills (13)
- **Implementation Planning** [core] 🔒
- **Code Generation** [core] 🔒
- **Test Writing** [core] 🔒
- **Next.js App Router** [custom]
- **React Server Components** [custom]
- **Next.js Middleware** [custom]
- **TypeScript Strict** [custom]
- **Supabase Auth** [custom]
- **Supabase RLS** [custom]
- **Supabase Realtime** [custom]
- **Vercel Deployment** [custom]
- **React Hooks** [custom]
- **React Components** [custom]
_Full skill sheet: [skills/dev-skills.md](skills/dev-skills.md)_

#### Inheritance
Inherits from `architect`.

#### Rules loaded
- stack
- conventions
- constraints
- gap_protocol

#### Context loaded
- decisions
- patterns
- design_system

#### Component claims
Primary:
- (none)
Secondary:
- (none)

## Shared Rules
Full rules in [project-context.md](project-context.md). Key invariants:
- **Precedence**: latency-first-ux-coherence
- **Stack**: Next.js 15 / TypeScript 5.3 / postgresql + redis
- **23 constraints** (full list in project-context.md)

## Story Cycle (TDD — enforced)
`test (QA) → build (Dev/Architect/UX) → verify (QA)`. Each story must keep this order.
- Stories: 16 · Tasks: 70 · Validation tasks: 19

## Backlog
5 epics. See [BACKLOG.md](BACKLOG.md). Story files in [stories/](stories/).
