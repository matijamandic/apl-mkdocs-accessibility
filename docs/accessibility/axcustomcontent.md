# AXCustomContent

**Category:** Class

**Platforms:** iOS 14.0+, iPadOS 14.0+, Mac Catalyst 14.0+, macOS 11.0+, tvOS 14.0+, visionOS 1.0+, watchOS 7.0+


## Overview

Objects that define custom content and the timing of its output.

## Declaration

```swift
class AXCustomContent
```

## Details

## Topics
- Creating custom content
- convenience init(attributedLabel: NSAttributedString, attributedValue: NSAttributedString)
- convenience init(label: String, value: String)
- init?(coder: NSCoder)
- Defining custom content
- var label: String
- var attributedLabel: NSAttributedString
- var value: String
- var attributedValue: NSAttributedString
- var importance: AXCustomContent.Importance
- enum Importance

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
- Custom accessibility content
- protocol AXCustomContentProvider
- typealias AXCustomContentReturnBlock

# AXCustom Content

## Overview

An AXCustomContent object contains the accessibility strings for the labels you apply to your accessibility content. Combine them with the AXCustomContentProvider protocol to allow your users to experience the content in a more appropriate manner for each assistive technology.

## Topics (Grouped)
### Creating custom content
- [init(attributedLabel:NSAttributedString,attributedValue:NSAttributedString)](https://developer.apple.com/documentation/accessibility/axcustomcontent/init(attributedlabel:attributedvalue:)) — convenience; Creates new custom content with an attributed string and attributed value.
- [init(label:String,value:String)](https://developer.apple.com/documentation/accessibility/axcustomcontent/init(label:value:)) — convenience; Creates new custom content with a label and value.
- [initcoder:NSCoder)](https://developer.apple.com/documentation/accessibility/axcustomcontent/init(coder:)) — ?(

### Defining custom content
- [label:String](axcustomcontentlabel.md) — var; A localized string that identifies the label for this content.
- [attributedLabel:NSAttributedString](axcustomcontentattributedlabel.md) — var; A localized attributed string that identifies the label for this content.
- [value:String](axcustomcontentvalue.md) — var; A localized string that provides a value for the label.
- [attributedValue:NSAttributedString](axcustomcontentattributedvalue.md) — var; A localized attributed string that provides a value for the label.
- [importance:AXCustomContent.Importance](axcustomcontentimportance-swiftproperty.md) — var; An object that determines when to output custom accessibility content.
- [Importance](axcustomcontentimportance-swiftenum.md) — enum; Objects that control the timing of content output.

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

### Custom accessibility content
- [AXCustomContentProvider](axcustomcontentprovider.md) — protocol; The interface for customizing the accessibility content.
- [AXCustomContentReturnBlock](axcustomcontentreturnblock.md) — typealias

## Code Examples

```swift
class AXCustomContent
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axcustomcontent](https://developer.apple.com/documentation/accessibility/axcustomcontent)*
