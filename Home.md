# WealthScope Wiki

> *Your entire portfolio, one intelligent view*

## Overview

WealthScope is a mobile-first investment intelligence application that consolidates all user assets—stocks, real estate, gold, bonds, crypto—into a single, intelligent dashboard. The product acts as a **personal CFO**, translating complex financial signals into clear, actionable insights.

## Key Features

| Feature | Description |
|---------|-------------|
| **Unified Dashboard** | All assets in one view with real-time valuations |
| **AI-Assisted Ingestion** | Document OCR with Gemini 3.0 Vision for fast data entry |
| **Shadow Pricing** | AI-powered valuation of illiquid assets |
| **What-If Engine** | Natural language scenario simulations |
| **Decision Briefings** | Automated executive-level analysis |

## Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | Go 1.23 + Gin + GORM |
| Frontend | Flutter 3.x + Riverpod |
| Database | PostgreSQL (Supabase) |
| AI/LLM | Google Gemini 3.0 |
| Payments | RevenueCat |

## Hackathon Timeline

**Duration**: 3 weeks  
**Team**: 1 Senior Full-Stack + 1 Junior Frontend

| Week | Focus |
|------|-------|
| Week 1 | Foundation (Auth, Assets, Dashboard) |
| Week 2 | AI Features (OCR, What-If, Chat, Shadow Pricing) |
| Week 3 | Polish (Briefings, Paywall, Testing, Demo) |

## Quick Start

### Documentation

1. **Product**: Start with [[Product Definition]] for requirements
2. **Architecture**: See [[System Architecture]] for technical design
3. **API**: Review [[API Design]] for endpoint contracts
4. **Data**: Check [[Data Model]] for database schema

### Development

- **AGENTS.md**: Global instructions for AI assistants
- **.cursor/rules/**: Cursor rules for code conventions
- **.cursor/skills/**: Cursor skills for complex features

## Key Documents

### Product Definition
- [[Product Definition]] - Vision, features, scope
- [[Audience & Personas]] - Target users
- [[Value Proposition]] - Why users choose WealthScope
- [[Feature Prioritization]] - MoSCoW matrix

### Technical Architecture
- [[System Architecture]] - C4 diagrams, stack decisions
- [[API Design]] - REST endpoints, contracts
- [[Data Model]] - PostgreSQL schema
- [[AI Integration]] - Gemini prompts, flows
- [[Shadow Pricing]] - Valuation algorithms
- [[Security & Privacy]] - OWASP, threat model

### Business
- [[Monetization Strategy]] - Freemium model
- [[RevenueCat Integration]] - Payment setup

### Hackathon
- [[Hackathon Context]] - Judging criteria, team
- [[Sprint Plan]] - 3-week timeline
- [[Demo Script]] - Presentation guide

---

*Last updated: January 2026*
