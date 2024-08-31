This ui node offers 2 different posters, which will be displayed when the video is not playing:
+ *Ready poster*: image to be shown when the video is ready for playback, but not playing yet (e.g. until the user hits the play button).
+ *Error poster*: image to be shown when there is problem that prohibits the video playback.

These posters can be:
+ An absolute url to an image resource.
+ A relative url to an image resource.
+ A data url, which contains the image resource embedded into the url.

This node offers a data url for both posters, because that works out of the box without the need to publish somehow the image file.  That allows users to get started more easily with this node.  However you can use your own custom images that fits your needs.

The default posters are SVG images:
+ *Ready SVG*:
  ```
  <svg xmlns="http://www.w3.org/2000/svg" shape-rendering="geometricPrecision" text-rendering="geometricPrecision" viewBox="0 0 8000 6000">
     <text fill="#0f0" stroke-width="0" dx="0" dy="0" font-family="&quot;e2cpuwzxbWl1:::Roboto&quot;" font-size="600" font-weight="700" transform="translate( 1011.24 3204.88)">
        <tspan y="0" stroke-width="0" font-weight="700"><![CDATA[Video Playback Ready]]></tspan>
      </text>
   </svg>
   ```
+ *Error SVG*:
   ```
   <svg xmlns="http://www.w3.org/2000/svg" shape-rendering="geometricPrecision" text-rendering="geometricPrecision" viewBox="0 0 8000 6000">
      <text fill="red" stroke-width="0" dx="0" dy="0" font-family="&quot;en69waIKg7C1:::Roboto&quot;" font-size="600" font-weight="700" transform="translate( 1183.96 3204.88)">
         <tspan y="0" stroke-width="0" font-weight="700"><![CDATA[Video Playback Error]]></tspan>
      </text>
   </svg>
   ```

These SVG images are base64 encoded (e.g. using [this](https://base64.guru/converter/encode) online base64 encoder) and next a data url is created like `data:image/svg+xml;base64,<base64_encoded_image>`.

