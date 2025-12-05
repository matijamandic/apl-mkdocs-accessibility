# AXDataSeriesDescriptor

**Category:** Class

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

An object that represents a series of data points.

## Declaration

```swift
class AXDataSeriesDescriptor
```

## Details

## Topics
- Creating a data series
- init(name: String, isContinuous: Bool, dataPoints: [AXDataPoint])
- init(attributedName: NSAttributedString, isContinuous: Bool, dataPoints: [AXDataPoint])
- Naming the series
- var name: String?
- var attributedName: NSAttributedString
- Configuring the data points
- var isContinuous: Bool
- var dataPoints: [AXDataPoint]
- class AXDataPoint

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

# AXData Series Descriptor

## Topics (Grouped)
### Creating a data series
- [initname:String,isContinuous:Bool,dataPoints: [AXDataPoint])](https://developer.apple.com/documentation/accessibility/axdataseriesdescriptor/init(name:iscontinuous:datapoints:)) — (; Creates a data series with the specified name, a Boolean value that indicates whether the series is continuous, and data points.
- [initattributedName:NSAttributedString,isContinuous:Bool,dataPoints: [AXDataPoint])](https://developer.apple.com/documentation/accessibility/axdataseriesdescriptor/init(attributedname:iscontinuous:datapoints:)) — (; Creates a data series with the specified attributed name, a Boolean value that indicates whether the series is continuous, and data points.

### Naming the series
- [name:String?](axdataseriesdescriptorname.md) — var; The name of the data series.
- [attributedName:NSAttributedString](axdataseriesdescriptorattributedname.md) — var; An attributed version of the data series name.

### Configuring the data points
- [isContinuous:Bool](axdataseriesdescriptoriscontinuous.md) — var; A Boolean value that determines whether the data series is continuous.
- [dataPoints: [AXDataPoint]](https://developer.apple.com/documentation/accessibility/axdataseriesdescriptor/datapoints) — var; The data points that the series contains.
- [AXDataPoint](axdatapoint.md) — class; An object that represents a single data point in a chart.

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
- [AXDataPoint](axdatapoint.md) — class; An object that represents a single data point in a chart.

## Code Examples

```swift
class AXDataSeriesDescriptor
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axdataseriesdescriptor](https://developer.apple.com/documentation/accessibility/axdataseriesdescriptor)*
