# AXFeatureOverrideSessionErrorDomain

**Category:** Global Variable

**Platforms:** iOS 18.2+, iPadOS 18.2+


## Declaration

```swift
let AXFeatureOverrideSessionErrorDomain: String
```

## Details

## See Also
- Override sessions
- class AXFeatureOverrideSession
- class AXFeatureOverrideSessionManager
- struct Options
- struct AXFeatureOverrideSessionError
- enum Code
- com.apple.developer.accessibility.merchant-api-control

- Accessibility
- AXFeatureOverrideSessionErrorDomain

# AXFeature Override Session Error Domain

## Topics (Grouped)
### Override sessions
- [AXFeatureOverrideSession](axfeatureoverridesession.md) — class; A token object that represents an override session held by your app.
- [AXFeatureOverrideSessionManager](axfeatureoverridesessionmanager.md) — class; A manager class to begin and end accessibility feature override sessions. Multiple override sessions are reconciled by combining the requests, preferring feature enablement. Ending all sessions restores the prior state of Accessibility feature enablement. Your app must be entitled with com.apple.developer.accessibility.merchant-api-control.
- [Options](axfeatureoverridesessionoptions.md) — struct; Options indicating which Accessibility features will be turned on or off when an override session is held by your app.
- [AXFeatureOverrideSessionError](axfeatureoverridesessionerror-swiftstruct.md) — struct
- [Code](axfeatureoverridesessionerror-swiftstructcode.md) — enum
- [com.apple.developer.accessibility.merchant-api-control](https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.developer.accessibility.merchant-api-control)

## Code Examples

```swift
let AXFeatureOverrideSessionErrorDomain: String
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionerrordomain](https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionerrordomain)*
