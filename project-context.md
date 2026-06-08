# Project Context — V1. - Carta digital

> Generated from InternalModel 1.0 · Gate 3: PASS_WITH_WARNINGS (10/12).
> This document governs ALL agents. No agent may violate it.

## Stack
- **framework**: Next.js 15 — Explicitly chosen in SB decision DEC-1YKDPC for standard stack and simple architecture. Next.js is one of the best-covered patterns by AI programming agents, re…
- **runtime**: Node.js 20 LTS — Required by Next.js 15; LTS ensures stability for production restaurant operations where downtime directly impacts customer service.
- **language**: TypeScript 5.3 (strict) — Inferred from stack analysis with high confidence. Provides type safety for menu data structures, translation management, and API contracts. Essential for AI ag…
- **service**: Supabase — Chosen in SB decision DEC-1YKDPC. PostgreSQL database with built-in authentication covers restaurant owner management. Supabase Realtime enables change propagat…
- **service**: OpenAI API — Required for DEC-2QL0CB decision on persistent translation. Generates Spanish to English and French translations for menu items with manual editing capability t…
- **service**: Vercel Blob — Integrated with Vercel hosting for menu item photos. CDN distribution supports public menu loading under 2-second constraint on 4G networks.
- **service**: shadcn/ui — Stack-standard UI component library for Next.js + Tailwind projects. Wraps Radix UI primitives (Sheet, Dialog, Toast/Sonner, Button, Form, etc.) with Tailwind s…
- **service**: Lucide React — Stack-standard icon set used by shadcn/ui components. Tree-shakeable SVG icons matching the design system's stroke style.
- **hosting**: Vercel latest — Selected in SB decision DEC-1YKDPC. Provides continuous deployment and CDN for public menu views without additional cost. Integrates seamlessly with Next.js for…

## Conventions
### Level 3
- **state_management**: rsc-minimal-client
- **rendering**: hybrid-rsc-realtime
- **navigation**: shadcn/ui + Radix UI primitives + Tailwind CSS
### Level 4
- **storage_strategy**: Relational (PostgreSQL) — normalized schema with foreign keys and constraints
### Level 5
- **interactions**: server-actions-rpc
- **accessibility**: WCAG 2.1 AA compliance with focus management for keyboard navigation. High contrast mode support. Screen reader labels for all interactive elements. Touch targets minimum 44px. Color-blind safe palett…
- **error_handling**: Form handling: react-hook-form-zod-shadcn

## Data Model
- **Restaurant** — Single restaurant instance with owner credentials and configuration _(rel: Has many MenuSections, one QRCode, one AllergenProfile)_
- **MenuSection** — Categorized groups of dishes (appetizers, mains, desserts) with ordering _(rel: Belongs to Restaurant, has many MenuItems, has ordering position)_
- **MenuItem** — Individual dish with price, description, allergens, availability, translations _(rel: Belongs to MenuSection, has many AllergenDeclarations, has ordering position)_
- **AllergenProfile** — Restaurant's allergen management configuration and audit trail _(rel: Belongs to Restaurant, tracks regulatory compliance per RD 126/2015)_
- **AllergenDeclaration** — Specific allergen presence declaration for a menu item (14 obligatory allergens) _(rel: Links MenuItem to Allergen, includes confidence level and last audit date)_
- **Translation** — AI-generated and human-reviewed translations for menu items (ES/EN/FR). Includes review_state field (pending/reviewed) — only reviewed trans… _(rel: Belongs to MenuItem, includes review status and quality score)_
- **QRCode** — Generated QR code linking to public menu view _(rel: Belongs to Restaurant, regenerated when menu structure changes)_
- **ActivityLog** — Non-compliance activity log for owner operations (navigation, draft edits, analytics views, login). Separate from AuditLog (ADR-16). Shorter… _(rel: References Restaurant and changed entities, required for regulatory compliance)_
- **AuditLog** — Append-only, immutable compliance log for RD 126/2015 traceability (ADR-16). Captures every AllergenDeclaration mutation, price change, and … _(rel: References Restaurant, MenuItem, AllergenDeclaration. Independent lifecycle from…)_
- **MenuViewEvent** — Raw event row for the public menu view (ADR-17). One row per QR scan and one per dish detail-open, with timestamp, device_locale (BCP-47 tag… _(rel: References Restaurant and MenuItem. Aggregated nightly into DailyMenuStat.)_
- **DailyMenuStat** — Aggregated counters per dish per day (scan_count, detail_open_count) derived from MenuViewEvent by a nightly job (ADR-17). Backs the owner's… _(rel: References Restaurant and MenuItem. Recomputed from MenuViewEvent.)_

## Patterns
- **[layout] Mobile-First Edit Dashboard** _(applies to: ux, architect, dev)_ — Single-page dashboard with collapsible sections for dishes, allergens, and settings. Uses vertical stack layout with sticky action buttons at bottom. Each secti…
- **[layout] Public Menu Progressive Layout** _(applies to: ux, architect, dev)_ — Responsive layout that renders server-side via Next.js RSC for the initial paint and then subscribes to a Supabase Realtime channel scoped to the restaurant for…
- **[interaction] One-Touch Sold Out Toggle** _(applies to: ux, architect, dev, qa)_ — Large toggle button on each dish card that immediately marks as sold out with optimistic UI update in the editor. Shows loading state for max 1 second, auto-rev…
- **[interaction] Inline Dish Editor** _(applies to: ux, architect, dev, qa)_ — Tap dish card to expand inline editor with price, description, and allergen checkboxes. Save/cancel buttons appear at bottom. Auto-saves on blur with debounce. …
- **[interaction] Drag-and-Drop Dish Reordering** _(applies to: ux, architect, dev)_ — Touch-friendly drag handles on dish cards for reordering within sections. Immediate visual feedback with placeholder gaps. Saves order on drop with optimistic u…
- **[interaction] Progressive Translation Review** _(applies to: ux, architect, dev, qa)_ — New dishes show translation pending badge. Tap opens side-by-side Spanish/English/French editor with LLM suggestions. Mark as reviewed to publish. Batch review …
- **[interaction] Allergen Compliance Validator** _(applies to: ux, architect, dev, qa)_ — Real-time validation of RD 126/2015 compliance as user selects allergens. Visual indicators for mandatory vs optional allergens. Prevents saving dishes without …
- **[data] Supabase RLS with Owner Isolation** _(applies to: architect, dev)_ — Row-level security policies ensure restaurant owners only access their own data. Policies on restaurants, dishes, and translations tables use auth.uid() matchin…
- **[data] Optimistic Updates with Rollback** _(applies to: architect, dev, qa)_ — Editor-only pattern (the public menu view never uses optimistic UI; it receives updates via Supabase Realtime per ADR-12). In the owner's editor, the client imm…
- **[content] Language Fallback with Pending Badge** _(applies to: ux, architect, dev, qa)_ — When the diner's device language has no reviewed translation for a dish, the public view shows the Spanish text plus a per-dish 'traducción pendiente' badge. Th…
- **[data] Hybrid Per-Field Readiness** _(applies to: architect, dev)_ — Each menu item carries per-block readiness flags rather than a global publish state (ADR-14). Price, description and availability are live for the public view a…
- **[data] Compliance Audit Log Separation** _(applies to: architect, dev, qa)_ — Two append-only logs (ADR-16). AuditLog is immutable and retains compliance-grade events (allergen mutations, price changes, publication actions) per RD 126/201…
- **[data] Event Telemetry — Raw + Aggregated** _(applies to: architect, dev)_ — The event counter (ADR-17) writes one raw MenuViewEvent row per QR scan and per dish detail-open for 100% precision. A nightly aggregation job populates DailyMe…

## Constraints
- [inherited] Seis restricciones que delimitan el espacio de soluciones posibles:  `solution_brief:PS-CON-01, problem_statement:PS-CON-01`
- [inherited] Precio. WTP medio del sector: 23,40 euros al mes. Mediana: 16-25 euros. Cualquier plan principal por encima de 29 euros al mes queda fuera del 67% acumulado de la demanda.  `solution_brief:PS-CON-02, problem_statement:PS-CON-02`
- [inherited] Simplicidad operativa. El usuario al que tiene que poder llegar la herramienta es el perfil de María. El 52% de los que probaron alguna app de carta digital y la abandonaron lo hicieron por complejida…  `solution_brief:PS-CON-03, problem_statement:PS-CON-03`
- [inherited] Equipo. No hay equipo de desarrollo propio. La construcción se apoyará en agentes de programación con IA, lo que obliga a arquitectura simple, stack estándar y rechazo de infraestructura compleja.  `solution_brief:PS-CON-04, problem_statement:PS-CON-04`
- [inherited] Tiempo de entrega. MVP operativo en tres meses como máximo. V1 se limita a funcionalidades que el 70% o más de los encuestados considera imprescindibles. Fuera de V1: multi-local, idiomas más allá de …  `solution_brief:PS-CON-05, problem_statement:PS-CON-05`
- [inherited] Normativa. Cumplimiento del RD 126/2015 (14 alérgenos de declaración obligatoria) innegociable desde el primer día.  `solution_brief:PS-CON-06, problem_statement:PS-CON-06`
- [inherited] Dispositivo. La edición tiene que funcionar completamente desde móvil Android de gama media con WiFi de restaurante. Es lo que tienen los tres perfiles entrevistados y presumiblemente la mayoría del s…  `solution_brief:PS-CON-07, problem_statement:PS-CON-07`
- [inherited] Interfaz web responsive optimizada para uso desde móvil Android. Permite al propietario crear, editar y eliminar platos de la carta, modificar precios, declarar alérgenos por plato, marcar platos como…  `solution_brief:CTR-01`
- [inherited] Interfaz web responsive optimizada para uso desde móvil Android. Permite al propietario crear, editar y eliminar platos de la carta, modificar precios, declarar alérgenos por plato, marcar platos como…  `solution_brief:CTR-02`
- [inherited] Interfaz web responsive optimizada para uso desde móvil Android. Permite al propietario crear, editar y eliminar platos de la carta, modificar precios, declarar alérgenos por plato, marcar platos como…  `solution_brief:CTR-03`
- [inherited] Interfaz web responsive optimizada para uso desde móvil Android. Permite al propietario crear, editar y eliminar platos de la carta, modificar precios, declarar alérgenos por plato, marcar platos como…  `solution_brief:CTR-04`
- [inherited] Vista pública de carta → Interfaz web responsive optimizada para uso desde móvil Android: Cambios en platos, precios, disponibilidad y alérgenos  `solution_brief:CTR-05`
- [inherited] Vista pública de carta → Servicio de traducción automática de platos españoles al inglés y francés: Traducciones validadas de nombres y descripciones de platos  `solution_brief:CTR-06`
- [inherited] Vista pública de carta → Gestor de alérgenos con sincronización automática y auditoría regulatoria: Declaraciones de alérgenos por plato para mostrar como iconos y filtros  `solution_brief:CTR-07`
- [inherited] Vista pública de carta → Contador de eventos para analytics mínimo: Eventos de escaneo de QR y visualización de platos  `solution_brief:CTR-08`
- [inherited] Servicio de traducción automática de platos españoles al inglés y francés. Combina un modelo de lenguaje (LLM) fine-tuneado con una base de datos de 150+ términos gastronómicos españoles (callos, coci…  `solution_brief:CTR-09`
- [inherited] Servicio de traducción automática de platos españoles al inglés y francés. Combina un modelo de lenguaje (LLM) fine-tuneado con una base de datos de 150+ términos gastronómicos españoles (callos, coci…  `solution_brief:CTR-10`
- [inherited] Gestor de alérgenos con sincronización automática y auditoría regulatoria → Interfaz web responsive optimizada para uso desde móvil Android: Declaraciones de alérgenos por plato desde la interfaz de e…  `solution_brief:CTR-11`
- [inherited] Gestor de alérgenos con sincronización automática y auditoría regulatoria → Vista pública de carta: Declaraciones de alérgenos por plato para mostrar como iconos y filtros  `solution_brief:CTR-12`
- [inherited] Contador de eventos para analytics mínimo → Interfaz web responsive optimizada para uso desde móvil Android: Datos de escaneos de QR y platos más vistos en los últimos 30 días  `solution_brief:CTR-13`
- [inherited] Contador de eventos para analytics mínimo → Vista pública de carta: Eventos de escaneo de QR y visualización de platos  `solution_brief:CTR-14`
- [contract] Traducciones de nombres y descripciones de platos en inglés y francés — Vista pública de carta ↔ Servicio de traducción automática de platos españoles al inglés y francés  `contract:CMP-Q6VL5G`
- [contract] Traducciones de nombres y descripciones de platos en inglés y francés — Servicio de traducción automática de platos españoles al inglés y francés. Combina un modelo de lenguaje (LLM) fine-tuneado con …  `contract:CMP-R58JGJ`

## Design System
- Layout: Mobile-first single-column layout with persistent action bar at bottom. Primary interface is a list-based dashboard with…
- Color tokens: ring: #16a34a; error: #ef4444; input: #ffffff; muted: #f8fafc; accent: #f59e0b; border: #e2e8f0; primary: #16a34a; success: #22c55e; warning: #f59e0b; secondary: #f1f5f9; background: #ffffff; foreground: #0f172a; destructive: #dc2626; muted-foreground: #64748b; accent-foreground: #ffffff; primary-foreground: #ffffff; secondary-foreground: #0f172a; destructive-foreground: #ffffff
- Typography: font-family: system-ui, -apple-system, sans-serif; font-size-lg: 18px; font-size-sm: 14px; font-size-xl: 20px; font-size-xs: 12px; font-size-2xl: 24px; font-size-base: 16px; line-height-tight: 1.25; font-weight-medium: 500; font-weight-normal: 400; line-height-normal: 1.5; line-height-relaxed: 1.625; font-weight-semibold: 600
- Spacing: 0: 0px; 1: 4px; 2: 8px; 3: 12px; 4: 16px; 5: 20px; 6: 24px; 8: 32px; 10: 40px; 12: 48px; 16: 64px; 20: 80px
- Responsive: Mobile-first approach with breakpoints at 640px (sm), 768px (md), and 1024px (lg). Primary experience optimized for Andr…
- Tokens source: generated

## Gap Protocol
- **Precedence rule**: latency-first-ux-coherence
- Error handling behavior for mobile editing interface when operations fail during critical actions → decided in Sprint 2: Deferred until core editing flows are implemented and we can test actual failure scenarios on target…
- Transactional consistency strategy when owner edits menu while diner reads carta simultaneously → decided in Sprint 2: Requires understanding of actual concurrency patterns from early user testing before choosing betwee…
- Rollback and retry behavior when owner's change operation fails mid-transaction → decided in Sprint 2: Implementation details depend on chosen database transaction model and error recovery patterns
- Automatic translation service timeout and fallback behavior when LLM takes longer than 2 seconds → decided in Sprint 1: Critical for MVP launch - affects user experience during dish creation workflow
- Owner workflow when rejecting automatic translation and publishing dish without translation → decided in Sprint 1: Impacts multi-language carta completeness and regulatory compliance strategy
- Construction method for 150+ gastronomic terms database - initial vs iterative build → decided in Phase 1: Affects MVP timeline and translation quality targets - needs validation with domain experts
- Allergen completion enforcement - block publication vs warning when 14 allergens incomplete → decided in Sprint 1: Critical for RD 126/2015 compliance constraint - legal risk must be clarified before implementation
- Analytics counter persistence strategy - database vs memory-only during session → decided in Sprint 3: Non-critical for MVP core functionality, can be decided after user behavior patterns emerge
- Data flow mechanism between editing interface and public view - REST API vs WebSocket vs polling → decided in Sprint 1: Fundamental architecture decision affecting latency constraint of 3 seconds propagation time
- Translation readiness validation before dish publication to meet 4.0/5 quality target → decided in Sprint 2: Depends on translation service implementation and quality measurement methodology
- Hosting provider and deployment configuration for production environment → decided in Sprint 3: Can use development environment initially - production scaling needs emerge after user validation

## Justified Decisions (ADRs)
- **Target single-local restaurants only in V1**: V1 will only cover single-local restaurants, excluding multi-local chains
  - Rejected: Support both single-local and multi-local restaurants in V1 (Would multiply data model and UI complexity, risking MVP del…); Target only multi-local chains for higher revenue per customer (Multi-local represents only 11% of the market, too small for…)
- **Limit translation to Spanish, English, and French**: V1 translation engine will support only Spanish, English, and French languages
  - Rejected: Include German as fourth language for tourist destinations (Only 18% demand, concentrated in destinations outside our ma…); Start with only Spanish-English translation (41% of target market demands French, significant enough to i…); Support 6+ languages including Italian, Portuguese, Chinese (Would multiply QA complexity and dilute translation quality …)
- **Minimal analytics in V1, not advanced analytics**: V1 will include only basic analytics (daily scans and dish views), excluding advanced analytics features
  - Rejected: Include advanced analytics with temporal filters and export (Sophisticated analytics demand comes mainly from multi-local…); No analytics at all in V1 (41% of sector considers basic analytics essential, and resea…)
- **Next.js + Supabase technology stack**: Use Next.js with Supabase as the primary technology stack without additional infrastructure
  - Rejected: Full-stack Node.js with PostgreSQL and Redis (Requires additional infrastructure setup and management, vio…); Laravel + MySQL traditional stack (Less optimal for AI agent construction, doesn't provide real…); Serverless functions with separate database (Would require orchestration between multiple services, viola…)
- **Persist translations in database with manual editing**: When owner creates/modifies a dish, engine generates Spanish → English and Spanish → French translations, stores them in database, and allows owner to manually …
  - Rejected: Real-time translation on each menu load (Would create cost and latency issues for public diner view, …); Pre-generated translations without manual editing capability (Risk that translation quality doesn't meet 4.0/5 threshold w…); Manual translation only, no automated generation (Would require owners to be bilingual/trilingual, excluding m…)
- **Static QR per restaurant with logo, no advanced customization**: Each restaurant receives a unique QR that links to their public menu. V1 QR is functional: contains access code and restaurant logo, without advanced customizat…
  - Rejected: Advanced QR customization with colors, shapes, frames, animations (No competitor offers this level of customization, unclear ma…); Plain QR without any customization (63% of sector considers some level of customization essentia…); QR with restaurant branding and custom design templates (Would require design system complexity not justified for V1 …)
- **One-touch dish depletion without confirmation**: Marking a dish as depleted requires only one touch without additional confirmation, saving and propagating the change in under 10 seconds
  - Rejected: Two-step confirmation for marking dishes as depleted (Would violate the under-10-seconds constraint and create fri…); Batch depletion marking for multiple dishes (Adds complexity and doesn't match the real-time individual d…)
- **Real-time change propagation with 30-second maximum latency for depletion**: Changes from owner (prices, descriptions, availability, allergens) propagate from mobile to public view in under 3 seconds, with depletion changes guaranteed un…
  - Rejected: Uniform 3-second propagation for all changes (Would require more complex infrastructure without significan…); 5-minute propagation for all changes (Too slow for depletion updates, would cause diner frustratio…)
- **Automatic translation invocation with mandatory owner review**: Translation service automatically triggers when creating or modifying dishes, generates English and French translations, and requires owner review and manual ed…
  - Rejected: Fully automatic translation without owner review (Risk of publishing low-quality translations that don't meet …); Optional translation review (Would allow publication of unreviewed translations, potentia…); Manual translation request only when owner chooses (Would create friction and likely result in incomplete multil…)
- **Complete allergen declaration validation before publication**: System validates that 100% of dishes have all 14 RD 126/2015 allergens declared (yes/no/traces) before allowing publication to public menu
  - Rejected: Allow publication with partial allergen information (Would violate RD 126/2015 legal requirements and expose rest…); Warn about missing allergens but allow publication (Would still permit legal non-compliance, unacceptable for re…); Default unknown allergens to 'no' (Could create false safety assumptions and serious health ris…)
- **Two-metric analytics: daily scans and dish ranking**: Analytics shows exactly two metrics: QR scans in last 30 days and ranking of most viewed dishes in same period, without temporal filters or export
  - Rejected: Comprehensive analytics with hourly breakdowns and export (No validated demand for complex analytics in single-local se…); Single metric: total scans only (Research shows owners need dish-level performance data to ma…); Real-time analytics dashboard with multiple views (Over-engineering for validated use case, would violate simpl…)
- **Single sync mechanism: Supabase Realtime for the public menu view**: All editor→public propagation uses Supabase Realtime over a WebSocket channel scoped to the restaurant. The public menu view is rendered server-side once (RSC i…
  - Rejected: ISR + webhook revalidation (Diner must refresh to see updates; incompatible with the in-…); Polling every N seconds (Cannot hit <3s reliably without high request volume on resta…); SSR without cache (Public page becomes DB-dependent per request and still requi…)
- **Server Actions for owner mutations with transactional AuditLog**: Every owner-side mutation (dish create/edit/delete, price update, allergen change, sold-out toggle, translation review) is invoked through a Next.js Server Acti…
  - Rejected: Direct Supabase client from browser with anon key + RLS (Auditability requires a DB trigger to populate AuditLog; tri…); Dedicated REST API under /api/ (Equivalent capability with more boilerplate than Server Acti…)
- **Hybrid per-field readiness (no global publish step)**: Menu items have no single 'published' flag. Each editable block carries its own readiness state. Price, description and availability are always live for the pub…
  - Rejected: Single 'publicar' button per dish (draft/published) (Friction for the María profile; adds explicit state during s…); Auto-publish everything, block save if incomplete (Prevents saving mid-edit; rules out 'sold-out in <10s' if al…)
- **Language fallback: Spanish + 'traducción pendiente' badge**: When the diner's device language is not Spanish and a dish has no reviewed translation in that language, the public view shows the Spanish text plus a per-dish …
  - Rejected: Silent fall back to Spanish without indicator (Diner has no signal that more language coverage exists); Show unreviewed automatic translation with 'draft' badge (Violates ADR-09's manual review gate); Hide the dish in the diner's language (Loses information; menu appears incomplete)
- **AuditLog separated from ActivityLog**: Two distinct tables. AuditLog is append-only and immutable, retaining compliance-grade RD 126/2015 events (allergen mutations, price changes, publication action…
  - Rejected: Single ActivityLog for everything (Either over-protects general activity or under-protects comp…); Three tables (AuditLog + EditorActivityLog + MenuViewEvent) (Editor activity and analytics events have different schemas;…)
- **Event counter — raw MenuViewEvent + aggregated DailyMenuStat**: The event counter writes one raw row per QR scan and per dish detail-open into MenuViewEvent (high-fidelity, immutable). A nightly aggregation job populates Dai…
  - Rejected: Raw events only (Dashboard cannot hit <2s with 3000+ events scanned per reque…); Aggregated counters only (Loses 100% precision; cannot recover individual events for a…)

## Roles & Responsibilities
- **PM Agent** (Project Manager) · **closed**: Planning, estimation, prioritization. Closed scope — does not accept additional skills.
  - Loads rules: constraints, gap_protocol · context: decisions
  - Boundaries: Closed scope — accepts no additional skills
- **UX Agent** (UX Designer): UI design, wireframes, user journeys, accessibility, design system.
  - Loads rules: design_system, patterns, constraints, gap_protocol · context: decisions
- **Architect Agent** (Software Architect): Architecture, data modeling, API design, patterns, infrastructure.
  - Loads rules: stack, conventions, patterns, constraints, gap_protocol · context: decisions
- **QA Agent** (Quality Assurance): Testing, accessibility audit, error handling, validation.
  - Loads rules: constraints, gap_protocol · context: decisions, conventions, patterns, design_system
- **Dev Agent** (Developer) · inherits architect: Implementation. Inherits stack skills from Constitution.
  - Loads rules: stack, conventions, constraints, gap_protocol · context: decisions, patterns, design_system
