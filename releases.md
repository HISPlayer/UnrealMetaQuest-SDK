# HISPlayer Meta Quest SDK Release Notes

### Version 3.1.0
##### December 11, 2026
- [**Added**] Download and offline playback support for HLS/DASH, DRM, Progressive Download contents.
- [**Added**] SetLogLevel API to set the HISPlayer log level.
- [**Improvement**] Improvement of software robustness.

### Version 3.0.0
##### Oct 27, 2026
- [**Added**] HISPlayerXRLayerProperties to support DRM Level 1 and direct rendering improvement to Android surface.

### Version 2.13.0
##### September 18, 2026
- [**Added**] Ambisonic support.
- [**Added**] ChangeVideoContent API support for Windows and MacOS editors.
- [**Added**] HISPlayerError type to identify the errors reported by the SDK.
- [**Improvement**] Improved stability when closing playback on Meta Quest.
- [**Improvement**] Improved the error handling system.

### Version 2.12.0
##### July 31, 2026
- [**Added**] Support for Unreal Engine 5.8.
- [**Improvement**] Improved AutoPlay behavior to ensure it is consistently applied when disabled during playback initialization.
- [**Improvement**] Improved video texture color space handling to ensure correct brightness levels across Editor platforms.

### Version 2.11.0.4
##### May 28, 2026
- [**Improvement**] Adapted for OpenXR compatibility on Unreal Engine versions 5.5, 5.6, and 5.7.
- [**Improvement**] Improved stereoscopic video quality for right eye.

### Version 2.11.0.3
##### May 12, 2026
- [**Improvement**] Enhanced ABR playback rendering to ensure video textures are updated correctly when stream resolution changes.
- [**Improvement**] Updated plugin content naming to follow Unreal Engine naming conventions.

### Version 2.11.0.2
##### April 23, 2026
- [**Improvement**] Improved stability of multi streams initialization.
- [**Improvement**] Enhanced multi streams synchronization feature stability and accuracy, removing the need to wait for video initialization.
- [**Improvement**] Extended stream synchronization to playback control actions, ensuring synchronized streams respond consistently to Play, Pause, Seek and Stop.
- [**Improvement**] Optimized Android packaging with Shipping configuration.

### Version 2.11.0.1
##### March 31, 2026
- [**Added**] Support for Unreal Engine 5.7.
- [**Added**] Support for stereoscopic video playback in Side-by-Side and Top-Bottom formats.
- [**Added**] SynchronizeMultiStreams API to enable synchronization between streams with optional time offset.
- [**Added**] StopSynchronization API to stop all active stream synchronization.

### Version 2.9.0.5
##### November 20, 2025
- [**Improvement**] Improved Vulkan rendering when Vulkan validation layer is enabled.

### Version 2.9.0.4
##### November 17, 2025
- [**Added**] Support for Unreal Engine 5.6.

### Version 2.9.0.3
##### October 22, 2025
- [**Improvement**] Optimized performance when taking off and putting back on the Meta Quest device.

### Version 2.9.0.2
##### June 24, 2025
- [**Improvement**] Initial release of HISPlayer Meta Quest SDK for UE 5.5 with optimized video rendering performance with Vulkan.
