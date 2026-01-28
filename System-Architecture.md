# 2. System Architecture

## 2.1 Architecture Overview

WealthScope follows a **Clean Architecture** approach with clear separation between domain logic, application services, and infrastructure concerns. The system is designed for a small team (2 developers) to build and maintain within a 3-week hackathon timeline.

### Architectural Style

- **Backend**: Layered Clean Architecture (Go 1.23)
- **Frontend**: Feature-first architecture (Flutter)
- **Communication**: REST API over HTTPS
- **Data**: PostgreSQL with Supabase

---

## 2.2 C4 Model Diagrams

### Level 1: System Context

```mermaid
flowchart TB
    subgraph users [Users]
        Investor[Retail Investor<br/>Primary User]
    end
    
    subgraph wealthscope [WealthScope System]
        WS[WealthScope<br/>Mobile App + Backend]
    end
    
    subgraph external [External Systems]
        Gemini[Google Gemini API<br/>LLM + Vision]
        MarketData[Market Data APIs<br/>Yahoo Finance / Alpha Vantage]
        RevenueCat[RevenueCat<br/>Subscription Management]
        Supabase[Supabase<br/>Database + Auth + Storage]
    end
    
    Investor -->|Uses mobile app| WS
    WS -->|AI processing| Gemini
    WS -->|Price feeds| MarketData
    WS -->|Payment processing| RevenueCat
    WS -->|Data persistence| Supabase
```

### Level 2: Container Diagram

```mermaid
flowchart TB
    subgraph mobile [Mobile Client]
        FlutterApp[Flutter App<br/>Dart 3.x]
    end
    
    subgraph backend [Backend Services]
        APIGateway[API Gateway<br/>Go + Gin]
        
        subgraph services [Domain Services]
            AssetService[Asset Service]
            PricingService[Pricing Service]
            WhatIfService[What-If Engine]
            BriefingService[Briefing Engine]
            ChatService[Chat Service]
        end
    end
    
    subgraph data [Data Layer]
        PostgreSQL[(PostgreSQL<br/>Supabase)]
        BlobStorage[(Blob Storage<br/>Supabase Storage)]
        Cache[(In-Memory Cache<br/>Go sync.Map)]
    end
    
    subgraph external [External APIs]
        Gemini[Google Gemini 3.0]
        Yahoo[Yahoo Finance]
        RC[RevenueCat]
    end
    
    FlutterApp -->|HTTPS/REST| APIGateway
    FlutterApp -->|SDK| RC
    
    APIGateway --> AssetService
    APIGateway --> PricingService
    APIGateway --> WhatIfService
    APIGateway --> BriefingService
    APIGateway --> ChatService
    
    AssetService --> PostgreSQL
    AssetService --> BlobStorage
    PricingService --> Yahoo
    PricingService --> Cache
    PricingService --> Gemini
    WhatIfService --> Gemini
    BriefingService --> Gemini
    ChatService --> Gemini
```

### Level 3: Component Diagram (Backend)

```mermaid
flowchart TB
    subgraph api [API Layer]
        Router[Gin Router]
        AuthMiddleware[Auth Middleware]
        RateLimiter[Rate Limiter]
        Handlers[HTTP Handlers]
    end
    
    subgraph application [Application Layer]
        AssetUseCase[Asset Use Cases]
        PricingUseCase[Pricing Use Cases]
        ScenarioUseCase[Scenario Use Cases]
        ChatUseCase[Chat Use Cases]
    end
    
    subgraph domain [Domain Layer]
        AssetEntity[Asset Entity]
        PortfolioEntity[Portfolio Entity]
        ScenarioEntity[Scenario Entity]
        UserEntity[User Entity]
        
        AssetRepo[Asset Repository Interface]
        PriceRepo[Price Repository Interface]
        UserRepo[User Repository Interface]
    end
    
    subgraph infrastructure [Infrastructure Layer]
        PostgresRepo[PostgreSQL Repository]
        GeminiClient[Gemini Client]
        YahooClient[Yahoo Finance Client]
        SupabaseAuth[Supabase Auth Client]
        StorageClient[Storage Client]
    end
    
    Router --> AuthMiddleware
    AuthMiddleware --> RateLimiter
    RateLimiter --> Handlers
    
    Handlers --> AssetUseCase
    Handlers --> PricingUseCase
    Handlers --> ScenarioUseCase
    Handlers --> ChatUseCase
    
    AssetUseCase --> AssetEntity
    AssetUseCase --> AssetRepo
    PricingUseCase --> PriceRepo
    
    AssetRepo -.->|implements| PostgresRepo
    PriceRepo -.->|implements| YahooClient
```

---

## 2.3 Technology Decisions

### Backend: Go 1.23

| Decision | Rationale |
|----------|-----------|
| **Language** | Go 1.23 (team requirement) |
| **Web Framework** | Gin - lightweight, fast, well-documented |
| **ORM** | GORM - simplifies PostgreSQL operations |
| **Validation** | go-playground/validator |
| **Config** | Viper for environment management |
| **Logging** | Zap (structured logging) |

### Frontend: Flutter

| Decision | Rationale |
|----------|-----------|
| **Framework** | Flutter 3.x - single codebase for iOS/Android |
| **State Management** | Riverpod 2.x - type-safe, testable |
| **HTTP Client** | Dio with interceptors |
| **Local Storage** | Hive for caching |
| **Charts** | fl_chart for visualizations |
| **Navigation** | go_router |

### Infrastructure

| Component | Choice | Rationale |
|-----------|--------|-----------|
| **Database** | Supabase PostgreSQL | Managed, free tier, auth included |
| **Auth** | Supabase Auth | JWT tokens, social login ready |
| **Storage** | Supabase Storage | Documents for OCR |
| **Backend Hosting** | Railway | Simple deploys, free tier |
| **AI Provider** | Google Gemini | Gemini 3.0 for chat + vision |
| **Payments** | RevenueCat | Required by hackathon |

---

## 2.4 Project Structure

### Backend (Go)

```
backend/
├── cmd/
│   └── api/
│       └── main.go              # Application entry point
├── internal/
│   ├── domain/                  # Domain layer (entities, interfaces)
│   │   ├── asset/
│   │   │   ├── entity.go
│   │   │   └── repository.go
│   │   ├── portfolio/
│   │   ├── scenario/
│   │   └── user/
│   ├── application/             # Use cases / application services
│   │   ├── asset/
│   │   │   ├── create_asset.go
│   │   │   ├── list_assets.go
│   │   │   └── ingest_document.go
│   │   ├── pricing/
│   │   ├── scenario/
│   │   └── chat/
│   ├── infrastructure/          # External implementations
│   │   ├── persistence/
│   │   │   └── postgres/
│   │   ├── external/
│   │   │   ├── gemini/
│   │   │   ├── yahoo/
│   │   │   └── supabase/
│   │   └── cache/
│   └── interfaces/              # API layer
│       ├── http/
│       │   ├── handlers/
│       │   ├── middleware/
│       │   ├── dto/
│       │   └── router.go
│       └── validation/
├── pkg/                         # Shared utilities
│   ├── errors/
│   ├── logger/
│   └── config/
├── migrations/                  # Database migrations
├── go.mod
├── go.sum
└── Makefile
```

### Frontend (Flutter)

```
frontend/
├── lib/
│   ├── main.dart
│   ├── app/
│   │   ├── app.dart
│   │   └── router.dart
│   ├── core/
│   │   ├── constants/
│   │   ├── theme/
│   │   ├── utils/
│   │   └── network/
│   │       ├── api_client.dart
│   │       └── interceptors/
│   ├── features/
│   │   ├── auth/
│   │   │   ├── data/
│   │   │   ├── domain/
│   │   │   └── presentation/
│   │   ├── dashboard/
│   │   ├── assets/
│   │   ├── scenarios/
│   │   ├── chat/
│   │   └── settings/
│   └── shared/
│       ├── widgets/
│       └── providers/
├── test/
├── pubspec.yaml
└── analysis_options.yaml
```

---

## 2.5 Key Design Patterns

### Repository Pattern

All data access is abstracted behind repository interfaces defined in the domain layer:

```go
// domain/asset/repository.go
type AssetRepository interface {
    Create(ctx context.Context, asset *Asset) error
    FindByID(ctx context.Context, id uuid.UUID) (*Asset, error)
    FindByUserID(ctx context.Context, userID uuid.UUID) ([]*Asset, error)
    Update(ctx context.Context, asset *Asset) error
    Delete(ctx context.Context, id uuid.UUID) error
}
```

### Use Case Pattern

Each business operation is encapsulated in a dedicated use case:

```go
// application/asset/create_asset.go
type CreateAssetUseCase struct {
    assetRepo    domain.AssetRepository
    pricingService PricingService
}

func (uc *CreateAssetUseCase) Execute(ctx context.Context, input CreateAssetInput) (*Asset, error) {
    // Validation, business rules, orchestration
}
```

### DTO Pattern

Clear separation between API contracts and domain entities:

```go
// interfaces/http/dto/asset.go
type CreateAssetRequest struct {
    Type        string  `json:"type" binding:"required,oneof=stock etf bond real_estate crypto gold"`
    Symbol      string  `json:"symbol,omitempty"`
    Name        string  `json:"name" binding:"required"`
    Quantity    float64 `json:"quantity" binding:"required,gt=0"`
    PurchasePrice float64 `json:"purchase_price" binding:"required,gt=0"`
}
```

---

## 2.6 Cross-Cutting Concerns

### Authentication Flow

```mermaid
sequenceDiagram
    participant App as Flutter App
    participant API as Go API
    participant Supabase as Supabase Auth
    
    App->>Supabase: Login (email/password or OAuth)
    Supabase-->>App: JWT Token
    App->>API: Request + Bearer Token
    API->>API: Validate JWT signature
    API->>API: Extract user_id from claims
    API-->>App: Response
```

### Error Handling Strategy

All errors follow a consistent structure:

```go
type AppError struct {
    Code    string `json:"code"`
    Message string `json:"message"`
    Details any    `json:"details,omitempty"`
}

// Standard error codes
const (
    ErrValidation     = "VALIDATION_ERROR"
    ErrNotFound       = "NOT_FOUND"
    ErrUnauthorized   = "UNAUTHORIZED"
    ErrForbidden      = "FORBIDDEN"
    ErrInternal       = "INTERNAL_ERROR"
    ErrExternalService = "EXTERNAL_SERVICE_ERROR"
)
```

### Logging Standards

Structured logging with correlation IDs:

```go
logger.Info("Asset created",
    zap.String("request_id", ctx.Value("request_id").(string)),
    zap.String("user_id", userID.String()),
    zap.String("asset_id", asset.ID.String()),
    zap.String("asset_type", asset.Type),
)
```

---

## 2.7 Scalability Considerations

### Current Design (Hackathon)

- Single backend instance on Railway
- Supabase managed PostgreSQL
- In-memory caching (sync.Map)

### Future Scaling Path

| Component | Current | Future |
|-----------|---------|--------|
| Backend | Single instance | Kubernetes pods |
| Cache | In-memory | Redis |
| Database | Supabase | Dedicated PostgreSQL |
| Queue | N/A | RabbitMQ/SQS for async AI |
| CDN | N/A | CloudFront for static assets |

---

## 2.8 Deployment Architecture

```mermaid
flowchart LR
    subgraph client [Client]
        iOS[iOS App]
        Android[Android App]
    end
    
    subgraph railway [Railway]
        GoAPI[Go API<br/>Container]
    end
    
    subgraph supabase [Supabase]
        DB[(PostgreSQL)]
        Auth[Auth Service]
        Storage[Storage]
    end
    
    subgraph external [External]
        Gemini[Google Gemini]
        Yahoo[Yahoo Finance]
        RC[RevenueCat]
    end
    
    iOS --> GoAPI
    Android --> GoAPI
    iOS --> RC
    Android --> RC
    
    GoAPI --> DB
    GoAPI --> Auth
    GoAPI --> Storage
    GoAPI --> Gemini
    GoAPI --> Yahoo
```

### Environment Configuration

| Environment | Backend URL | Database | Purpose |
|-------------|-------------|----------|---------|
| Development | localhost:8080 | Local PostgreSQL | Local development |
| Staging | staging.wealthscope.app | Supabase (staging) | Testing |
| Production | api.wealthscope.app | Supabase (prod) | Demo/Production |
