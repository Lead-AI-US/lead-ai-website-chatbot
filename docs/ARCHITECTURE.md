# Architecture

## Status

Prototype / MVP

This document describes the intended architecture. It must be updated when implementation files are added.

## System Context

Lead.AI Website Chatbot supports this product role: Embeddable website chatbot widget.

Business problem: Website visitors leave without asking questions or becoming leads.

## Core Layers

- **Experience layer:** user-facing screens, widgets, reports, dashboards, or documentation flows.
- **API/workflow layer:** input validation, business rules, routing, integrations, and orchestration.
- **AI layer:** prompts, scoring, summaries, explanations, recommendations, or decision support.
- **Data layer:** product records, configuration, outputs, audit records, and analytics events.
- **Security layer:** authentication, authorization, secret management, privacy, logging, and abuse controls.

## Planned Components

- Chat widget
- FAQ answering
- Lead capture form
- Business knowledge base
- Contact handoff
- Conversation summary
- Embed script
- Admin configuration placeholder

## Data And Integration Notes

- Store only the data required for the workflow.
- Keep provider-specific code behind clear adapters.
- Document data retention and deletion expectations before production use.
- Avoid storing private customer data in logs or public examples.

## Architecture Principles

- Keep the MVP small and testable.
- Separate UI, backend, AI, and integration concerns.
- Validate inputs before persistence or AI processing.
- Make important AI outputs reviewable and explainable.
