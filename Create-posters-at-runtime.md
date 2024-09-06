In some use cases it might be usefull to generate (ready and/or error) posters on the fly.

The following example [flow](https://github.com/bartbutenaers/node-red-dashboard-2-ui-video/blob/main/examples/generate%20posters%20at%20runtime.json) demonstrates some way to accomplish it:

![image](https://github.com/user-attachments/assets/dfe062fc-61d9-48fd-8652-896f6d96e80e)

In the function node, the specified SVG string will be encoded as base64 and then converted to a data url:

```
let readySvgString = 
`<svg xmlns="http://www.w3.org/2000/svg" shape-rendering="geometricPrecision" text-rendering="geometricPrecision" viewBox="0 0 8000 6000">
   <text fill="#0f0" stroke-width="0" dx="0" dy="0" font-family="&quot;e2cpuwzxbWl1:::Roboto&quot;" font-size="600" font-weight="700" transform="translate( 1011.24 3204.88)">
      <tspan y="0" stroke-width="0" font-weight="700"><![CDATA[Custom ready text]]></tspan>
    </text>
 </svg>`

let errorSvgString =
`<svg xmlns="http://www.w3.org/2000/svg" shape-rendering="geometricPrecision" text-rendering="geometricPrecision" viewBox="0 0 8000 6000">
   <text fill="red" stroke-width="0" dx="0" dy="0" font-family="&quot;en69waIKg7C1:::Roboto&quot;" font-size="600" font-weight="700" transform="translate( 1183.96 3204.88)">
      <tspan y="0" stroke-width="0" font-weight="700"><![CDATA[Video Playback Error]]></tspan>
   </text>
</svg>`

let readySvgBase64 = Buffer.from(readySvgString, 'utf-8').toString('base64')
let errorSvgBase64 = Buffer.from(errorSvgString, 'utf-8').toString('base64')

msg.ui_update = {
   readyPoster: `data:image/svg+xml;base64,` + readySvgBase64,
   errorPoster: `data:image/svg+xml;base64,` + errorSvgBase64,
}

return msg;
```

