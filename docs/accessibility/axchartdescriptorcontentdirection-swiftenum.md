# AXChartDescriptor.ContentDirection

**Category:** Enumeration

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

A constant that describes the content direction of the chart.

## Declaration

```swift
enum ContentDirection
```

## Details

## Topics
- Content directions
- case leftToRight
- case rightToLeft
- case bottomToTop
- case topToBottom
- case radialClockwise
- case radialCounterClockwise
- init?(rawValue: Int)

## Relationships
- BitwiseCopyable
- Equatable
- Hashable
- RawRepresentable
- Sendable
- SendableMetatype

## See Also
- Specifying the content layout
- var contentFrame: CGRect
- var contentDirection: AXChartDescriptor.ContentDirection

- Accessibility
- AXChartDescriptor
- AXChartDescriptor.ContentDirection

# AXChart Descriptor .Content Direction

## Overview

Use content direction to specify the direction of the x-axis, which the audio graph represents as time. For example, a bar chart might have a content direction of AXChartDescriptor.ContentDirection.leftToRight , and a pie chart might have a content direction of AXChartDescriptor.ContentDirection.radialClockwise .

## Topics (Grouped)
### Content directions
- [leftToRight](axchartdescriptorcontentdirection-swiftenumlefttoright.md) — case; A content direction with an x-axis that increases from left to right.
- [rightToLeft](axchartdescriptorcontentdirection-swiftenumrighttoleft.md) — case; A content direction with an x-axis that increases from right to left.
- [bottomToTop](axchartdescriptorcontentdirection-swiftenumbottomtotop.md) — case; A content direction with an x-axis that increases from bottom to top.
- [topToBottom](axchartdescriptorcontentdirection-swiftenumtoptobottom.md) — case; A content direction with an x-axis that increases from top to bottom.
- [radialClockwise](axchartdescriptorcontentdirection-swiftenumradialclockwise.md) — case; A content direction with a radial x-axis that increases clockwise.
- [radialCounterClockwise](axchartdescriptorcontentdirection-swiftenumradialcounterclockwise.md) — case; A content direction with a radial x-axis that increases counterclockwise.

### Initializers
- [initrawValue:Int)](https://developer.apple.com/documentation/accessibility/axchartdescriptor/contentdirection-swift.enum/init(rawvalue:)) — ?(

### Conforms To
- [BitwiseCopyable](https://developer.apple.com/documentation/Swift/BitwiseCopyable)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [RawRepresentable](https://developer.apple.com/documentation/Swift/RawRepresentable)
- [Sendable](https://developer.apple.com/documentation/Swift/Sendable)
- [SendableMetatype](https://developer.apple.com/documentation/Swift/SendableMetatype)

### Specifying the content layout
- [contentFrame:CGRect](axchartdescriptorcontentframe.md) — var; The bounds of the view, in screen coordinates, for visually rendering data values.
- [contentDirection:AXChartDescriptor.ContentDirection](axchartdescriptorcontentdirection-swiftproperty.md) — var; The direction of the content in the chart.

## Code Examples

```swift
enum ContentDirection
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axchartdescriptor/contentdirection-swift.enum](https://developer.apple.com/documentation/accessibility/axchartdescriptor/contentdirection-swift.enum)*
