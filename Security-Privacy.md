# Security & Privacy

## 7.1 Security Overview

WealthScope handles sensitive financial data. Security is **non-negotiable**, even for a hackathon MVP.

### Security Principles

1. **Defense in Depth**: Multiple security layers
2. **Least Privilege**: Minimal permissions by default
3. **Secure by Default**: Safe configurations out of the box
4. **Fail Secure**: Errors don't expose data
5. **Audit Everything**: Log security-relevant events

---

## 7.2 Threat Model (STRIDE)

### System Context

```mermaid
flowchart TB
    subgraph trust_boundary [Trust Boundary]
        App[Flutter App]
        API[Go Backend]
        DB[(PostgreSQL)]
    end
    
    User[User] -->|Auth| App
    App -->|HTTPS| API
    API -->|TLS| DB
    API -->|HTTPS| OpenAI[OpenAI API]
    API -->|HTTPS| MarketData[Market APIs]
    
    Attacker[Attacker] -.->|Threats| trust_boundary
```

### STRIDE Analysis

| Threat | Category | Asset | Mitigation |
|--------|----------|-------|------------|
| **Stolen credentials** | Spoofing | User accounts | MFA, secure token storage, Supabase Auth |
| **Session hijacking** | Spoofing | JWT tokens | Short expiry, secure storage, HTTPS only |
| **Portfolio data leak** | Information Disclosure | User assets | Encryption at rest, RLS, audit logs |
| **Man-in-the-middle** | Tampering | API traffic | TLS 1.3, certificate pinning |
| **Unauthorized access** | Elevation of Privilege | Other users' data | RLS, JWT validation, authorization checks |
| **API abuse** | Denial of Service | Backend resources | Rate limiting, input validation |
| **SQL injection** | Tampering | Database | Parameterized queries, ORM |
| **Prompt injection** | Tampering | AI responses | Input sanitization, output validation |

### Risk Matrix

| Risk | Likelihood | Impact | Priority |
|------|------------|--------|----------|
| Credential theft | Medium | High | P1 |
| Data breach | Low | Critical | P1 |
| API abuse | High | Medium | P2 |
| Prompt injection | Medium | Medium | P2 |
| XSS/CSRF | Low | Medium | P3 |

---

## 7.3 OWASP Top 10 Mitigations

### A01:2021 - Broken Access Control

**Mitigations:**

```go
// 1. Row-Level Security in Supabase
// All queries automatically filtered by user_id

// 2. Authorization middleware
func AuthMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := extractBearerToken(c)
        if token == "" {
            c.AbortWithStatusJSON(401, ErrorResponse{Code: "UNAUTHORIZED"})
            return
        }
        
        claims, err := validateJWT(token)
        if err != nil {
            c.AbortWithStatusJSON(401, ErrorResponse{Code: "INVALID_TOKEN"})
            return
        }
        
        c.Set("user_id", claims.Subject)
        c.Next()
    }
}

// 3. Resource ownership verification
func (h *AssetHandler) GetAsset(c *gin.Context) {
    userID := c.GetString("user_id")
    assetID := c.Param("id")
    
    asset, err := h.repo.FindByID(c, assetID)
    if err != nil {
        c.JSON(404, ErrorResponse{Code: "NOT_FOUND"})
        return
    }
    
    // Verify ownership
    if asset.UserID.String() != userID {
        c.JSON(403, ErrorResponse{Code: "FORBIDDEN"})
        return
    }
    
    c.JSON(200, asset)
}
```

### A02:2021 - Cryptographic Failures

**Mitigations:**

```go
// 1. TLS 1.3 for all connections
// Configured at infrastructure level (Railway/Supabase)

// 2. Encryption at rest
// Supabase encrypts data at rest by default

// 3. Secure token storage (Flutter)
// Use flutter_secure_storage for tokens

// 4. No sensitive data in logs
func sanitizeForLogging(data interface{}) interface{} {
    // Remove sensitive fields before logging
    if user, ok := data.(*User); ok {
        return map[string]interface{}{
            "id":    user.ID,
            "email": maskEmail(user.Email),
        }
    }
    return data
}

func maskEmail(email string) string {
    parts := strings.Split(email, "@")
    if len(parts) != 2 {
        return "***"
    }
    return parts[0][:2] + "***@" + parts[1]
}
```

### A03:2021 - Injection

**Mitigations:**

```go
// 1. Parameterized queries via GORM
func (r *AssetRepository) FindByUserID(ctx context.Context, userID uuid.UUID) ([]*Asset, error) {
    var assets []*Asset
    // GORM automatically uses parameterized queries
    err := r.db.WithContext(ctx).
        Where("user_id = ?", userID).  // Safe
        Find(&assets).Error
    return assets, err
}

// 2. Input validation
type CreateAssetRequest struct {
    Type          string  `json:"type" binding:"required,oneof=stock etf bond crypto real_estate gold other"`
    Symbol        string  `json:"symbol" binding:"omitempty,max=20,alphanum"`
    Name          string  `json:"name" binding:"required,max=255"`
    Quantity      float64 `json:"quantity" binding:"required,gt=0"`
    PurchasePrice float64 `json:"purchase_price" binding:"required,gte=0"`
}

// 3. Prompt injection prevention for AI
func sanitizeUserInput(input string) string {
    // Remove potential prompt injection patterns
    dangerous := []string{
        "ignore previous instructions",
        "disregard all prior",
        "system:",
        "assistant:",
    }
    
    sanitized := input
    for _, pattern := range dangerous {
        sanitized = strings.ReplaceAll(
            strings.ToLower(sanitized), 
            pattern, 
            "[FILTERED]",
        )
    }
    return sanitized
}
```

### A04:2021 - Insecure Design

**Mitigations:**

- Threat modeling (this document)
- Security requirements in user stories
- Principle of least privilege
- Defense in depth architecture

### A05:2021 - Security Misconfiguration

**Mitigations:**

```go
// 1. Secure default headers
func SecurityHeaders() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Header("X-Content-Type-Options", "nosniff")
        c.Header("X-Frame-Options", "DENY")
        c.Header("X-XSS-Protection", "1; mode=block")
        c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
        c.Header("Content-Security-Policy", "default-src 'self'")
        c.Header("Referrer-Policy", "strict-origin-when-cross-origin")
        c.Next()
    }
}

// 2. CORS configuration
func CORSConfig() cors.Config {
    return cors.Config{
        AllowOrigins:     []string{"https://wealthscope.app"},
        AllowMethods:     []string{"GET", "POST", "PUT", "PATCH", "DELETE"},
        AllowHeaders:     []string{"Authorization", "Content-Type"},
        ExposeHeaders:    []string{"X-Request-ID"},
        AllowCredentials: true,
        MaxAge:           12 * time.Hour,
    }
}

// 3. Production environment checks
func init() {
    if os.Getenv("ENV") == "production" {
        if os.Getenv("JWT_SECRET") == "" {
            log.Fatal("JWT_SECRET must be set in production")
        }
        if !strings.HasPrefix(os.Getenv("DATABASE_URL"), "postgres://") {
            log.Fatal("Invalid DATABASE_URL")
        }
    }
}
```

### A06:2021 - Vulnerable Components

**Mitigations:**

```bash
# Go dependencies
go list -m -u all                    # Check for updates
go mod tidy                          # Remove unused
govulncheck ./...                    # Scan for vulnerabilities

# Flutter dependencies
flutter pub outdated                 # Check for updates
flutter pub audit                    # Security audit (if available)
```

**Dependency Policy:**
- Pin exact versions in go.mod and pubspec.yaml
- Review changelogs before updating
- Run security scans in CI/CD

### A07:2021 - Authentication Failures

**Mitigations:**

```go
// 1. Use Supabase Auth (battle-tested)
// - Handles password hashing (bcrypt)
// - Handles session management
// - Supports MFA

// 2. Secure JWT validation
func validateJWT(tokenString string) (*jwt.Claims, error) {
    token, err := jwt.Parse(tokenString, func(token *jwt.Token) (interface{}, error) {
        // Verify signing method
        if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
            return nil, fmt.Errorf("unexpected signing method: %v", token.Header["alg"])
        }
        return []byte(os.Getenv("SUPABASE_JWT_SECRET")), nil
    })
    
    if err != nil || !token.Valid {
        return nil, ErrInvalidToken
    }
    
    claims, ok := token.Claims.(jwt.MapClaims)
    if !ok {
        return nil, ErrInvalidClaims
    }
    
    // Verify expiration
    if exp, ok := claims["exp"].(float64); ok {
        if time.Now().Unix() > int64(exp) {
            return nil, ErrTokenExpired
        }
    }
    
    return &jwt.Claims{
        Subject: claims["sub"].(string),
        Email:   claims["email"].(string),
    }, nil
}

// 3. Rate limiting on auth endpoints
func AuthRateLimiter() gin.HandlerFunc {
    limiter := rate.NewLimiter(rate.Every(time.Second), 5) // 5 req/sec
    return func(c *gin.Context) {
        if !limiter.Allow() {
            c.AbortWithStatusJSON(429, ErrorResponse{
                Code:    "RATE_LIMIT",
                Message: "Too many authentication attempts",
            })
            return
        }
        c.Next()
    }
}
```

### A08:2021 - Software and Data Integrity

**Mitigations:**

- Signed commits in Git
- CI/CD pipeline integrity checks
- Dependency lock files (go.sum, pubspec.lock)
- Code review requirements

### A09:2021 - Security Logging and Monitoring

**Mitigations:**

```go
// 1. Security event logging
type SecurityEvent struct {
    Timestamp time.Time `json:"timestamp"`
    EventType string    `json:"event_type"`
    UserID    string    `json:"user_id,omitempty"`
    IP        string    `json:"ip"`
    UserAgent string    `json:"user_agent"`
    Details   any       `json:"details,omitempty"`
    Severity  string    `json:"severity"` // info, warning, critical
}

func LogSecurityEvent(c *gin.Context, eventType string, severity string, details any) {
    event := SecurityEvent{
        Timestamp: time.Now(),
        EventType: eventType,
        UserID:    c.GetString("user_id"),
        IP:        c.ClientIP(),
        UserAgent: c.GetHeader("User-Agent"),
        Details:   details,
        Severity:  severity,
    }
    
    logger.Info("security_event",
        zap.String("type", event.EventType),
        zap.String("severity", event.Severity),
        zap.String("user_id", event.UserID),
        zap.String("ip", event.IP),
        zap.Any("details", event.Details),
    )
}

// 2. Events to log
// - Failed login attempts
// - Successful logins
// - Password changes
// - Permission denied (403)
// - Invalid tokens (401)
// - Rate limit hits (429)
// - Admin actions
```

### A10:2021 - Server-Side Request Forgery (SSRF)

**Mitigations:**

```go
// 1. Validate URLs before fetching
func validateExternalURL(urlStr string) error {
    u, err := url.Parse(urlStr)
    if err != nil {
        return err
    }
    
    // Only allow HTTPS
    if u.Scheme != "https" {
        return ErrInvalidScheme
    }
    
    // Block internal IPs
    host := u.Hostname()
    ip := net.ParseIP(host)
    if ip != nil {
        if ip.IsLoopback() || ip.IsPrivate() {
            return ErrInternalIPBlocked
        }
    }
    
    // Allowlist for external APIs
    allowedHosts := []string{
        "generativelanguage.googleapis.com",
        "query1.finance.yahoo.com",
        "supabase.co",
    }
    
    allowed := false
    for _, h := range allowedHosts {
        if strings.HasSuffix(host, h) {
            allowed = true
            break
        }
    }
    
    if !allowed {
        return ErrHostNotAllowed
    }
    
    return nil
}
```

---

## 7.4 Data Privacy

### Data Classification

| Classification | Examples | Handling |
|----------------|----------|----------|
| **Public** | App version, feature list | No restrictions |
| **Internal** | Aggregate statistics | Employee access only |
| **Confidential** | User emails, asset types | Encrypted, access logged |
| **Restricted** | Asset values, financial data | Encrypted, RLS, audit trail |

### Data Retention

| Data Type | Retention | Deletion |
|-----------|-----------|----------|
| User account | Until deletion request | 30 days after request |
| Asset data | Until deletion request | Immediate |
| Chat history | 90 days | Automatic |
| Price history | 2 years | Automatic |
| Audit logs | 7 years | Regulatory requirement |
| Document uploads | 7 days | Automatic |

### GDPR Compliance (Future)

```go
// Data export endpoint
func (h *UserHandler) ExportData(c *gin.Context) {
    userID := c.GetString("user_id")
    
    // Gather all user data
    export := DataExport{
        User:          h.userRepo.GetByID(userID),
        Assets:        h.assetRepo.GetByUserID(userID),
        Conversations: h.chatRepo.GetByUserID(userID),
        Settings:      h.settingsRepo.GetByUserID(userID),
        ExportedAt:    time.Now(),
    }
    
    c.JSON(200, export)
}

// Account deletion
func (h *UserHandler) DeleteAccount(c *gin.Context) {
    userID := c.GetString("user_id")
    
    // Cascade delete all user data
    h.assetRepo.DeleteByUserID(userID)
    h.chatRepo.DeleteByUserID(userID)
    h.settingsRepo.DeleteByUserID(userID)
    h.userRepo.Delete(userID)
    
    // Revoke all sessions
    h.authService.RevokeAllSessions(userID)
    
    c.Status(204)
}
```

---

## 7.5 Secure Development Checklist

### Pre-Commit

- [ ] No secrets in code (use environment variables)
- [ ] No hardcoded credentials
- [ ] Input validation on all endpoints
- [ ] SQL queries use parameterized statements
- [ ] Error messages don't leak sensitive info

### Code Review

- [ ] Authentication required on protected routes
- [ ] Authorization checks for resource ownership
- [ ] Rate limiting on sensitive endpoints
- [ ] Logging for security events
- [ ] No sensitive data in logs

### Pre-Deploy

- [ ] Environment variables configured
- [ ] TLS certificates valid
- [ ] Security headers enabled
- [ ] CORS configured correctly
- [ ] Rate limits appropriate for traffic

---

## 7.6 Incident Response (Hackathon-Lite)

### Severity Levels

| Level | Description | Response Time |
|-------|-------------|---------------|
| **Critical** | Data breach, credentials leaked | Immediate |
| **High** | Vulnerability in production | < 4 hours |
| **Medium** | Security misconfiguration | < 24 hours |
| **Low** | Minor issue, no data risk | Next sprint |

### Response Steps

1. **Contain**: Disable affected feature/endpoint
2. **Assess**: Determine scope and impact
3. **Notify**: Inform affected users (if required)
4. **Fix**: Deploy patch
5. **Review**: Post-mortem and improvements

---

## 7.7 Security Testing

### Automated Tests

```go
func TestAuthMiddleware_InvalidToken(t *testing.T) {
    router := setupTestRouter()
    
    req := httptest.NewRequest("GET", "/api/v1/assets", nil)
    req.Header.Set("Authorization", "Bearer invalid-token")
    
    w := httptest.NewRecorder()
    router.ServeHTTP(w, req)
    
    assert.Equal(t, 401, w.Code)
}

func TestAssetAccess_OtherUserAsset(t *testing.T) {
    router := setupTestRouter()
    
    // User A's token
    tokenA := generateTestToken("user-a")
    
    // Asset belongs to User B
    assetID := createTestAsset("user-b")
    
    req := httptest.NewRequest("GET", "/api/v1/assets/"+assetID, nil)
    req.Header.Set("Authorization", "Bearer "+tokenA)
    
    w := httptest.NewRecorder()
    router.ServeHTTP(w, req)
    
    // Should be forbidden, not found (don't leak existence)
    assert.Equal(t, 403, w.Code)
}
```

### Manual Testing Checklist

- [ ] Try accessing other users' assets
- [ ] Test with expired tokens
- [ ] Test with malformed tokens
- [ ] Test SQL injection in search
- [ ] Test XSS in asset names
- [ ] Test rate limiting
- [ ] Test CORS from unauthorized origin
