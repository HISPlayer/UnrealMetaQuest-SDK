# Download Video Content for Offline Playback

The HISPlayer Meta Quest SDK for Unreal supports downloading video content for offline playback.
The download functions are Blueprint nodes of the **HISPlayer** category, so they can be called from any Blueprint (an actor, a widget, a Game Instance...). The downloader is application-wide: it is not tied to a stream index and it does not need a player or a level with `BP_HISPlayer`.

### Set Up the Downloader

It is necessary to call **HISPlayer Setup Downloader** before calling any other download node. This node initializes everything required to use the HISPlayer download functions. Pass the license key that is associated with the SDK, the same one used by the player (see [License Key](./setup-guide.md#license-key)).

The sample project shows a complete download flow in the content list menu (**Content > HISPlayerResources > UI > ContentList**):
* `BP_Menu` calls **HISPlayer Setup Downloader** with its **License Key** variable. If you received a license key from HISPlayer, set it as the value of that variable.
* Each row of the content list (`WBP_ContentItem`) has a **Download** button. Depending on the row's **Download Mode** (*Adaptive* or *Progressive*) and its DRM settings, it calls **HISPlayer Download Adaptive Stream**, **HISPlayer Download Adaptive Stream With DRM** or **HISPlayer Download Progressive**.

<!-- Blueprint screenshot (Setup Downloader + Download node) can be added here, e.g. ./images/download-blueprint.png -->

## Download Video Content

There are three download nodes. **HISPlayer Download Adaptive Stream** downloads adaptive streaming content such as HLS and DASH, and **HISPlayer Download Adaptive Stream With DRM** downloads Widevine DRM protected adaptive streaming content. **HISPlayer Download Progressive** downloads progressive files.

The content URL is also the download identifier: use the same URL to play, track or remove the download.

### Adaptive Video Content (HLS, DASH) Download
Adaptive content downloading supports both non-DRM and Widevine DRM content.
Adaptive streaming content is composed of several different bitrate tracks. The downloaded content will include only one bitrate track because the content will be played locally.

The **mimeType** parameter is optional (for example `application/x-mpegURL` or `application/dash+xml`). When it is left empty, the MIME type is inferred from the URL.

#### Select a Bitrate Track
With the **maxWidth** and **maxHeight** parameters, you can specify the track to download. The SDK will internally select the highest bitrate track that meets your **maxWidth** and **maxHeight** values. A value of 0 means no limit, so the highest bitrate track is downloaded.

#### Download Widevine DRM Content
Use **HISPlayer Download Adaptive Stream With DRM** to download Widevine DRM content. Together with the content, the SDK acquires an offline licence from the license server, so the content can be played later without a network connection. Pass the **keyServerURI** of the license server and, if the server needs them, the **tokenKey** and **tokenValue** of the license request header.

The **useDRML1** parameter selects the Widevine security level of the offline licence: `true` for the device default level (L1), `false` to force L3. Pass the same value used for online playback of the content.
* **L1**: the content is played offline through the [XR Video Layer](./xr-video-layer.md). The SDK selects the protected layer automatically for content downloaded with L1.
* **L3**: the content can be played offline with or without the XR Video Layer.

> [!NOTE]
> Widevine L1 offline licences are not restored reliably on some devices, Meta Quest included. On these devices, set **useDRML1** to `false` (L3) for downloads.

A content URL can hold only one download. If you download the same URL again, for example with another security level, the new download replaces the existing one.

#### Select Audio and Subtitle Tracks
Content can include multiple audio and subtitle tracks.
With the **audioLanguages** and **subtitleLanguages** parameters, you can specify which tracks will be downloaded.
Each parameter accepts a comma-separated list of language tags. For example, if the content includes English, Korean, and French audio tracks and you want to download only the English and Korean tracks, you can set **audioLanguages** to `"en,ko"`. If you want to download all tracks, leave the parameter empty or set it to `"ALL"`.

### Progressive Video Content Download
The **HISPlayer Download Progressive** node downloads a progressive file (for example, an MP4) for offline playback.

## Track the Download

Downloads run in the background. To show their progress in the UI, poll these nodes, for example with a timer:
* **HISPlayer Get Download State**: the state of the download as an integer (`0` Queued, `1` Stopped, `2` Downloading, `3` Completed, `4` Failed, `5` Removing, `7` Restarting), or `-1` if there is no download for the URL.
* **HISPlayer Get Download Percent**: the progress from 0 to 100, or `-1` if it is unknown.

**HISPlayer Setup Downloader** and the download nodes check the license key in the background. Poll **HISPlayer Get Downloader Error** after calling them: it returns the `HISPlayerError` code of the last license error (for example `3` License not found, or `99` Network failed), or `-1` if there was none. Reading the error clears it. These errors are reported only to the downloader: they do not close any player.

## Manage Downloaded Content
All downloaded content is identified by its content URL.
Downloaded files are stored in the local application's cache folder.
Therefore, if the application is uninstalled, all downloaded contents are removed as well.

The following nodes manage downloaded content:
* **HISPlayer Get Completed Downloads**: the URLs of all completed downloads.
* **HISPlayer Remove Download**: removes one download. If the download has an offline DRM licence, the licence is released as well.
* **HISPlayer Clear All Downloads**: removes every download.
* **HISPlayer Sync Downloads**: removes the download records whose files are missing on the device.

**HISPlayer Remove Download** and **HISPlayer Clear All Downloads** do not need the license server, so they also work without a network connection.
Please refer to the [**HISPlayer API**](./hisplayer-api.md#offline-download-functions) for more details.

## Offline Playback

When playing content, the SDK internally checks whether the content has already been downloaded. No extra node is needed: open the player with the same URL used for the download. If the content is available locally, it will play in offline mode. For partially downloaded content, the player will utilize the locally downloaded segments and seamlessly switch to streaming for any missing segments.

Downloaded Widevine DRM content is played with the offline licence stored at download time, at the security level selected for that download (L1 or L3).

Without a network connection, the license key can't be checked online. Downloaded content can still be played, under the license granted by the last successful online check of the license key; content that has not been downloaded can't be played.
