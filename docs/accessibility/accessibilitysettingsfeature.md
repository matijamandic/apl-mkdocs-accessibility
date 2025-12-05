# AccessibilitySettings.Feature

**Category:** Enumeration

**Platforms:** iOS 18.0+, iPadOS 18.0+, Mac Catalyst 18.0+, macOS 15.0+, tvOS 18.0+, visionOS 2.0+, watchOS 11.0+


## Overview

Constants that describe specific Accessibility settings in the Settings app.

## Declaration

```swift
enum Feature
```

## Details

## Topics
- Audio features
- case personalVoiceAllowAppsToRequestToUse
- Accessibility feature structure creation
- init?(rawValue: Int)
- Enumeration Cases
- case allowAppsToAddAudioToCalls
- case assistiveTouch
- case assistiveTouchDevices
- case dwellControl

## Relationships
- BitwiseCopyable
- Equatable
- Hashable
- RawRepresentable
- Sendable
- SendableMetatype

## See Also
- Opening the Settings app
- static func openSettings(for: AccessibilitySettings.Feature) async throws

- Accessibility
- AccessibilitySettings
- AccessibilitySettings.Feature

# Accessibility Settings .Feature

## Topics (Grouped)
### Audio features
- [personalVoiceAllowAppsToRequestToUse](accessibilitysettingsfeaturepersonalvoiceallowappstorequesttouse.md) — case; A constant for opening the Settings app to the setting for Personal Voice > Allow Apps to Request to Use.

### Accessibility feature structure creation
- [initrawValue:Int)](https://developer.apple.com/documentation/accessibility/accessibilitysettings/feature/init(rawvalue:)) — ?(

### Enumeration Cases
- [allowAppsToAddAudioToCalls](accessibilitysettingsfeatureallowappstoaddaudiotocalls.md) — case
- [assistiveTouch](accessibilitysettingsfeatureassistivetouch.md) — case
- [assistiveTouchDevices](accessibilitysettingsfeatureassistivetouchdevices.md) — case
- [dwellControl](accessibilitysettingsfeaturedwellcontrol.md) — case

### Conforms To
- [BitwiseCopyable](https://developer.apple.com/documentation/Swift/BitwiseCopyable)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [RawRepresentable](https://developer.apple.com/documentation/Swift/RawRepresentable)
- [Sendable](https://developer.apple.com/documentation/Swift/Sendable)
- [SendableMetatype](https://developer.apple.com/documentation/Swift/SendableMetatype)

### Opening the Settings app
- [funcopenSettings(for:AccessibilitySettings.Feature)asyncthrows](https://developer.apple.com/documentation/accessibility/accessibilitysettings/opensettings(for:)) — static; Opens the Settings app to a specific section of Accessibility settings.

## Code Examples

```swift
enum Feature
```

---

*Source: [https://developer.apple.com/documentation/accessibility/accessibilitysettings/feature](https://developer.apple.com/documentation/accessibility/accessibilitysettings/feature)*
