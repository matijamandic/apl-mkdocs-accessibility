# AXNumericDataAxisDescriptor

**Category:** Class

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

An object that represents an axis of numerical data.

## Declaration

```swift
class AXNumericDataAxisDescriptor
```

## Details

## Topics
- Creating a numeric data axis
- convenience init(title: String, range: ClosedRange<Double>, gridlinePositions: [Double], valueDescriptionProvider: (Double) -> String)
- convenience init(attributedTitle: NSAttributedString, range: ClosedRange<Double>, gridlinePositions: [Double], valueDescriptionProvider: (Double) -> String)
- Specifying the value description
- var valueDescriptionProvider: (Double) -> String
- Configuring the axis scale
- var scaleType: AXNumericDataAxisDescriptor.ScaleType
- enum ScaleType
- Configuring the axis range
- var range: ClosedRange<Double>
- Configuring the gridlines
- var gridlinePositions: [Double]

## Relationships
- NSObject
- AXDataAxisDescriptor
- CVarArg
- CustomDebugStringConvertible
- CustomStringConvertible
- Equatable
- Hashable
- NSCopying
- NSObjectProtocol

## See Also
- Axis representation
- class AXCategoricalDataAxisDescriptor

- Accessibility
- AXNumericDataAxisDescriptor

# AXNumeric Data Axis Descriptor

## Topics (Grouped)
### Creating a numeric data axis
- [init(title:String,range:ClosedRange<Double>,gridlinePositions: [Double],valueDescriptionProvider: (Double) ->String)](https://developer.apple.com/documentation/accessibility/axnumericdataaxisdescriptor/init(title:range:gridlinepositions:valuedescriptionprovider:)) — convenience; Creates a numeric data axis with the specified title, range, gridline positions, and value description provider closure.
- [init(attributedTitle:NSAttributedString,range:ClosedRange<Double>,gridlinePositions: [Double],valueDescriptionProvider: (Double) ->String)](https://developer.apple.com/documentation/accessibility/axnumericdataaxisdescriptor/init(attributedtitle:range:gridlinepositions:valuedescriptionprovider:)) — convenience; Creates a numeric data axis with the specified attributed title, range, gridline positions, and value description provider closure.

### Specifying the value description
- [valueDescriptionProvider: (Double) ->String](axnumericdataaxisdescriptorvaluedescriptionprovider.md) — var; A description to speak for a particular data value on the axis.

### Configuring the axis scale
- [scaleType:AXNumericDataAxisDescriptor.ScaleType](axnumericdataaxisdescriptorscaletype-swiftproperty.md) — var; The scale for the axis.
- [ScaleType](axnumericdataaxisdescriptorscaletype-swiftenum.md) — enum; Constants that describe the scale of a numeric axis.

### Configuring the axis range
- [range:ClosedRange<Double>](axnumericdataaxisdescriptorrange.md) — var; A range that defines the minimum and maximum displayable values for the axis.

### Configuring the gridlines
- [gridlinePositions: [Double]](https://developer.apple.com/documentation/accessibility/axnumericdataaxisdescriptor/gridlinepositions-5cfmw) — var; The positions of the gridlines along the axis.

### Inherits From
- [NSObject](https://developer.apple.com/documentation/ObjectiveC/NSObject-swift.class)

### Conforms To
- [AXDataAxisDescriptor](axdataaxisdescriptor.md)
- [CVarArg](https://developer.apple.com/documentation/Swift/CVarArg)
- [CustomDebugStringConvertible](https://developer.apple.com/documentation/Swift/CustomDebugStringConvertible)
- [CustomStringConvertible](https://developer.apple.com/documentation/Swift/CustomStringConvertible)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [NSCopying](https://developer.apple.com/documentation/Foundation/NSCopying)
- [NSObjectProtocol](https://developer.apple.com/documentation/ObjectiveC/NSObjectProtocol)

### Axis representation
- [AXDataAxisDescriptor](axdataaxisdescriptor.md) — protocol; The basic interface for a data axis in a chart.
- [AXCategoricalDataAxisDescriptor](axcategoricaldataaxisdescriptor.md) — class; An object that represents an axis of categorical data.

## Code Examples

```swift
class AXNumericDataAxisDescriptor
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axnumericdataaxisdescriptor](https://developer.apple.com/documentation/accessibility/axnumericdataaxisdescriptor)*
