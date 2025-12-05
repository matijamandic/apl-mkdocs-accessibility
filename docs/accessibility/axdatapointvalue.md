# AXDataPointValue

**Category:** Class

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

A single data value.

## Declaration

```swift
class AXDataPointValue
```

## Details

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
- Specifying the data value
- var xValue: AXDataPointValue
- var yValue: AXDataPointValue?
- enum Value

# AXData Point Value

## Overview

An AXDataPointValue can be either numeric or categorical. Data points in a numeric axis use the number property, and data points in a categorical axis use the category property.

## Topics (Grouped)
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

### Specifying the data value
- [xValue:AXDataPointValue](axdatapointxvalue.md) — var; The value of the x-axis for the data point.
- [yValue:AXDataPointValue?](axdatapointyvalue.md) — var; The value of the y-axis for the data point.
- [Value](axdatapointvalue.md) — enum; Constants that describe types of data values.

## Code Examples

```swift
class AXDataPointValue
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axdatapointvalue](https://developer.apple.com/documentation/accessibility/axdatapointvalue)*
