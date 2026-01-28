# 1. Product Definition

## 1.1 Executive Summary

**Product Name:** WealthScope *(working title)*  
**Tagline:** *Your entire portfolio, one intelligent view*

### Elevator Pitch (30 seconds)

WealthScope is a mobile-first investment intelligence application that consolidates **all of a user's assets**—stocks, real estate, gold, bonds, and crypto—into a single, intelligent dashboard.

Unlike traditional portfolio trackers that only support listed assets, WealthScope **automatically values illiquid assets** such as real estate or physical precious metals using AI-driven estimation models. The product provides real-time risk analysis, conversational "what-if" simulations, and proactive alerts about hidden geographic or sector exposure.

WealthScope acts as a **personal CFO**, translating complex financial signals into clear, actionable insights—without requiring spreadsheets, financial jargon, or a human advisor.

---

## 1.2 Problem Statement

### The Core Problem

Modern investors face a **fragmentation crisis**:

1. **Asset Dispersion**: Average retail investors hold assets across 4-8 different platforms (brokers, banks, crypto exchanges, physical holdings)
2. **Invisible Illiquid Assets**: Real estate, precious metals, and alternative investments are excluded from traditional trackers
3. **Hidden Risk Concentration**: Without unified visibility, investors unknowingly accumulate dangerous sector or geographic exposure
4. **Information Overload**: Macro news lacks personal context—investors don't know how global events affect *their* portfolio
5. **Advisor Cost Barrier**: Professional wealth management costs $2,000-$5,000/year, excluding most retail investors

### Why Now?

- **AI Maturity**: Gemini 3.0 Vision enables document parsing that was impossible 2 years ago
- **Mobile-First Generation**: Target users manage finances primarily from smartphones
- **Post-2022 Market Volatility**: Increased awareness of portfolio risk after tech/crypto crashes
- **Democratization Trend**: Robinhood proved retail investors want professional-grade tools

---

## 1.3 Product Vision

### North Star

> *"Every investor deserves the insights of a personal CFO, regardless of portfolio size."*

### 3-Year Vision

WealthScope becomes the **default wealth intelligence layer** for self-directed investors in the Americas and Europe, providing:

- Unified net worth tracking across all asset classes
- AI-powered risk analysis and scenario planning
- Proactive, contextualized financial guidance

### Hackathon MVP Vision (3 Weeks)

Deliver a **functional, demonstrable prototype** that proves:

1. Multi-asset consolidation works (manual + AI-assisted)
2. Illiquid asset valuation is feasible (Shadow Pricing)
3. Conversational what-if analysis creates tangible user value
4. The monetization model (RevenueCat) is integrated

---

## 1.4 Core Features (MVP Scope)

### Primary Features (Must Have)

| Feature | Description | User Value |
|---------|-------------|------------|
| **Manual Asset Entry** | Form-based input for all asset types | Full control, transparency |
| **AI-Assisted Ingestion** | OCR + Gemini 3.0 Vision for document parsing | 10x faster data entry |
| **Unified Dashboard** | Single view of total net worth | Eliminates spreadsheet chaos |
| **Real-Time Pricing** | Live prices for listed assets | Accurate, current valuation |
| **Risk Analysis** | Sector/geographic exposure breakdown | Reveals hidden concentration |
| **What-If Engine** | Natural language scenario simulation | Decision support without MBA |
| **RevenueCat Paywall** | Freemium monetization | Required for hackathon |

### Secondary Features (Should Have)

| Feature | Description | Demo Impact |
|---------|-------------|-------------|
| **Shadow Pricing** | AI valuation of illiquid assets | Innovation flagship |
| **AI Chatbot** | Conversational financial assistant | Wow factor |
| **Decision Briefings** | Automated executive summaries | CFO experience |
| **Proactive Alerts** | Context-aware notifications | Perceived intelligence |

---

## 1.5 Technical Scope

### Technology Stack

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Backend** | Go 1.23 + Gin | Performance, type safety, required by team |
| **Frontend** | Flutter 3.x | Single codebase for iOS/Android |
| **Database** | PostgreSQL (Supabase) | Relational integrity, JSON support |
| **Auth** | Supabase Auth + JWT | Rapid implementation, secure |
| **Storage** | Supabase Storage | Document/image storage for OCR |
| **AI/LLM** | Google Gemini 3.0 | Best vision + reasoning balance |
| **Market Data** | Alpha Vantage / Yahoo Finance | Free tier sufficient for MVP |
| **Payments** | RevenueCat | Required by hackathon rules |
| **Hosting** | Railway (backend) + Supabase | Cost-effective, fast deploy |

### Architectural Principles

1. **Clean Architecture**: Domain logic isolated from frameworks
2. **API-First**: Mobile app consumes REST API
3. **Stateless Backend**: Horizontal scalability ready
4. **Async AI Calls**: Non-blocking LLM interactions
5. **Security by Design**: OWASP compliance from day one

---

## 1.6 Out of Scope (Won't Have)

The following are explicitly **excluded** from the hackathon MVP:

- Trading or order execution
- Direct broker API integrations (Plaid, etc.)
- Multi-user / family accounts
- Tax optimization or reporting
- Native apps for both iOS AND Android (single platform for demo)
- Offline mode
- Multi-language UI (English only for MVP)

---

## 1.7 Success Criteria

### Hackathon Demo Requirements

| Criterion | Target | Measurement |
|-----------|--------|-------------|
| **Functional MVP** | All primary features working | Live demo without crashes |
| **User Flow Complete** | Onboarding → Dashboard → What-If | End-to-end walkthrough |
| **AI Integration Visible** | OCR + Chat + Scenarios | 3+ AI touchpoints in demo |
| **Monetization Active** | RevenueCat paywall triggered | Payment flow demonstrated |
| **Innovation Clear** | Shadow Pricing showcased | Unique value articulated |

### Technical Quality Gates

- Zero critical security vulnerabilities
- API response time < 500ms (p95)
- App startup time < 3 seconds
- No crashes during demo flow
