Nowadays most IP camera's offer RTSP streams.  Because that allows RTSP clients to stream audio and video, and to control the stream (like pause and play):

![image](https://github.com/user-attachments/assets/65114af4-7abe-43ad-b437-5afb1497d724)

This tutorial explains how you can play such streams in your Node-RED dashboard D2.  

***CAUTION:*** Often people think that they need to paste their cam's RTSP url into the player config screen, and that the player in the browser will play the RTSP stream directly from the camera.  However that is **NOT** the case for a number of reasons:
+ Most modern browsers do not natively support RTSP streams.
+ RTSP doesn't support adaptive bitrate streaming, which means the quality of the video can adjust dynamically based on the viewer’s internet connection (to ensure smoother playback with less buffering).
+ The RTSP security is not as good as https. encrypted using HTTPS.
+ RTSP streams don't use the http layer, so they can face issues with firewalls and Network Address Translation (NAT). 

Because HTTP Live Streaming (HLS) streaming can solve these issues, we will use HLS streaming in this tutorial.  Which means our Node-RED flow will setup an RTSP stream with the IP camera, which needs to be converted to a HLS stream to show it inside the dashboard:

![image](https://github.com/user-attachments/assets/b77a6eeb-3a74-4bf7-a812-f8ddf2201801)

See [flow](https://github.com/bartbutenaers/node-red-dashboard-2-ui-video/blob/main/examples/show%20rtsp%20stream.json) here.

1. Install FFmpeg on the device where Node-RED is running, which is required for step 2.

2. Install my [node-red-contrib-rtsp-client](https://github.com/bartbutenaers/node-red-contrib-rtsp-client) node, which acts an RTSP client to communicate with your IP camera.  This node uses FFmpeg behind the cover.  

   Note that this node is not published on npm yet, because its jpeg extraction feature doesn't work yet (which we don't need here).  So at this moment you still need to install it directly from my Github repo.

3. Enter the rtsp url from your camera into the node's config screen, and - if required - your camera's username and password:

   ![image](https://github.com/user-attachments/assets/37ead000-f2ea-4837-b121-fe92bee0ba06)

   Optionally you can enable the autostart feature, and you could remove the 2 Inject nodes from the example flow.  Also make sure the path to your FFmpeg executable is correct!

4. Install the [@kevingodell/node-red-mp4frag](https://github.com/kevinGodell/node-red-mp4frag) node via the Node-RED 'manage pallet' menu.  That node can convert the fragmented mp4 output (from the RTSP client node) into an HLS stream, by generating an m3u8 playlist file and segment files.

5. Enter a sub-path name in the mp4frag node's config screen, where your HLS stream should become available.  In my case it will be *'demo'*:

   ![image](https://github.com/user-attachments/assets/e259b6e0-5d69-4c6d-a724-ab75e715e870)

   So my HLS playlist file will become available at <my-node-red-base-path>/mp4frag/demo/hls/m3u8.  But if you have streams from multiple IP camera's, you can use here for example *'front_door'* instead of *'demo'*.  

   Make also sure that http is enabled and socketio disabled.

6. Start the RTSP stream.  If everything is fine, the RTSP client node will show the process id (pid) of the FFmpeg background process that is handling the RTSP stream as client.

   Have a look at the Node-RED log in case it fails.  You might find there more error related information, like e.g. an incorrect path to the FFmpeg executable.

7. If the RTSP client stream is sending output messages (containing fragmented MP4 buffers), then the status of the mp4frag node will become green.

8. As soon as the mp4frag node has created a HLS m3u8 playlist file, it will send the playlist url to the video ui node.  The (relative) path to the playlist file will be displayed in the status of the function node.

9. Now you should be able to start (auto)playing the HLS stream in your dashboard.

   Have a look at the browser console log in case it fails.  Or in the *'Network'* tabsheet of your browser developer tools, where you can find hints (incorrect url, permission denied, ...).

Note that this is a rather complex process, so lots of things can go wrong...
