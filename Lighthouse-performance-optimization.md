_This article focuses on the performance aspect of lighthouse testing_

Lighthouse can be run via the Chrome dev tools, or a [standalone site](https://web.dev/measure/). Never run it on a development version on the app, as it will behave much worse and generally inconsistent.

As lighthouse checks for many aspects of our app, I will focus on the main issues which can affect performance scoring, and how to solve them if they show up.

### `Properly size images` and `Serve images in next-gen formats`

Probably the most common issues, see [this wiki entry](https://github.com/hochschule-darmstadt/einander-helfen/wiki/Image-Optimization) on how to fix this.


### `Reduce unused JavaScript` and `Reduce unused CSS`

This indicates abnormally large bundle sizes. As we run a SPA, its unrealistic to always have great scores here, compared to static sites. However, very bad scores here still indicate that our JS and/or CSS bundles could be optimized further.
How to do this varies a lot on the used build system and libraries. A good starting point for visualizing the JS bundle composition is [the Webpack bundle analyzer](https://github.com/webpack-contrib/webpack-bundle-analyzer).

### `Serve static assets with an efficient cache policy` or any other tip mentioning caching

This usually affects media assets, but should also apply to the build artifacts of our SPA. As both of them are exported through our build system, which generates cache-secure build artifacts (by including their hash in the file name), all assets should be fine to be cached for a long time (30 days or 1 year are common values). This needs to be configured in the NGINX config.
