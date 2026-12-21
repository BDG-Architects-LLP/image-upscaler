# Image Upscaler

**BDG Architects · Internal utility**

Enlarge a PNG, JPEG, or WebP image to **2× or 4×** its original width and height, then save it as a PNG. The tool runs in your browser and keeps your image on your device.

## Quick start

1. Download [image-upscaler.html](./image-upscaler.html) and open the saved file in a current desktop version of Chrome or Edge. No installation is required.
2. Choose an image to see its original dimensions.
3. Select **2×** or **4×** and check the output dimensions.
4. Click **Upscale & Download**. Choose a save location if prompted and keep the tab open until the export finishes.

For example, a 1,920 × 1,080 pixel image named `lobby.jpg` gives you these options.

| Scale | Output dimensions | Filename |
| --- | --- | --- |
| 2× | 3,840 × 2,160 px | `lobby-2x.png` |
| 4× | 7,680 × 4,320 px | `lobby-4x.png` |

## Choosing a scale

Start with **2×** unless you need a larger output. A 4× image contains 16 times as many pixels as the original and can take several minutes to export.

The tool preserves proportions and transparency and uses browser-based smoothing. It cannot recover missing detail. If text or linework is already blurry, try exporting a higher-resolution image from the original drawing or model.

## Large files and troubleshooting

| If you encounter this | What to do |
| --- | --- |
| The source image is rejected | Check the format and file size. Input limits are 512 MB and 100 megapixels. Both dimensions must fit within the output limit at 2×. |
| The output is too large | Choose 2× or crop the source. Neither output dimension can exceed 32,768 pixels. |
| The download exceeds the 512 MB memory limit | Use desktop Chrome or Edge and save directly to disk when prompted. If needed, reduce the scale. |
| Streaming PNG export is unavailable | Open the HTML file in an up-to-date desktop version of Chrome or Edge. |

## How it works

The single HTML file uses the Canvas API to resize the image in tiles and the Compression Streams API to encode the PNG. For outputs above 25 million pixels, the tool offers direct-to-disk saving when the browser supports it.

Image processing stays on your device. The page loads Bootstrap 5.3.3 styling from jsDelivr, so an internet connection is needed for the intended layout.

---

© 2026 BDG Architects LLP · Internal use only
