# prefersNonBlinkingTextInsertionIndicator

**Category:** Type Property

**Platforms:** iOS 18.0+, iPadOS 18.0+, Mac Catalyst 18.0+, macOS 15.0+, tvOS 18.0+, visionOS 2.0+, watchOS 11.0+


## Overview

A Boolean value that indicates whether the system setting to prefer a nonblinking cursor in editable text fields is on.

## Declaration

```swift
static var prefersNonBlinkingTextInsertionIndicator: Bool { get }
```

## Details

## See Also
- Reducing animation for text insertion indicators
- static let prefersNonBlinkingTextInsertionIndicatorDidChangeNotification: NSNotification.Name

- Accessibility
- AccessibilitySettings
- prefersNonBlinkingTextInsertionIndicator

# prefers Non Blinking Text Insertion Indicator

## Discussion

The value of this property is true if the system setting for Prefer Non-Blinking Cursor is on; otherwise, false . This preference is relevant for apps that draw custom insertion indicators.

## Topics (Grouped)
### Reducing animation for text insertion indicators
- [letprefersNonBlinkingTextInsertionIndicatorDidChangeNotification:NSNotification.Name](accessibilitysettingsprefersnonblinkingtextinsertionindicatordidchangenotification.md) — static; A notification that posts when the system setting to prefer a nonblinking cursor in editable text fields changes.

## Code Examples

```swift
static var prefersNonBlinkingTextInsertionIndicator: Bool { get }
```

---

*Source: [https://developer.apple.com/documentation/accessibility/accessibilitysettings/prefersnonblinkingtextinsertionindicator](https://developer.apple.com/documentation/accessibility/accessibilitysettings/prefersnonblinkingtextinsertionindicator)*
