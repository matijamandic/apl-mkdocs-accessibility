# xAxis

**Category:** Instance Property

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

The axis descriptor for the chart’s x-axis.

## Declaration

```swift
var xAxis: any AXDataAxisDescriptor { get set }
```

## Details

## See Also
- Specifying the axes
- var yAxis: AXNumericDataAxisDescriptor?
- var additionalAxes: [any AXDataAxisDescriptor]
- protocol AXDataAxisDescriptor

# x Axis

## Topics (Grouped)
### Specifying the axes
- [yAxis:AXNumericDataAxisDescriptor?](axchartdescriptoryaxis.md) — var; The axis descriptor for the chart’s y-axis.
- [additionalAxes: [anyAXDataAxisDescriptor]](https://developer.apple.com/documentation/accessibility/axchartdescriptor/additionalaxes-2adwh) — var; The descriptors for additional categorical or numerical axes beyond the x-axis and y-axis.
- [AXDataAxisDescriptor](axdataaxisdescriptor.md) — protocol; The basic interface for a data axis in a chart.

## Code Examples

```swift
var xAxis: any AXDataAxisDescriptor { get set }
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axchartdescriptor/xaxis-7sb9a](https://developer.apple.com/documentation/accessibility/axchartdescriptor/xaxis-7sb9a)*
