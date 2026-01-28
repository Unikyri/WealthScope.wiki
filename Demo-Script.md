# 12. Demo Script

## 12.1 Demo Overview

| Item | Details |
|------|---------|
| **Duration** | 10 minutes (5 min demo + 5 min Q&A) |
| **Format** | Live demo with prepared data |
| **Backup** | Pre-recorded video |
| **Device** | iPhone (primary), Android (backup) |

---

## 12.2 Pre-Demo Checklist

### 30 Minutes Before

- [ ] Device charged >80%
- [ ] Do Not Disturb enabled
- [ ] App reinstalled (clean state)
- [ ] Demo account logged in
- [ ] Demo data seeded
- [ ] Network connection tested
- [ ] Backup video accessible
- [ ] Screen mirroring working

### Demo Data Setup

**Demo User Profile:**
- Name: "Alex Chen"
- Risk Profile: Moderate
- Portfolio Value: ~$125,000

**Seeded Assets:**
| Asset | Type | Value | Purpose |
|-------|------|-------|---------|
| AAPL | Stock | $25,000 | Tech exposure |
| MSFT | Stock | $20,000 | Tech exposure |
| VOO | ETF | $30,000 | Diversified |
| Miami Condo | Real Estate | $35,000 | Shadow pricing demo |
| Gold Bars | Gold | $15,000 | Alternative asset |

**Pre-created Scenarios:**
- "What if there's a tech crash?"
- "What if inflation rises to 8%?"

---

## 12.3 Demo Script

### Opening (30 seconds)

> "Hi everyone. I'm [Name], and I'm excited to show you WealthScope—your personal CFO in your pocket.
>
> WealthScope solves a problem every self-directed investor faces: fragmented portfolios. We have stocks in one app, real estate value in a spreadsheet, and gold... somewhere. WealthScope brings everything together."

**Action:** Show phone with app open on dashboard.

---

### Part 1: The Dashboard (1 minute)

> "This is Alex's portfolio. In one glance, Alex can see their total net worth: $125,000. The dashboard shows allocation by asset type, sector, and geography.
>
> Notice something interesting—Alex has 65% exposure to US tech stocks. That's a concentrated risk most people don't even realize they have."

**Action:**
1. Show dashboard with total value
2. Scroll to pie charts
3. Point to sector concentration
4. Tap on the risk alert

> "WealthScope doesn't just show data—it surfaces insights. This risk alert tells Alex they might be overexposed to one sector."

---

### Part 2: Adding Assets with AI (1.5 minutes)

> "Let me show you how easy it is to add assets. Alex just received a brokerage statement."

**Action:**
1. Tap "Add Asset" → "Scan Document"
2. Take photo of prepared statement (or use pre-uploaded)
3. Wait for AI extraction

> "Our AI, powered by Google Gemini 3.0, extracts all the relevant information. It found 3 stocks, with their symbols, quantities, and purchase prices."

**Action:**
1. Show extracted results with confidence scores
2. Point to the edit capability

> "Alex can review and edit anything before confirming. The AI suggests—Alex decides. This takes 10 seconds instead of 10 minutes of manual entry."

**Action:** Tap "Confirm All"

---

### Part 3: Shadow Pricing (1 minute)

> "Now here's where WealthScope gets really interesting. This Miami condo—you can't look up its price on Yahoo Finance. Traditional apps ignore these assets.
>
> WealthScope estimates its value using AI-powered Shadow Pricing."

**Action:**
1. Tap on the real estate asset
2. Show valuation details

> "We analyze comparable sales, market trends, and property attributes to estimate the current value: $352,000, with 78% confidence. Alex now sees their TRUE net worth, not just the traded portion."

---

### Part 4: What-If Engine (1.5 minutes)

> "But knowing your portfolio isn't enough. What happens if markets change? Let me ask a question."

**Action:**
1. Open What-If Engine
2. Type or speak: "What if there's a 30% tech crash?"

> "WealthScope doesn't just show numbers—it thinks. Our AI simulates the scenario across Alex's entire portfolio."

**Action:** Show results

> "A 30% tech crash would reduce Alex's portfolio by $18,500—a 15% drop. The analysis shows which assets are most affected and suggests hedging strategies.
>
> This is the kind of insight that used to require a $500/month financial advisor."

---

### Part 5: AI Chat (1 minute)

> "Alex can also have a conversation with WealthScope."

**Action:**
1. Open chat
2. Type: "Should I be worried about my tech exposure?"

> "The AI has full context of Alex's portfolio. It gives personalized advice, not generic tips. And notice—it suggests running a scenario. Everything is connected."

**Action:** Show the AI's contextual response

---

### Part 6: Monetization (1 minute)

> "WealthScope is free to start. Basic portfolio tracking, 3 AI scans per month, and predefined scenarios—all free.
>
> But when Alex wants unlimited AI features or Shadow Pricing for real estate, they see this..."

**Action:**
1. Attempt to access a Pro feature
2. Show paywall

> "A clear upgrade path to Pro at $9.99/month. RevenueCat handles the entire subscription lifecycle—trials, renewals, and analytics."

**Action:** Show subscription options

> "This is a sustainable business model. Users get value before they pay, and the paywall appears at the moment of highest intent."

---

### Closing (30 seconds)

> "WealthScope is a personal CFO that:
> - Unifies all your assets in one view
> - Values things that don't have a ticker symbol
> - Simulates the future so you can plan
> - And does it all through conversation
>
> It's not just another portfolio tracker. It's intelligence for your entire wealth.
>
> Thank you. I'm happy to take questions."

---

## 12.4 Q&A Preparation

### Expected Questions

**Q: How accurate is Shadow Pricing?**
> A: We show a confidence score with every valuation. For real estate, we use comparable sales when available, with AI as a fallback. Users see exactly how confident we are, and can always override with their own estimate.

**Q: What about data security?**
> A: Financial data is encrypted at rest and in transit. We use Supabase with row-level security—users can only see their own data. We don't store actual account credentials; users enter positions manually or through our AI extraction.

**Q: How do you make money?**
> A: Freemium model. Free users get basic portfolio tracking. Pro users pay $9.99/month for unlimited AI features, Shadow Pricing, and personalized briefings. We're targeting 5-8% conversion, which is sustainable in this segment.

**Q: What's the tech stack?**
> A: Go backend for performance and type safety. Flutter for cross-platform mobile. Supabase for database and auth. Google Gemini 3.0 for AI features. RevenueCat for subscriptions. Clean architecture throughout.

**Q: How do you handle market data?**
> A: We use Yahoo Finance API for real-time prices on listed assets. Prices are cached for 1 minute to balance freshness with API limits. For illiquid assets, Shadow Pricing updates daily or on-demand.

**Q: What's your competitive advantage?**
> A: Three things: 1) Shadow Pricing for illiquid assets—no competitor does this. 2) Conversational What-If simulations—not just charts, but actual scenario analysis. 3) Contextual AI that knows YOUR portfolio—not generic advice.

**Q: What would you build next?**
> A: Direct broker integrations for automatic position sync, family/multi-user accounts, and tax-loss harvesting suggestions. But for MVP, we focused on the core value proposition.

---

## 12.5 Demo Recovery Scenarios

### App Crashes
1. Stay calm
2. "Let me refresh that—mobile apps can be temperamental in demos!"
3. Restart app
4. If persists, switch to video backup

### AI Takes Too Long
1. "While the AI is thinking, let me explain what's happening..."
2. Explain the prompt engineering
3. If >15 seconds, show pre-cached result

### Network Issues
1. "Looks like we have a network hiccup"
2. Switch to offline screenshots
3. Explain what would happen

### RevenueCat Not Loading
1. "Let me show you the paywall from our design specs"
2. Show screenshot
3. Explain the integration is complete

---

## 12.6 Backup Materials

### Pre-Recorded Video
- Location: `demo/backup_video.mp4`
- Duration: 5 minutes
- Content: Same as live demo
- Quality: 1080p, clear audio

### Screenshots
- Dashboard with full portfolio
- OCR extraction results
- Shadow Pricing detail
- What-If scenario results
- Chat conversation
- Paywall screen

### Slide Deck (If Needed)
- Architecture diagram
- Feature comparison table
- Monetization model
- Team introduction

---

## 12.7 Post-Demo

### Immediate
- [ ] Thank judges
- [ ] Offer to show any feature in detail
- [ ] Collect feedback

### After Session
- [ ] Note all questions asked
- [ ] Document feedback received
- [ ] Identify improvement areas
- [ ] Celebrate team effort!
