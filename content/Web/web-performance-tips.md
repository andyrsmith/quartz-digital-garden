---
title: Web Performance Tips
date: 11/30/2026
tags:
  - inbox
  - web-performance
links:
id: "202611302108"
---

# Web Performance Tips

## Metrics for Measuring Performance

These metrics can be found in your Dev Tools in the Lighthouse tab. 
### LCP (Largest Content Paint)

This metric measures the time it takes for the largest image, text block, video, or any content takes to become visible in the view port

2.5 seconds is good and anything over 4 seconds is not good.

If received a poor rating check on a few things
- Do you have blocking code
- Do not lazy load the LCP
- Use fetchpriorty high for content in view port and low for everything else
- Reduce the file size of content
- Reduce the time to first byte (TTFP)

### CLS (Cumulative Layout Shift)

This scores any expected layout shifts.  This can cause the use to misclick, interrupts reading, hurts SEO, and can cause accessiblity issues.

A score of 0.1 or less is good and 0.25 or move needs improvement

To do to improve
- Add height and width to images, iframes and embedded content containers.
	- Images can use srcset for differenct screen sizes
- Avoid updating CSS when page is loading
- Use similar font fallbacks.  Different fonts can have different sizes
### INP (Interaction to Next Paint)

This Assesses the page's overall responsiveness.  This could be user clicks, taps, etc during the user's visit.  Ignores one highest value for every 50 interactions

<200 ms is good and => 500ms is bad

What can do to improve
- Use callbacks to move what you can off the main thread
- Defer non important task to next threading
- Avoid layout thrashing: When JS updates the layout then has to read updates
- Smaller the DOM the better

### TTFP (Time to First Byte)

Time between starting navigation to the page and when it first loads

=< 800ms is good and => 1800 ms bad

Ways to improve
- On certain platforms like WordPress may need to choose a different plugin or theme
- Might need to add more memory to hosting or move from shared hosting
- Use an CDN
- Cache content by using the cache-control headers
- Avoid redirects
- Stream markup in chunks rather than all at once

### FCP (First Contentful Paint)

Time when first navigate to when the user see the first content render on page

<= 1.8 seconds good => 3 seconds bad

Ways to improve
- Remove blocking JS code
- Minify CSS
- Remove unused JS and CSS code
- Reduce TTFP (Time to first byte)
- Avoid redirects
- Avoid big payload request
- Use static assets and use a good cache policy
- Reduce the size of DOM
- Use a backup font so text can appear while font loads
- Keep transfers size low
- Minimize critical request depth

## General Tips

### Compression

- Use gzip and Brotli compression.  Brotli compression is best. This can be set on the web server or CDN.

### Minimize Redirects

Redirects slow down page load as it needs to make one connection then make another connection.  Check dev tools and look for 301 or 302s
Use curl command to see the hops: 
`curl -IL <url>`

### Blocking JS 

Any script that does not need to be downloaded before initial render should be moved outside head. 

### Browser Hints

- Use browser hints
	- preconnect : establishes connection to another origin for resources that are priority
	- dns-prefetch: preforms DNS lookup
	- prefetch: for low priority resources that might not be needed or needed later
	- fetch priority: default is low, and can be used to make sure resource downloads sooner

### Fonts

- Better to use link tag instead of @font-face. font-face creates a chain of downloads.  WOFF2 format is the best compression to use

### Images and Media

- Use formats like WebP/AVIF instead of PNG/JPEG
- Set width and height on images to prevent CLS
- Lazy load images that are not in initial viewport
- Use CSS in place of images where able
- Use a CDN
- Set fetchpriority high for the LCP image and low for images not in initial viewport 
	- `fetchpriority="high"`

### links (css/images/js)

- Minify CSS
- Remove unused CSS
- Avoid using @import tag as CSS file will need to wait until one is downloaded before downloading the next one
- Use defer or aysnc for JS to prevent blocking code. 
	- `<script src="app.js" defer></script>`
	- Defer waits until HTML is parsed and Async is executed when downloaded and parse.  Async could execute out of order
- Remove unused JS code
- Code splitting JS to split between JS that needs to run on page load and outside of page load. 

