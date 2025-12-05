# Accessibility API

**Category:** API Collection


## Overview

Browse API in the Accessibility framework.

## Details

## Topics
- System settings
- struct AccessibilitySettings
- Notifications
- enum AccessibilityNotification
- struct AccessibilityTechnology
- static let automation: AccessibilityTechnology
- static let fullKeyboardAccess: AccessibilityTechnology
- static let hoverText: AccessibilityTechnology
- static let speakScreen: AccessibilityTechnology
- static let switchControl: AccessibilityTechnology
- static let voiceControl: AccessibilityTechnology
- static let voiceOver: AccessibilityTechnology
- static let zoom: AccessibilityTechnology
- class AccessibilityRequest
- Features
- API ReferenceCustomized accessibility content
- API ReferenceAudio graphs
- API ReferenceHearing device support
- func AXNameFromColor(CGColor) -> String
- Braille
- API ReferenceBraille displays
- class AXBrailleTable
- class AXBrailleTranslator
- class AXBrailleTranslationResult
- Math expressions
- class AXMathExpressionNumber
- class AXMathExpressionIdentifier
- class AXMathExpressionOperator
- class AXMathExpressionText
- class AXMathExpressionFenced
- class AXMathExpressionRow
- class AXMathExpressionTable
- class AXMathExpressionTableCell
- class AXMathExpressionTableRow
- class AXMathExpressionUnderOver
- class AXMathExpressionSubSuperscript
- class AXMathExpressionFraction
- class AXMathExpressionMultiscript
- class AXMathExpressionRoot
- class AXMathExpression
- protocol AXMathExpressionProvider
- Override sessions
- class AXFeatureOverrideSession
- class AXFeatureOverrideSessionManager
- struct Options
- let AXFeatureOverrideSessionErrorDomain: String
- struct AXFeatureOverrideSessionError
- enum Code
- com.apple.developer.accessibility.merchant-api-control
- Deprecated
- func AXAnimatedImagesEnabled() -> Bool
- func AXPrefersHeadAnchorAlternative() -> Bool
- func AXPrefersHorizontalTextLayout() -> Bool

- Accessibility
- Accessibility API

## Overview

While many Apple frameworks provide built-in accessibility support, the Accessibility framework defines API for supporting additional accessibility features across multiple platforms. The Accessibility framework includes API that enable you to:

- Respond to changes in Accessibility system settings
- Post accessibility notifications
- Define an accessible representation of your chart to support audio graphs
- Interact with hardware such as braille displays and hearing devices
- Generate a localized description of a color

## Topics (Grouped)
### System settings
- [AccessibilitySettings](accessibilitysettings.md) — struct; A structure for working with accessibility system settings.

### Notifications
- [AccessibilityNotification](accessibilitynotification.md) — enum; Types of accessibility notifications that an app can post.

### Assistive technologies
- [AccessibilityTechnology](accessibilitytechnology.md) — struct
- [letautomation:AccessibilityTechnology](accessibilitytechnologyautomation.md) — static
- [letfullKeyboardAccess:AccessibilityTechnology](accessibilitytechnologyfullkeyboardaccess.md) — static
- [lethoverText:AccessibilityTechnology](accessibilitytechnologyhovertext.md) — static
- [letspeakScreen:AccessibilityTechnology](accessibilitytechnologyspeakscreen.md) — static
- [letswitchControl:AccessibilityTechnology](accessibilitytechnologyswitchcontrol.md) — static
- [letvoiceControl:AccessibilityTechnology](accessibilitytechnologyvoicecontrol.md) — static
- [letvoiceOver:AccessibilityTechnology](accessibilitytechnologyvoiceover.md) — static
- [letzoom:AccessibilityTechnology](accessibilitytechnologyzoom.md) — static
- [AccessibilityRequest](accessibilityrequest.md) — class

### Features
- [Customized accessibility content](customized-accessibility-content.md) — API Reference; Customize your apps to deliver accessibility information to your users in measured portions as they need it.
- [Audio graphs](audio-graphs.md) — API Reference; Define an accessible representation of your chart for VoiceOver to generate an audio graph.
- [Hearing device support](hearing-device-support.md) — API Reference; Access information about paired hearing aid devices and streaming status.
- [AXNameFromColor(CGColor) ->String](https://developer.apple.com/documentation/accessibility/axnamefromcolor(_:)) — func; Returns a localized description of the color to use in accessibility attributes.

### Braille
- [Braille displays](braille-displays.md) — API Reference; Display a graphical representation of images, icons, data, and more on a two-dimensional braille display.
- [AXBrailleTable](axbrailletable.md) — class; A rule for translating print text to Braille, and back-translating Braille to print text.
- [AXBrailleTranslator](axbrailletranslator.md) — class; Translates print text to Braille and Braille to print text according to the given Braille table.
- [AXBrailleTranslationResult](axbrailletranslationresult.md) — class; The result of translation or back-translation.

### Math expressions
- [AXMathExpressionNumber](axmathexpressionnumber.md) — class
- [AXMathExpressionIdentifier](axmathexpressionidentifier.md) — class
- [AXMathExpressionOperator](axmathexpressionoperator.md) — class
- [AXMathExpressionText](axmathexpressiontext.md) — class
- [AXMathExpressionFenced](axmathexpressionfenced.md) — class
- [AXMathExpressionRow](axmathexpressionrow.md) — class
- [AXMathExpressionTable](axmathexpressiontable.md) — class
- [AXMathExpressionTableCell](axmathexpressiontablecell.md) — class
- [AXMathExpressionTableRow](axmathexpressiontablerow.md) — class
- [AXMathExpressionUnderOver](axmathexpressionunderover.md) — class
- [AXMathExpressionSubSuperscript](axmathexpressionsubsuperscript.md) — class
- [AXMathExpressionFraction](axmathexpressionfraction.md) — class
- [AXMathExpressionMultiscript](axmathexpressionmultiscript.md) — class
- [AXMathExpressionRoot](axmathexpressionroot.md) — class
- [AXMathExpression](axmathexpression.md) — class
- [AXMathExpressionProvider](axmathexpressionprovider.md) — protocol

### Override sessions
- [AXFeatureOverrideSession](axfeatureoverridesession.md) — class; A token object that represents an override session held by your app.
- [AXFeatureOverrideSessionManager](axfeatureoverridesessionmanager.md) — class; A manager class to begin and end accessibility feature override sessions. Multiple override sessions are reconciled by combining the requests, preferring feature enablement. Ending all sessions restores the prior state of Accessibility feature enablement. Your app must be entitled with com.apple.developer.accessibility.merchant-api-control.
- [Options](axfeatureoverridesessionoptions.md) — struct; Options indicating which Accessibility features will be turned on or off when an override session is held by your app.
- [AXFeatureOverrideSessionErrorDomain:String](axfeatureoverridesessionerrordomain.md) — let
- [AXFeatureOverrideSessionError](axfeatureoverridesessionerror-swiftstruct.md) — struct
- [Code](axfeatureoverridesessionerror-swiftstructcode.md) — enum
- [com.apple.developer.accessibility.merchant-api-control](https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.developer.accessibility.merchant-api-control)

### Deprecated
- [AXAnimatedImagesEnabled() ->Bool](https://developer.apple.com/documentation/accessibility/axanimatedimagesenabled()) — func; Returns a Boolean value that indicates whether the system setting for Animated Images is on.
- [AXPrefersHeadAnchorAlternative() ->Bool](https://developer.apple.com/documentation/accessibility/axprefersheadanchoralternative()) — func; Returns a Boolean value that indicates the person’s preference for content that follows their head position.
- [AXPrefersHorizontalTextLayout() ->Bool](https://developer.apple.com/documentation/accessibility/axprefershorizontaltextlayout()) — func; Returns a Boolean value that indicates whether the

---

*Source: [https://developer.apple.com/documentation/accessibility/accessibility-api](https://developer.apple.com/documentation/accessibility/accessibility-api)*
