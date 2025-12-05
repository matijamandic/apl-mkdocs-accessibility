# AXBrailleTable

**Category:** Class

**Platforms:** iOS 26.0+, iPadOS 26.0+, Mac Catalyst 26.0+, macOS 26.0+, tvOS 26.0+, visionOS 26.0+, watchOS 26.0+


## Overview

A rule for translating print text to Braille, and back-translating Braille to print text.

## Declaration

```swift
class AXBrailleTable
```

## Details

## Topics
- init?(identifier: String)
- var identifier: String
- var isEightDot: Bool
- var language: Locale.Language
- var locales: Set<Locale>
- var localizedName: String
- var localizedProviderName: String
- var providerIdentifier: String
- class func defaultTable(for: Locale) -> AXBrailleTable?
- class func languageAgnosticTables() -> Set<AXBrailleTable>
- class func supportedLocales() -> Set<Locale>
- class func tables(for: Locale) -> Set<AXBrailleTable>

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
- class AXBrailleTranslator
- class AXBrailleTranslationResult

# AXBraille Table

## Topics (Grouped)
### Initializers
- [initidentifier:String)](https://developer.apple.com/documentation/accessibility/axbrailletable/init(identifier:)) — ?(; Returns nil if there is no table with the given identifier.

### Instance Properties
- [identifier:String](axbrailletableidentifier.md) — var; A unique string that identifies this table.
- [isEightDot:Bool](axbrailletableiseightdot.md) — var; Returns true if this table makes use of eight dots as opposed to six dots.
- [language:Locale.Language](axbrailletablelanguage-3stsd.md) — var
- [locales:Set<Locale>](axbrailletablelocales.md) — var; All locales this table supports.
- [localizedName:String](axbrailletablelocalizedname.md) — var; The localized name of this table for user display.
- [localizedProviderName:String](axbrailletablelocalizedprovidername.md) — var; The localized name of the provider of this table for user display.
- [providerIdentifier:String](axbrailletableprovideridentifier.md) — var; The identifier of the provider of this table.

### Type Methods
- [funcdefaultTable(for:Locale) ->AXBrailleTable?](https://developer.apple.com/documentation/accessibility/axbrailletable/defaulttable(for:)) — class; The default table that provides translations for the given locale’s language. Returns nil if there is none.
- [funclanguageAgnosticTables() ->Set<AXBrailleTable>](https://developer.apple.com/documentation/accessibility/axbrailletable/languageagnostictables()) — class; All tables that are not specific to any language.
- [funcsupportedLocales() ->Set<Locale>](https://developer.apple.com/documentation/accessibility/axbrailletable/supportedlocales()) — class; All locales supported by existing tables.
- [functables(for:Locale) ->Set<AXBrailleTable>](https://developer.apple.com/documentation/accessibility/axbrailletable/tables(for:)) — class; All tables that provide translations for the given locale’s language.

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
- [AXBrailleTranslator](axbrailletranslator.md) — class; Translates print text to Braille and Braille to print text according to the given Braille table.
- [AXBrailleTranslationResult](axbrailletranslationresult.md) — class; The result of translation or back-translation.

## Code Examples

```swift
class AXBrailleTable
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axbrailletable](https://developer.apple.com/documentation/accessibility/axbrailletable)*
