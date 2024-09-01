In most use cases there is no point in loading video, when the video is hidden.  Because loading hidden videos would result in a lot of bandwith to be wasted, by transferring a lot of data that will never be viewed.

To solve this problem, this node offers two related settings:
+ Option to allow hidden videos to be unloaded automatically.
+ Option to specify when a video is considered as hidden.  By specifying the *intersection threshold*, the video will be unloaded when less visible as this threshold (percentage).

It is easy to check if the automatic unloading of hidden videos works as expected.  You can check that in different ways, for example:

## Look at the logs

You can test this by scrolling the video in the dashboard out of the visible viewport, and meanwhile have a look at the Debug sidebar (if in this node the log type is set to *"msg"*):

![hidden_video_debug](https://github.com/user-attachments/assets/39c1e8c1-8c8c-4cb2-a1a3-a73af3dee32b)

## Look at the requests

It is also possible to have a look at the Network tabsheet in your browser developer tools.  That tabsheet shows all the requests that the dashboard sends to load data.  When specifying an m3u8 playlist file in the url, this node will start by downloading that playlist file.  Once the playlist has been loaded, it will start loading the ts segment files one by one.  This loading will stop as soon as the video becomes unavailable:

![hidden_video_netwerk](https://github.com/user-attachments/assets/1a8bc9ce-0182-430d-981f-035ad1f12ba2)
