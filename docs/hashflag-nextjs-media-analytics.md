# Media Management & Analytics

> **The bar:** you can push a user's image through a CDN pipeline that serves the right format at the right size, and you can read real session data to tell whether the feature you shipped is actually helping anyone.

Media is where good apps get slow. A single un-optimized hero image can outweigh your entire JavaScript bundle, and users on a phone over a weak signal feel every kilobyte. Half of shipping production software is moving pictures and video through your app without wrecking load time.

The other half is knowing what happens after you deploy. Code that passes every test can still confuse the person using it. Analytics and session tooling close that loop: they tell you where users hesitate, where they rage-click, and whether the thing you built is earning its place. This module covers both halves — the media pipeline and the feedback loop.

## 13.1 Cloudinary Integration

*Objective: manage media assets like a professional service instead of dumping files in a folder.*

Cloudinary is a hosted media backend. You upload an original once, and it stores that master asset and generates every variant you ask for on the fly through URL parameters. That is the mental shift: you stop pre-generating thumbnails and start requesting transformations at delivery time. Setup means an account, a cloud name, and an API key/secret pair kept in environment variables — never committed.

The upload workflow has two shapes. Signed uploads route through your own server so you control who can upload and what; unsigned uploads use an upload preset and go straight from the browser, which is faster to build but must be locked down with preset restrictions. Once assets land, transformations and optimization do the heavy lifting: resize, crop, adjust quality, and convert format all from the URL. Add `f_auto` and `q_auto` and Cloudinary picks the best format and quality for the requesting browser automatically.

Two things trip people up. First, responsive images and video handling are not free — you still have to request the right widths and tell the browser about them, and video needs its own transformation and streaming settings. Second, asset organization and tagging is the part everyone skips and later regrets; without folders and tags, a few hundred uploads become an unsearchable pile.

**Drill:**

- Configure a cloud with credentials in env vars and confirm `cloudinary` reads them
- Build a signed upload through an API route and an unsigned upload with an upload preset
- Chain transformations in a delivery URL: `w_`, `c_fill`, `q_auto`, `f_auto`
- Deliver a responsive `srcset` and a transformed video variant
- Tag and folder assets on upload so they stay searchable

## 13.2 Image Optimization

*Objective: make images small and fast without making them look bad.*

Format is the first lever. `WebP` and `AVIF` are dramatically smaller than the `JPEG` and `PNG` files most people still ship — AVIF smallest, WebP the safe default, with JPEG/PNG as fallbacks for old browsers. You rarely pick by hand; you let the CDN negotiate format per request. But you should understand the tradeoffs, because AVIF encodes slowly and PNG is still right for sharp-edged graphics and transparency.

Getting bytes down is only half of perceived speed. Lazy loading defers off-screen images until the user scrolls near them, so the initial load carries only what's visible. Pair that with a placeholder technique — a tiny blurred version of the image or a gray skeleton box — so layout doesn't jump and the user sees something immediately instead of a blank gap.

CDN integration ties it together: images served from an edge node near the user beat images served from your origin every time. The common self-taught mistake is art direction and responsive images — shipping one giant image and letting CSS shrink it. That still downloads the giant file. Real responsive images send a phone a phone-sized file, and art direction lets you serve a differently *cropped* image at different breakpoints, not just a scaled one.

**Drill:**

- Serve `AVIF`/`WebP` with `JPEG`/`PNG` fallback via `<picture>` or CDN auto-format
- Add `loading="lazy"` and measure the change in initial payload
- Ship a blur-up placeholder and a skeleton loader
- Write a `srcset`/`sizes` pair that sends each device an appropriately sized file
- Use `<picture>` with `media` queries for true art-direction crops

## 13.3 Microsoft Clarity

*Objective: watch how real users behave instead of guessing.*

Microsoft Clarity is a free behavioral analytics tool. Setup is a small tracking script and a project ID; from there it records what people actually do. Session recordings replay individual visits so you can watch a user struggle in real time — this is often more honest than any survey. Heatmaps aggregate clicks, scrolls, and attention across many sessions so you can see, at a glance, what the crowd touches and what they never scroll to.

The point of all this is user interaction insights that lead to identifying UX issues. Rage clicks, dead clicks, and abrupt exits are signals a form is confusing or a button looks clickable but isn't. You will find bugs and dark corners that no test suite would ever catch, because tests verify what you thought of and recordings show what you didn't.

Privacy is not optional here. Session recording touches real user behavior, so mask sensitive fields, respect consent, and know what your privacy policy promises before you turn it on. Recording a password field or PII is a serious mistake, and Clarity gives you masking controls specifically so you don't.

**Drill:**

- Install the Clarity script and confirm sessions appear in the dashboard
- Review a session recording end to end and note one friction point
- Read a click and scroll heatmap and identify dead/rage clicks
- Turn on field masking for any input carrying sensitive data

## 13.4 Web Analytics

*Objective: track site performance and let the numbers drive your next change.*

Google Analytics 4 is the industry-standard quantitative layer. Where Clarity shows you *how* one person behaved, GA4 tells you *how many* and *how often* across everyone. The GA4 basics are its event-based model: nearly everything is an event, and you get a batch of them automatically (page views, scrolls, outbound clicks) the moment you install it.

The value shows up when you go beyond the defaults. Event tracking lets you record the specific actions that matter to your product — a signup started, a resource downloaded. Conversion tracking marks the events that represent real goals so you can measure completion rates. Custom dimensions attach your own context to events (which plan, which cohort) so you can slice the data by things GA4 could never know on its own.

All of this exists to serve data-driven optimization: you form a hypothesis, ship a change, and read whether the numbers moved. The trap for self-taught engineers is tracking everything and deciding nothing — a dashboard full of vanity metrics you never act on. Instrument the two or three events tied to your actual goal, and ignore the rest until you need it.

**Drill:**

- Install GA4 and verify real-time events fire
- Send a custom event for a meaningful product action
- Mark an event as a conversion and read its completion rate
- Attach a custom dimension and segment a report by it

## 13.5 Hands-On Lab: Media Pipeline

*Objective: build one complete media handling system, front to back.*

!!! tip "What you ship"
    A working media pipeline in a Next.js app that a real user could run, plus the analytics to prove it works:

    - A **Cloudinary upload** wired into Next.js — the user picks a file, it uploads, and the returned asset URL is stored and rendered.
    - **Responsive image components** that request the right format and size per device, with a blur or skeleton placeholder so nothing janks on load.
    - **Microsoft Clarity tracking** installed and confirmed, with sensitive fields masked.
    - An **analytics dashboard** view that surfaces the key events and conversions you instrumented, so the loop from "ship" to "measure" is closed.

!!! note "On the VWC codebase"
    The Vets Who Code app runs **Next.js 15 on the Pages Router**, so wire your Cloudinary upload as a handler in `src/pages/api/` rather than an App Router route handler, and load your GA4/Clarity scripts through the Pages Router document/app entry points. Anywhere the curriculum reaches for server data fetching, translate it to `getServerSideProps` or `getStaticProps`. Keep secrets (Cloudinary API secret, analytics IDs) in environment variables, and remember Tailwind here uses the `tw-` prefix — an unprefixed class on your image components silently does nothing.
