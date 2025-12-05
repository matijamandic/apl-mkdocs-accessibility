# AXCustomContentProvider

**Category:** Protocol

**Platforms:** iOS 14.0+, iPadOS 14.0+, Mac Catalyst 14.0+, macOS 11.0+, tvOS 14.0+, visionOS 1.0+, watchOS 7.0+


## Overview

The interface for customizing the accessibility content.

## Declaration

```swift
protocol AXCustomContentProvider : NSObjectProtocol
```

## Details

## Topics
- Providing custom content
- var accessibilityCustomContent: [AXCustomContent]!
- var accessibilityCustomContentBlock: AXCustomContentReturnBlock?

## Relationships
- NSObjectProtocol

## See Also
- Custom accessibility content
- class AXCustomContent
- typealias AXCustomContentReturnBlock

# AXCustom Content Provider

## Topics (Grouped)
### Providing custom content
- [accessibilityCustomContent: [AXCustomContent]!](https://developer.apple.com/documentation/accessibility/axcustomcontentprovider/accessibilitycustomcontent) — var; An array of custom objects for creating accessible content.Required

### Instance Properties
- [accessibilityCustomContentBlock:AXCustomContentReturnBlock?](axcustomcontentprovideraccessibilitycustomcontentblock.md) — var

### Inherits From
- [NSObjectProtocol](https://developer.apple.com/documentation/ObjectiveC/NSObjectProtocol)

### Custom accessibility content
- [AXCustomContent](axcustomcontent.md) — class; Objects that define custom content and the timing of its output.
- [AXCustomContentReturnBlock](axcustomcontentreturnblock.md) — typealias

## Code Examples

```swift
protocol AXCustomContentProvider : NSObjectProtocol
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axcustomcontentprovider](https://developer.apple.com/documentation/accessibility/axcustomcontentprovider)*
