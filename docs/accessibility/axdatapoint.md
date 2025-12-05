# AXDataPoint

**Category:** Class

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

An object that represents a single data point in a chart.

## Declaration

```swift
class AXDataPoint
```

## Details

## Topics
- Creating a data point
- convenience init(x: String, y: Double?, additionalValues: [AXDataPoint.Value], label: String?)
- convenience init(x: Double, y: Double?, additionalValues: [AXDataPoint.Value], label: String?)
- Specifying the data value
- var xValue: AXDataPointValue
- var yValue: AXDataPointValue?
- class AXDataPointValue
- enum Value
- Specifying the label
- var label: String?
- var attributedLabel: NSAttributedString?

## Relationships
- NSObject
- CVarArg
- CustomDebugStringConvertible
- CustomStringConvertible
- Equatable
- Hashable
- NSCopying
- NSObjectProtocol

## See Also
- Data representation
- class AXDataSeriesDescriptor

# AXData Point

## Topics (Grouped)
### Creating a data point
- [init(x:String,y:Double?,additionalValues: [AXDataPoint.Value],label:String?)](https://developer.apple.com/documentation/accessibility/axdatapoint/init(x:y:additionalvalues:label:)-83xvg) — convenience; Creates a data point with the specified x-value, y-value, additional values, and label.
- [init(x:Double,y:Double?,additionalValues: [AXDataPoint.Value],label:String?)](https://developer.apple.com/documentation/accessibility/axdatapoint/init(x:y:additionalvalues:label:)-4v3sb) — convenience; Creates a data point with the specified x-value, y-value, additional values, and label.

### Specifying the data value
- [xValue:AXDataPointValue](axdatapointxvalue.md) — var; The value of the x-axis for the data point.
- [yValue:AXDataPointValue?](axdatapointyvalue.md) — var; The value of the y-axis for the data point.
- [AXDataPointValue](axdatapointvalue.md) — class; A single data value.
- [Value](axdatapointvalue.md) — enum; Constants that describe types of data values.

### Specifying the label
- [label:String?](axdatapointlabel.md) — var; The label for the data point.
- [attributedLabel:NSAttributedString?](axdatapointattributedlabel.md) — var; An attributed version of the label for the data point.

### Inherits From
- [NSObject](https://developer.apple.com/documentation/ObjectiveC/NSObject-swift.class)

### Conforms To
- [CVarArg](https://developer.apple.com/documentation/Swift/CVarArg)
- [CustomDebugStringConvertible](https://developer.apple.com/documentation/Swift/CustomDebugStringConvertible)
- [CustomStringConvertible](https://developer.apple.com/documentation/Swift/CustomStringConvertible)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [NSCopying](https://developer.apple.com/documentation/Foundation/NSCopying)
- [NSObjectProtocol](https://developer.apple.com/documentation/ObjectiveC/NSObjectProtocol)

### Data representation
- [AXDataSeriesDescriptor](axdataseriesdescriptor.md) — class; An object that represents a series of data points.

## Code Examples

```swift
class AXDataPoint
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axdatapoint](https://developer.apple.com/documentation/accessibility/axdatapoint)*
