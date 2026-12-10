# HISPlayer API

## Public API
The following public APIs are provided by **HISPlayerTypes**.

* **enum class HISPlayerStatus**: The different status in which the stream can be settled:
  * **NONE**
  * **CLOSE**: The stream is closed.
  * **STOP**: The content is stopped.
  * **PLAY**: The content is playing.
  * **PAUSE**: The content is paused.

* **enum class EHISPlayerXRLayerShape**: The Shape of XR Video Layer:
  * **Quad**: Quad.
  * **Equirect360**: Equirect with 360 degrees.
  * **Equirect180**: Equirect with 180 degrees.

* **enum class HISPlayerStereoFormat**: The Video Stereo Format:
  * **None**: Mono.
  * **TopBottom**: Top Bottom format.
  * **SideBySide**: Side By Side format.  

* **enum class EHISPlayerXRLayerPlacement**: The Order of XR Layer Render:
  * **Overlay**: Right after the projection layer (from index 1), before the engine's stereo layers, so stereo layers draw over the video.
  * **Underlay**: Before the projection layer (from index 0).
   
* **enum class HISPlayerLogLevel**: The different log levels. The log levels are accumulative, meaning that, when a higher log level is choosen, the logs of lower levels will also be displayed. For example: If Error level is choosen, only Error logs will be displayed. If Debug level is choosen; Debug, Info, Warning and Error messages will be displayed:
  * **DEBUG**: Logs messages useful for debugging and troubleshooting purposes, typically only visible during development.
  * **INFO**: Provides general informational messages about the application's execution.
  * **WARNING**: Indicates potential issues or situations that may require attention.
  * **ERROR**: Indicates critical errors that may prevent the application from functioning correctly.
  * **NONE** : No log messages will appear.

* **struct FHISPlayerPlaybackProperties**: Use these properties to change the playback’s behavior from the editor.
  * **bool bAutoplay**: The content will automatically play after buffering is complete.
  * **bool bLooping**: The content will automatically loop after it ends.
  * **bool bMute**: The content audio will be muted.

* **struct FHISPlayerXRLayerProperties**: Use these properties to setup XR Layer's properties.
  * **bool Enable**: Whether this instance outputs through an XR layer. When off, the texture path is used.
  * **EHISPlayerXRLayerShape Shape**: The shape of output video. Quad, Equirect 360, Equirect 180
  * **EHISPlayerXRLayerPlacement Placement**: The order of XR Video Layer. Overlay or Underlay.  
  * **bool bMatchVideoAspect**: Quad only. Shrinks the quad inside the screen area to the aspect ratio of one eye of the video.

* **public class UDelegateManager**: Use this delegate to receive the different HISPlayer events.
  * **OnLoading**: The content starts loading.
    * **Param1**: Stream's index.
  * **OnPlay**: The content starts playing.
    * **Param1**: Stream's index.
  * **OnPause**: The content pauses.
    * **Param1**: Stream's index.
  * **OnStop**: The content stops.
    * **Param1**: Stream's index.
  * **OnEndContent**: The content ends.
    * **Param1**: Stream's index.
  * **OnTrackChanged**: The track of the stream has changed. 
    * **Param1**: Stream's index.
  * **OnInitComplete**: The stream has finished loading process, and its ready to start playing. *(SDK v2.3.0 and above)*
    * **Param1**: Stream's index.
  * **OnSeekComplete**: The stream has finished loading process, and its ready to start playing. *(SDK v2.3.0 and above)*
    * **Param1**: Stream's index. 
<p align="center">
<img src="./images/blueprint-example.png">
</p>

* **public struct HISPlayerTrack** *(SDK v2.3.0 and above)*:
  * **string id**: Id of the track.
  * **int bitrate**: Bitrate of the track in bits per second.
  * **int width**: Width of the track.
  * **int framerate**: Framerate of the track in frames per second.

## Functions
Use the following UFunctions in your blueprint or script to make your custom HISPlayer implementation.

#### static void SetLogLevel(HISPlayerLogLevel logLevel) // HISPlayer Set Log Level
Set the HISPlayer log level. Messages below the selected level are not printed, and `NONE` disables all log messages.
It can be called at any time, and it does not require `BeginPlay`.
  * **Param1**: The log level. See `HISPlayerLogLevel`.

#### static void BeginPlay(int numStreams) // HISPlayer BeginPlay
Pre-initialize HISPlayer. You must call this function on BeginPlay before the SetUp.
  * **Param1**: The number of streams to instantiate.

#### static void EnableXRVideoLayer(int streamIndex, AActor* TargetActor, const FHISPlayerXRLayerProperties& Properties, HISPlayerStereoFormat StereoFormat) // HISPlayer Enable XR Video Layer
Setup HISPlayer XR Layer which outputs the stream through XR Layer.
Call it after `BeginPlay` and before `Setup` of the same stream. Does nothing when Properties.Enable is off or this API is not called.
  * **Param1**: Stream index.
  * **Param2**: Target XR Video Layer Actor.
  * **Param3**: XR Video Layer Properties.
  * **Param4**: Video stereo format.

#### static void Setup(int streamIndex, UTexture2D*& outputTexture) // HISPlayer Setup
Initialize HISPlayer. It creates a texture in runtime internally.
  * **Param1**: Stream index.
  * **Param2**: Result texture reference.

#### static int OpenPlayer(int streamIndex, const FString& url) // HISPlayer Open Player
Start HISPlayer. A valid URL must be passed as parameter.
  * **Param1**: Stream index.
  * **Param2**: Video URL.
  * **Return**: 0 on success.

#### static int OpenPlayerWithDRM(int streamIndex, const FString& url, const FString& keyServerUri, const FString& tokenHeader, const FString& tokenValue) // HISPlayer Open Player With DRM
Start HISPlayer. A valid URL and Key Server URI must be passed as parameter. In the case of using DRM Token, a valid Token Header and Token Value must be passed as well.
  * **Param1**: Stream index.
  * **Param2**: Video URL.
  * **Param3**: The license URL key associated.
  * **Param4**: Token header.
  * **Param5**: Token value.
  * **Return**: 0 on success.

#### static void ChangeVideoContent(int streamIndex, const FString& url) // HISPlayer Change Video Content
Change current video. A valid URL must be passed as parameter.
  * **Param1**: Stream index.
  * **Param2**: New video URL.

#### static void ChangeVideoContentWithDRM(int streamIndex, const FString& url, const FString& keyServerUri, const FString& tokenHeader, const FString& tokenValue) // HISPlayer Change Video Content With DRM
Change current video. A valid URL and Key Server URI must be passed as parameter. In the case of using DRM Token, a valid Token Header and Token Value must be passed as well.
  * **Param1**: Stream index.
  * **Param2**: New video URL.
  * **Param3**: The license URL key associated.
  * **Param4**: Token header.
  * **Param5**: Token value.

### static FStrig GetWidevineSecurityLevel(int streamIndex)  // HISPlayer Get Current Widevien Security Level
Get current Widevine DRM Security Level.
  * **Param1**: Stream index.
  * **Return**: Returns the level of the last DRM session ("L1"/"L3"), or an empty string if none was created.

#### static void Update(int streamIndex) // HISPlayer Update
Update each frame, needs to be called every frame.
  * **Param1**: Stream index.

#### static void Resume(int streamIndex) // HISPlayer Resume
Resume the video.
  * **Param1**: Stream index.

#### static void Pause(int streamIndex) // HISPlayer Pause
Pause the video.
  * **Param1**: Stream index.

#### static void Stop(int streamIndex) // HISPlayer Stop
Stop the video and, next time it's played, it will begin from start.
  * **Param1**: Stream index.

#### static void Seek(int streamIndex, int msec) // HISPlayer Seek
Seeks the video to a certain position.
  * **Param1**: Stream index.
  * **Param2**: Position to seek in miliseconds.

#### static void SetVolume(int streamIndex, float newVolume) // HISPlayer SetVolume
Set Playback volume.
  * **Param1**: Stream index.
  * **Param2**: Must be included in the range [0.0f, 1.0f].

#### static void SetMute(int streamIndex, bool isMute) // HISPlayer SetMute
Mute the current audio.
  * **Param1**: Stream index.
  * **Param2**: True for mute, False for unmute.

#### static int GetCurrentPosition(int streamIndex) // HISPlayer GetCurrentPosition
Returns the current time position of the current track.
  * **Param1**: Stream index.
  * **Return**: Returns the current time position of the current track in miliseconds.

#### static int GetTotalTime(int streamIndex) // HISPlayer GetTotalTime
Returns the total time of the current track.
  * **Param1**: Stream index.
  * **Return**: Returns the current time position of the current track in miliseconds.

#### static void SetPlaybackRate(int streamIndex, double rate) // HISPlayer Set Playback Rate
Set the playback speed rate.
  * **Param1**: Stream index.
  * **Param2**: Playback speed rate (1.0 for regular playback, 1.5 for 150% speed playback…etc). Min value 0.01 - Max value 8.0.

#### static double GetPlaybackRate(int streamIndex) // HISPlayer Get Playback Rate
Get the current playback speed rate.
  * **Param1**: Stream index.
  * **Return**: The current playback speed rate (1.0 for regular playback, 1.5 for 150% speed playback…etc).

#### static void Close(int streamIndex) // HISPlayer Close
Must be called for closing and releasing HISPlayer.
  * **Param1**: Stream index.

#### static void CreateNewTexture(int streamIndex, FIntPoint resolution, UTexture2D*& outputTexture) // HISPlayer Create New Texture 
Create a new texture of a new resolution for a particular stream. 
  * **Param1**: Stream index.
  * **Param2**: FIntPoint for resolution. X value for Width, Y value for Height.
  * **Param3**: Result texture reference.

#### static void SetPlaybackProperties(int streamIndex, const FHISPlayerPlaybackProperties& Properties) // HISPlayer Set PlayBack Properties
Set the current playback properties of the stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: PlayerPlaybackProperties type.

#### static HISPlayerStatus GetPlayerStatus(int streamIndex) // HISPlayer Get Player Status
Get the current player status.
  * **Param1**: Stream index.
  * **Return**: Stream status as a HISPlayerStatus type.

#### static UDelegateManager* GetDelegateManager(int streamIndex) // HISPlayer Get Delegate Manager
Get the Delegate Manager.
  * **Param1**: Stream index.
  * **Return**: Delegate manager reference.

#### static int GetVideoHeight(int streamIndex) // HISPlayer Get Video Height
Get the height of the current track of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Return**: Video height.

#### static int GetVideoWidth(int streamIndex) // HISPlayer Get Video Width
Get the width of the current track of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Return**: Video width.

#### static int GetTrackCount(int streamIndex) // HISPlayer Get Track Count
Get the number of tracks of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.

#### static TArray<HISPlayerTrack> GetTracks(int streamIndex) // HISPlayer Get Tracks
Provides information about all the tracks of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: Track index.
  * **Return**: TArray of HISPlayerTracks.

#### static int GetTrackBitrate(int streamIndex, int trackIndex) // HISPlayer Get Track Bitrate
Get the number of tracks of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: Track index.
  * **Return**: Bitrate of the track.

#### static int GetTrackFramerate(int streamIndex, int trackIndex) // HISPlayer HISPlayer Get Track Framerate
Get the width of a certain track of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: Track index.
  * **Return**: Framerate of the track.

#### static int GetTrackWidth(int streamIndex, int trackIndex) // HISPlayer Get Track Width
Get the width in pixels of a certain track of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: Track index.
  * **Return**: Width in pixels of the track.

#### static int GetTrackHeight(int streamIndex, int trackIndex) // HISPlayer Get Track Height
Get the width of a certain track of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: Track index.
  * **Return**: Height in pixels of the track.

#### static FString GetTrackID(int streamIndex, int trackIndex) // HISPlayer Get Track ID
Get the ID of a certain track of a certain stream. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: Track index.
  * **Return**: FString of the ID.

#### static void SelectTrack(int streamIndex, int trackIndex) // HISPlayer Select Track
Select a certain track of a certain stream to be used as the main track. The available tracks can be obtained from the tracks returned from the method GetTracks. *(SDK v2.3.0 and above)*
  * **Param1**: Stream index.
  * **Param2**: Track index.

#### static void SynchronizeMultiStream(int primaryStreamIndex, int secondaryStreamIndex, int64 offsetMS = 0) // HISPlayer Synchronize Multi Stream
Synchronizes the playback of a secondary stream following the primary stream. The primaryStreamIndex is the index of the main stream, and the secondaryStreamIndex is the index of the stream that will follow it.
The offsetMS (Optional) defines the time offset in milliseconds between both streams. A value of 0 means both streams are synchronized to the same timestamp. Use a positive value if the secondary stream should play ahead of the primary stream, or a negative value if it should play behind.
The secondary stream will automatically seek to match the primary stream current time plus the defined offset.
Additionally, playback control operations are synchronized across all linked streams. When calling **Play, Pause, Stop, or Seek** on the primary stream, the same action is automatically applied to all synchronized secondary streams. This removes the need to manually control each stream individually. *(SDK v2.11.0.1 and above)*

  * **Param1**: Primary stream index.
  * **Param2**: Secondary stream index.
  * **Param3**: Offset in milliseconds to apply between streams. *(Optional)*

#### static void StopSynchronization() // HISPlayer Stop Synchronization
Stop all active stream synchronizations. *(SDK v2.11.0.1 and above)*

## Offline Download Functions
Use the following UFunctions to download content for offline playback. The downloader is application-wide (not tied to a stream index), and the content URL is the download identifier. Please refer to [Download Video Content](./download_content.md) for the full flow.

#### static void SetupDownloader(const FString& licenseKey) // HISPlayer Setup Downloader
Initialize the HISPlayer downloader. It is necessary to call this function before using any other download function. The license key is checked in the background: poll **GetDownloaderError** for the result.
  * **Param1**: HISPlayer license key.

#### static void DownloadAdaptiveStream(const FString& url, const FString& mimeType, const FString& audioLanguages, const FString& subtitleLanguages, int maxWidth, int maxHeight) // HISPlayer Download Adaptive Stream
Download an adaptive (HLS/DASH) stream for offline playback. Only one bitrate track is downloaded: the highest one that meets **maxWidth** and **maxHeight**.
  * **Param1**: Manifest URL (HLS .m3u8 / DASH .mpd). It is also the download identifier.
  * **Param2**: MIME type hint (e.g. application/x-mpegURL, application/dash+xml). *(Optional, may be empty)*
  * **Param3**: Comma-separated audio language tags (e.g. "en,ko"). Empty or "ALL" downloads all audio languages.
  * **Param4**: Comma-separated subtitle language tags. Empty or "ALL" downloads all subtitle languages.
  * **Param5**: Maximum video width. 0 means no limit.
  * **Param6**: Maximum video height. 0 means no limit.

#### static void DownloadAdaptiveStreamWithDRM(const FString& url, const FString& mimeType, const FString& audioLanguages, const FString& subtitleLanguages, int maxWidth, int maxHeight, const FString& keyServerURI, const FString& tokenKey, const FString& tokenValue, bool useDRML1) // HISPlayer Download Adaptive Stream With DRM
Download an adaptive (HLS/DASH) stream protected by Widevine DRM for offline playback, together with a persistable offline licence. Downloading the same URL again replaces the existing download, including its offline licence and security level.
  * **Param1-6**: Same as **DownloadAdaptiveStream**.
  * **Param7**: Widevine license server URI.
  * **Param8**: License request header name. *(Optional, may be empty)*
  * **Param9**: License request header value. *(Optional, may be empty)*
  * **Param10**: Widevine security level of the offline licence: true for the device default (L1), false to force L3. Pass the same value used for online playback. Content downloaded with L1 is played offline through the [XR Video Layer](./xr-video-layer.md). Widevine L1 offline licences are not restored reliably on some devices (Meta Quest included): use false there.

#### static void DownloadProgressive(const FString& url) // HISPlayer Download Progressive
Download a progressive content (MP4 and similar) for offline playback.
  * **Param1**: Content URL. It is also the download identifier.

#### static void RemoveDownload(const FString& url) // HISPlayer Remove Download
Remove a downloaded content (its files and its download record). If the download has an offline DRM licence, the licence is released as well. It does not need the license server, so it also works offline.
  * **Param1**: The URL used when the download was requested.

#### static TArray<FString> GetCompletedDownloads() // HISPlayer Get Completed Downloads
Get the URLs of all completed downloads.
  * **Return**: Array of URLs of the completed downloads.

#### static TArray<FString> SyncDownloads() // HISPlayer Sync Downloads
Reconcile the download database with the files on the device, removing the records whose files are missing (e.g. deleted manually).
  * **Return**: Array of URLs of the removed records.

#### static void ClearAllDownloads() // HISPlayer Clear All Downloads
Delete all downloaded files and reset the download database. It does not need the license server, so it also works offline.

#### static int GetDownloadState(const FString& url) // HISPlayer Get Download State
Get the state of a download, for UI polling.
  * **Param1**: The URL used when the download was requested.
  * **Return**: 0 Queued, 1 Stopped, 2 Downloading, 3 Completed, 4 Failed, 5 Removing, 7 Restarting, or -1 if there is no such download.

#### static float GetDownloadPercent(const FString& url) // HISPlayer Get Download Percent
Get the download progress of a download, for UI polling.
  * **Param1**: The URL used when the download was requested.
  * **Return**: Percent downloaded [0..100], or -1 if unknown or there is no such download.

#### static int GetDownloaderError() // HISPlayer Get Downloader Error
Get the last license error of the downloader. **SetupDownloader** and the download functions check the license in the background, so poll this function after calling them. Reading the error clears it. These errors are not sent to the players: a failed check of the downloader does not close a player.
  * **Return**: The HISPlayerError code (e.g. 3 License not found, 99 Network failed), or -1 if there was none since the previous call.
