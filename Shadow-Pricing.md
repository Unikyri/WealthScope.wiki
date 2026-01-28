# 6. Shadow Pricing Engine

## 6.1 Overview

Shadow Pricing is WealthScope's **innovation flagship feature**—the ability to estimate the current market value of illiquid assets that don't have readily available market prices.

### Supported Asset Types

| Asset Type | Valuation Method | Data Sources |
|------------|------------------|--------------|
| **Real Estate** | Comparable sales + AI | Property indices, location data |
| **Gold/Precious Metals** | Spot price + purity | Commodity markets |
| **Art & Collectibles** | AI estimation | Auction data, market trends |
| **Private Equity** | NAV estimation | Industry multiples |
| **Bonds (unlisted)** | DCF + credit spread | Yield curves, ratings |

---

## 6.2 Architecture

```mermaid
flowchart TB
    subgraph triggers [Valuation Triggers]
        Manual[Manual Request]
        Scheduled[Daily Scheduled]
        AssetUpdate[Asset Update]
    end
    
    subgraph engine [Shadow Pricing Engine]
        Router[Asset Type Router]
        
        subgraph methods [Valuation Methods]
            RealEstate[Real Estate Valuator]
            Metals[Precious Metals Valuator]
            Bonds[Bond Valuator]
            AI[AI Fallback Valuator]
        end
        
        Aggregator[Confidence Aggregator]
    end
    
    subgraph external [External Data]
        PropertyAPI[Property Data API]
        CommodityAPI[Commodity Prices]
        YieldCurve[Yield Curve Data]
        Gemini[Google Gemini 3.0]
    end
    
    subgraph storage [Storage]
        ValuationDB[(Valuations Table)]
        PriceCache[(Price Cache)]
    end
    
    Manual --> Router
    Scheduled --> Router
    AssetUpdate --> Router
    
    Router --> RealEstate
    Router --> Metals
    Router --> Bonds
    Router --> AI
    
    RealEstate --> PropertyAPI
    Metals --> CommodityAPI
    Bonds --> YieldCurve
    AI --> Gemini
    
    RealEstate --> Aggregator
    Metals --> Aggregator
    Bonds --> Aggregator
    AI --> Aggregator
    
    Aggregator --> ValuationDB
    CommodityAPI --> PriceCache
```

---

## 6.3 Real Estate Valuation

### Methodology: Comparable Sales Approach

The primary method for residential and commercial real estate.

```mermaid
flowchart LR
    A[Property Data] --> B[Find Comparables]
    B --> C[Apply Adjustments]
    C --> D[Calculate Price/SQM]
    D --> E[Apply Market Trend]
    E --> F[Final Estimate]
```

### Algorithm

```go
type RealEstateValuator struct {
    propertyAPI PropertyDataAPI
    gemini      *gemini.Client
}

type PropertyInput struct {
    Address      string
    City         string
    Country      string
    PropertyType string  // residential, commercial, land
    AreaSQM      float64
    YearBuilt    int
    Condition    string  // excellent, good, fair, poor
    Features     []string // pool, garage, garden, etc.
}

type ValuationResult struct {
    EstimatedValue   float64
    Confidence       float64
    Method           string
    PricePerSQM      float64
    Comparables      []Comparable
    Adjustments      []Adjustment
    MarketTrend      string
    ValuationDate    time.Time
}

func (v *RealEstateValuator) Valuate(ctx context.Context, input PropertyInput) (*ValuationResult, error) {
    // Step 1: Find comparable properties
    comparables, err := v.propertyAPI.FindComparables(ComparableQuery{
        City:         input.City,
        PropertyType: input.PropertyType,
        AreaRange:    [2]float64{input.AreaSQM * 0.8, input.AreaSQM * 1.2},
        MaxAgeDays:   180, // Last 6 months
        Limit:        10,
    })
    
    if len(comparables) < 3 {
        // Fallback to AI estimation if insufficient data
        return v.AIFallbackValuation(ctx, input)
    }
    
    // Step 2: Calculate base price per SQM
    var totalPricePerSQM float64
    var weights float64
    for _, comp := range comparables {
        weight := v.calculateWeight(comp, input)
        totalPricePerSQM += comp.PricePerSQM * weight
        weights += weight
    }
    basePricePerSQM := totalPricePerSQM / weights
    
    // Step 3: Apply adjustments
    adjustments := v.calculateAdjustments(input, comparables)
    adjustedPricePerSQM := basePricePerSQM
    for _, adj := range adjustments {
        adjustedPricePerSQM *= adj.Factor
    }
    
    // Step 4: Apply market trend
    trend := v.propertyAPI.GetMarketTrend(input.City, input.PropertyType)
    trendFactor := 1.0 + (trend.YoYChange / 100 / 12) // Monthly adjustment
    finalPricePerSQM := adjustedPricePerSQM * trendFactor
    
    // Step 5: Calculate final value
    estimatedValue := finalPricePerSQM * input.AreaSQM
    
    // Step 6: Calculate confidence
    confidence := v.calculateConfidence(len(comparables), comparables, adjustments)
    
    return &ValuationResult{
        EstimatedValue:  estimatedValue,
        Confidence:      confidence,
        Method:          "comparable_sales",
        PricePerSQM:     finalPricePerSQM,
        Comparables:     comparables,
        Adjustments:     adjustments,
        MarketTrend:     trend.Direction,
        ValuationDate:   time.Now(),
    }, nil
}
```

### Adjustment Factors

| Factor | Adjustment Range | Trigger |
|--------|-----------------|---------|
| **Condition** | -15% to +10% | Property condition vs average |
| **Age** | -1% per 5 years | Older than average comparables |
| **Features** | +2% to +8% | Pool, garage, renovations |
| **Floor (apartments)** | +1% per floor | Higher floors premium |
| **View** | +5% to +15% | Sea view, city view |
| **Location Quality** | -10% to +20% | Neighborhood desirability |

```go
type Adjustment struct {
    Factor      string  // "condition", "age", "features", etc.
    Value       float64 // 1.05 = +5%, 0.95 = -5%
    Reasoning   string
}

func (v *RealEstateValuator) calculateAdjustments(input PropertyInput, comps []Comparable) []Adjustment {
    adjustments := []Adjustment{}
    
    // Condition adjustment
    conditionFactors := map[string]float64{
        "excellent": 1.10,
        "good":      1.00,
        "fair":      0.92,
        "poor":      0.85,
    }
    if factor, ok := conditionFactors[input.Condition]; ok && factor != 1.0 {
        adjustments = append(adjustments, Adjustment{
            Factor:    "condition",
            Value:     factor,
            Reasoning: fmt.Sprintf("Property condition: %s", input.Condition),
        })
    }
    
    // Age adjustment
    avgAge := averageAge(comps)
    propertyAge := time.Now().Year() - input.YearBuilt
    if propertyAge > avgAge {
        ageDiff := propertyAge - avgAge
        factor := 1.0 - (float64(ageDiff) * 0.002) // -0.2% per year older
        adjustments = append(adjustments, Adjustment{
            Factor:    "age",
            Value:     factor,
            Reasoning: fmt.Sprintf("Property %d years older than average", ageDiff),
        })
    }
    
    // Feature adjustments
    featureValues := map[string]float64{
        "pool":       1.05,
        "garage":     1.03,
        "garden":     1.02,
        "renovated":  1.08,
        "sea_view":   1.15,
    }
    for _, feature := range input.Features {
        if factor, ok := featureValues[feature]; ok {
            adjustments = append(adjustments, Adjustment{
                Factor:    "feature",
                Value:     factor,
                Reasoning: fmt.Sprintf("Has %s", feature),
            })
        }
    }
    
    return adjustments
}
```

### Confidence Calculation

```go
func (v *RealEstateValuator) calculateConfidence(numComps int, comps []Comparable, adjs []Adjustment) float64 {
    // Base confidence from number of comparables
    baseConfidence := math.Min(float64(numComps)/5.0, 1.0) * 0.5 // Max 0.5 from comps
    
    // Reduce confidence for high price variance
    priceVariance := calculateVariance(comps)
    variancePenalty := math.Min(priceVariance/0.3, 0.2) // Max -0.2 for high variance
    
    // Reduce confidence for many adjustments
    adjustmentPenalty := float64(len(adjs)) * 0.03 // -3% per adjustment
    
    // Boost confidence for recent comparables
    recencyBoost := 0.0
    recentCount := 0
    for _, c := range comps {
        if time.Since(c.SaleDate).Hours() < 24*30 { // Last 30 days
            recentCount++
        }
    }
    recencyBoost = float64(recentCount) / float64(len(comps)) * 0.15
    
    confidence := baseConfidence + 0.35 - variancePenalty - adjustmentPenalty + recencyBoost
    return math.Max(0.3, math.Min(0.95, confidence))
}
```

---

## 6.4 Precious Metals Valuation

### Methodology: Spot Price + Physical Attributes

```go
type MetalsValuator struct {
    commodityAPI CommodityPriceAPI
}

type MetalInput struct {
    MetalType  string  // gold, silver, platinum, palladium
    Form       string  // bar, coin, jewelry
    WeightOz   float64
    Purity     float64 // 0.999, 0.916 (22k), etc.
}

func (v *MetalsValuator) Valuate(ctx context.Context, input MetalInput) (*ValuationResult, error) {
    // Get current spot price
    spotPrice, err := v.commodityAPI.GetSpotPrice(input.MetalType)
    if err != nil {
        return nil, err
    }
    
    // Calculate pure metal value
    pureMetalValue := spotPrice.PricePerOz * input.WeightOz * input.Purity
    
    // Apply form premium/discount
    formFactors := map[string]float64{
        "bar":     1.02,  // +2% premium for bars
        "coin":    1.05,  // +5% premium for coins (collectible)
        "jewelry": 0.85,  // -15% for jewelry (resale discount)
        "scrap":   0.75,  // -25% for scrap
    }
    formFactor := formFactors[input.Form]
    if formFactor == 0 {
        formFactor = 1.0
    }
    
    estimatedValue := pureMetalValue * formFactor
    
    // High confidence for metals (liquid market)
    confidence := 0.95
    if input.Form == "jewelry" || input.Form == "scrap" {
        confidence = 0.80 // Lower confidence for resale estimates
    }
    
    return &ValuationResult{
        EstimatedValue: estimatedValue,
        Confidence:     confidence,
        Method:         "spot_price",
        Factors: map[string]interface{}{
            "spot_price":   spotPrice.PricePerOz,
            "weight_oz":    input.WeightOz,
            "purity":       input.Purity,
            "form_premium": formFactor,
        },
        ValuationDate: time.Now(),
    }, nil
}
```

---

## 6.5 Bond Valuation

### Methodology: Discounted Cash Flow

```go
type BondValuator struct {
    yieldCurveAPI YieldCurveAPI
}

type BondInput struct {
    FaceValue    float64
    CouponRate   float64   // Annual coupon rate (e.g., 0.05 for 5%)
    MaturityDate time.Time
    PaymentFreq  int       // 1=annual, 2=semi-annual, 4=quarterly
    CreditRating string    // AAA, AA, A, BBB, BB, B, etc.
    Issuer       string
}

func (v *BondValuator) Valuate(ctx context.Context, input BondInput) (*ValuationResult, error) {
    // Get risk-free yield curve
    yieldCurve, _ := v.yieldCurveAPI.GetCurve("USD")
    
    // Calculate time to maturity
    ttm := input.MaturityDate.Sub(time.Now()).Hours() / (24 * 365)
    
    // Get appropriate discount rate
    riskFreeRate := yieldCurve.GetRate(ttm)
    creditSpread := getCreditSpread(input.CreditRating)
    discountRate := riskFreeRate + creditSpread
    
    // Calculate present value of coupon payments
    couponPayment := input.FaceValue * input.CouponRate / float64(input.PaymentFreq)
    numPayments := int(ttm * float64(input.PaymentFreq))
    
    pvCoupons := 0.0
    for i := 1; i <= numPayments; i++ {
        t := float64(i) / float64(input.PaymentFreq)
        pvCoupons += couponPayment / math.Pow(1+discountRate/float64(input.PaymentFreq), float64(i))
    }
    
    // Calculate present value of face value
    pvFace := input.FaceValue / math.Pow(1+discountRate, ttm)
    
    estimatedValue := pvCoupons + pvFace
    
    // Confidence based on credit rating clarity
    confidence := 0.90
    if input.CreditRating == "" {
        confidence = 0.70
    }
    
    return &ValuationResult{
        EstimatedValue: estimatedValue,
        Confidence:     confidence,
        Method:         "dcf",
        Factors: map[string]interface{}{
            "risk_free_rate": riskFreeRate,
            "credit_spread":  creditSpread,
            "discount_rate":  discountRate,
            "ttm_years":      ttm,
        },
        ValuationDate: time.Now(),
    }, nil
}

func getCreditSpread(rating string) float64 {
    spreads := map[string]float64{
        "AAA": 0.003,  // 0.3%
        "AA":  0.005,
        "A":   0.008,
        "BBB": 0.015,
        "BB":  0.030,
        "B":   0.050,
        "CCC": 0.100,
    }
    if spread, ok := spreads[rating]; ok {
        return spread
    }
    return 0.020 // Default spread for unrated
}
```

---

## 6.6 AI Fallback Valuation

When traditional methods lack sufficient data, we use Gemini 3.0 for estimation.

```go
const AIValuationPrompt = `You are an expert asset valuator. 
Estimate the current market value of this asset based on the provided information.

Asset Details:
{{.AssetJSON}}

Provide your valuation in JSON format:
{
  "estimated_value": 125000.00,
  "confidence": 0.65,
  "currency": "USD",
  "methodology": "Brief description of how you arrived at this value",
  "comparable_references": [
    "Reference 1: description and value",
    "Reference 2: description and value"
  ],
  "risk_factors": [
    "Factor that could affect this valuation"
  ],
  "value_range": {
    "low": 100000.00,
    "high": 150000.00
  }
}

Be conservative with confidence scores. 
If you have significant uncertainty, reflect that in a lower confidence and wider value range.`

func (v *AIFallbackValuator) Valuate(ctx context.Context, asset Asset) (*ValuationResult, error) {
    assetJSON, _ := json.Marshal(asset)
    
    prompt := renderTemplate(AIValuationPrompt, map[string]string{
        "AssetJSON": string(assetJSON),
    })
    
    resp, err := v.gemini.GenerateContent(ctx, gemini.GenerateContentRequest{
        Model: "gemini-3.0-flash",
        Messages: []gemini.Message{
            {Role: "system", Content: prompt},
            {Role: "user", Content: "Please provide your valuation."},
        },
        MaxTokens:   800,
        Temperature: 0.2,
    })
    
    // Parse response...
    var result AIValuationResponse
    json.Unmarshal([]byte(resp.Choices[0].Message.Content), &result)
    
    // Cap AI confidence at 0.75 (never fully trust AI-only valuations)
    confidence := math.Min(result.Confidence, 0.75)
    
    return &ValuationResult{
        EstimatedValue: result.EstimatedValue,
        Confidence:     confidence,
        Method:         "ai_estimation",
        Factors:        result,
        ValuationDate:  time.Now(),
    }, nil
}
```

---

## 6.7 Valuation Scheduling

```go
type ValuationScheduler struct {
    engine    *ShadowPricingEngine
    assetRepo AssetRepository
    cron      *cron.Cron
}

func (s *ValuationScheduler) Start() {
    // Daily valuation at 6 AM UTC
    s.cron.AddFunc("0 6 * * *", func() {
        ctx := context.Background()
        
        // Get all assets needing valuation
        assets, _ := s.assetRepo.FindNeedingValuation(ctx, 24*time.Hour)
        
        for _, asset := range assets {
            if asset.Type == "stock" || asset.Type == "etf" || asset.Type == "crypto" {
                // Listed assets use market prices, not shadow pricing
                continue
            }
            
            result, err := s.engine.Valuate(ctx, asset)
            if err != nil {
                log.Error("Valuation failed", zap.Error(err), zap.String("asset_id", asset.ID.String()))
                continue
            }
            
            // Save valuation
            s.saveValuation(ctx, asset.ID, result)
            
            // Update asset's current value
            s.assetRepo.UpdateCurrentValue(ctx, asset.ID, result.EstimatedValue)
        }
    })
    
    s.cron.Start()
}
```

---

## 6.8 Confidence Interpretation

| Confidence | Label | User Message |
|------------|-------|--------------|
| ≥ 0.90 | High | "Reliable estimate based on strong market data" |
| 0.75-0.89 | Good | "Reasonable estimate with some uncertainty" |
| 0.60-0.74 | Moderate | "Estimate has notable uncertainty" |
| 0.40-0.59 | Low | "Rough estimate—consider getting professional appraisal" |
| < 0.40 | Very Low | "Speculative estimate—use with caution" |

---

## 6.9 Data Sources (MVP)

### Real Estate

| Source | Coverage | Cost | Notes |
|--------|----------|------|-------|
| **Zillow API** | USA | Free tier | Limited calls |
| **Redfin** | USA | Scraping | Legal gray area |
| **Idealista API** | Spain/Europe | Paid | Good for EU |
| **OpenStreetMap + AI** | Global | Free | Lower accuracy |

### Commodities

| Source | Data | Cost |
|--------|------|------|
| **Yahoo Finance** | Gold, Silver spot | Free |
| **Metals API** | All precious metals | Free tier |
| **Alpha Vantage** | Commodities | Free tier |

### For MVP

Start with:
1. **Metals**: Yahoo Finance API (reliable, free)
2. **Real Estate**: AI-only estimation (works globally)
3. **Other**: AI-only estimation

Post-hackathon: Integrate proper property APIs by region.
