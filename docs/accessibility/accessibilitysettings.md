# AccessibilitySettings

**Category:** Structure

**Platforms:** iOS 14.0+, iPadOS 14.0+, Mac Catalyst 14.0+, macOS 11.0+, tvOS 14.0+, visionOS 1.0+, watchOS 7.0+


## Overview

A structure for working with accessibility system settings.

## Declaration

```swift
struct AccessibilitySettings
```

## Details

## Topics
- Opening the Settings app
- static func openSettings(for: AccessibilitySettings.Feature) async throws
- enum Feature
- Pausing animated images
- API ReferenceAnimated images
- static var animatedImagesEnabled: Bool
- static var animatedImagesEnabledDidChangeNotification: Notification.Name
- Customizing vertical text layout
- API ReferenceHorizontal text
- static var prefersHorizontalTextLayout: Bool
- static var prefersHorizontalTextLayoutDidChangeNotification: Notification.Name
- Supporting head-anchored content
- static var prefersHeadAnchorAlternative: Bool
- static var prefersHeadAnchorAlternativeDidChangeNotification: Notification.Name
- Reducing animation for text insertion indicators
- static var prefersNonBlinkingTextInsertionIndicator: Bool
- static let prefersNonBlinkingTextInsertionIndicatorDidChangeNotification: NSNotification.Name
- Checking if Assistive Access is running
- static var isAssistiveAccessEnabled: Bool
- Creating an accessibility settings structure
- init()
- static var prefersActionSliderAlternative: Bool
- static let prefersActionSliderAlternativeDidChangeNotification: NSNotification.Name
- static var showBordersEnabled: Bool
- static let showBordersEnabledStatusDidChangeNotification: NSNotification.Name

## Relationships
- BitwiseCopyable

# Accessibility Settings

## Topics (Grouped)
### Opening the Settings app
- [funcopenSettings(for:AccessibilitySettings.Feature)asyncthrows](https://developer.apple.com/documentation/accessibility/accessibilitysettings/opensettings(for:)) — static; Opens the Settings app to a specific section of Accessibility settings.
- [Feature](accessibilitysettingsfeature.md) — enum; Constants that describe specific Accessibility settings in the Settings app.

### Pausing animated images
- [Animated images](animated-images.md) — API Reference; Pause animations in animated images in your app when people turn off the Animated Images setting.
- [varanimatedImagesEnabled:Bool](accessibilitysettingsanimatedimagesenabled.md) — static; A Boolean value that indicates whether the system setting for playing animated images is on.
- [varanimatedImagesEnabledDidChangeNotification:Notification.Name](accessibilitysettingsanimatedimagesenableddidchangenotification.md) — static; A notification that posts when the system setting for playing animated images changes.

### Customizing vertical text layout
- [Horizontal text](horizontal-text.md) — API Reference; Lay out vertical text horizontally in your app when people turn on the Prefer Horizontal Text setting.
- [varprefersHorizontalTextLayout:Bool](accessibilitysettingsprefershorizontaltextlayout.md) — static; A Boolean value that indicates whether the system setting to prefer horizontal text for languages that support both vertical and horizontal text layout is on.
- [varprefersHorizontalTextLayoutDidChangeNotification:Notification.Name](accessibilitysettingsprefershorizontaltextlayoutdidchangenotification.md) — static; A notification that posts when the system setting to prefer horizontal text for languages that support both vertical and horizontal text layout changes.

### Supporting head-anchored content
- [varprefersHeadAnchorAlternative:Bool](accessibilitysettingsprefersheadanchoralternative.md) — static; A Boolean value that indicates the person’s preference for content that follows their head position.
- [varprefersHeadAnchorAlternativeDidChangeNotification:Notification.Name](accessibilitysettingsprefersheadanchoralternativedidchangenotification.md) — static; A notification that posts when the system setting for head-anchored content changes.

### Reducing animation for text insertion indicators
- [varprefersNonBlinkingTextInsertionIndicator:Bool](accessibilitysettingsprefersnonblinkingtextinsertionindicator.md) — static; A Boolean value that indicates whether the system setting to prefer a nonblinking cursor in editable text fields is on.
- [letprefersNonBlinkingTextInsertionIndicatorDidChangeNotification:NSNotification.Name](accessibilitysettingsprefersnonblinkingtextinsertionindicatordidchangenotification.md) — static; A notification that posts when the system setting to prefer a nonblinking cursor in editable text fields changes.

### Checking if Assistive Access is running
- [varisAssistiveAccessEnabled:Bool](accessibilitysettingsisassistiveaccessenabled.md) — static; A Boolean value that indicates whether Assistive Access is running.

### Creating an accessibility settings structure
- [init](https://developer.apple.com/documentation/accessibility/accessibilitysettings/init()) — ()

### Type Properties
- [varprefersActionSliderAlternative:Bool](accessibilitysettingsprefersactionslideralternative.md) — static
- [letprefersActionSliderAlternativeDidChangeNotification:NSNotification.Name](accessibilitysettingsprefersactionslideralternativedidchangenotification.md) — static
- [varshowBordersEnabled:Bool](accessibilitysettingsshowbordersenabled.md) — static
- [letshowBordersEnabledStatusDidChangeNotification:NSNotification.Name](accessibilitysettingsshowbordersenabledstatusdidchangenotification.md) — static

### Conforms To
- [BitwiseCopyable](https://developer.apple.com/documentation/Swift/BitwiseCopyable)

## Code Examples

```swift
struct AccessibilitySettings
```

---

*Source: [https://developer.apple.com/documentation/accessibility/accessibilitysettings](https://developer.apple.com/documentation/accessibility/accessibilitysettings)*
