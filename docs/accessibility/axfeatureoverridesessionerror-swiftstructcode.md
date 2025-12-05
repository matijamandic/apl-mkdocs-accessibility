# AXFeatureOverrideSessionError.Code

**Category:** Enumeration

**Platforms:** iOS 18.2+, iPadOS 18.2+


## Declaration

```swift
enum Code
```

## Details

## Topics
- Enumeration Cases
- case appNotEntitled
- case overrideIsAlreadyActive
- case overrideNotFoundForUUID
- case undefined
- init?(rawValue: Int)

## Relationships
- BitwiseCopyable
- Equatable
- Hashable
- RawRepresentable
- Sendable
- SendableMetatype

## See Also
- Override sessions
- class AXFeatureOverrideSession
- class AXFeatureOverrideSessionManager
- struct Options
- let AXFeatureOverrideSessionErrorDomain: String
- struct AXFeatureOverrideSessionError
- com.apple.developer.accessibility.merchant-api-control

- Accessibility
- AXFeatureOverrideSessionError
- AXFeatureOverrideSessionError.Code

# AXFeature Override Session Error .Code

## Topics (Grouped)
### Enumeration Cases
- [appNotEntitled](axfeatureoverridesessionerror-swiftstructcodeappnotentitled.md) — case
- [overrideIsAlreadyActive](axfeatureoverridesessionerror-swiftstructcodeoverrideisalreadyactive.md) — case
- [overrideNotFoundForUUID](axfeatureoverridesessionerror-swiftstructcodeoverridenotfoundforuuid.md) — case
- [undefined](axfeatureoverridesessionerror-swiftstructcodeundefined.md) — case

### Initializers
- [initrawValue:Int)](https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionerror-swift.struct/code/init(rawvalue:)) — ?(

### Conforms To
- [BitwiseCopyable](https://developer.apple.com/documentation/Swift/BitwiseCopyable)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [RawRepresentable](https://developer.apple.com/documentation/Swift/RawRepresentable)
- [Sendable](https://developer.apple.com/documentation/Swift/Sendable)
- [SendableMetatype](https://developer.apple.com/documentation/Swift/SendableMetatype)

### Override sessions
- [AXFeatureOverrideSession](axfeatureoverridesession.md) — class; A token object that represents an override session held by your app.
- [AXFeatureOverrideSessionManager](axfeatureoverridesessionmanager.md) — class; A manager class to begin and end accessibility feature override sessions. Multiple override sessions are reconciled by combining the requests, preferring feature enablement. Ending all sessions restores the prior state of Accessibility feature enablement. Your app must be entitled with com.apple.developer.accessibility.merchant-api-control.
- [Options](axfeatureoverridesessionoptions.md) — struct; Options indicating which Accessibility features will be turned on or off when an override session is held by your app.
- [AXFeatureOverrideSessionErrorDomain:String](axfeatureoverridesessionerrordomain.md) — let
- [AXFeatureOverrideSessionError](axfeatureoverridesessionerror-swiftstruct.md) — struct
- [com.apple.developer.accessibility.merchant-api-control](https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.developer.accessibility.merchant-api-control)

## Code Examples

```swift
enum Code
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionerror-swift.struct/code](https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionerror-swift.struct/code)*
