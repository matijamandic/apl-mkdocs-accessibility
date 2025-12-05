# Customized accessibility content

**Category:** API Collection


## Overview

Customize your apps to deliver accessibility information to your users in measured portions as they need it.

## Details

## Topics
- Custom accessibility content
- class AXCustomContent
- protocol AXCustomContentProvider
- typealias AXCustomContentReturnBlock

## See Also
- Features
- API ReferenceAudio graphs
- API ReferenceHearing device support
- func AXNameFromColor(CGColor) -> String

- Accessibility
- Accessibility API
- Customized accessibility content

## Overview

The Custom Content API is useful for delivering accessibility information from complex data sets to your users in measured portions. Using this API allows you to leverage assistive technologies to present only the accessible content your app’s users need, when they need it.

For example, in a photography app, you may want the user to know the date, time, orientation, and shutter speed for a photo. However, the user might not always need that complete set of information. Using the custom content provider in your app lets the user experience the content in way that’s more appropriate for an assistive technology.

## Topics (Grouped)
### Custom accessibility content
- [AXCustomContent](axcustomcontent.md) — class; Objects that define custom content and the timing of its output.
- [AXCustomContentProvider](axcustomcontentprovider.md) — protocol; The interface for customizing the accessibility content.
- [AXCustomContentReturnBlock](axcustomcontentreturnblock.md) — typealias

### Features
- [Audio graphs](audio-graphs.md) — API Reference; Define an accessible representation of your chart for VoiceOver to generate an audio graph.
- [Hearing device support](hearing-device-support.md) — API Reference; Access information about paired hearing aid devices and streaming status.
- [AXNameFromColor(CGColor) ->String](https://developer.apple.com/documentation/accessibility/axnamefromcolor(_:)) — func; Returns a localized description of the color to use in accessibility attributes.

---

*Source: [https://developer.apple.com/documentation/accessibility/customized-accessibility-content](https://developer.apple.com/documentation/accessibility/customized-accessibility-content)*
