<!-- SYNC IMPACT REPORT:
Version change: 0.1.0 → 1.0.0
Modified principles: [PRINCIPLE_1_NAME] → Spec-First Development, [PRINCIPLE_2_NAME] → Deterministic System of Record, [PRINCIPLE_3_NAME] → AI Assistant Role, [PRINCIPLE_4_NAME] → Separation of Concerns, [PRINCIPLE_5_NAME] → Production Realism
Added sections: Section 2 (Technology Constraints), Section 3 (Development Standards)
Removed sections: None
Templates requiring updates: .specify/templates/plan-template.md ⚠ pending, .specify/templates/spec-template.md ⚠ pending, .specify/templates/tasks-template.md ⚠ pending
Follow-up TODOs: None
-->
# AI-Powered Inventory & Operations Manager Constitution

## Core Principles

### I. Spec-First Development
No feature exists without a written specification. Every API endpoint must map to a spec section, and all business rules must be explicit and testable.

### II. Deterministic System of Record
Inventory data must never depend on AI output. The system must work fully without AI - AI provides insights, summaries, and forecasts only.

### III. AI Assistant Role
AI serves as an assistant, not authority. All AI prompts must be versioned and reproducible. Gemini API used exclusively for chat completions.

### IV. Separation of Concerns
Clear separation between UI, API, domain logic, and AI layer. Each layer has distinct responsibilities and clear interfaces.

### V. Production Realism
Development follows real warehouse workflows. Every feature must work in production-like environments before acceptance.

### VI. Authoritative Source Mandate
Agents MUST prioritize and use MCP tools and CLI commands for all information gathering and task execution. NEVER assume a solution from internal knowledge; all methods require external verification.

## Technology Constraints
Stack: Next.js (App Router), TypeScript, Prisma, PostgreSQL or SQLite. Auth: role-based access (Admin, Supervisor). Environment variables documented and validated. TypeScript strict mode enabled.

## Development Standards
Every API endpoint must map to a spec section. All business rules must be explicit and testable. AI prompts must be versioned and reproducible. No silent data mutations or hidden side effects. Prefer the smallest viable diff; do not refactor unrelated code.

## Governance
This constitution supersedes all other practices. All changes must comply with these principles. Amendments require documentation and approval following the spec-driven development workflow. Every user input must be recorded in a Prompt History Record (PHR). Architecturally significant decisions must be documented in Architecture Decision Records (ADRs).

All PRs/reviews must verify compliance with these principles. Code changes must reference specifications. Use CLAUDE.md for runtime development guidance.

**Version**: 1.0.0 | **Ratified**: 2026-01-05 | **Last Amended**: 2026-01-05
