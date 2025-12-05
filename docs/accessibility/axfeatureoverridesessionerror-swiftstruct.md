# AXFeatureOverrideSessionError

**Category:** Structure

**Platforms:** iOS 18.2+, iPadOS 18.2+


## Declaration

```swift
struct AXFeatureOverrideSessionError
```

## Details

## Topics
- static var appNotEntitled: AXFeatureOverrideSessionError.Code
- static var errorDomain: String
- static var overrideIsAlreadyActive: AXFeatureOverrideSessionError.Code
- static var overrideNotFoundForUUID: AXFeatureOverrideSessionError.Code
- static var undefined: AXFeatureOverrideSessionError.Code

## Relationships
- CustomNSError
- Equatable
- Error
- Hashable
- Sendable
- SendableMetatype

## See Also
- Override sessions
- class AXFeatureOverrideSession
- class AXFeatureOverrideSessionManager
- struct Options
- let AXFeatureOverrideSessionErrorDomain: String
- enum Code
- com.apple.developer.accessibility.merchant-api-control

- Accessibility
- AXFeatureOverrideSessionError

# AXFeature Override Session Error

## Topics (Grouped)
### Type Properties
- [varappNotEntitled:AXFeatureOverrideSessionError.Code](axfeatureoverridesessionerror-swiftstructappnotentitled.md) — static
- [varerrorDomain:String](axfeatureoverridesessionerror-swiftstructerrordomain.md) — static
- [varoverrideIsAlreadyActive:AXFeatureOverrideSessionError.Code](axfeatureoverridesessionerror-swiftstructoverrideisalreadyactive.md) — static
- [varoverrideNotFoundForUUID:AXFeatureOverrideSessionError.Code](axfeatureoverridesessionerror-swiftstructoverridenotfoundforuuid.md) — static
- [varundefined:AXFeatureOverrideSessionError.Code](axfeatureoverridesessionerror-swiftstructundefined.md) — static

### Conforms To
- [CustomNSError](https://developer.apple.com/documentation/Foundation/CustomNSError)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Error](https://developer.apple.com/documentation/Swift/Error)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [Sendable](https://developer.apple.com/documentation/Swift/Sendable)
- [SendableMetatype](https://developer.apple.com/documentation/Swift/SendableMetatype)

### Override sessions
- [AXFeatureOverrideSession](axfeatureoverridesession.md) — class; A token object that represents an override session held by your app.
- [AXFeatureOverrideSessionManager](axfeatureoverridesessionmanager.md) — class; A manager class to begin and end accessibility feature override sessions. Multiple override sessions are reconciled by combining the requests, preferring feature enablement. Ending all sessions restores the prior state of Accessibility feature enablement. Your app must be entitled with com.apple.developer.accessibility.merchant-api-control.
- [Options](axfeatureoverridesessionoptions.md) — struct; Options indicating which Accessibility features will be turned on or off when an override session is held by your app.
- [AXFeatureOverrideSessionErrorDomain:String](axfeatureoverridesessionerrordomain.md) — let
- [Code](axfeatureoverridesessionerror-swiftstructcode.md) — enum
- [com.apple.developer.accessibility.merchant-api-control](https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.developer.accessibility.merchant-api-control)

## Code Examples

```swift
struct AXFeatureOverrideSessionError
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionerror-swift.struct](https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionerror-swift.struct)*
