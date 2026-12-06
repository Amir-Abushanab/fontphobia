---
'fontphobia': patch
---

A crawl waits for a late largest-contentful-paint entry before recording a page as led by text. It read the entries 100 ms after the page's images were decoded, and on a slow machine the entry for an image can arrive after that, so a page led by a photo could be recorded as led by text and `auto --allow inline-core` could give fonts the large allowance there. When the entries say text and the layout says an image is the largest thing on screen, the visit now waits up to a second for the image's entry. Seen on macOS CI.
