# AXBrailleMap

**Category:** Class

**Platforms:** iOS 15.2+, iPadOS 15.2+, Mac Catalyst 15.2+, macOS 12.1+, tvOS 15.2+, visionOS 1.0+, watchOS 8.2+


## Overview

A representation of a two-dimensional braille display.

## Declaration

```swift
class AXBrailleMap
```

## Details

## Topics
- Creating a braille map
- init?(coder: NSCoder)
- Getting display dimensions
- var dimensions: CGSize
- Accessing dots
- func setHeight(Float, at: CGPoint)
- func height(at: CGPoint) -> Float
- subscript(CGPoint) -> Float
- Displaying images
- func present(CGImage)

## Relationships
- NSObject
- CVarArg
- CustomDebugStringConvertible
- CustomStringConvertible
- Equatable
- Hashable
- NSCoding
- NSCopying
- NSObjectProtocol
- NSSecureCoding

## See Also
- Braille maps
- protocol AXBrailleMapRenderer

# AXBraille Map

## Overview

A braille map object represents a two-dimensional braille display that’s connected to the current Apple device. By specifying the dot patterns in the braille map, you can change the content the user experiences. To render the data from the braille map to the display, implement AXBrailleMapRenderer .

## Topics (Grouped)
### Creating a braille map
- [initcoder:NSCoder)](https://developer.apple.com/documentation/accessibility/axbraillemap/init(coder:)) — ?(

### Getting display dimensions
- [dimensions:CGSize](axbraillemapdimensions.md) — var; The number of pins in each dimension of the braille display.

### Accessing dots
- [setHeight(Float,at:CGPoint)](https://developer.apple.com/documentation/accessibility/axbraillemap/setheight(_:at:)) — func; Sets the height of an individual pin on the braille display.
- [height(at:CGPoint) ->Float](https://developer.apple.com/documentation/accessibility/axbraillemap/height(at:)) — func; Retrieves the height of an individual pin on the braille display.
- [(CGPoint) ->Float](https://developer.apple.com/documentation/accessibility/axbraillemap/subscript(_:)) — subscript; Accesses the height of an individual pin on the braille display.

### Displaying images
- [present(CGImage)](https://developer.apple.com/documentation/accessibility/axbraillemap/present(_:)) — func; Converts the data from the image you specify into the braille map.

### Inherits From
- [NSObject](https://developer.apple.com/documentation/ObjectiveC/NSObject-swift.class)

### Conforms To
- [CVarArg](https://developer.apple.com/documentation/Swift/CVarArg)
- [CustomDebugStringConvertible](https://developer.apple.com/documentation/Swift/CustomDebugStringConvertible)
- [CustomStringConvertible](https://developer.apple.com/documentation/Swift/CustomStringConvertible)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [NSCoding](https://developer.apple.com/documentation/Foundation/NSCoding)
- [NSCopying](https://developer.apple.com/documentation/Foundation/NSCopying)
- [NSObjectProtocol](https://developer.apple.com/documentation/ObjectiveC/NSObjectProtocol)
- [NSSecureCoding](https://developer.apple.com/documentation/Foundation/NSSecureCoding)

### Braille maps
- [AXBrailleMapRenderer](axbraillemaprenderer.md) — protocol; The interface for providing data for a braille map.

## Code Examples

```swift
class AXBrailleMap
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axbraillemap](https://developer.apple.com/documentation/accessibility/axbraillemap)*
