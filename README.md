# Time Well Wasted

**A wildly overengineered clock for Android TV and Google TV.** Built by Waste of Time Studios.

## See it in action

![Looping preview from the Time Well Wasted video](media/time-well-wasted-preview.gif)

[Watch the full video on YouTube](https://youtu.be/r4m5r6mJpDM) · [Download the MP4](https://raw.githubusercontent.com/russellmcg/time-well-wasted/main/media/time-well-wasted.mp4)

I wanted a ClockClock 24 for my office. They’re about $8,000, so I figured I’d save some money and make my own. Seemed reasonable at the time.

We’re now on version 1.32. It has a slider for how black the black is.

Your phone already tells the time. This one needs 24 little clock faces, at least 48 moving hands, and a television. The studio name is doing a lot of work here.

[**Download the signed Android TV APK (v1.32)**](https://raw.githubusercontent.com/russellmcg/time-well-wasted/main/Time-Well-Wasted-TV-v1.32.apk)

## What it does

It turns your TV into a full-screen kinetic clock. On each minute change, the hands move through a pattern and settle into the new time. Choose a wave, a synchronized spin, or **All** to cycle through animations. There are black and white faces, adjustable mat colors and sizes, a Black depth slider, and 12- or 24-hour time.

## How it works

The app reads your TV’s local time and maps each digit onto six dials. The hands line up to form the strokes, and an extra hand can rotate out to finish a junction on digits like 3 or 8. Android runs the clock in a full-screen WebView with its graphics and animation bundled locally. It works offline and remembers your settings.

| Black face | White face |
| --- | --- |
| ![Rendered preview of the black clock face at 04:30](media/clock-dark.webp) | ![Rendered preview of the white clock face at 04:30](media/clock-light.webp) |

The previews are rendered from the same clock graphics and hand-motion code as the app.

## Install on your TV

1. Download the signed APK above. On your TV, you can enter the direct link in **Downloader by AFTVnews**, or copy the APK to a USB drive and open it from a TV file manager.
2. Open the APK and choose **Install**. If Google TV asks, select **Settings**, enable **Allow from this source** for the app that opened the file, then reopen the APK.
3. Open **Time Well Wasted** from your TV’s Apps screen. Press **Up** for settings and **OK** to switch between the black and white faces.

If you already installed **Kinetic Clock 24** from this repo, install the renamed APK over it to keep your settings. This build is for Android TV and Google TV, including TVs like the Hisense CanvasTV.

APK SHA-256: `83864dce765dffe2b70ddfbfffe547c21dd3f2c447c7daa346d57a52014d9b55`

![The wall clock and the small desk display both read 6:31](media/office-clock.jpg)

*Both screens say 6:31. The one on the desk came that way.*

## Inspiration

Inspired by [ClockClock 24 by Humans since 1982](https://www.humanssince1982.com/en-us/products/clockclock-24-white). The Wave mode took cues from [Vallasc’s replica project](https://github.com/Vallasc/clockclock24-replica). Time Well Wasted is an independent hobby project.
