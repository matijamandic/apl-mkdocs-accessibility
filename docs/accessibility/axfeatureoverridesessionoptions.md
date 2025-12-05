# AXFeatureOverrideSession.Options

**Category:** Structure

**Platforms:** iOS 18.2+, iPadOS 18.2+


## Overview

Options indicating which Accessibility features will be turned on or off when an override session is held by your app.

## Declaration

```swift
struct Options
```

## Details

## Topics
- init(rawValue: UInt)
- static var grayscale: AXFeatureOverrideSession.Options
- static var invertColors: AXFeatureOverrideSession.Options
- static var voiceControl: AXFeatureOverrideSession.Options
- static var voiceOver: AXFeatureOverrideSession.Options
- static var zoom: AXFeatureOverrideSession.Options

## Relationships
- BitwiseCopyable
- Equatable
- ExpressibleByArrayLiteral
- OptionSet
- RawRepresentable
- Sendable
- SendableMetatype
- SetAlgebra

## See Also
- Override sessions
- class AXFeatureOverrideSession
- class AXFeatureOverrideSessionManager
- let AXFeatureOverrideSessionErrorDomain: String
- struct AXFeatureOverrideSessionError
- enum Code
- com.apple.developer.accessibility.merchant-api-control

- Accessibility
- AXFeatureOverrideSession
- AXFeatureOverrideSession.Options

# AXFeature Override Session .Options

## Topics (Grouped)
### Initializers
- [initrawValue:UInt)](https://developer.apple.com/documentation/accessibility/axfeatureoverridesession/options/init(rawvalue:)) — (

### Type Properties
- [vargrayscale:AXFeatureOverrideSession.Options](axfeatureoverridesessionoptionsgrayscale.md) — static
- [varinvertColors:AXFeatureOverrideSession.Options](axfeatureoverridesessionoptionsinvertcolors.md) — static
- [varvoiceControl:AXFeatureOverrideSession.Options](axfeatureoverridesessionoptionsvoicecontrol.md) — static
- [varvoiceOver:AXFeatureOverrideSession.Options](axfeatureoverridesessionoptionsvoiceover.md) — static
- [varzoom:AXFeatureOverrideSession.Options](axfeatureoverridesessionoptionszoom.md) — static

### Conforms To
- [BitwiseCopyable](https://developer.apple.com/documentation/Swift/BitwiseCopyable)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [ExpressibleByArrayLiteral](https://developer.apple.com/documentation/Swift/ExpressibleByArrayLiteral)
- [OptionSet](https://developer.apple.com/documentation/Swift/OptionSet)
- [RawRepresentable](https://developer.apple.com/documentation/Swift/RawRepresentable)
- [Sendable](https://developer.apple.com/documentation/Swift/Sendable)
- [SendableMetatype](https://developer.apple.com/documentation/Swift/SendableMetatype)
- [SetAlgebra](https://developer.apple.com/documentation/Swift/SetAlgebra)

### Override sessions
- [AXFeatureOverrideSession](axfeatureoverridesession.md) — class; A token object that represents an override session held by your app.
- [AXFeatureOverrideSessionManager](axfeatureoverridesessionmanager.md) — class; A manager class to begin and end accessibility feature override sessions. Multiple override sessions are reconciled by combining the requests, preferring feature enablement. Ending all sessions restores the prior state of Accessibility feature enablement. Your app must be entitled with com.apple.developer.accessibility.merchant-api-control.
- [AXFeatureOverrideSessionErrorDomain:String](axfeatureoverridesessionerrordomain.md) — let
- [AXFeatureOverrideSessionError](axfeatureoverridesessionerror-swiftstruct.md) — struct
- [Code](axfeatureoverridesessionerror-swiftstructcode.md) — enum
- [com.apple.developer.accessibility.merchant-api-control](https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.developer.accessibility.merchant-api-control)

## Code Examples

```swift
struct Options
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axfeatureoverridesession/options](https://developer.apple.com/documentation/accessibility/axfeatureoverridesession/options)*
