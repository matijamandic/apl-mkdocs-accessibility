# AXBrailleTranslationResult

**Category:** Class

**Platforms:** iOS 26.0+, iPadOS 26.0+, Mac Catalyst 26.0+, macOS 26.0+, tvOS 26.0+, visionOS 26.0+, watchOS 26.0+


## Overview

The result of translation or back-translation.

## Declaration

```swift
class AXBrailleTranslationResult
```

## Details

## Topics
- var resultString: String
- func inputIndex(forResultIndex: String.Index) -> String.Index?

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

## See Also
- Braille
- API ReferenceBraille displays
- class AXBrailleTable
- class AXBrailleTranslator

- Accessibility
- AXBrailleTranslationResult

# AXBraille Translation Result

## Topics (Grouped)
### Instance Properties
- [resultString:String](axbrailletranslationresultresultstring.md) — var; The resulting string after translation or back-translation.

### Instance Methods
- [inputIndex(forResultIndex:String.Index) ->String.Index?](https://developer.apple.com/documentation/accessibility/axbrailletranslationresult/inputindex(forresultindex:)) — func; Maps a location in the resultString to where it came from in the input string.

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

### Braille
- [Braille displays](braille-displays.md) — API Reference; Display a graphical representation of images, icons, data, and more on a two-dimensional braille display.
- [AXBrailleTable](axbrailletable.md) — class; A rule for translating print text to Braille, and back-translating Braille to print text.
- [AXBrailleTranslator](axbrailletranslator.md) — class; Translates print text to Braille and Braille to print text according to the given Braille table.

## Code Examples

```swift
class AXBrailleTranslationResult
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axbrailletranslationresult](https://developer.apple.com/documentation/accessibility/axbrailletranslationresult)*
