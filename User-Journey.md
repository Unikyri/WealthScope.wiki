## 1.6 User Journey Map

This section describes the end-to-end user journey, highlighting key moments of value discovery (“Aha!” moments) and conversion triggers.  
All flow diagrams are rendered using **Mermaid** for direct visualization in the GitHub Wiki.

---

### Phase 1: Onboarding (First 5 Minutes)

**Goal:** Deliver immediate value and demonstrate the core promise of the product.

#### User Flow

```mermaid
flowchart TD
    A[Download & Launch App] --> B[Skip Login\nGuest Mode]
    B --> C[Add Your First Asset]
    C --> D{Asset Entry Method}
    D -->|Option A| E[Manual Entry\nSimple Form]
    D -->|Option B| F[Take Photo of Document\nOCR]
    E --> G[Asset Processed]
    F --> G[Asset Processed]
    G --> H[Asset Appears in Dashboard\nReal-Time Price]
    H --> I[Tooltip\nAdd more assets to see risk analysis]

```

**Aha! Moment:**  
The user sees their **first asset valued in real time**, confirming the product’s immediate usefulness.

---

### Phase 2: Portfolio Building (Days 1–7)

**Goal:** Reveal hidden insights and demonstrate analytical value.

#### User Flow

```mermaid
flowchart TD
    A[User Adds 3–5 More Assets] --> B[Unified Dashboard Updates]
    B --> C[Shows Total Net Worth]
    B --> D[Breakdown by Asset Type]
    B --> E[First Risk Alert:<br/>70% Exposure to US Tech Stocks]
    E --> F[User Clicks Alert]
    F --> G[Basic Risk Briefing Displayed]
```

**Aha! Moment:**  
The user discovers a **concentrated risk they were previously unaware of**, validating the need for the product.

---

### Phase 3: Advanced Usage (Week 2+)

**Goal:** Drive perceived intelligence and trigger monetization.

#### User Flow

```mermaid
flowchart TD
    A[User Explores What-If Scenarios] --> B[Question\nWhat if there is a recession?]
    B --> C[System Simulates Portfolio Impact]
    C --> D[User Asks via Chat\nShould I sell my tech stocks?]
    D --> E[AI Suggests Strategic Options\nNo Execution]
    E --> F[Paywall Displayed\nAdvanced analysis in Pro plan]

```

**Conversion Trigger:**  
The user encounters the paywall **after receiving tangible, personalized value**, increasing willingness to pay.

---

### Journey Summary

- **Onboarding:** Speed and clarity establish trust  
- **Portfolio Building:** Insight reveals hidden risk  
- **Advanced Usage:** Intelligence creates monetization readiness  

The journey is intentionally designed to move from **visibility → insight → decision support → conversion**.
