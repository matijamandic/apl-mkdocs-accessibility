# AXCustomContent.Importance

**Category:** Enumeration

**Platforms:** iOS 14.0+, iPadOS 14.0+, Mac Catalyst 14.0+, macOS 11.0+, tvOS 14.0+, visionOS 1.0+, watchOS 7.0+


## Overview

Objects that control the timing of content output.

## Declaration

```swift
enum Importance
```

## Details

## Topics
- Creating a content importance enumeration
- init?(rawValue: UInt)
- Setting content importance
- case `default`
- case high

## Relationships
- BitwiseCopyable
- Equatable
- Hashable
- RawRepresentable
- Sendable
- SendableMetatype

## See Also
- Defining custom content
- var label: String
- var attributedLabel: NSAttributedString
- var value: String
- var attributedValue: NSAttributedString
- var importance: AXCustomContent.Importance

- Accessibility
- AXCustomContent
- AXCustomContent.Importance

# AXCustom Content .Importance

## Topics (Grouped)
### Creating a content importance enumeration
- [initrawValue:UInt)](https://developer.apple.com/documentation/accessibility/axcustomcontent/importance-swift.enum/init(rawvalue:)) — ?(

### Setting content importance
- [`default`](axcustomcontentimportance-swiftenumdefault.md) — case; Output the content to the user on demand.
- [high](axcustomcontentimportance-swiftenumhigh.md) — case; Output the content to the user immediately.

### Conforms To
- [BitwiseCopyable](https://developer.apple.com/documentation/Swift/BitwiseCopyable)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [RawRepresentable](https://developer.apple.com/documentation/Swift/RawRepresentable)
- [Sendable](https://developer.apple.com/documentation/Swift/Sendable)
- [SendableMetatype](https://developer.apple.com/documentation/Swift/SendableMetatype)

### Defining custom content
- [label:String](axcustomcontentlabel.md) — var; A localized string that identifies the label for this content.
- [attributedLabel:NSAttributedString](axcustomcontentattributedlabel.md) — var; A localized attributed string that identifies the label for this content.
- [value:String](axcustomcontentvalue.md) — var; A localized string that provides a value for the label.
- [attributedValue:NSAttributedString](axcustomcontentattributedvalue.md) — var; A localized attributed string that provides a value for the label.
- [importance:AXCustomContent.Importance](axcustomcontentimportance-swiftproperty.md) — var; An object that determines when to output custom accessibility content.

## Code Examples

```swift
enum Importance
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axcustomcontent/importance-swift.enum](https://developer.apple.com/documentation/accessibility/axcustomcontent/importance-swift.enum)*
