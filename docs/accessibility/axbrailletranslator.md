# AXBrailleTranslator

**Category:** Class

**Platforms:** iOS 26.0+, iPadOS 26.0+, Mac Catalyst 26.0+, macOS 26.0+, tvOS 26.0+, visionOS 26.0+, watchOS 26.0+


## Overview

Translates print text to Braille and Braille to print text according to the given Braille table.

## Declaration

```swift
class AXBrailleTranslator
```

## Details

## Topics
- init(brailleTable: AXBrailleTable)
- func backTranslateBraille(String) -> AXBrailleTranslationResult
- func translatePrintText(String) -> AXBrailleTranslationResult

## Relationships
- NSObject
- CVarArg
- CustomDebugStringConvertible
- CustomStringConvertible
- Equatable
- Hashable
- NSObjectProtocol

## See Also
- Braille
- API ReferenceBraille displays
- class AXBrailleTable
- class AXBrailleTranslationResult

# AXBraille Translator

## Topics (Grouped)
### Initializers
- [initbrailleTable:AXBrailleTable)](https://developer.apple.com/documentation/accessibility/axbrailletranslator/init(brailletable:)) — (

### Instance Methods
- [backTranslateBraille(String) ->AXBrailleTranslationResult](https://developer.apple.com/documentation/accessibility/axbrailletranslator/backtranslatebraille(_:)) — func; Input Braille should use the unicode Braille characters (0x2800-0x28FF).
- [translatePrintText(String) ->AXBrailleTranslationResult](https://developer.apple.com/documentation/accessibility/axbrailletranslator/translateprinttext(_:)) — func; Output Braille uses the unicode Braille characters (0x2800-0x28FF).

### Inherits From
- [NSObject](https://developer.apple.com/documentation/ObjectiveC/NSObject-swift.class)

### Conforms To
- [CVarArg](https://developer.apple.com/documentation/Swift/CVarArg)
- [CustomDebugStringConvertible](https://developer.apple.com/documentation/Swift/CustomDebugStringConvertible)
- [CustomStringConvertible](https://developer.apple.com/documentation/Swift/CustomStringConvertible)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [NSObjectProtocol](https://developer.apple.com/documentation/ObjectiveC/NSObjectProtocol)

### Braille
- [Braille displays](braille-displays.md) — API Reference; Display a graphical representation of images, icons, data, and more on a two-dimensional braille display.
- [AXBrailleTable](axbrailletable.md) — class; A rule for translating print text to Braille, and back-translating Braille to print text.
- [AXBrailleTranslationResult](axbrailletranslationresult.md) — class; The result of translation or back-translation.

## Code Examples

```swift
class AXBrailleTranslator
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axbrailletranslator](https://developer.apple.com/documentation/accessibility/axbrailletranslator)*
