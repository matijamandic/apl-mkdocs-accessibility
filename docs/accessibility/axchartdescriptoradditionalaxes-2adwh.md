# additionalAxes

**Category:** Instance Property

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

The descriptors for additional categorical or numerical axes beyond the x-axis and y-axis.

## Declaration

```swift
var additionalAxes: [any AXDataAxisDescriptor] { get set }
```

## Details

## See Also
- Specifying the axes
- var xAxis: any AXDataAxisDescriptor
- var yAxis: AXNumericDataAxisDescriptor?
- protocol AXDataAxisDescriptor

# additional Axes

## Topics (Grouped)
### Specifying the axes
- [xAxis: anyAXDataAxisDescriptor](axchartdescriptorxaxis-7sb9a.md) — var; The axis descriptor for the chart’s x-axis.
- [yAxis:AXNumericDataAxisDescriptor?](axchartdescriptoryaxis.md) — var; The axis descriptor for the chart’s y-axis.
- [AXDataAxisDescriptor](axdataaxisdescriptor.md) — protocol; The basic interface for a data axis in a chart.

## Code Examples

```swift
var additionalAxes: [any AXDataAxisDescriptor] { get set }
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axchartdescriptor/additionalaxes-2adwh](https://developer.apple.com/documentation/accessibility/axchartdescriptor/additionalaxes-2adwh)*
