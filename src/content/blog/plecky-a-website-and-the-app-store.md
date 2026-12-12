---
title: 'Plecky part 6: a website and the App Store'
date: '2026-12-12 12:00'
author: 'acidjunk'
category: ['Computerz', 'Music']
tags: ["Computerz","Music","plecky","gamedev","astro","ios","testflight"]
thumbnail: '/images/posts/plecky-a-website-and-the-app-store/home.jpg'
status: 'published'
---

*Part 6 of the Plecky series. Part 1: [a plectrum with rock hair](/plecky-a-plectrum-with-rock-hair/). Part 2: [MIDI, calibration, iPad and Windows](/plecky-midi-calibration-ipad-and-windows/). Part 3: [LAN party, stars and Android](/plecky-lan-party-stars-and-android/). Part 4: [Coco, worlds and a jetpack](/plecky-coco-worlds-and-a-jetpack/). Part 5: [chases, roadies and real music](/plecky-chases-roadies-and-real-music/).*

Short one this time. Plecky has its own website now, and the App Store is getting close.

## The site

[plecky-rhythm-platformer.com](https://plecky-rhythm-platformer.com)

![The home page with the trailer and the price](/images/posts/plecky-a-website-and-the-app-store/home.jpg)

- **Astro**, same as this blog. Static, pushed to GitHub Pages with a GitHub Action.
- **Every page is a world from the game.** Same colours, emblems and font (Barlow Condensed) as the menus. The home page is Tutorial, the play test page is JAM with falling notes, the bands page is Death Metal with a gig poster, the bug page is Thrash with hazard stripes.
- **The trailer** is made by the promo script in the game repo, cut down to 720p and 5 MB.
- **Three forms** through Formspree: sign up for the public test, sign up your band, report a bug.
- **Google Analytics** with a cookie banner. No cookies until you click "Allow stats".
- **Price: €5.** On iOS, Apple TV, Android, Steam and Windows. No ads.

![The bands page](/images/posts/plecky-a-website-and-the-app-store/bands.jpg)

I took a few things out again: the end bosses aren't on the site anymore, and neither is most of the Coco info. You have to find some stuff yourself.

## The App Store

Build 5 (version 0.8.0) is in App Store Connect and on TestFlight. The flow:

```bash
scripts/ios-archive.sh            # release export, Xcode archive, upload
scripts/asc.py builds --wait      # wait until Apple has processed it
scripts/asc.py testflight         # to the testers
```

For the real release `asc.py` can also do the store texts, the screenshots, the privacy form ("data not collected") and the submit for review. The only thing that has to be done by hand is creating the app record, one click on the website.

What bit me twice: the Apple ID session in Xcode expires, and then the upload fails with `exportArchive Failed to Use Accounts`. Sign in again (Xcode > Settings > Accounts) and only the upload step needs to run again on the archive that is already there.

Android: there's an APK now, but no Play Store track yet.

Next: screenshots for the store, and then: submit for review!
