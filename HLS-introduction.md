Http Live Streaming (HLS) is a media streaming protocol based on HTTP developed by Apple Inc, to play online live video streams (inclusive audio).  The advantage of using http is that a simple webserver is enough, which means no extra software needs to be installed on the server.  In our case Node-RED already has an embedded ExpressJs webserver, which fits our needs.

In contradiction to e.g. an mp4 file (which is a video of a fixed limited length), HLS is used to show a live video stream of infinite length.  This can be useful for example to watch video streams from IP cameras.

## Hls library
In order to be able to show a Hls live stream, you need a Hls player.  Unfortunately only a few browsers (see overview [here](https://caniuse.com/?search=hls)) support Hls out of the box.  For all other browsers this node uses the [Hls.js](https://github.com/video-dev/hls.js/blob/master/README.md) library to accomplish this.

Note that it is possible to tell this node to use Hls.js, even when native Hls support is available:

![image](https://github.com/user-attachments/assets/63f46942-a5ac-4f28-877f-f3bb5be41daa)

## Network traffic
Since http is being used, we can have a look at the Network tabsheet of the developer tools to see how Hls works.  

1. To start an Hls live stream, the url in this node needs to point at the ***(m3u8) playlist***.

2. This node will start downloading the playlist file from the specified url:

   ![image](https://github.com/user-attachments/assets/66789029-a634-4327-b6eb-51d93c089f93)

3. From that playlist file, this node knows the name and location of the ***Transport Stream (TS)*** files.  These files are small containers which contain fragments of audio and video.  Note that ***fragmented MP4 (fmp4)*** files are becoming more popular than TS files, because they provide less overhead and the same files can be used both for HLS and DASH streaming.

4. From the screenshot in step 1, you can see that the browser will start downloading the TS files.  

5. By playing these small segments files one by one after each other, the player can provide you a live video stream.

## Playlist types

There are a couple of playlist types:

+ The playlist show above, refers to individual TS (or fmp4) files.

+ It is also possible to have a playlist that refers to a single TS or mp4 file, e.g. for non-realtime video like e.g. recordings from an IP camera.  In that case the playlist refers to different parts of that same file:
   ```
   #EXTM3U
   #EXT-X-TARGETDURATION:11
   #EXT-X-MEDIA-SEQUENCE:0
   #EXT-X-VERSION:4
   #EXTINF:10.0,
   #EXT-X-BYTERANGE:75232@0
   media.ts
   #EXTINF:10.0,
   #EXT-X-BYTERANGE:82112@752321
   media.ts 
   #EXTINF:10.0, 
   #EXT-X-BYTERANGE:69864
   media.t
   ...
   ```
   Note that your webserver needs to support Http Range requests for this!