# categoryOrder

**Category:** Instance Property

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

A list of every category value for the axis in the order they appear visually in the graph or legend.

## Declaration

```swift
var categoryOrder: [String] { get set }
```

## Details

- Accessibility
- AXCategoricalDataAxisDescriptor
- categoryOrder

# category Order

## Discussion

If your categorical axis represents, for example, blood type data, and the legend lists AB , A , B , O in that order, provide an array that contains the strings "AB" , "A" , "B" , and "O" in the same order.

## Code Examples

```swift
var categoryOrder: [String] { get set }
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axcategoricaldataaxisdescriptor/categoryorder](https://developer.apple.com/documentation/accessibility/axcategoricaldataaxisdescriptor/categoryorder)*
