# Cake on the mountain

A small 3D birthday surprise that runs in the browser. Walk up a snowy mountain, search the house for two hidden keys, then blow out the candles and really slice the cake. It ends with fireworks.

## Run it

Open `index.html` in a recent browser. It needs an internet connection, because three.js and the fonts load from a CDN.

## Make it yours

Search for `Make it yours` in `index.html`:

- `PHOTOS`: up to 6 pictures for the frames, as file paths or `data:` URIs. Empty frames show a painting.
- `HEADLINE`: the opening title
- `FINALE` and `FINALE_LINE`: the text on the last screen

Photos and names you add are visible to anyone who can see the repository or the page.

## How it works

Everything is in one HTML file, with no build step.

- **Cake:** each piece is a list of cutting planes, so any straight cut splits it into new solid pieces. Bites use the same method.
- **Lighting:** a generated HDR sky lights the scene, with soft shadows and screen-space ambient occlusion.
- **Snow and materials:** procedural noise in the shaders, with approximate subsurface scattering and glints on the snow.
- **Sound:** made in the browser with the Web Audio API.
