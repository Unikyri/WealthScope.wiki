# 8. Monetization Strategy

## 8.1 Overview

WealthScope uses a **freemium model** with a free tier that delivers immediate value and a Pro tier that unlocks advanced features for power users.

### Business Model

| Model | Description |
|-------|-------------|
| **Type** | Freemium SaaS (B2C) |
| **Pricing** | Subscription (monthly/annual) |
| **Payment** | RevenueCat (required by hackathon) |
| **Target** | Self-directed retail investors |

---

## 8.2 Pricing Tiers

### Free Tier

**Target**: New users, casual investors, evaluation period

| Feature | Limit |
|---------|-------|
| Manual asset entry | Unlimited |
| AI-assisted ingestion (OCR) | 3 documents/month |
| Portfolio dashboard | Full access |
| Real-time prices (listed) | Full access |
| Basic risk analysis | Sector & country breakdown |
| What-If scenarios | 3 predefined scenarios |
| AI chat | 10 messages/month |
| Decision briefings | Market summaries only |
| Shadow pricing | Not included |

### Pro Tier

**Target**: Active investors, users who found value in Free tier

**Price**: $9.99/month or $79.99/year (33% discount)

| Feature | Limit |
|---------|-------|
| All Free features | Unlimited |
| AI-assisted ingestion (OCR) | Unlimited |
| What-If scenarios | Unlimited custom scenarios |
| AI chat | Unlimited |
| Decision briefings | Full personalized briefings |
| Shadow pricing | All illiquid assets |
| Priority support | Email support |
| Export reports (PDF) | Included |

---

## 8.3 Feature Gating Strategy

### Paywall Triggers

```mermaid
flowchart TD
    A[User Action] --> B{Free Tier?}
    B -->|Yes| C{Limit Reached?}
    B -->|No| D[Allow Action]
    C -->|No| D
    C -->|Yes| E[Show Soft Paywall]
    E --> F{User Converts?}
    F -->|Yes| G[Upgrade to Pro]
    F -->|No| H[Return to Free Experience]
```

### Soft vs Hard Paywalls

| Type | Behavior | Use Case |
|------|----------|----------|
| **Soft Paywall** | Shows value preview, then asks to upgrade | What-If results, briefing previews |
| **Hard Paywall** | Blocks access entirely | Shadow pricing, unlimited OCR |

### Implementation

```dart
// Flutter: Check feature access
class FeatureGate {
  final RevenueCatService _revenueCat;
  
  Future<bool> canAccessFeature(String feature) async {
    final isProUser = await _revenueCat.isProSubscriber();
    
    switch (feature) {
      case 'shadow_pricing':
      case 'unlimited_ocr':
      case 'unlimited_chat':
        return isProUser;
        
      case 'what_if_custom':
        if (isProUser) return true;
        final used = await _getMonthlyUsage('what_if');
        return used < 3;
        
      case 'ocr':
        if (isProUser) return true;
        final ocrUsed = await _getMonthlyUsage('ocr');
        return ocrUsed < 3;
        
      default:
        return true; // Free by default
    }
  }
  
  Future<void> showPaywallIfNeeded(String feature, BuildContext context) async {
    final canAccess = await canAccessFeature(feature);
    if (!canAccess) {
      await showProPaywall(context, trigger: feature);
    }
  }
}
```

---

## 8.4 Conversion Funnel

### Stages

```mermaid
flowchart LR
    A[Download] --> B[Onboarding]
    B --> C[First Asset Added]
    C --> D[Portfolio Viewed]
    D --> E[Feature Limit Hit]
    E --> F[Paywall Shown]
    F --> G[Trial Started]
    G --> H[Subscription Converted]
```

### Key Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Download → Onboarding** | 80% | Complete first asset |
| **Onboarding → Engaged** | 60% | 3+ assets, 2+ sessions |
| **Engaged → Paywall View** | 40% | Hit any feature limit |
| **Paywall → Trial** | 20% | Start free trial |
| **Trial → Paid** | 50% | Convert after trial |
| **Overall Free → Paid** | 4-6% | Industry benchmark |

---

## 8.5 Trial Strategy

### 7-Day Pro Trial

- Triggered after user hits first paywall
- Full Pro features unlocked
- No credit card required (RevenueCat handles)
- Countdown visible in app
- Reminder notifications at Day 5, Day 7

### Trial Messaging

```
Day 1: "Welcome to Pro! Here's what you can do now..."
Day 3: "You've run 5 What-If scenarios this week!"
Day 5: "Your trial ends in 2 days. Keep Pro?"
Day 7: "Last day of Pro trial. Upgrade to keep access."
Day 8: "Your trial ended. Upgrade anytime to continue."
```

---

## 8.6 Value Demonstration

### Before Paywall

Show users the VALUE they're missing, not just the feature:

**Bad:**
> "Shadow Pricing is a Pro feature. Upgrade to access."

**Good:**
> "Your Miami property is estimated at **$485,000** (+12% from purchase). Unlock Shadow Pricing to see this and all future valuations."

### Paywall Screen Content

```
┌─────────────────────────────────────┐
│  Unlock Your Full Portfolio View    │
│                                     │
│  🏠 Shadow Pricing                  │
│     Know your real estate's true    │
│     market value, updated monthly.  │
│                                     │
│  🤖 Unlimited AI Chat               │
│     Ask any financial question,     │
│     with your portfolio context.    │
│                                     │
│  📊 Custom What-If Scenarios        │
│     Simulate any market condition   │
│     and see your portfolio impact.  │
│                                     │
│  ─────────────────────────────────  │
│                                     │
│  $9.99/month or $79.99/year (save   │
│  33%)                               │
│                                     │
│  [Start 7-Day Free Trial]           │
│                                     │
│  [Maybe Later]                      │
└─────────────────────────────────────┘
```

---

## 8.7 Pricing Psychology

### Anchoring

- Show annual price first ($79.99/year = $6.67/month)
- Compare to alternatives ("vs $200/month for a financial advisor")

### Loss Aversion

- After trial: "You'll lose access to 5 custom scenarios you created"
- Show what they've gained: "You've discovered $12,000 in hidden value"

### Social Proof (Future)

- "Join 10,000+ investors using Pro"
- "Pro users check their portfolio 3x more often"

---

## 8.8 Revenue Projections (Synthetic)

For hackathon demo purposes:

| Metric | Month 1 | Month 3 | Month 6 |
|--------|---------|---------|---------|
| Downloads | 5,000 | 15,000 | 30,000 |
| Active Users | 2,500 | 8,000 | 18,000 |
| Free Users | 2,400 | 7,500 | 16,500 |
| Pro Users | 100 | 500 | 1,500 |
| Conversion Rate | 4% | 6.25% | 8.3% |
| MRR | $999 | $4,995 | $14,985 |
| ARR (projected) | $12k | $60k | $180k |

### Unit Economics

| Metric | Value |
|--------|-------|
| **CAC** (Customer Acquisition Cost) | $15 (estimated) |
| **ARPU** (Avg Revenue Per User) | $9.99/month |
| **LTV** (Lifetime Value) | $120 (12-month avg) |
| **LTV:CAC Ratio** | 8:1 (healthy) |

---

## 8.9 Churn Prevention

### At-Risk Signals

- No login in 14 days
- Stopped adding assets
- Trial ended without conversion
- Payment failed

### Retention Actions

| Signal | Action |
|--------|--------|
| Inactive 7 days | Push: "Your portfolio changed +2.3% this week" |
| Inactive 14 days | Email: "Here's what you missed" |
| Trial ending | In-app: Trial countdown + value summary |
| Payment failed | Email + in-app: Update payment method |
| Cancelled | Survey: "Help us improve" |

---

## 8.10 Localization (Future)

### Regional Pricing

| Region | Monthly | Annual | Rationale |
|--------|---------|--------|-----------|
| USA/Europe | $9.99 | $79.99 | Base price |
| LATAM | $4.99 | $39.99 | PPP adjusted |
| SEA | $2.99 | $24.99 | PPP adjusted |

### Payment Methods

- Credit/Debit Card (global)
- Apple Pay / Google Pay
- PayPal (where supported)
- Local methods per region (future)
