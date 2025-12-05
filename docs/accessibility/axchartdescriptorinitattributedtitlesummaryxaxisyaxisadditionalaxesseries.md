# init(attributedTitle:summary:xAxis:yAxis:additionalAxes:series:)

**Category:** Initializer

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

Creates a chart descriptor with the specified attributed title, summary, x-axis descriptor, y-axis descriptor, descriptors for additional axes, and array of data series.

## Declaration

```swift
convenience init(
    attributedTitle: NSAttributedString? = nil,
    summary: String? = nil,
    xAxis: any AXDataAxisDescriptor,
    yAxis: AXNumericDataAxisDescriptor? = nil,
    additionalAxes: [any AXDataAxisDescriptor] = [],
    series: [AXDataSeriesDescriptor]
)
```

## Details

## See Also
- Creating a chart
- convenience init(title: String?, summary: String?, xAxis: any AXDataAxisDescriptor, yAxis: AXNumericDataAxisDescriptor?, additionalAxes: [any AXDataAxisDescriptor], series: [AXDataSeriesDescriptor])

- Accessibility
- AXChartDescriptor
- init(attributedTitle:summary:xAxis:yAxis:additionalAxes:series:)

# init(attributed Title: summary: xAxis: yAxis: additional Axes: series:)

## Topics (Grouped)
### Creating a chart
- [init(title:String?,summary:String?,xAxis: anyAXDataAxisDescriptor,yAxis:AXNumericDataAxisDescriptor?,additionalAxes: [anyAXDataAxisDescriptor],series: [AXDataSeriesDescriptor])](https://developer.apple.com/documentation/accessibility/axchartdescriptor/init(title:summary:xaxis:yaxis:additionalaxes:series:)) — convenience; Creates a chart descriptor with the specified title, summary, x-axis descriptor, y-axis descriptor, descriptors for additional axes, and array of data series.

## Code Examples

```swift
convenience init(
    attributedTitle: NSAttributedString? = nil,
    summary: String? = nil,
    xAxis: any AXDataAxisDescriptor,
    yAxis: AXNumericDataAxisDescriptor? = nil,
    additionalAxes: [any AXDataAxisDescriptor] = [],
    series: [AXDataSeriesDescriptor]
)
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axchartdescriptor/init(attributedtitle:summary:xaxis:yaxis:additionalaxes:series:)](https://developer.apple.com/documentation/accessibility/axchartdescriptor/init(attributedtitle:summary:xaxis:yaxis:additionalaxes:series:))*
