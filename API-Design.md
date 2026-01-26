# 3. API Design

## 3.1 API Overview

WealthScope exposes a RESTful API consumed by the Flutter mobile application. The API follows REST best practices with consistent patterns for authentication, error handling, and resource naming.

### Base URL

| Environment | URL |
|-------------|-----|
| Development | `http://localhost:8080/api/v1` |
| Staging | `https://staging-api.wealthscope.app/api/v1` |
| Production | `https://api.wealthscope.app/api/v1` |

### API Versioning

- Version prefix in URL path: `/api/v1/`
- Breaking changes require new version
- Deprecation notices via `X-API-Deprecated` header

---

## 3.2 Authentication

### Auth Flow

All protected endpoints require a valid JWT token from Supabase Auth.

```
Authorization: Bearer <jwt_token>
```

### Token Structure

```json
{
  "sub": "user-uuid",
  "email": "user@example.com",
  "aud": "authenticated",
  "exp": 1234567890,
  "iat": 1234567800
}
```

### Public Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/api/v1/auth/callback` | POST | OAuth callback handler |

---

## 3.3 Standard Response Format

### Success Response

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2026-01-26T10:00:00Z"
  }
}
```

### Paginated Response

```json
{
  "success": true,
  "data": [ ... ],
  "meta": {
    "request_id": "uuid",
    "timestamp": "2026-01-26T10:00:00Z",
    "pagination": {
      "page": 1,
      "per_page": 20,
      "total": 150,
      "total_pages": 8
    }
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "field": "quantity",
      "reason": "must be greater than 0"
    }
  },
  "meta": {
    "request_id": "uuid",
    "timestamp": "2026-01-26T10:00:00Z"
  }
}
```

### HTTP Status Codes

| Code | Usage |
|------|-------|
| 200 | Successful GET, PUT, PATCH |
| 201 | Successful POST (resource created) |
| 204 | Successful DELETE |
| 400 | Validation error |
| 401 | Authentication required |
| 403 | Permission denied |
| 404 | Resource not found |
| 422 | Business logic error |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 503 | Service unavailable |

---

## 3.4 Endpoints Reference

### Assets

#### Create Asset

```http
POST /api/v1/assets
Content-Type: application/json
Authorization: Bearer <token>
```

**Request Body:**

```json
{
  "type": "stock",
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "quantity": 10.5,
  "purchase_price": 150.00,
  "purchase_date": "2024-06-15",
  "currency": "USD",
  "notes": "Long-term hold"
}
```

**Asset Types:**

| Type | Required Fields | Optional Fields |
|------|-----------------|-----------------|
| `stock` | symbol, quantity, purchase_price | purchase_date, notes |
| `etf` | symbol, quantity, purchase_price | purchase_date, notes |
| `bond` | name, quantity, purchase_price, maturity_date | coupon_rate, notes |
| `crypto` | symbol, quantity, purchase_price | wallet_address, notes |
| `real_estate` | name, purchase_price, location | area_sqm, property_type, notes |
| `gold` | name, quantity, purchase_price | purity, form (bar/coin), notes |
| `other` | name, purchase_price | description, notes |

**Response (201):**

```json
{
  "success": true,
  "data": {
    "id": "asset-uuid",
    "user_id": "user-uuid",
    "type": "stock",
    "symbol": "AAPL",
    "name": "Apple Inc.",
    "quantity": 10.5,
    "purchase_price": 150.00,
    "current_price": 185.50,
    "current_value": 1947.75,
    "gain_loss": 372.75,
    "gain_loss_percent": 23.67,
    "currency": "USD",
    "created_at": "2026-01-26T10:00:00Z",
    "updated_at": "2026-01-26T10:00:00Z"
  }
}
```

#### List Assets

```http
GET /api/v1/assets?type=stock&page=1&per_page=20
Authorization: Bearer <token>
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| type | string | Filter by asset type |
| page | int | Page number (default: 1) |
| per_page | int | Items per page (default: 20, max: 100) |
| sort_by | string | Field to sort by (default: created_at) |
| sort_order | string | asc or desc (default: desc) |

#### Get Asset

```http
GET /api/v1/assets/{id}
Authorization: Bearer <token>
```

#### Update Asset

```http
PUT /api/v1/assets/{id}
Authorization: Bearer <token>
```

#### Delete Asset

```http
DELETE /api/v1/assets/{id}
Authorization: Bearer <token>
```

---

### AI-Assisted Ingestion

#### Upload Document for OCR

```http
POST /api/v1/assets/ingest
Content-Type: multipart/form-data
Authorization: Bearer <token>
```

**Form Fields:**

| Field | Type | Description |
|-------|------|-------------|
| file | file | Image or PDF document |
| hint | string | Optional hint about document type |

**Response (200):**

```json
{
  "success": true,
  "data": {
    "extraction_id": "extraction-uuid",
    "status": "pending_review",
    "extracted_assets": [
      {
        "confidence": 0.92,
        "type": "stock",
        "symbol": "AAPL",
        "name": "Apple Inc.",
        "quantity": 10,
        "purchase_price": 150.00,
        "source_text": "10 shares AAPL @ $150.00"
      }
    ],
    "raw_text": "Portfolio Statement...",
    "warnings": []
  }
}
```

#### Confirm Extracted Assets

```http
POST /api/v1/assets/ingest/{extraction_id}/confirm
Authorization: Bearer <token>
```

**Request Body:**

```json
{
  "confirmed_assets": [
    {
      "index": 0,
      "accept": true,
      "overrides": {
        "quantity": 15
      }
    }
  ]
}
```

---

### Portfolio

#### Get Portfolio Summary

```http
GET /api/v1/portfolio/summary
Authorization: Bearer <token>
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "total_value": 125000.00,
    "total_invested": 100000.00,
    "total_gain_loss": 25000.00,
    "total_gain_loss_percent": 25.00,
    "currency": "USD",
    "last_updated": "2026-01-26T10:00:00Z",
    "breakdown_by_type": [
      { "type": "stock", "value": 75000.00, "percent": 60.0 },
      { "type": "real_estate", "value": 30000.00, "percent": 24.0 },
      { "type": "gold", "value": 20000.00, "percent": 16.0 }
    ],
    "breakdown_by_sector": [
      { "sector": "Technology", "value": 50000.00, "percent": 40.0 },
      { "sector": "Real Estate", "value": 30000.00, "percent": 24.0 }
    ],
    "breakdown_by_geography": [
      { "country": "USA", "value": 80000.00, "percent": 64.0 },
      { "country": "Europe", "value": 25000.00, "percent": 20.0 }
    ]
  }
}
```

#### Get Risk Analysis

```http
GET /api/v1/portfolio/risk
Authorization: Bearer <token>
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "risk_score": 72,
    "risk_level": "moderate_high",
    "concentration_alerts": [
      {
        "type": "sector",
        "name": "Technology",
        "exposure_percent": 65.0,
        "threshold": 40.0,
        "severity": "warning",
        "recommendation": "Consider diversifying into other sectors"
      }
    ],
    "diversification_score": 45,
    "volatility_30d": 12.5,
    "beta": 1.15
  }
}
```

---

### Scenarios (What-If Engine)

#### Run Scenario

```http
POST /api/v1/scenarios/run
Authorization: Bearer <token>
```

**Request Body:**

```json
{
  "query": "What happens to my portfolio if there is a 20% market correction?",
  "parameters": {
    "timeframe": "6_months"
  }
}
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "scenario_id": "scenario-uuid",
    "query": "What happens to my portfolio if there is a 20% market correction?",
    "analysis": {
      "summary": "A 20% market correction would reduce your portfolio value by approximately $18,500...",
      "current_value": 125000.00,
      "projected_value": 106500.00,
      "projected_change": -18500.00,
      "projected_change_percent": -14.8,
      "most_affected_assets": [
        {
          "asset_id": "uuid",
          "name": "AAPL",
          "current_value": 5000.00,
          "projected_value": 4000.00,
          "change_percent": -20.0
        }
      ],
      "hedge_suggestions": [
        "Consider increasing gold allocation to 15%",
        "Treasury bonds may provide stability"
      ]
    },
    "confidence": 0.85,
    "generated_at": "2026-01-26T10:00:00Z"
  }
}
```

#### List Saved Scenarios

```http
GET /api/v1/scenarios
Authorization: Bearer <token>
```

#### Get Predefined Scenarios

```http
GET /api/v1/scenarios/templates
Authorization: Bearer <token>
```

**Response:**

```json
{
  "success": true,
  "data": [
    {
      "id": "recession",
      "name": "Economic Recession",
      "description": "Simulates a typical recession scenario with 30% equity decline"
    },
    {
      "id": "inflation_surge",
      "name": "High Inflation",
      "description": "Simulates 8%+ annual inflation impact"
    },
    {
      "id": "tech_crash",
      "name": "Tech Sector Crash",
      "description": "Simulates 40% decline in technology stocks"
    }
  ]
}
```

---

### Chat (AI Assistant)

#### Send Message

```http
POST /api/v1/chat/message
Authorization: Bearer <token>
```

**Request Body:**

```json
{
  "message": "Should I sell my tech stocks given current market conditions?",
  "conversation_id": "optional-uuid"
}
```

**Response (200):**

```json
{
  "success": true,
  "data": {
    "conversation_id": "conversation-uuid",
    "message_id": "message-uuid",
    "response": "Based on your portfolio composition...",
    "suggested_actions": [
      {
        "type": "scenario",
        "label": "Run tech correction scenario",
        "action_data": { "template": "tech_crash" }
      }
    ],
    "sources": [
      "Your portfolio data",
      "Current market conditions"
    ]
  }
}
```

#### Get Conversation History

```http
GET /api/v1/chat/conversations/{id}
Authorization: Bearer <token>
```

---

### Decision Briefings

#### Get Latest Briefings

```http
GET /api/v1/briefings
Authorization: Bearer <token>
```

**Response (200):**

```json
{
  "success": true,
  "data": [
    {
      "id": "briefing-uuid",
      "type": "market_event",
      "title": "Fed Rate Decision Impact",
      "severity": "medium",
      "created_at": "2026-01-26T10:00:00Z",
      "summary": "The Federal Reserve announced a 0.25% rate cut...",
      "portfolio_impact": {
        "affected_value": 15000.00,
        "affected_percent": 12.0,
        "direction": "positive"
      },
      "options": [
        {
          "action": "hold",
          "description": "Maintain current positions",
          "projected_outcome": "+2.5% over 3 months"
        },
        {
          "action": "rebalance",
          "description": "Increase bond allocation",
          "projected_outcome": "Reduced volatility"
        }
      ],
      "recommendation": "hold",
      "read": false
    }
  ]
}
```

#### Mark Briefing as Read

```http
PATCH /api/v1/briefings/{id}/read
Authorization: Bearer <token>
```

---

### User Settings

#### Get User Profile

```http
GET /api/v1/users/me
Authorization: Bearer <token>
```

#### Update User Profile

```http
PATCH /api/v1/users/me
Authorization: Bearer <token>
```

**Request Body:**

```json
{
  "display_name": "John Doe",
  "preferred_currency": "USD",
  "risk_profile": "moderate",
  "notification_preferences": {
    "briefings": true,
    "price_alerts": true,
    "weekly_summary": false
  }
}
```

---

## 3.5 Rate Limiting

### Limits

| Tier | Requests/Minute | Requests/Hour |
|------|-----------------|---------------|
| Free | 30 | 500 |
| Pro | 100 | 2000 |

### Headers

```http
X-RateLimit-Limit: 30
X-RateLimit-Remaining: 25
X-RateLimit-Reset: 1706270460
```

### Rate Limit Exceeded Response (429)

```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "details": {
      "retry_after": 45
    }
  }
}
```

---

## 3.6 Webhook Events (Future)

Reserved for future implementation:

| Event | Description |
|-------|-------------|
| `asset.price_alert` | Price threshold crossed |
| `briefing.new` | New briefing available |
| `portfolio.risk_alert` | Risk threshold exceeded |

---

## 3.7 API Client SDK (Flutter)

Example Dart client usage:

```dart
final api = WealthScopeApi(
  baseUrl: 'https://api.wealthscope.app/api/v1',
  token: authToken,
);

// Create asset
final asset = await api.assets.create(CreateAssetRequest(
  type: AssetType.stock,
  symbol: 'AAPL',
  name: 'Apple Inc.',
  quantity: 10.5,
  purchasePrice: 150.00,
));

// Run scenario
final scenario = await api.scenarios.run(
  query: 'What if inflation rises to 8%?',
);
```
