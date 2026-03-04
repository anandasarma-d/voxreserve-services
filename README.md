# VoxReserve

**GenAI-powered voice-first reservation engine** — a proof-of-concept that lets users book tickets (e.g. movie/theatre) via voice. User intent is extracted from speech; all booking logic remains deterministic.

---

## Project Status

🚧 In development — this repository tracks the implementation of the VoxReserve PoC.
Architecture, schema, and APIs are being built incrementally.

---

## Demo

Coming soon: [voxreserve.labs.ananda-damaraju.me](https://voxreserve.labs.ananda-damaraju.me)

---

## Table of Contents

- [Project Status](#project-status)
- [Demo](#demo)
- [Problem Statement](#problem-statement)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [System Flow](#system-flow)
- [Modules](#modules)
- [Architecture](#architecture)
- [Design Principles](#design-principles)
- [Scope & Guardrails](#scope--guardrails)
- [What This Demonstrates](#what-this-demonstrates)
- [Repository Structure](#repository-structure)
- [Documentation](#documentation)

---

## Problem Statement

Traditional ticket booking flows are UI-heavy: users click through movie, theatre, time, and seat selection. VoxReserve explores a **voice-driven** workflow where:

- User intent is captured from speech.
- GenAI assists interaction; **booking logic stays deterministic** and remains the source of truth.

---

## Features

- **Email + password** login with demo users.
- **Voice-based booking**: microphone input → browser speech recognition → transcript.
- **LLM intent extraction**: transcript → structured booking intent.
- **Structured booking summary** shown in the UI.
- **Theatre and seat selection** via interactive layout.
- **Reservation confirmation** sent by email.

---

## Tech Stack

| Layer           | Technologies |
|----------------|--------------|
| **Backend**    | Java 21, Spring Boot 3, Spring AI, Spring Web, Spring Data JPA, PostgreSQL |
| **Frontend**   | Next.js 14, TypeScript, Tailwind CSS, shadcn/ui, Lucide Icons |
| **Email**      | SMTP (e.g. Gmail app password) |
| **Infrastructure** | Linode VM, NGINX reverse proxy |

---

## System Flow

```
Voice Input
   ↓
Speech-to-Text
   ↓
LLM Intent Extraction
   ↓
Domain Validation
   ↓
Theatre Selection
   ↓
Seat Selection
   ↓
Booking Confirmation
   ↓
Email Invoice
```

*Later: diagram will replace this text flow.*

---

## Modules

- **Authentication** — email + password.
- **Voice interaction** — microphone capture and transcript (browser speech API).
- **AI intent extraction** — LLM parses transcript into structured intent.
- **Theatre discovery** — list and select theatres.
- **Seat management** — seat layout and selection.
- **Booking** — reservation workflow and booking states.
- **Email notification** — send confirmation/invoice.

---

## Architecture

- **AI layer** — intent parsing only (transcript → structured fields).
- **Domain layer** — validation and booking rules.
- **Application layer** — reservation workflow orchestration.
- **Infrastructure layer** — database, email, API integrations.

AI is used only to interpret user speech; all business rules and state live in the deterministic domain and application layers.

---

## Design Principles

- **AI assists interaction** — it does not control or replace booking logic.
- **Deterministic system is the source of truth** — validation, availability, and confirmation are rule-based.
- **No RAG or LangChain** — no document retrieval or knowledge search; Spring AI is sufficient for intent extraction.

---

## Scope & Guardrails

VoxReserve is **strictly a proof-of-concept**. Scope is intentionally limited:

- ✅ Demo auth, voice booking, theatre/seat selection, email confirmation.
- ❌ No payment gateway, OTP login, or large-scale infrastructure.
- ❌ No expansion into real third-party integrations beyond the PoC.

The goal is **architecture demonstration** and clarity, not production feature completeness.

---

## What This Demonstrates

- Responsible AI integration in transactional systems.
- Clear separation of **probabilistic AI** (intent) and **deterministic business logic** (booking).
- End-to-end full-stack product development with modern practices.
- Architectural clarity suitable for blog posts and portfolio demos.

---

## Repository Structure

- **Backend**: packages for `domain`, `application`, `api`, `ai`, `infrastructure`.
- **Frontend**: app pages, components, utilities, API clients.
- AI integration is isolated from domain and application services.

---

## Documentation

See [docs/](docs/README.md) for planned documentation: ERD, design documents, API docs (to be added incrementally).
