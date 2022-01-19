### Why?
Images should load fast not only for better UX, but also to to optimize for [LCP](https://web.dev/lcp/), which directly affects SEO rankings on Google (the impact of Core Web Vitals on other search providers like DuckDuckGo is unknown).

### How?
As we do not use any asset delivery service like Cloudinary or an optimizing CDN, all images need to be optimized beforehand and checked into the repository in their processed state.
This step shall not be forgotten when adding new images, and should be checked on every pull request to make sure its done properly.

Optimization usually consists of these steps:
1. Figure out at which effective sizes the image will be rendered. From this, pick some breakpoints and define the fitting image dimensions. Often, 1-2 breakpoints (mobile/desktop) are fine. Desktop dimensions can be measured on a 1080p screen, as 4k and other high-rez resolutions are still quite uncommon.
2. Resize/crop original image down to its variant dimensions
3. Convert each image to 2 or 3 formats: JPG, WebP and optionally also AVIF. This can be done using ImageMagick, which is installed in the devcontainer. When converting, we can and should also play around with the quality parameter to reduce our file size as much as possible. Example command to convert to WebP with 50% quality: `magick example.png -quality 50 -define webp:lossless=true example.webp`.
4. Add the generated images to the repository and name them well :)
5. Embed them using a `<picture>` and `<srcset>` elements which pick the best image based off media queries and format hints. Dont forget that old browser versions may not support WebP, and AVIF is still flagged as experimental in Safari.


Note: This obviously does not apply to SVG or PNG icons, which sould be compression-free and are usually small enough to not make any difference.