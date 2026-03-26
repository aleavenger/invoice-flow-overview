# Invoice Flow

**AI-powered invoice processing system for NFS-e automation.**

> End-to-end invoice management SaaS built for Brazilian companies, automating the entire NFS-e lifecycle — from ingestion and AI classification to multi-level approval and ERP validation.

---

## Overview

Invoice Flow automates the processing of Notas Fiscais de Servico Eletronica (NFS-e) by combining AI-powered document parsing with structured approval workflows. The system eliminates manual data entry, accelerates approval cycles, and maintains a complete audit trail for financial compliance.

### Key Capabilities

- **Multi-Channel Ingestion** — Manual entry, PDF/XML upload, or automated IMAP email import
- **AI-Powered Parsing** — Google Gemini extracts invoice data and classifies cost centers with confidence scoring
- **ERP Validation** — Purchase order validation against Nomus ERP via custom connector
- **Multi-Level Approvals** — Dynamic routing based on invoice amount (Gestor > Financeiro > Diretoria)
- **Role-Based Access Control** — Granular permission profiles with approval limits
- **Real-Time Dashboards** — Invoice status tracking, AI accuracy metrics, and fiscal reporting
- **Full Audit Trail** — Every action logged for regulatory compliance

---

## Architecture

```
                        ┌──────────────────────────┐
                        │      React Frontend      │
                        │  (TypeScript + shadcn/ui) │
                        └────────────┬─────────────┘
                                     │
                            Supabase Client SDK
                                     │
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
    ┌─────────▼──────────┐ ┌────────▼────────┐ ┌──────────▼──────────┐
    │   Auth (GoTrue)    │ │  PostgreSQL DB  │ │   Edge Functions    │
    │   JWT + RBAC       │ │  + RLS Policies │ │   (Deno Runtime)    │
    └────────────────────┘ └─────────────────┘ └──────────┬──────────┘
                                                          │
                              ┌────────────────┬──────────┼──────────┐
                              │                │                     │
                    ┌─────────▼──────┐ ┌───────▼───────┐ ┌──────────▼─────┐
                    │  Gemini AI API │ │  Nomus ERP    │ │  IMAP Servers  │
                    │  (Parse + AI   │ │  (PO Valid.)  │ │  (Email Import)│
                    │   Classify)    │ │               │ │                │
                    └────────────────┘ └───────────────┘ └────────────────┘
```

### Data Flow

```
Invoice Input ─► AI Parsing ─► Cost Center Classification ─► PO Validation
                                                                    │
                                          ┌─────────────────────────┘
                                          ▼
                                  Approval Workflow
                                (amount-based routing)
                                          │
                            ┌─────────────┼─────────────┐
                            ▼             ▼             ▼
                        Gestor      Financeiro      Diretoria
                            │             │             │
                            └─────────────┼─────────────┘
                                          ▼
                                 Approved / Rejected
                                 (+ full audit log)
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix) |
| **Backend** | Supabase Edge Functions (Deno), PostgreSQL with RLS |
| **AI** | Google Gemini API (document parsing + classification) |
| **Auth** | Supabase GoTrue (JWT), Row-Level Security |
| **ERP Integration** | Nomus Connector (custom Python bridge) |
| **Email Import** | ImapFlow (IMAP protocol) |
| **Hosting** | Cloudflare Pages (frontend), Supabase (backend) |
| **Testing** | Vitest (unit), Playwright (E2E) |

---

## Features

### Invoice Management
- Create invoices manually, upload PDF/XML, or import from email
- Real-time dashboard with filtering, search, and status tracking
- Detail view with inline editing

### AI Classification
- Automatic cost center classification using Gemini
- Confidence scoring with visual indicators
- Manual correction interface for misclassifications
- Complete AI decision audit trail

### PO Validation
- Automatic validation against ERP on invoice creation
- Detects divergences: supplier CNPJ, total amount, item quantities
- Configurable blocking mode (hard-block or advisory)

### Multi-Level Approvals
- Dynamic routing based on invoice amount ranges
- 3-tier workflow: Gestor > Financeiro > Diretoria
- Role-based approval with configurable limits
- Approval undo capability (permissioned)

### Admin Controls
- User management with role/permission assignment
- Granular permission profiles (view, edit, delete, approve limits)
- Workflow configuration UI
- Email import settings (IMAP credentials, encrypted storage)
- Audit log viewer

### Email Integration
- IMAP-based automatic invoice import
- Encrypted credential storage
- Retry queue for failed imports
- Audit logging of all email imports

---

## Security Model

```
Layer 1: Authentication     JWT tokens (Supabase Auth)
Layer 2: RBAC               Permission profiles + user roles
Layer 3: Row-Level Security  Postgres RLS policies
Layer 4: Function Validation JWT verification in Edge Functions
Layer 5: Service Role        Privileged operations (admin only)
```

---

## Database Schema (Highlights)

| Table | Purpose |
|-------|---------|
| `nfse` | Core invoice records (status, amount, cost center, confidence) |
| `profiles` | Users with permission profile assignments |
| `permission_profiles` | Granular permissions (view, edit, delete, approve, limits) |
| `approval_steps` | Multi-level approval tracking |
| `workflow_configs` | Dynamic routing rules (amount ranges > roles) |
| `cost_centers` | Company cost center master data |
| `po_validation_status` | PO validation results with divergence tracking |
| `ai_decision_logs` | AI classification audit trail |
| `audit_logs` | Compliance trail for all privileged operations |

---

## Status

**In active development** — 72% complete, 21/29 features delivered.

Core invoice processing, AI classification, approval workflows, and admin controls are functional. Email import and advanced reporting are in progress.

---

## Related Projects

- [Nomus Connector](https://github.com/aleavenger/nomus-connector-overview) — ERP integration layer used for PO validation
- [PaperclipAI](https://github.com/aleavenger/paperclipai-overview) — AI orchestration platform managing development agents

---

## License

This is a proprietary project. Source code is not publicly available.

Architecture overview and technical details available on request.

---

**Built by [Alexandre Pereira dos Santos](https://github.com/aleavenger)**
