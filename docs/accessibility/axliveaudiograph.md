# AXLiveAudioGraph

**Category:** Class

**Platforms:** iOS 15.0+, iPadOS 15.0+, Mac Catalyst 15.0+, macOS 12.0+, tvOS 15.0+, visionOS 1.0+, watchOS 8.0+


## Overview

An object that represents an audio graph for a live-updating, continuous data series for VoiceOver.

## Declaration

```swift
class AXLiveAudioGraph
```

## Details

## Topics
- Controlling playback
- class func start()
- class func stop()
- Configuring pitch
- class func updateValue(Double)

## Relationships
- NSObject
- CVarArg
- CustomDebugStringConvertible
- CustomStringConvertible
- Equatable
- Hashable
- NSObjectProtocol

# AXLive Audio Graph

## Overview

Use AXLiveAudioGraph to interact with an ongoing, continuous stream of data that updates with new data in real time.

## Topics (Grouped)
### Controlling playback
- [funcstart()](https://developer.apple.com/documentation/accessibility/axliveaudiograph/start()) — class; Begins the live audio graph session.
- [funcstop()](https://developer.apple.com/documentation/accessibility/axliveaudiograph/stop()) — class; Ends the live audio graph session.

### Configuring pitch
- [funcupdateValue(Double)](https://developer.apple.com/documentation/accessibility/axliveaudiograph/updatevalue(_:)) — class; Sets the pitch of the audio graph’s tone.

### Inherits From
- [NSObject](https://developer.apple.com/documentation/ObjectiveC/NSObject-swift.class)

### Conforms To
- [CVarArg](https://developer.apple.com/documentation/Swift/CVarArg)
- [CustomDebugStringConvertible](https://developer.apple.com/documentation/Swift/CustomDebugStringConvertible)
- [CustomStringConvertible](https://developer.apple.com/documentation/Swift/CustomStringConvertible)
- [Equatable](https://developer.apple.com/documentation/Swift/Equatable)
- [Hashable](https://developer.apple.com/documentation/Swift/Hashable)
- [NSObjectProtocol](https://developer.apple.com/documentation/ObjectiveC/NSObjectProtocol)

## Code Examples

```swift
class AXLiveAudioGraph
```

---

*Source: [https://developer.apple.com/documentation/accessibility/axliveaudiograph](https://developer.apple.com/documentation/accessibility/axliveaudiograph)*
