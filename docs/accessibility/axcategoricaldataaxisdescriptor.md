# AXCategoricalDataAxisDescriptor

**Category:** Class

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

An object that represents an axis of categorical data.

## Declaration

```swift
class AXCategoricalDataAxisDescriptor
```

## Details

## Topics
- Creating a categorial data axis
- init(title: String, categoryOrder: [String])
- init(attributedTitle: NSAttributedString, categoryOrder: [String])
- Configuring the order of categories
- var categoryOrder: [String]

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
- class AXNumericDataAxisDescriptor

- Accessibility
- AXCategoricalDataAxisDescriptor

# AXCategorical Data Axis Descriptor

## Overview

A categorical data axis divides information into groups, or categories. For example, a categorical axis may represent blood type data divided into the possible categories AB , A , B , and O .

## Topics (Grouped)
### Creating a categorial data axis
- [inittitle:String,categoryOrder: [String])](https://developer.apple.com/documentation/accessibility/axcategoricaldataaxisdescriptor/init(title:categoryorder:)) — (; Creates a categorical data axis with the specified title and an array of categories in the specified order.
- [initattributedTitle:NSAttributedString,categoryOrder: [String])](https://developer.apple.com/documentation/accessibility/axcategoricaldataaxisdescriptor/init(attributedtitle:categoryorder:)) — (; Creates a categorical data axis with the specified attributed title and an array of categories in the specified order.

### Configuring the order of categories
- [categoryOrder: [String]](https://developer.apple.com/documentation/accessibility/axcategoricaldataaxisdescriptor/categoryorder) — var; A list of every category value for the axis in the order they appear visually in the graph or legend.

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
- [AXNumericDataAxisDescriptor](axnumericdataaxisdescriptor.md) — class; An object that represents an axis of numerical data.

## Code Examples

```swift
class AXCategoricalDataAxisDescriptor
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axcategoricaldataaxisdescriptor](https://developer.apple.com/documentation/accessibility/axcategoricaldataaxisdescriptor)*
