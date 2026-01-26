# 4. Data Model

## 4.1 Overview

WealthScope uses PostgreSQL (via Supabase) as its primary data store. The schema is designed for:

- **Flexibility**: Support multiple asset types with different attributes
- **Performance**: Optimized for common queries (user portfolio, price lookups)
- **Auditability**: Track all changes with timestamps
- **Security**: Row-level security (RLS) via Supabase

---

## 4.2 Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ assets : owns
    users ||--o{ conversations : has
    users ||--o{ briefings : receives
    users ||--o{ scenarios : runs
    users ||--|| user_settings : has
    
    assets ||--o{ price_history : has
    assets ||--o{ asset_valuations : has
    
    conversations ||--o{ messages : contains
    
    users {
        uuid id PK
        string email
        string display_name
        timestamp created_at
        timestamp updated_at
    }
    
    assets {
        uuid id PK
        uuid user_id FK
        string type
        string symbol
        string name
        decimal quantity
        decimal purchase_price
        date purchase_date
        string currency
        jsonb metadata
        timestamp created_at
        timestamp updated_at
    }
    
    price_history {
        uuid id PK
        uuid asset_id FK
        decimal price
        string source
        timestamp recorded_at
    }
    
    asset_valuations {
        uuid id PK
        uuid asset_id FK
        decimal estimated_value
        decimal confidence
        string method
        jsonb factors
        timestamp created_at
    }
    
    user_settings {
        uuid id PK
        uuid user_id FK
        string preferred_currency
        string risk_profile
        jsonb notification_prefs
        timestamp updated_at
    }
    
    conversations {
        uuid id PK
        uuid user_id FK
        string title
        timestamp created_at
        timestamp updated_at
    }
    
    messages {
        uuid id PK
        uuid conversation_id FK
        string role
        text content
        jsonb metadata
        timestamp created_at
    }
    
    scenarios {
        uuid id PK
        uuid user_id FK
        string query
        jsonb parameters
        jsonb result
        timestamp created_at
    }
    
    briefings {
        uuid id PK
        uuid user_id FK
        string type
        string title
        string severity
        jsonb content
        boolean read
        timestamp created_at
    }
```

---

## 4.3 Table Definitions

### users

Synced from Supabase Auth. Extended with application-specific fields.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    email VARCHAR(255) NOT NULL UNIQUE,
    display_name VARCHAR(100),
    avatar_url TEXT,
    subscription_tier VARCHAR(20) DEFAULT 'free' CHECK (subscription_tier IN ('free', 'pro', 'enterprise')),
    subscription_expires_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index for email lookups
CREATE INDEX idx_users_email ON users(email);

-- Trigger for updated_at
CREATE TRIGGER update_users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### assets

Core table storing all user assets.

```sql
CREATE TABLE assets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Asset identification
    type VARCHAR(50) NOT NULL CHECK (type IN (
        'stock', 'etf', 'bond', 'crypto', 
        'real_estate', 'gold', 'other'
    )),
    symbol VARCHAR(20),           -- For listed assets (AAPL, BTC)
    name VARCHAR(255) NOT NULL,
    
    -- Quantities and values
    quantity DECIMAL(20, 8) NOT NULL CHECK (quantity > 0),
    purchase_price DECIMAL(20, 2) NOT NULL CHECK (purchase_price >= 0),
    purchase_date DATE,
    currency VARCHAR(3) DEFAULT 'USD',
    
    -- Current valuation (cached)
    current_price DECIMAL(20, 2),
    current_value DECIMAL(20, 2),
    last_price_update TIMESTAMP WITH TIME ZONE,
    
    -- Type-specific metadata (JSONB for flexibility)
    metadata JSONB DEFAULT '{}',
    
    -- Audit
    notes TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT valid_symbol CHECK (
        (type IN ('stock', 'etf', 'crypto') AND symbol IS NOT NULL)
        OR type NOT IN ('stock', 'etf', 'crypto')
    )
);

-- Indexes
CREATE INDEX idx_assets_user_id ON assets(user_id);
CREATE INDEX idx_assets_type ON assets(type);
CREATE INDEX idx_assets_symbol ON assets(symbol) WHERE symbol IS NOT NULL;
CREATE INDEX idx_assets_user_type ON assets(user_id, type);

-- Trigger
CREATE TRIGGER update_assets_updated_at
    BEFORE UPDATE ON assets
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### Asset Metadata by Type

The `metadata` JSONB column stores type-specific attributes:

**stock / etf:**
```json
{
  "exchange": "NASDAQ",
  "sector": "Technology",
  "industry": "Consumer Electronics",
  "country": "USA"
}
```

**bond:**
```json
{
  "issuer": "US Treasury",
  "coupon_rate": 4.5,
  "maturity_date": "2030-06-15",
  "bond_type": "government",
  "rating": "AAA"
}
```

**real_estate:**
```json
{
  "property_type": "residential",
  "address": "123 Main St",
  "city": "Miami",
  "country": "USA",
  "area_sqm": 150,
  "year_built": 2015,
  "rental_income": 2000
}
```

**gold:**
```json
{
  "form": "bar",
  "purity": 0.999,
  "weight_oz": 10,
  "storage_location": "Bank vault"
}
```

**crypto:**
```json
{
  "network": "ethereum",
  "wallet_address": "0x...",
  "staking": false
}
```

### price_history

Historical price records for assets.

```sql
CREATE TABLE price_history (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    price DECIMAL(20, 8) NOT NULL,
    source VARCHAR(50) NOT NULL,  -- 'yahoo', 'alpha_vantage', 'shadow_pricing'
    recorded_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Prevent duplicates
    UNIQUE(asset_id, recorded_at, source)
);

-- Index for time-series queries
CREATE INDEX idx_price_history_asset_time 
    ON price_history(asset_id, recorded_at DESC);

-- Partition by month for performance (optional for MVP)
-- CREATE TABLE price_history_2026_01 PARTITION OF price_history
--     FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```

### asset_valuations

Shadow pricing valuations for illiquid assets.

```sql
CREATE TABLE asset_valuations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    asset_id UUID NOT NULL REFERENCES assets(id) ON DELETE CASCADE,
    
    -- Valuation result
    estimated_value DECIMAL(20, 2) NOT NULL,
    confidence DECIMAL(3, 2) NOT NULL CHECK (confidence BETWEEN 0 AND 1),
    
    -- Methodology
    method VARCHAR(50) NOT NULL CHECK (method IN (
        'comparable_sales', 'income_approach', 
        'market_index', 'ai_estimation'
    )),
    
    -- Factors used in valuation
    factors JSONB NOT NULL DEFAULT '{}',
    
    -- Audit
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Index for latest valuation lookup
CREATE INDEX idx_valuations_asset_latest 
    ON asset_valuations(asset_id, created_at DESC);
```

**Example factors JSONB:**
```json
{
  "comparable_properties": [
    {"address": "125 Main St", "price": 450000, "sqm": 145},
    {"address": "130 Main St", "price": 480000, "sqm": 160}
  ],
  "price_per_sqm": 3100,
  "location_adjustment": 1.05,
  "condition_adjustment": 0.98,
  "market_trend": "stable"
}
```

### user_settings

User preferences and configuration.

```sql
CREATE TABLE user_settings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    
    -- Preferences
    preferred_currency VARCHAR(3) DEFAULT 'USD',
    risk_profile VARCHAR(20) DEFAULT 'moderate' CHECK (
        risk_profile IN ('conservative', 'moderate', 'aggressive')
    ),
    investment_horizon VARCHAR(20) DEFAULT 'medium_term' CHECK (
        investment_horizon IN ('short_term', 'medium_term', 'long_term')
    ),
    
    -- Notification preferences
    notification_prefs JSONB DEFAULT '{
        "briefings": true,
        "price_alerts": true,
        "weekly_summary": true,
        "push_enabled": true
    }',
    
    -- UI preferences
    theme VARCHAR(10) DEFAULT 'system' CHECK (theme IN ('light', 'dark', 'system')),
    
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TRIGGER update_user_settings_updated_at
    BEFORE UPDATE ON user_settings
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### conversations

Chat conversation threads.

```sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255),
    message_count INT DEFAULT 0,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_conversations_user ON conversations(user_id, updated_at DESC);
```

### messages

Individual chat messages.

```sql
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
    
    role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'assistant', 'system')),
    content TEXT NOT NULL,
    
    -- Additional context
    metadata JSONB DEFAULT '{}',  -- tokens used, model, etc.
    
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_messages_conversation ON messages(conversation_id, created_at);
```

### scenarios

Saved what-if scenarios.

```sql
CREATE TABLE scenarios (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Query
    query TEXT NOT NULL,
    parameters JSONB DEFAULT '{}',
    
    -- Result (cached)
    result JSONB NOT NULL,
    
    -- Metadata
    is_saved BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE INDEX idx_scenarios_user ON scenarios(user_id, created_at DESC);
CREATE INDEX idx_scenarios_saved ON scenarios(user_id) WHERE is_saved = TRUE;
```

### briefings

Automated decision briefings.

```sql
CREATE TABLE briefings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Classification
    type VARCHAR(50) NOT NULL CHECK (type IN (
        'market_event', 'portfolio_alert', 
        'risk_warning', 'opportunity', 'summary'
    )),
    severity VARCHAR(20) NOT NULL CHECK (severity IN ('low', 'medium', 'high', 'critical')),
    
    -- Content
    title VARCHAR(255) NOT NULL,
    content JSONB NOT NULL,
    
    -- State
    read BOOLEAN DEFAULT FALSE,
    dismissed BOOLEAN DEFAULT FALSE,
    
    -- Timing
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    expires_at TIMESTAMP WITH TIME ZONE
);

CREATE INDEX idx_briefings_user_unread ON briefings(user_id, created_at DESC) 
    WHERE read = FALSE AND dismissed = FALSE;
```

### document_extractions

Temporary storage for OCR extraction results.

```sql
CREATE TABLE document_extractions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Source
    storage_path TEXT NOT NULL,
    original_filename VARCHAR(255),
    
    -- Extraction result
    status VARCHAR(20) DEFAULT 'pending' CHECK (
        status IN ('pending', 'processing', 'completed', 'failed')
    ),
    extracted_data JSONB,
    raw_text TEXT,
    
    -- Processing
    error_message TEXT,
    processed_at TIMESTAMP WITH TIME ZONE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    
    -- Cleanup
    expires_at TIMESTAMP WITH TIME ZONE DEFAULT NOW() + INTERVAL '7 days'
);

CREATE INDEX idx_extractions_user ON document_extractions(user_id, created_at DESC);
```

---

## 4.4 Row-Level Security (RLS)

Supabase RLS policies ensure users only access their own data.

```sql
-- Enable RLS on all tables
ALTER TABLE assets ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_settings ENABLE ROW LEVEL SECURITY;
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
ALTER TABLE scenarios ENABLE ROW LEVEL SECURITY;
ALTER TABLE briefings ENABLE ROW LEVEL SECURITY;

-- Assets policy
CREATE POLICY "Users can only access own assets"
    ON assets FOR ALL
    USING (auth.uid() = user_id);

-- Settings policy
CREATE POLICY "Users can only access own settings"
    ON user_settings FOR ALL
    USING (auth.uid() = user_id);

-- Similar policies for other tables...
```

---

## 4.5 Database Functions

### update_updated_at_column

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### calculate_portfolio_value

```sql
CREATE OR REPLACE FUNCTION calculate_portfolio_value(p_user_id UUID)
RETURNS TABLE (
    total_value DECIMAL,
    total_invested DECIMAL,
    gain_loss DECIMAL,
    gain_loss_percent DECIMAL
) AS $$
BEGIN
    RETURN QUERY
    SELECT 
        COALESCE(SUM(current_value), 0) as total_value,
        COALESCE(SUM(quantity * purchase_price), 0) as total_invested,
        COALESCE(SUM(current_value) - SUM(quantity * purchase_price), 0) as gain_loss,
        CASE 
            WHEN SUM(quantity * purchase_price) > 0 
            THEN ((SUM(current_value) - SUM(quantity * purchase_price)) / SUM(quantity * purchase_price) * 100)
            ELSE 0
        END as gain_loss_percent
    FROM assets
    WHERE user_id = p_user_id AND is_active = TRUE;
END;
$$ LANGUAGE plpgsql;
```

---

## 4.6 Migration Strategy

### Initial Migration

File: `migrations/001_initial_schema.sql`

Run order:
1. Create functions
2. Create tables (respecting FK dependencies)
3. Create indexes
4. Enable RLS
5. Create policies
6. Insert seed data (if any)

### Migration Commands

```bash
# Using golang-migrate
migrate -path ./migrations -database "$DATABASE_URL" up

# Rollback
migrate -path ./migrations -database "$DATABASE_URL" down 1
```

---

## 4.7 Performance Considerations

### Indexes Summary

| Table | Index | Purpose |
|-------|-------|---------|
| assets | user_id | User's portfolio lookup |
| assets | symbol | Price update batch |
| assets | (user_id, type) | Filter by type |
| price_history | (asset_id, recorded_at DESC) | Latest price |
| conversations | (user_id, updated_at DESC) | Recent chats |
| briefings | (user_id, created_at DESC) WHERE unread | Unread count |

### Caching Strategy

| Data | Cache TTL | Invalidation |
|------|-----------|--------------|
| Asset prices | 1 minute | On price update |
| Portfolio summary | 5 minutes | On asset change |
| User settings | 1 hour | On update |
