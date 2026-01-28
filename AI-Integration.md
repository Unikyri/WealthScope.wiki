# 5. AI Integration

## 5.1 Overview

WealthScope integrates AI capabilities through Google's Gemini 3.0 model for three core features:

1. **Document OCR & Extraction**: Parse financial documents to extract asset information
2. **Conversational Assistant**: Answer financial questions with portfolio context
3. **What-If Engine**: Simulate portfolio impact of hypothetical scenarios

All AI interactions follow a **human-in-the-loop** principle: the AI suggests, the user confirms.

---

## 5.2 AI Architecture

```mermaid
flowchart TB
    subgraph client [Flutter App]
        UI[User Interface]
        Camera[Camera/Gallery]
    end
    
    subgraph api [Go Backend]
        Handler[HTTP Handler]
        AIService[AI Service]
        PromptBuilder[Prompt Builder]
        ResponseParser[Response Parser]
    end
    
    subgraph gemini [Google Gemini API]
        Gemini3[Gemini 3.0]
        Vision[Gemini Vision]
    end
    
    subgraph context [Context Sources]
        Portfolio[User Portfolio]
        Settings[User Settings]
        MarketData[Market Data]
    end
    
    UI --> Handler
    Camera --> Handler
    Handler --> AIService
    AIService --> PromptBuilder
    PromptBuilder --> Portfolio
    PromptBuilder --> Settings
    PromptBuilder --> MarketData
    AIService --> Gemini3
    AIService --> Vision
    Gemini3 --> ResponseParser
    Vision --> ResponseParser
    ResponseParser --> Handler
```

---

## 5.3 Document OCR & Extraction

### Flow

```mermaid
sequenceDiagram
    participant User
    participant App
    participant API
    participant OpenAI
    participant Storage
    
    User->>App: Upload document (photo/PDF)
    App->>API: POST /assets/ingest
    API->>Storage: Save document
    API->>Gemini: Gemini 3.0 Vision analysis
    Gemini-->>API: Extracted data + confidence
    API-->>App: Extraction result (pending review)
    App->>User: Show extracted assets for confirmation
    User->>App: Confirm/Edit/Reject each asset
    App->>API: POST /assets/ingest/{id}/confirm
    API-->>App: Assets created
```

### Vision Prompt

```go
const DocumentExtractionPrompt = `You are a financial document analyzer. 
Extract all investment assets from this document image.

For each asset found, provide:
- type: one of [stock, etf, bond, crypto, real_estate, gold, other]
- symbol: ticker symbol if applicable (e.g., AAPL, BTC)
- name: full name of the asset
- quantity: number of shares/units
- price: purchase price per unit
- date: purchase date if visible
- confidence: your confidence level (0.0 to 1.0)

Return JSON array format:
{
  "assets": [
    {
      "type": "stock",
      "symbol": "AAPL",
      "name": "Apple Inc.",
      "quantity": 10,
      "price": 150.00,
      "date": "2024-06-15",
      "confidence": 0.95,
      "source_text": "the exact text you extracted this from"
    }
  ],
  "document_type": "brokerage_statement|tax_form|receipt|other",
  "warnings": ["any issues or uncertainties"]
}

Be conservative with confidence scores. If any field is uncertain, lower the confidence.
If you cannot determine a required field, omit that asset entirely.`
```

### Extraction Response Handling

```go
type ExtractionResult struct {
    Assets       []ExtractedAsset `json:"assets"`
    DocumentType string           `json:"document_type"`
    Warnings     []string         `json:"warnings"`
    RawText      string           `json:"raw_text"`
}

type ExtractedAsset struct {
    Type       string   `json:"type"`
    Symbol     *string  `json:"symbol,omitempty"`
    Name       string   `json:"name"`
    Quantity   float64  `json:"quantity"`
    Price      float64  `json:"price"`
    Date       *string  `json:"date,omitempty"`
    Confidence float64  `json:"confidence"`
    SourceText string   `json:"source_text"`
}

func (s *AIService) ExtractFromDocument(ctx context.Context, imageURL string) (*ExtractionResult, error) {
    resp, err := s.gemini.GenerateContent(ctx, gemini.GenerateContentRequest{
        Model: "gemini-3.0-flash",
        Messages: []gemini.Message{
            {
                Role:    "system",
                Content: DocumentExtractionPrompt,
            },
            {
                Role: "user",
                Parts: []gemini.Part{
                    {Type: "image_url", ImageURL: &gemini.ImageURL{URL: imageURL}},
                },
            },
        },
        MaxTokens:   1000,
        Temperature: 0.1, // Low temperature for accuracy
    })
    // Parse and validate response...
}
```

---

## 5.4 Conversational Assistant (Chat)

### System Prompt

```go
const ChatSystemPrompt = `You are WealthScope AI, a professional financial assistant.

Your role:
- Answer questions about the user's portfolio
- Explain financial concepts in simple terms
- Suggest (never execute) investment actions
- Provide context-aware insights

Your constraints:
- NEVER provide specific buy/sell recommendations
- NEVER predict exact future prices
- ALWAYS clarify you are not a licensed financial advisor
- ALWAYS base answers on the user's actual portfolio data when relevant

User's Portfolio Context:
{{.PortfolioSummary}}

User's Risk Profile: {{.RiskProfile}}
Investment Horizon: {{.InvestmentHorizon}}

When answering:
1. Be concise but thorough
2. Use the portfolio data when relevant
3. Explain your reasoning
4. Suggest follow-up actions (run scenarios, etc.) when appropriate`
```

### Context Injection

```go
type ChatContext struct {
    PortfolioSummary   string
    RiskProfile        string
    InvestmentHorizon  string
    RecentBriefings    []string
    ConversationHistory []Message
}

func (s *AIService) BuildChatPrompt(ctx context.Context, userID uuid.UUID, query string) ([]gemini.Message, error) {
    // Fetch user's portfolio
    portfolio, _ := s.portfolioRepo.GetSummary(ctx, userID)
    settings, _ := s.settingsRepo.GetByUserID(ctx, userID)
    
    // Build context
    context := ChatContext{
        PortfolioSummary:  formatPortfolioForPrompt(portfolio),
        RiskProfile:       settings.RiskProfile,
        InvestmentHorizon: settings.InvestmentHorizon,
    }
    
    // Render system prompt with template
    systemPrompt := renderTemplate(ChatSystemPrompt, context)
    
    messages := []gemini.Message{
        {Role: "system", Content: systemPrompt},
    }
    
    // Add conversation history (last 10 messages)
    for _, msg := range context.ConversationHistory {
        messages = append(messages, gemini.Message{
            Role:    msg.Role,
            Content: msg.Content,
        })
    }
    
    // Add current query
    messages = append(messages, gemini.Message{
        Role:    "user",
        Content: query,
    })
    
    return messages, nil
}
```

### Portfolio Summary Format

```go
func formatPortfolioForPrompt(p *Portfolio) string {
    return fmt.Sprintf(`
Total Portfolio Value: $%.2f
Total Invested: $%.2f
Overall Return: %.1f%%

Asset Allocation:
%s

Top Holdings:
%s

Risk Alerts:
%s
`, p.TotalValue, p.TotalInvested, p.GainLossPercent,
   formatAllocation(p.BreakdownByType),
   formatTopHoldings(p.TopAssets),
   formatRiskAlerts(p.Alerts))
}
```

### Response Structure

```go
type ChatResponse struct {
    Response         string           `json:"response"`
    SuggestedActions []SuggestedAction `json:"suggested_actions,omitempty"`
    Sources          []string         `json:"sources"`
}

type SuggestedAction struct {
    Type       string          `json:"type"`  // "scenario", "briefing", "asset_detail"
    Label      string          `json:"label"`
    ActionData json.RawMessage `json:"action_data"`
}
```

---

## 5.5 What-If Engine (Scenario Simulation)

### System Prompt

```go
const ScenarioSystemPrompt = `You are a financial scenario simulator.
Given a user's portfolio and a hypothetical scenario, calculate the projected impact.

User's Current Portfolio:
{{.PortfolioJSON}}

Scenario Analysis Rules:
1. Apply realistic market correlations
2. Consider asset-specific sensitivities
3. Account for diversification effects
4. Provide confidence intervals

Output JSON format:
{
  "summary": "Brief explanation of the scenario impact",
  "current_value": 125000.00,
  "projected_value": 106500.00,
  "change_amount": -18500.00,
  "change_percent": -14.8,
  "confidence": 0.75,
  "timeframe": "6 months",
  "asset_impacts": [
    {
      "asset_id": "uuid",
      "name": "AAPL",
      "current_value": 5000.00,
      "projected_value": 4000.00,
      "change_percent": -20.0,
      "reasoning": "Tech stocks typically decline 1.2x market in corrections"
    }
  ],
  "hedge_suggestions": [
    "Suggestion 1",
    "Suggestion 2"
  ],
  "assumptions": [
    "Assumption made in this analysis"
  ]
}`
```

### Scenario Types

| Type | Parameters | Example Query |
|------|------------|---------------|
| **Market Correction** | severity (%), duration | "What if markets drop 20%?" |
| **Sector Crash** | sector, severity | "What if tech crashes 40%?" |
| **Inflation** | rate, duration | "What if inflation hits 8%?" |
| **Interest Rates** | direction, magnitude | "What if Fed raises rates 1%?" |
| **Currency** | pair, change | "What if USD weakens 10%?" |
| **Geopolitical** | region, event_type | "What if there's a European recession?" |

### Query Classification

```go
func (s *AIService) ClassifyScenarioQuery(query string) (*ScenarioClassification, error) {
    prompt := fmt.Sprintf(`Classify this financial scenario query:
"%s"

Return JSON:
{
  "type": "market_correction|sector_crash|inflation|interest_rates|currency|geopolitical|custom",
  "parameters": {
    // type-specific parameters
  },
  "timeframe": "3_months|6_months|1_year|custom",
  "severity": "mild|moderate|severe"
}`, query)
    
    // Call Gemini 3.0 for classification
    // ...
}
```

### Impact Calculation

```go
type ScenarioEngine struct {
    gemini      *gemini.Client
    marketData  MarketDataService
    portfolio   PortfolioRepository
}

func (e *ScenarioEngine) RunScenario(ctx context.Context, userID uuid.UUID, query string) (*ScenarioResult, error) {
    // 1. Get user's portfolio
    portfolio, _ := e.portfolio.GetDetailed(ctx, userID)
    
    // 2. Classify the scenario
    classification, _ := e.ClassifyScenarioQuery(query)
    
    // 3. Get relevant market data
    marketContext := e.getMarketContext(classification)
    
    // 4. Build prompt with full context
    messages := e.buildScenarioPrompt(portfolio, classification, marketContext)
    
    // 5. Call Gemini 3.0 for analysis
    resp, _ := e.gemini.GenerateContent(ctx, gemini.GenerateContentRequest{
        Model:       "gemini-3.0-flash",
        Messages:    messages,
        MaxTokens:   2000,
        Temperature: 0.3,
    })
    
    // 6. Parse and validate response
    return parseScenarioResponse(resp)
}
```

---

## 5.6 Decision Briefing Generation

### Trigger Conditions

Briefings are generated automatically when:

1. **Market Event**: Significant index movement (>2% daily)
2. **Portfolio Alert**: Concentration threshold exceeded
3. **Price Alert**: User-defined price targets hit
4. **Scheduled**: Weekly portfolio summary

### Briefing Prompt

```go
const BriefingPrompt = `Generate an executive decision briefing for this portfolio situation.

Context:
{{.TriggerEvent}}

User's Portfolio:
{{.PortfolioSummary}}

User's Risk Profile: {{.RiskProfile}}

Generate a briefing with:
1. Situation summary (2-3 sentences)
2. Portfolio impact (specific numbers)
3. 2-3 strategic options with projected outcomes
4. Clear recommendation based on user's risk profile

Format as JSON:
{
  "title": "Brief title",
  "severity": "low|medium|high|critical",
  "summary": "Situation explanation",
  "portfolio_impact": {
    "affected_value": 15000.00,
    "affected_percent": 12.0,
    "direction": "positive|negative|neutral"
  },
  "options": [
    {
      "action": "hold|rebalance|reduce|increase",
      "description": "What this option means",
      "projected_outcome": "Expected result"
    }
  ],
  "recommendation": "hold|rebalance|reduce|increase",
  "reasoning": "Why this recommendation"
}`
```

---

## 5.7 Prompt Engineering Best Practices

### Temperature Settings

| Use Case | Temperature | Rationale |
|----------|-------------|-----------|
| Document OCR | 0.1 | Maximum accuracy |
| Chat | 0.7 | Natural conversation |
| Scenarios | 0.3 | Balanced analysis |
| Briefings | 0.4 | Structured but varied |

### Token Management

```go
const (
    MaxContextTokens    = 8000
    MaxResponseTokens   = 2000
    ReservedTokens      = 500  // For system overhead
)

func (s *AIService) TruncateContext(messages []Message, maxTokens int) []Message {
    // Count tokens
    totalTokens := 0
    for _, m := range messages {
        totalTokens += estimateTokens(m.Content)
    }
    
    // Truncate from oldest messages if over limit
    if totalTokens > maxTokens {
        // Keep system prompt + last N messages
        // ...
    }
    return messages
}
```

### Error Handling

```go
type AIError struct {
    Type    string `json:"type"`
    Message string `json:"message"`
    Retry   bool   `json:"retry"`
}

func (s *AIService) HandleGeminiError(err error) *AIError {
    switch {
    case errors.Is(err, gemini.ErrRateLimit):
        return &AIError{"rate_limit", "Too many requests", true}
    case errors.Is(err, gemini.ErrContextLength):
        return &AIError{"context_overflow", "Query too complex", false}
    case errors.Is(err, gemini.ErrTimeout):
        return &AIError{"timeout", "Request timed out", true}
    default:
        return &AIError{"unknown", "AI service unavailable", true}
    }
}
```

---

## 5.8 Cost Optimization

### Caching Strategy

```go
type PromptCache struct {
    cache *redis.Client
    ttl   time.Duration
}

// Cache scenario results for identical queries
func (c *PromptCache) GetScenario(userID, queryHash string) (*ScenarioResult, bool) {
    key := fmt.Sprintf("scenario:%s:%s", userID, queryHash)
    // Check cache...
}

// Cache market context to reduce repeated API calls
func (c *PromptCache) GetMarketContext(date string) (*MarketContext, bool) {
    // Daily market data can be cached...
}
```

### Token Estimation

```go
// Rough token estimation (4 chars ≈ 1 token for English)
func estimateTokens(text string) int {
    return len(text) / 4
}

// Pre-flight check before API call
func (s *AIService) CheckTokenBudget(messages []Message) error {
    total := 0
    for _, m := range messages {
        total += estimateTokens(m.Content)
    }
    if total > MaxContextTokens {
        return ErrContextTooLarge
    }
    return nil
}
```

### Usage Tracking

```go
type AIUsage struct {
    UserID       uuid.UUID
    Feature      string  // "ocr", "chat", "scenario", "briefing"
    PromptTokens int
    OutputTokens int
    Cost         float64
    CreatedAt    time.Time
}

func (s *AIService) TrackUsage(userID uuid.UUID, feature string, resp gemini.GenerateContentResponse) {
    usage := AIUsage{
        UserID:       userID,
        Feature:      feature,
        PromptTokens: resp.Usage.PromptTokens,
        OutputTokens: resp.Usage.CompletionTokens,
        Cost:         calculateCost(resp.Usage),
        CreatedAt:    time.Now(),
    }
    s.usageRepo.Save(usage)
}

func calculateCost(usage gemini.Usage) float64 {
    // Gemini 3.0 pricing (as of 2024)
    inputCost := float64(usage.PromptTokens) * 0.00125 / 1000  // $0.00125 per 1K tokens
    outputCost := float64(usage.CompletionTokens) * 0.005 / 1000  // $0.005 per 1K tokens
    return inputCost + outputCost
}
```

---

## 5.9 Testing AI Features

### Mock Responses for Development

```go
// Use during development to avoid API costs
type MockAIService struct{}

func (m *MockAIService) ExtractFromDocument(ctx context.Context, imageURL string) (*ExtractionResult, error) {
    return &ExtractionResult{
        Assets: []ExtractedAsset{
            {Type: "stock", Symbol: ptr("AAPL"), Name: "Apple Inc.", Quantity: 10, Price: 150.00, Confidence: 0.95},
        },
        DocumentType: "brokerage_statement",
    }, nil
}
```

### Prompt Testing Checklist

- [ ] Test with edge cases (empty portfolio, single asset)
- [ ] Test with malformed documents (blurry images, partial data)
- [ ] Test with adversarial inputs (injection attempts)
- [ ] Verify JSON output is always valid
- [ ] Verify confidence scores are calibrated
- [ ] Test token limits with large portfolios
