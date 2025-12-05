# AXFeatureOverrideSessionManager

**Category:** Class

**Platforms:** iOS 18.2+, iPadOS 18.2+


## Overview

A manager class to begin and end accessibility feature override sessions. Multiple override sessions are reconciled by combining the requests, preferring feature enablement. Ending all sessions restores the prior state of Accessibility feature enablement. Your app must be entitled with com.apple.developer.accessibility.merchant-api-control.

## Declaration

```swift
class AXFeatureOverrideSessionManager
```

## Details

## Topics
- func beginOverrideSession(enabling: AXFeatureOverrideSession.Options, disabling: AXFeatureOverrideSession.Options) throws -> AXFeatureOverrideSession
- func end(AXFeatureOverrideSession) throws
- class var sharedInstance: AXFeatureOverrideSessionManager

## Relationships
- NSObject
- CVarArg
- CustomDebugStringConvertible
- CustomStringConvertible
- Equatable
- Hashable
- NSObjectProtocol

## See Also
- Override sessions
- class AXFeatureOverrideSession
- struct Options
- let AXFeatureOverrideSessionErrorDomain: String
- struct AXFeatureOverrideSessionError
- enum Code
- com.apple.developer.accessibility.merchant-api-control

- Accessibility
- AXFeatureOverrideSessionManager

# AXFeature Override Session Manager

## Topics (Grouped)
### Instance Methods
- [beginOverrideSession(enabling:AXFeatureOverrideSession.Options,disabling:AXFeatureOverrideSession.Options)throws->AXFeatureOverrideSession](https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionmanager/beginoverridesession(enabling:disabling:)) — func
- [end(AXFeatureOverrideSession)throws](https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionmanager/end(_:)) — func

### Type Properties
- [varsharedInstance:AXFeatureOverrideSessionManager](axfeatureoverridesessionmanagersharedinstance.md) — class

### Inherits From
- [NSObject](https://developer.apple.com/documentation/ObjectiveC/NSObject-swift.class)

### Conforms To
- [CVarArg](https://developer.apple.com/documentation/Swift/CVarArg)
- [CustomDebugStringConvertible](https://developer.apple.com/documentation/Swift/CustomDebugStringConvertible)
- [CustomStringConvertible](https://developer.apple.com/documentation/Swift/CustomStringConvertible)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [NSObjectProtocol](https://developer.apple.com/documentation/ObjectiveC/NSObjectProtocol)

### Override sessions
- [AXFeatureOverrideSession](axfeatureoverridesession.md) — class; A token object that represents an override session held by your app.
- [Options](axfeatureoverridesessionoptions.md) — struct; Options indicating which Accessibility features will be turned on or off when an override session is held by your app.
- [AXFeatureOverrideSessionErrorDomain:String](axfeatureoverridesessionerrordomain.md) — let
- [AXFeatureOverrideSessionError](axfeatureoverridesessionerror-swiftstruct.md) — struct
- [Code](axfeatureoverridesessionerror-swiftstructcode.md) — enum
- [com.apple.developer.accessibility.merchant-api-control](https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.developer.accessibility.merchant-api-control)

## Code Examples

```swift
class AXFeatureOverrideSessionManager
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionmanager](https://developer.apple.com/documentation/accessibility/axfeatureoverridesessionmanager)*
