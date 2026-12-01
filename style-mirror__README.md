![Style Mirror](banner.svg)

# Style Mirror

Your webcam, restyled live in eight looks. Rate each one and see which aesthetics you reach for.

[Try it live](https://koushiki1122.github.io/style-mirror/)

## How to use

- **Looks:** Original, Ink, Halftone, Pop art, Mosaic, Thermal, Neon, Glitch.
- **Intensity** changes how strongly each look is applied.
- **Random style** jumps to another look. **Auto tour** changes the look every 7 seconds in random order.
- **Save image** downloads the current frame. Press **1** to **5** to rate.

No camera? An animated test pattern is shown instead.

## Data you can download

Every rating is saved to a CSV on your own device with these columns:

```
time,style,intensity,mode,source,rating
```

`mode` is `manual` or `tour`. `source` is `webcam` or `test`.

## Privacy

The webcam stays in your browser. Nothing is uploaded to a server of mine.

## Built with

WebGL fragment shaders. A single `index.html`, no build step. To run it locally, open the file in a browser, or serve the folder with `python3 -m http.server` (the camera and sensors need `localhost` or HTTPS).

## Note

This is a learning tool and a demonstration, not a validated research instrument.

By [Koushiki Roy](https://github.com/KOUSHIKI1122)
