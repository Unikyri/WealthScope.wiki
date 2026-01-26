# 11. Sprint Plan (3 Weeks)

## 11.1 Overview

```mermaid
gantt
    title WealthScope Hackathon Timeline
    dateFormat  YYYY-MM-DD
    section Week 1
    Project Setup           :w1-setup, 2026-01-27, 1d
    Auth & User Management  :w1-auth, after w1-setup, 2d
    Asset CRUD Backend      :w1-asset-be, after w1-auth, 2d
    Asset UI Screens        :w1-asset-ui, after w1-setup, 4d
    Dashboard Backend       :w1-dash-be, after w1-asset-be, 1d
    Dashboard UI            :w1-dash-ui, after w1-asset-ui, 1d
    
    section Week 2
    AI OCR Integration      :w2-ocr, 2026-02-03, 2d
    What-If Engine          :w2-whatif, after w2-ocr, 2d
    Chat Feature            :w2-chat, after w2-whatif, 2d
    Shadow Pricing          :w2-shadow, after w2-ocr, 2d
    AI UI Screens           :w2-ai-ui, 2026-02-03, 5d
    RevenueCat Setup        :w2-rc, 2026-02-03, 2d
    
    section Week 3
    Decision Briefings      :w3-brief, 2026-02-10, 2d
    Paywall UI              :w3-paywall, 2026-02-10, 2d
    Polish & Animations     :w3-polish, after w3-paywall, 2d
    Testing & Bug Fixes     :w3-test, 2026-02-10, 4d
    Demo Preparation        :w3-demo, after w3-polish, 2d
    Final Review            :w3-final, 2026-02-15, 1d
```

---

## 11.2 Week 1: Foundation (Days 1-7)

### Goal
Build the core infrastructure and basic asset management functionality.

### Day 1-2: Project Setup & Auth

#### Backend Tasks
- [ ] Initialize Go project structure
- [ ] Set up Supabase project
- [ ] Configure environment variables
- [ ] Implement JWT validation middleware
- [ ] Create user sync from Supabase Auth
- [ ] Set up database migrations
- [ ] Deploy initial backend to Railway

#### Frontend Tasks
- [ ] Initialize Flutter project
- [ ] Set up folder structure (feature-first)
- [ ] Configure Riverpod
- [ ] Implement Supabase Auth flow
- [ ] Create login/signup screens
- [ ] Set up navigation (go_router)
- [ ] Configure theme and design tokens

#### Deliverables
- [ ] User can sign up and log in
- [ ] JWT tokens validated on backend
- [ ] Basic app shell running

### Day 3-4: Asset Management (Backend)

#### Backend Tasks
- [ ] Create Asset entity and repository
- [ ] Implement CRUD endpoints for assets
- [ ] Add input validation
- [ ] Implement RLS policies
- [ ] Add asset type-specific validation
- [ ] Create price history table
- [ ] Add basic error handling

#### API Endpoints
```
POST   /api/v1/assets          - Create asset
GET    /api/v1/assets          - List user's assets
GET    /api/v1/assets/:id      - Get single asset
PUT    /api/v1/assets/:id      - Update asset
DELETE /api/v1/assets/:id      - Delete asset
```

### Day 3-5: Asset Management (Frontend)

#### Frontend Tasks
- [ ] Create asset list screen
- [ ] Create add asset form
- [ ] Implement asset type selection
- [ ] Create asset detail view
- [ ] Add edit/delete functionality
- [ ] Implement form validation
- [ ] Add loading states

### Day 5-6: Dashboard & Portfolio

#### Backend Tasks
- [ ] Create portfolio summary endpoint
- [ ] Implement value calculations
- [ ] Add breakdown by type/sector/geography
- [ ] Integrate market price API (Yahoo Finance)
- [ ] Cache price data

#### Frontend Tasks
- [ ] Create dashboard screen
- [ ] Implement portfolio summary card
- [ ] Add pie charts for allocation
- [ ] Create asset list widget
- [ ] Add pull-to-refresh

### Day 7: Week 1 Review

- [ ] Integration testing
- [ ] Bug fixes
- [ ] Code review
- [ ] Update documentation
- [ ] Plan Week 2 adjustments

### Week 1 Milestone Checklist

| Feature | Backend | Frontend | Integrated |
|---------|---------|----------|------------|
| Auth (signup/login) | ✓ | ✓ | ✓ |
| Asset CRUD | ✓ | ✓ | ✓ |
| Portfolio Dashboard | ✓ | ✓ | ✓ |
| Live Prices | ✓ | - | ✓ |

---

## 11.3 Week 2: AI Features & Monetization (Days 8-14)

### Goal
Implement AI-powered features and set up monetization infrastructure.

### Day 8-9: AI Document Ingestion (OCR)

#### Backend Tasks
- [ ] Set up OpenAI client
- [ ] Implement document upload endpoint
- [ ] Create Vision API integration
- [ ] Build extraction prompt
- [ ] Parse and validate AI response
- [ ] Create extraction confirmation flow
- [ ] Store documents in Supabase Storage

#### Frontend Tasks
- [ ] Create document upload screen
- [ ] Implement camera/gallery picker
- [ ] Show extraction results for review
- [ ] Add edit capability for extracted data
- [ ] Implement confirmation flow

### Day 9-10: What-If Engine

#### Backend Tasks
- [ ] Create scenario endpoint
- [ ] Build scenario system prompt
- [ ] Implement portfolio context injection
- [ ] Parse scenario results
- [ ] Create predefined scenario templates
- [ ] Cache scenario results

#### Frontend Tasks
- [ ] Create scenario input screen
- [ ] Implement voice input (optional)
- [ ] Display scenario results
- [ ] Add visualization (charts)
- [ ] Create scenario history view

### Day 10-11: AI Chat

#### Backend Tasks
- [ ] Create chat endpoint
- [ ] Implement conversation management
- [ ] Build chat system prompt with portfolio context
- [ ] Handle message streaming (optional)
- [ ] Store conversation history

#### Frontend Tasks
- [ ] Create chat interface
- [ ] Implement message bubbles
- [ ] Add typing indicator
- [ ] Handle suggested actions
- [ ] Implement conversation list

### Day 11-12: Shadow Pricing

#### Backend Tasks
- [ ] Create shadow pricing service
- [ ] Implement precious metals valuation
- [ ] Implement real estate AI valuation
- [ ] Create valuation scheduling
- [ ] Store valuation history

#### Frontend Tasks
- [ ] Display shadow pricing badge
- [ ] Show valuation details modal
- [ ] Add confidence indicator
- [ ] Create valuation history view

### Day 12-13: RevenueCat Integration

#### Backend Tasks
- [ ] Set up RevenueCat webhook endpoint
- [ ] Implement subscription status sync
- [ ] Add entitlement checking to endpoints
- [ ] Create usage tracking for limits

#### Frontend Tasks
- [ ] Initialize RevenueCat SDK
- [ ] Implement feature gating
- [ ] Create paywall screen (basic)
- [ ] Handle subscription status changes
- [ ] Test sandbox purchases

### Day 14: Week 2 Review

- [ ] Integration testing for AI features
- [ ] Performance testing
- [ ] Bug fixes
- [ ] Subscription flow testing
- [ ] Plan Week 3 priorities

### Week 2 Milestone Checklist

| Feature | Backend | Frontend | Integrated |
|---------|---------|----------|------------|
| Document OCR | ✓ | ✓ | ✓ |
| What-If Scenarios | ✓ | ✓ | ✓ |
| AI Chat | ✓ | ✓ | ✓ |
| Shadow Pricing | ✓ | ✓ | ✓ |
| RevenueCat | ✓ | ✓ | ✓ |

---

## 11.4 Week 3: Polish & Demo (Days 15-21)

### Goal
Polish the product, fix bugs, and prepare a compelling demo.

### Day 15-16: Decision Briefings & Alerts

#### Backend Tasks
- [ ] Create briefing generation service
- [ ] Implement market event triggers
- [ ] Build briefing prompt
- [ ] Create briefing CRUD endpoints

#### Frontend Tasks
- [ ] Create briefings list screen
- [ ] Design briefing card
- [ ] Implement read/dismiss actions
- [ ] Add notification badges

### Day 16-17: Paywall Polish

#### Frontend Tasks
- [ ] Polish paywall design
- [ ] Add feature comparison
- [ ] Implement trial messaging
- [ ] Add restore purchases
- [ ] Test all paywall triggers
- [ ] Add analytics events

### Day 17-18: UX Polish

#### Frontend Tasks
- [ ] Add loading skeletons
- [ ] Implement animations (Hero, Fade)
- [ ] Add empty state illustrations
- [ ] Polish error states
- [ ] Improve form UX
- [ ] Add haptic feedback
- [ ] Test on multiple devices

### Day 18-19: Testing & Bug Fixes

#### Both
- [ ] End-to-end testing of all flows
- [ ] Fix critical bugs
- [ ] Performance optimization
- [ ] Security review
- [ ] Accessibility check
- [ ] Memory leak check

### Day 19-20: Demo Preparation

#### Tasks
- [ ] Seed demo data
- [ ] Write demo script
- [ ] Practice demo 3+ times
- [ ] Prepare backup plans
- [ ] Record demo video
- [ ] Prepare Q&A responses

### Day 21: Final Review & Submission

- [ ] Final bug check
- [ ] Verify deployment
- [ ] Test demo flow one more time
- [ ] Submit deliverables
- [ ] Celebrate!

### Week 3 Milestone Checklist

| Task | Status |
|------|--------|
| Decision Briefings working | ✓ |
| Paywall polished | ✓ |
| Animations added | ✓ |
| All bugs fixed | ✓ |
| Demo script ready | ✓ |
| Demo video recorded | ✓ |
| Submission complete | ✓ |

---

## 11.5 Daily Schedule Template

### Senior Developer Day

```
09:00 - 09:15  Daily standup
09:15 - 12:00  Deep work (backend development)
12:00 - 13:00  Lunch break
13:00 - 14:00  Code review / Junior support
14:00 - 17:00  Deep work (continued)
17:00 - 17:30  PR reviews, documentation
17:30 - 18:00  Planning next day
```

### Junior Developer Day

```
09:00 - 09:15  Daily standup
09:15 - 12:00  Deep work (frontend development)
12:00 - 13:00  Lunch break
13:00 - 13:30  Sync with Senior (if needed)
13:30 - 17:00  Deep work (continued)
17:00 - 17:30  Testing, bug logging
17:30 - 18:00  Planning next day
```

---

## 11.6 Scope Cut List

If running behind schedule, cut in this order:

### Nice to Have (Cut First)
1. Dark mode
2. Export to PDF
3. Onboarding tutorial
4. Multi-currency support

### Should Have (Cut if Necessary)
1. Proactive alerts
2. Interactive drill-down charts
3. Decision briefings (use simple version)
4. Voice input for scenarios

### Must Have (Never Cut)
1. Manual asset entry
2. AI OCR (can simplify)
3. Dashboard
4. Basic risk analysis
5. What-If (can reduce scenarios)
6. RevenueCat integration

---

## 11.7 Emergency Protocols

### Backend Down
1. Check Railway logs
2. Verify environment variables
3. Check Supabase status
4. Rollback to last working deploy

### OpenAI API Issues
1. Switch to mock responses
2. Disable AI features temporarily
3. Show graceful error messages

### RevenueCat Issues
1. Verify API keys
2. Check sandbox mode
3. Test with different account
4. Contact RevenueCat support

### Demo Day Issues
1. Have video backup ready
2. Prepare offline screenshots
3. Have talking points for each feature
4. Stay calm and pivot gracefully
