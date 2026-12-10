# Screen sharing example (iOS)

This example shows how to add screen sharing to an app that uses the Jitsi Meet iOS SDK.
For a description of the code, see [Screen Sharing integration](https://jitsi.github.io/handbook/docs/dev-guide/dev-guide-ios-sdk#screen-sharing-integration) in the iOS SDK guide.

## Before you build

The app and the Broadcast Upload Extension share data through an app group.
App group IDs and bundle IDs are unique across all Apple developer teams.
So you cannot sign the example with the IDs in this repository.
Before you build, change these values to your own:

1. In Xcode, set **Team** for the `JitsiSDKScreenSharingTest` and `Broadcast Extension` targets.
2. Change the bundle IDs of the two targets.
3. Register your own app group, and select it for both targets in **Signing & Capabilities > App Groups**.
4. Set the same app group in these places:
   - `RTCAppGroupIdentifier` in `JitsiSDKScreenSharingTest/Info.plist`
   - `appGroupIdentifier` in `Broadcast Extension/SampleHandler.swift`
5. Set `RTCScreenSharingExtension` in `JitsiSDKScreenSharingTest/Info.plist` to the bundle ID of the `Broadcast Extension` target.

Screen sharing does not work in the iOS Simulator. Use a physical device.
