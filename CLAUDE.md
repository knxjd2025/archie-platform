# CLAUDE.md

## Image and Vercel cost rules

These rules protect our Vercel bill. Follow them any time you add, change, or push images or code.
Rules 2, 3 and 5 are Next.js settings. Rules 9 to 13 apply wherever the site deploys to Vercel. Repos that are not Next.js or not on Vercel (native apps, Expo, Python) still follow the image rules.

### Images
1. Before adding a photo, shrink it: max 1600px wide, under 300 KB. Use WebP or AVIF.
2. (Next.js) In next.config, set `images.deviceSizes` and `images.imageSizes` to only the sizes the layout uses. Don't keep the long default list.
3. (Next.js) Set `images.minimumCacheTTL` to at least 2592000 (30 days) for images that rarely change.
4. Never add changing values to image URLs (timestamps, random numbers, session IDs). The same image must always have the same URL. To replace an image, give the new file a new name, because the 30-day cache keeps serving the old file at the old URL.
5. Logos, icons, and fixed graphics go in /public as plain files. Don't run them through optimization. In Next.js, use a plain `<img>` or set `unoptimized` on `next/image`.
6. Images from outside feeds (like listing photos): save them once, or serve them through a cached route. Don't re-process them on every page load.
7. Add `loading="lazy"` to images below the fold.
8. In the commit message or PR, list how many new images were added and their sizes.

### Deploys
9. Batch small changes. Don't push one tiny fix at a time.
10. Test in a preview deployment, not production.
11. Skip builds for docs-only or non-site file changes using Vercel's "Ignored Build Step" (set in the project settings).
12. Don't create new Vercel projects for tests. Use branches or previews.
13. After any deploy that adds images, check Vercel Usage within two days.
