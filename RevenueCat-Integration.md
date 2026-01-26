# 9. RevenueCat Integration

## 9.1 Overview

RevenueCat is the required payment infrastructure for the hackathon. It handles:

- Subscription management (iOS/Android)
- Receipt validation
- Entitlement checking
- Analytics & metrics
- Webhook events

---

## 9.2 Setup Requirements

### RevenueCat Dashboard

1. Create new project "WealthScope"
2. Configure platforms:
   - iOS: App Store Connect credentials
   - Android: Google Play Console credentials
3. Create Products:
   - `pro_monthly` - $9.99/month
   - `pro_annual` - $79.99/year
4. Create Entitlements:
   - `pro` - Grants access to Pro features
5. Create Offerings:
   - `default` - Contains both products

### Environment Variables

```bash
# Backend
REVENUECAT_API_KEY=sk_xxxxxxxxxxxxxxxx  # Secret key for API
REVENUECAT_WEBHOOK_SECRET=whsec_xxxxx   # Webhook signature

# Mobile (public keys)
REVENUECAT_IOS_KEY=appl_xxxxxxxx
REVENUECAT_ANDROID_KEY=goog_xxxxxxxx
```

---

## 9.3 Flutter Integration

### Installation

```yaml
# pubspec.yaml
dependencies:
  purchases_flutter: ^6.0.0
```

### Initialization

```dart
// lib/core/services/revenuecat_service.dart
import 'package:purchases_flutter/purchases_flutter.dart';

class RevenueCatService {
  static const String _iosKey = String.fromEnvironment('REVENUECAT_IOS_KEY');
  static const String _androidKey = String.fromEnvironment('REVENUECAT_ANDROID_KEY');
  
  Future<void> initialize() async {
    await Purchases.setLogLevel(LogLevel.debug); // Remove in production
    
    PurchasesConfiguration configuration;
    if (Platform.isIOS) {
      configuration = PurchasesConfiguration(_iosKey);
    } else {
      configuration = PurchasesConfiguration(_androidKey);
    }
    
    await Purchases.configure(configuration);
  }
  
  Future<void> login(String userId) async {
    await Purchases.logIn(userId);
  }
  
  Future<void> logout() async {
    await Purchases.logOut();
  }
}
```

### Check Subscription Status

```dart
class RevenueCatService {
  // ...
  
  Future<bool> isProSubscriber() async {
    try {
      final customerInfo = await Purchases.getCustomerInfo();
      return customerInfo.entitlements.active.containsKey('pro');
    } catch (e) {
      // Fail closed - assume not subscribed on error
      return false;
    }
  }
  
  Future<DateTime?> getSubscriptionExpirationDate() async {
    final customerInfo = await Purchases.getCustomerInfo();
    final proEntitlement = customerInfo.entitlements.active['pro'];
    if (proEntitlement != null) {
      return proEntitlement.expirationDate;
    }
    return null;
  }
  
  Stream<CustomerInfo> get customerInfoStream {
    return Purchases.customerInfoStream;
  }
}
```

### Display Paywall

```dart
class RevenueCatService {
  // ...
  
  Future<Offerings?> getOfferings() async {
    try {
      return await Purchases.getOfferings();
    } catch (e) {
      return null;
    }
  }
  
  Future<bool> purchasePackage(Package package) async {
    try {
      final customerInfo = await Purchases.purchasePackage(package);
      return customerInfo.entitlements.active.containsKey('pro');
    } on PurchasesErrorCode catch (e) {
      if (e == PurchasesErrorCode.purchaseCancelledError) {
        // User cancelled - not an error
        return false;
      }
      rethrow;
    }
  }
  
  Future<bool> restorePurchases() async {
    try {
      final customerInfo = await Purchases.restorePurchases();
      return customerInfo.entitlements.active.containsKey('pro');
    } catch (e) {
      return false;
    }
  }
}
```

### Paywall Widget

```dart
// lib/features/subscription/presentation/paywall_screen.dart
class PaywallScreen extends ConsumerStatefulWidget {
  final String trigger; // What feature triggered the paywall
  
  const PaywallScreen({required this.trigger, super.key});
  
  @override
  ConsumerState<PaywallScreen> createState() => _PaywallScreenState();
}

class _PaywallScreenState extends ConsumerState<PaywallScreen> {
  Offerings? _offerings;
  bool _isLoading = true;
  Package? _selectedPackage;
  
  @override
  void initState() {
    super.initState();
    _loadOfferings();
  }
  
  Future<void> _loadOfferings() async {
    final offerings = await ref.read(revenueCatProvider).getOfferings();
    setState(() {
      _offerings = offerings;
      _isLoading = false;
      // Default to annual (better value)
      _selectedPackage = offerings?.current?.annual;
    });
  }
  
  @override
  Widget build(BuildContext context) {
    if (_isLoading) {
      return const Center(child: CircularProgressIndicator());
    }
    
    final offering = _offerings?.current;
    if (offering == null) {
      return const Center(child: Text('Unable to load subscription options'));
    }
    
    return Scaffold(
      appBar: AppBar(
        title: const Text('Upgrade to Pro'),
        leading: IconButton(
          icon: const Icon(Icons.close),
          onPressed: () => Navigator.pop(context),
        ),
      ),
      body: Column(
        children: [
          // Feature list
          Expanded(
            child: ListView(
              padding: const EdgeInsets.all(16),
              children: [
                _buildFeatureItem(
                  icon: Icons.home,
                  title: 'Shadow Pricing',
                  description: 'Real-time valuation of real estate, gold, and more',
                ),
                _buildFeatureItem(
                  icon: Icons.chat,
                  title: 'Unlimited AI Chat',
                  description: 'Ask any financial question, anytime',
                ),
                _buildFeatureItem(
                  icon: Icons.trending_up,
                  title: 'Custom Scenarios',
                  description: 'Simulate any market condition',
                ),
                _buildFeatureItem(
                  icon: Icons.article,
                  title: 'Decision Briefings',
                  description: 'Personalized executive summaries',
                ),
              ],
            ),
          ),
          
          // Pricing options
          Container(
            padding: const EdgeInsets.all(16),
            child: Column(
              children: [
                // Annual option
                _buildPricingOption(
                  package: offering.annual!,
                  label: 'Annual',
                  savings: 'Save 33%',
                  isSelected: _selectedPackage == offering.annual,
                ),
                const SizedBox(height: 8),
                
                // Monthly option
                _buildPricingOption(
                  package: offering.monthly!,
                  label: 'Monthly',
                  isSelected: _selectedPackage == offering.monthly,
                ),
                
                const SizedBox(height: 16),
                
                // Purchase button
                SizedBox(
                  width: double.infinity,
                  child: ElevatedButton(
                    onPressed: _purchase,
                    style: ElevatedButton.styleFrom(
                      padding: const EdgeInsets.symmetric(vertical: 16),
                    ),
                    child: Text(
                      'Start 7-Day Free Trial',
                      style: Theme.of(context).textTheme.titleMedium,
                    ),
                  ),
                ),
                
                const SizedBox(height: 8),
                
                // Restore purchases
                TextButton(
                  onPressed: _restorePurchases,
                  child: const Text('Restore Purchases'),
                ),
                
                // Terms
                Text(
                  'Cancel anytime. Terms apply.',
                  style: Theme.of(context).textTheme.bodySmall,
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
  
  Widget _buildFeatureItem({
    required IconData icon,
    required String title,
    required String description,
  }) {
    return ListTile(
      leading: Icon(icon, color: Theme.of(context).primaryColor),
      title: Text(title),
      subtitle: Text(description),
    );
  }
  
  Widget _buildPricingOption({
    required Package package,
    required String label,
    String? savings,
    required bool isSelected,
  }) {
    return GestureDetector(
      onTap: () => setState(() => _selectedPackage = package),
      child: Container(
        padding: const EdgeInsets.all(16),
        decoration: BoxDecoration(
          border: Border.all(
            color: isSelected 
              ? Theme.of(context).primaryColor 
              : Colors.grey.shade300,
            width: isSelected ? 2 : 1,
          ),
          borderRadius: BorderRadius.circular(8),
        ),
        child: Row(
          children: [
            Radio<Package>(
              value: package,
              groupValue: _selectedPackage,
              onChanged: (v) => setState(() => _selectedPackage = v),
            ),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(label, style: const TextStyle(fontWeight: FontWeight.bold)),
                  Text(package.storeProduct.priceString),
                ],
              ),
            ),
            if (savings != null)
              Container(
                padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
                decoration: BoxDecoration(
                  color: Colors.green,
                  borderRadius: BorderRadius.circular(4),
                ),
                child: Text(
                  savings,
                  style: const TextStyle(color: Colors.white, fontSize: 12),
                ),
              ),
          ],
        ),
      ),
    );
  }
  
  Future<void> _purchase() async {
    if (_selectedPackage == null) return;
    
    final success = await ref
        .read(revenueCatProvider)
        .purchasePackage(_selectedPackage!);
    
    if (success && mounted) {
      Navigator.pop(context, true); // Return success
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Welcome to Pro!')),
      );
    }
  }
  
  Future<void> _restorePurchases() async {
    final restored = await ref.read(revenueCatProvider).restorePurchases();
    
    if (mounted) {
      if (restored) {
        Navigator.pop(context, true);
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Purchases restored!')),
        );
      } else {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('No purchases to restore')),
        );
      }
    }
  }
}
```

---

## 9.4 Backend Integration

### Webhook Handler

```go
// internal/interfaces/http/handlers/webhook_handler.go
package handlers

import (
    "crypto/hmac"
    "crypto/sha256"
    "encoding/hex"
    "encoding/json"
    "io"
    "net/http"
    
    "github.com/gin-gonic/gin"
)

type RevenueCatWebhook struct {
    Event struct {
        Type                   string `json:"type"`
        AppUserID              string `json:"app_user_id"`
        ProductID              string `json:"product_id"`
        ExpirationAtMs         int64  `json:"expiration_at_ms"`
        PurchasedAtMs          int64  `json:"purchased_at_ms"`
        Store                  string `json:"store"`
        Environment            string `json:"environment"`
    } `json:"event"`
}

func (h *WebhookHandler) HandleRevenueCat(c *gin.Context) {
    // Verify signature
    signature := c.GetHeader("X-RevenueCat-Signature")
    body, _ := io.ReadAll(c.Request.Body)
    
    if !h.verifySignature(body, signature) {
        c.JSON(http.StatusUnauthorized, gin.H{"error": "invalid signature"})
        return
    }
    
    var webhook RevenueCatWebhook
    if err := json.Unmarshal(body, &webhook); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid payload"})
        return
    }
    
    // Process event
    switch webhook.Event.Type {
    case "INITIAL_PURCHASE":
        h.handleNewSubscription(c.Request.Context(), webhook)
    case "RENEWAL":
        h.handleRenewal(c.Request.Context(), webhook)
    case "CANCELLATION":
        h.handleCancellation(c.Request.Context(), webhook)
    case "EXPIRATION":
        h.handleExpiration(c.Request.Context(), webhook)
    case "BILLING_ISSUE":
        h.handleBillingIssue(c.Request.Context(), webhook)
    }
    
    c.JSON(http.StatusOK, gin.H{"status": "processed"})
}

func (h *WebhookHandler) verifySignature(body []byte, signature string) bool {
    secret := os.Getenv("REVENUECAT_WEBHOOK_SECRET")
    mac := hmac.New(sha256.New, []byte(secret))
    mac.Write(body)
    expectedSig := hex.EncodeToString(mac.Sum(nil))
    return hmac.Equal([]byte(signature), []byte(expectedSig))
}

func (h *WebhookHandler) handleNewSubscription(ctx context.Context, webhook RevenueCatWebhook) {
    userID := webhook.Event.AppUserID
    
    // Update user's subscription status
    h.userRepo.UpdateSubscription(ctx, userID, &SubscriptionUpdate{
        Tier:      "pro",
        ExpiresAt: time.UnixMilli(webhook.Event.ExpirationAtMs),
        ProductID: webhook.Event.ProductID,
        Store:     webhook.Event.Store,
    })
    
    // Log event
    h.logger.Info("New subscription",
        zap.String("user_id", userID),
        zap.String("product_id", webhook.Event.ProductID),
    )
}
```

### Subscription Status Sync

```go
// Periodically sync subscription status with RevenueCat
func (s *SubscriptionService) SyncSubscription(ctx context.Context, userID string) error {
    // Call RevenueCat REST API
    req, _ := http.NewRequest("GET", 
        fmt.Sprintf("https://api.revenuecat.com/v1/subscribers/%s", userID),
        nil,
    )
    req.Header.Set("Authorization", "Bearer "+os.Getenv("REVENUECAT_API_KEY"))
    
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    
    var subscriber RevenueCatSubscriber
    json.NewDecoder(resp.Body).Decode(&subscriber)
    
    // Check if pro entitlement is active
    proEntitlement, hasProf := subscriber.Entitlements["pro"]
    if hasPro && proEntitlement.ExpiresDate.After(time.Now()) {
        s.userRepo.UpdateSubscription(ctx, userID, &SubscriptionUpdate{
            Tier:      "pro",
            ExpiresAt: proEntitlement.ExpiresDate,
        })
    } else {
        s.userRepo.UpdateSubscription(ctx, userID, &SubscriptionUpdate{
            Tier: "free",
        })
    }
    
    return nil
}
```

---

## 9.5 Testing

### Sandbox Testing

1. **iOS**: Use Sandbox Apple ID in TestFlight
2. **Android**: Add test users in Google Play Console
3. **RevenueCat**: Use `SANDBOX` environment in dashboard

### Test Scenarios

```dart
// Test helper for mocking RevenueCat
class MockRevenueCatService implements RevenueCatService {
  bool _isPro = false;
  
  void setProStatus(bool isPro) => _isPro = isPro;
  
  @override
  Future<bool> isProSubscriber() async => _isPro;
  
  @override
  Future<bool> purchasePackage(Package package) async {
    _isPro = true;
    return true;
  }
}

// Widget test
testWidgets('shows paywall when accessing pro feature', (tester) async {
  final mockRC = MockRevenueCatService();
  mockRC.setProStatus(false);
  
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        revenueCatProvider.overrideWithValue(mockRC),
      ],
      child: const MyApp(),
    ),
  );
  
  // Try to access shadow pricing
  await tester.tap(find.text('Shadow Pricing'));
  await tester.pumpAndSettle();
  
  // Verify paywall is shown
  expect(find.text('Upgrade to Pro'), findsOneWidget);
});
```

### RevenueCat Dashboard Checks

- [ ] Products created (pro_monthly, pro_annual)
- [ ] Entitlement "pro" linked to products
- [ ] Offering "default" contains both packages
- [ ] Webhook URL configured
- [ ] Sandbox mode enabled for testing
- [ ] Test purchases work on device

---

## 9.6 Analytics Events

### Track Conversion Funnel

```dart
// Log RevenueCat events
Purchases.addCustomerInfoUpdateListener((info) {
  if (info.entitlements.active.containsKey('pro')) {
    Analytics.track('subscription_started', {
      'source': 'in_app',
    });
  }
});

// Log paywall views
void showPaywall(String trigger) {
  Analytics.track('paywall_viewed', {
    'trigger': trigger,
  });
  Navigator.push(...);
}
```

### RevenueCat Charts

Monitor in RevenueCat dashboard:
- Monthly Recurring Revenue (MRR)
- Active Subscriptions
- Conversion Rate
- Churn Rate
- Trial Conversion Rate
