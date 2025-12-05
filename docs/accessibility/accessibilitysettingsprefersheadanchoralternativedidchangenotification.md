# prefersHeadAnchorAlternativeDidChangeNotification

**Category:** Type Property

**Platforms:** visionOS 2.0+


## Overview

A notification that posts when the system setting for head-anchored content changes.

## Declaration

```swift
static var prefersHeadAnchorAlternativeDidChangeNotification: Notification.Name { get }
```

## Details

## See Also
- Head-anchored content
- static var prefersHeadAnchorAlternative: Bool

- Accessibility
- AccessibilitySettings
- prefersHeadAnchorAlternativeDidChangeNotification

# prefers Head Anchor Alternative Did Change Notification

## Discussion

The system sends this notification when the setting for head-anchored content changes. When you receive this notification, call prefersHeadAnchorAlternative to get the new setting.

On Apple Vision Pro, apps can create a heads-up display effect by setting up content to follow the person’s head position. This effect allows the content to remain in the same position, no matter where the person looks. However, some assistive technologies are incompatible with this type of content. For example, a technology might use the person’s head movements to control the current selection, or they might magnify content to make it easier to read. Anchoring content to the head position prevents these technologies from interacting with that content.

## Topics (Grouped)
### Head-anchored content
- [varprefersHeadAnchorAlternative:Bool](accessibilitysettingsprefersheadanchoralternative.md) — static; A Boolean value that indicates the person’s preference for content that follows their head position.

## Code Examples

```swift
static var prefersHeadAnchorAlternativeDidChangeNotification: Notification.Name { get }
```

---

*Source: [https://developer.apple.com/documentation/accessibility/accessibilitysettings/prefersheadanchoralternativedidchangenotification](https://developer.apple.com/documentation/accessibility/accessibilitysettings/prefersheadanchoralternativedidchangenotification)*
