
# JANSAHAAYAK — System Architecture

## 1. Overview
Architecture documentation for JANSAHAAYAK.

## 2. Architecture Principles
- Modular architecture
- Security by design
- Privacy by design
- Scalability
- Maintainability
- Reliability
- Admin review and approval of scheme information (administration only; no human operator in citizen assistance, DEC-001)
- Source-backed government information

## 3. Architecture Activities

The documentation structure was confirmed by the project owner on 19 December 2026 (DOC-01 in the decision register). Activity IDs A01 to A12 are kept; A13 to A16 were added.

| ID | Architecture Area | Document (planned where not yet created) | Status |
|---|---|---|---|
| A01 | System Context | [SYSTEM_CONTEXT.md](SYSTEM_CONTEXT.md) | Approved — SYSTEM_CONTEXT.md version 0.6, 19 December 2026 |
| A02 | High-Level Architecture | [HIGH_LEVEL_ARCHITECTURE.md](HIGH_LEVEL_ARCHITECTURE.md) | In Progress — version 0.1 draft: Group 1 foundations (HLA-00 to HLA-06) |
| A03 | Frontend Architecture | Covered by ADMIN_ARCHITECTURE.md (A15). V1 has no citizen web or app frontend (DOC-03); the Case File link page is covered by A16 | Not Started |
| A04 | Backend Architecture | COMPONENT_ARCHITECTURE.md | Not Started |
| A05 | Voice Architecture | VOICE_ARCHITECTURE.md | Not Started |
| A06 | AI Architecture | AI_ARCHITECTURE.md | Not Started |
| A07 | Data Collection Architecture | SCHEME_DATA_ARCHITECTURE.md | Not Started |
| A08 | Knowledge Architecture | KNOWLEDGE_ARCHITECTURE.md | Not Started |
| A09 | Database Architecture | ../design/DATABASE_DESIGN.md | Not Started |
| A10 | Integration Architecture | INTEGRATION_ARCHITECTURE.md | Not Started |
| A11 | Security Architecture | SECURITY_ARCHITECTURE.md | Not Started |
| A12 | Infrastructure Architecture | DEPLOYMENT_ARCHITECTURE.md | Not Started |
| A13 | WhatsApp Architecture | WHATSAPP_ARCHITECTURE.md | Not Started |
| A14 | Citizen Data Architecture | CITIZEN_DATA_ARCHITECTURE.md | Not Started |
| A15 | Admin Architecture | ADMIN_ARCHITECTURE.md | Not Started |
| A16 | Case File Architecture | CASE_FILE_ARCHITECTURE.md | Not Started |

Related planning documents (not architecture activities): ../design/API_DESIGN.md, ../engineering/TECHNOLOGY_DECISIONS.md, ../engineering/TESTING_STRATEGY.md and ../engineering/IMPLEMENTATION_ROADMAP.md. All are planned and not yet created.

## 4. Architecture Decisions and Open Questions
- Architecture and planning decisions: [DECISION_REGISTER.md](DECISION_REGISTER.md). Product decisions DEC-001 to DEC-020 stay in the Vision and the FRD and are referenced there, not copied.
- Open questions: [OPEN_QUESTIONS.md](OPEN_QUESTIONS.md), which indexes the existing OQ, ND, T and SCQ items and records new architecture questions as AQ-xx.

## 5. Change History
All significant architecture changes must be recorded.

| Date | Change |
|---|---|
| 19 December 2026 | Activities A13 to A16 added and planned documents named (DOC-01); A02 in progress; decision and open-question registers created |
