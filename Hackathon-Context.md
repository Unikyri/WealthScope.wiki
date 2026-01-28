# 10. Hackathon Context

## 10.1 Competition Overview

### Key Information

| Item | Details |
|------|---------|
| **Duration** | 3 weeks |
| **Team Size** | 2 (1 Senior Full-Stack + 1 Junior Frontend) |
| **Budget** | Unlimited (not a constraint) |
| **Platform** | Mobile-first (iOS primary, Android secondary) |
| **Required Integration** | RevenueCat for monetization |

---

## 10.2 Judging Criteria

### Scoring Breakdown

| Criterion | Weight | Our Strategy |
|-----------|--------|--------------|
| **Audience Fit** | 30% | Clear persona alignment, solves real pain points |
| **User Experience** | 25% | Polished UI, intuitive flows, delightful interactions |
| **Monetization Potential** | 20% | RevenueCat integration, clear upgrade path |
| **Innovation** | 15% | Shadow Pricing, AI-powered features |
| **Technical Quality** | 10% | Clean code, no crashes, good architecture |

### Strategy Per Criterion

#### Audience Fit (30%)
- **Target**: Self-directed retail investors with $15k-$300k portfolio
- **Pain Points Addressed**:
  - Fragmented asset tracking → Unified dashboard
  - No visibility into illiquid assets → Shadow Pricing
  - Hidden risk exposure → Risk analysis
  - Information overload → What-If Engine
- **Demo Evidence**: Show persona-aligned user journey

#### User Experience (25%)
- **Focus Areas**:
  - Fast onboarding (<2 minutes to value)
  - Clean, modern UI (Tailwind-inspired design)
  - Smooth animations (Lottie, Hero transitions)
  - Helpful empty states and tooltips
- **Demo Evidence**: Live walkthrough highlighting UX polish

#### Monetization Potential (20%)
- **Requirements**:
  - RevenueCat fully integrated
  - Clear Free vs Pro feature split
  - Paywall triggered naturally in demo
  - Subscription flow working end-to-end
- **Demo Evidence**: Show actual purchase flow (sandbox)

#### Innovation (15%)
- **Differentiators**:
  - Shadow Pricing for illiquid assets (unique)
  - AI-assisted document ingestion
  - Conversational What-If Engine
  - Proactive Decision Briefings
- **Demo Evidence**: Highlight unique features competitors don't have

#### Technical Quality (10%)
- **Standards**:
  - No crashes during demo
  - Fast response times (<500ms)
  - Clean architecture (reviewable code)
  - Security basics in place
- **Demo Evidence**: Smooth performance, no errors

---

## 10.3 Team Allocation

### Senior Full-Stack Developer (You)

**Responsibilities:**
- Backend architecture and implementation (Go 1.23)
- Database design and migrations
- AI/OpenAI integration
- API design and implementation
- Security implementation
- DevOps and deployment
- Code reviews
- Technical decision-making

**Time Allocation (3 weeks):**
| Week | Focus | Effort |
|------|-------|--------|
| 1 | Backend core (auth, assets, API) | 100% |
| 2 | AI features (OCR, chat, scenarios) | 80% backend, 20% integration support |
| 3 | Polish, optimization, demo prep | 50% backend, 50% integration/testing |

### Junior Frontend Developer

**Responsibilities:**
- Flutter UI implementation
- State management (Riverpod)
- API integration
- UI animations and polish
- RevenueCat client integration
- Testing on devices

**Time Allocation (3 weeks):**
| Week | Focus | Effort |
|------|-------|--------|
| 1 | Core screens (auth, dashboard, assets) | 100% |
| 2 | Feature screens (chat, scenarios, settings) | 100% |
| 3 | Polish, animations, paywall, testing | 100% |

### Collaboration Points

| Topic | Lead | Support |
|-------|------|---------|
| API contracts | Senior | Junior validates |
| Data models | Senior | Junior consumes |
| UI/UX decisions | Junior proposes | Senior reviews |
| Performance | Senior | Junior reports issues |
| Demo script | Joint | Joint |

---

## 10.4 Risk Assessment

### Technical Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Gemini API instability | Low | High | Implement fallbacks, mock responses |
| Flutter learning curve | Medium | Medium | Provide code templates, pair programming |
| Supabase limitations | Low | Medium | Test early, have backup plans |
| RevenueCat integration issues | Medium | High | Start integration Week 1 |

### Timeline Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Feature creep | High | High | Strict MoSCoW adherence |
| Integration delays | Medium | High | API-first development |
| Testing time crunch | High | Medium | Continuous testing, not end-loaded |
| Demo preparation | Medium | High | Script ready by Day 18 |

### Mitigation Strategies

1. **Daily Standups**: 15-minute sync every morning
2. **Feature Flags**: Ship features behind flags for easy disable
3. **Scope Cuts**: Pre-defined "nice to have" list for dropping
4. **Parallel Development**: Independent work streams where possible

---

## 10.5 Definition of Done

### Feature Complete Criteria

A feature is "done" when:

- [ ] Code implemented and reviewed
- [ ] Unit tests passing (>70% coverage for critical paths)
- [ ] API endpoint documented
- [ ] UI matches design
- [ ] No linting errors
- [ ] Works on target device
- [ ] Error handling in place
- [ ] Loading states implemented
- [ ] Analytics events added
- [ ] Accessibility basics (labels, contrast)

### Demo Ready Criteria

The product is "demo ready" when:

- [ ] All Must Have features working
- [ ] Happy path flows without crashes
- [ ] Performance acceptable (no visible lag)
- [ ] Demo script practiced 3+ times
- [ ] Backup plan for live issues
- [ ] Data seeded for compelling demo
- [ ] RevenueCat sandbox working

---

## 10.6 Communication Plan

### Internal (Team)

| Channel | Purpose | Frequency |
|---------|---------|-----------|
| Daily standup | Sync, blockers | Daily AM |
| Slack/Discord | Async questions | Continuous |
| Code review | PR reviews | Same-day turnaround |
| Weekly retro | Process improvement | End of each week |

### External (Judges)

| Deliverable | When | Content |
|-------------|------|---------|
| Demo video | Day 21 | 5-minute product walkthrough |
| Technical doc | Day 21 | Architecture overview |
| Live demo | TBD | 10-minute presentation + Q&A |

---

## 10.7 Success Definition

### Minimum Success (Bronze)

- [ ] Working MVP with all Must Have features
- [ ] RevenueCat integrated
- [ ] Demo completed without major issues
- [ ] Positive judge feedback

### Target Success (Silver)

- [ ] All Must Have + most Should Have features
- [ ] Polished UX with animations
- [ ] Compelling demo with clear value proposition
- [ ] Top 50% of submissions

### Stretch Success (Gold)

- [ ] All planned features
- [ ] Production-ready quality
- [ ] Outstanding demo
- [ ] Top 10% / Winner tier
