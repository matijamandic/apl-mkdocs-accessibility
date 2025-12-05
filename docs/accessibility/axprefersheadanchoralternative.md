# AXPrefersHeadAnchorAlternative()

**Category:** Function

**Platforms:** visionOS 1.0–2.0Deprecated


## Overview

Returns a Boolean value that indicates the person’s preference for content that follows their head position.

## Declaration

```swift
@backDeployed(before: visionOS 2.0)
func AXPrefersHeadAnchorAlternative() -> Bool
```

## Details

## See Also
- Deprecated
- func AXAnimatedImagesEnabled() -> Bool
- func AXPrefersHorizontalTextLayout() -> Bool

- Accessibility
- AXPrefersHeadAnchorAlternative() Deprecated

# AXPrefers Head Anchor Alternative()

## Return Value

true if the person doesn’t want content anchored to their head position, or false if anchoring content to the head position is acceptable.

## Discussion

On Apple Vision Pro, apps can create a heads-up display effect by setting up content to follow the person’s head position. This effect allows the content to remain in the same position, no matter where the person looks. However, some assistive technologies are incompatible with this type of content. For example, a technology might use the person’s head movements to control the current selection. Anchoring content to the head position prevents affected technologies from interacting with that content.

If your app contains head-anchored content, call this function before you display that content. If the function returns true , find alternate ways to display your content. For example, display it in a regular window.

## Topics (Grouped)
### Deprecated
- [AXAnimatedImagesEnabled() ->Bool](https://developer.apple.com/documentation/accessibility/axanimatedimagesenabled()) — func; Returns a Boolean value that indicates whether the system setting for Animated Images is on.
- [AXPrefersHorizontalTextLayout() ->Bool](https://developer.apple.com/documentation/accessibility/axprefershorizontaltextlayout()) — func; Returns a Boolean value that indicates whether the system setting for Prefer Horizontal Text is on.

## Code Examples

```swift
@backDeployed(before: visionOS 2.0)
func AXPrefersHeadAnchorAlternative() -> Bool
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axprefersheadanchoralternative()](https://developer.apple.com/documentation/accessibility/axprefersheadanchoralternative())*
