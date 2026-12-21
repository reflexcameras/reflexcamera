---
layout: minimal-rma
title: "Reflex Flight | Bat survey video analysis"
description: "Reflex Flight turns infrared and thermal bat footage into timestamped summary images that make important activity fast to find and verify. Use the web app at app.reflexcameras.co.uk for £8 + VAT per hour of footage, or download the Windows desktop app from £250 a year."
body_class: "concept-three concept-four concept-five concept-six analysis-page"
concept: 6
stylesheet: "/assets/css/concept-three.css"
additional_stylesheet: "/assets/css/concept-five.css"
page_stylesheet: "/assets/css/analysis-service.css"
theme_color: "#071013"
permalink: /footage-analysis/
# Windows desktop app: files are in the reflexcameras-downloads bucket. Replace them in place and update the version and checksum here with each release.
desktop_version: "1.1.2"
desktop_sha256: "6d8b5e589f13f913ef2c32428ed856db69ba6b54594b85bcd814c34f9d7f85f2"
desktop_download_base: "https://storage.googleapis.com/reflexcameras-downloads/desktop"
---

**Reflex Flight** is a specialised video processing programme designed to significantly reduce the time required to analyse any bat infrared (IR) or thermal footage. The programme creates a series of timestamped JPEG images. Each image summarises all movement detected within a 15-second segment of video, helping you quickly identify when and where bat activity occurs. There are two ways to use Reflex Flight, a web app at [app.reflexcameras.co.uk](https://app.reflexcameras.co.uk) or a [Windows desktop app](#windows-desktop-app) to process footage on your own PC.

### Significant Time Savings

Reflex Flight's automated method eliminates the need to manually watch hours of footage. You can go straight to the moments that matter, the exact sections where bats are recorded, saving you hours of review time.

Users report being able to review footage from around 25 emergence surveys per day using Reflex Flight, more than four times the number achievable by watching videos manually at 1.5× speed.

### Improved Detection Accuracy

Manual analysis has two major limitations: fatigue and limited focus. As a result, fast-moving bats, which are often visible for less than a second as they emerge or re-enter, can easily be missed during review of a two-hour video, particularly when they blend into grey backgrounds.

Using Reflex Flight, even subtle or hard-to-detect bat movements become visible. The system is extremely sensitive to motion and highlights activity in clear red, green, and blue colours, making it simple to identify bat movements.

Reflex Flight's processing method reliably identifies and highlights key events such as bat emergence/ re-entry points and flight paths, enabling more accurate assessments than traditional manual review alone.

### You Stay in Control

You remain in charge of interpreting the results.

The timestamped JPEG images correspond directly to the original video, allowing you to quickly navigate to the relevant sections and verify motion events for yourself.

### Flight Paths and Roost Counts

With **Flight paths**, the standard setting, Reflex Flight follows each animal and draws its path on the image: a hollow circle where it started, an arrow showing which way it went, and a number. Every point of every path is saved in a CSV file you can open in Excel.

* **Tripwire boxes:** place boxes around a roost entrance and Reflex Flight counts flight paths going in and out. Counts work best on clear footage.
* **Processing zones:** leave out areas such as moving leaves, water or cobwebs, so motion is only looked for where it matters.
* **Free previews:** check your settings on your own videos before you process anything.

### Pricing and Free Trials

The web app and the desktop app use the same detection, the same settings and the same results viewer. They differ in where the work happens and how you pay.

| | Web app | Desktop app |
|---|---|---|
| Price | £8 + VAT per hour of footage, paid with credits (1 credit = 1 minute of video) | £250 a year for one computer, or £800 a year for five computers |
| Free trial | 20 free minutes for new accounts | 20 minutes of video |
| Where it runs | In the cloud. You upload your videos. | On your own Windows PC. Nothing is uploaded. |
| Results | A ZIP file to download, available for 48 hours | Saved in a folder beside your videos |
| Watching video in the viewer | Up to a viewing allowance per job, for 48 hours | No limit, it plays your own copies of the videos |
| Best for | Occasional jobs, or when you don't have a Windows PC | Large volumes of video and long viewing sessions |
| Get started | [Open the web app](https://app.reflexcameras.co.uk) | [Download for Windows](#windows-desktop-app) |

## How Reflex Flight works

<ol class="structured-numbered-list">
  <li><span><strong>Choose your videos.</strong> Upload a folder to the <a href="https://app.reflexcameras.co.uk">web app</a>, or choose a folder in the <a href="#windows-desktop-app">Windows desktop app</a>. Subfolders, such as one per night or per site, are kept in your results.</span></li>
  <li><span><strong>Check the settings with a free preview.</strong> The defaults suit most footage, and the camera type is picked from your videos' picture size. Preview the result on your own footage, and add tripwire boxes or processing zones if you need them.</span></li>
  <li><span><strong>Process.</strong> Reflex Flight makes one image for each 15 seconds of video, or any length from 5 to 60 seconds, with flight paths drawn on.</span></li>
  <li><span><strong>Review and verify.</strong> Flick through the images in the results viewer, then select flight paths and play them over the original video to confirm what you saw.</span></li>
</ol>

## Example Results

The following examples illustrate the type of outputs produced by the Reflex Flight. Each sequence of summary images highlights movement detected within the analysed video segments. The full-width image under each pair shows the same section with Flight paths turned on, with each animal's path numbered and an arrow showing its direction.

#### Example 1: Thermal Camera Detection

Bat emergence recorded using thermal imaging cameras.  
The processing highlights a trail of motion corresponding to a bat emerging from different locations on a building. The exact emergence location can be identified with ease. Movement in the clouds and bushes is also highlighted but this can be easily be distinguished from the bat activity.

<div class="analysis-media-grid">
  <div class="analysis-media-card">
    <p><strong>Thermal Video 1 - Pixfra A613</strong></p>
    <video controls preload="none" poster="/assets/images/rma/thermal-21-41-15-noaudio-poster.png" width="640" height="512" playsinline>
      <source src="/assets/images/rma/thermal-21-41-15-noaudio.mp4?v=20261009-first-video-fix" type="video/mp4">
    </video>
  </div>

  <div class="analysis-media-card">
    <p><strong>Summary Image - Pixfra A613</strong></p>
    <img src="/assets/images/rma/thermal-21-41-15-noaudio.jpg" alt="Thermal Bat Motion Summary" width="100%">
  </div>

  <div class="analysis-media-card analysis-media-card--wide">
    <p><strong>Flight Paths - Pixfra A613</strong></p>
    <img src="/assets/images/rma/flight-paths/thermal-21-41-15-noaudio.jpg" alt="Flight paths drawn by Reflex Flight" width="100%" loading="lazy">
  </div>
</div>

<div class="analysis-media-grid">
  <div class="analysis-media-card">
    <p><strong>Thermal Video 2 - Nightfox DV2</strong></p>
    <video controls preload="none" poster="/assets/images/rma/ANTThermalEmergence-poster.png" width="1280" height="720" playsinline>
      <source src="/assets/images/rma/ANTThermalEmergence.mp4?v=20261009-faststart-2" type="video/mp4">
    </video>
  </div>

  <div class="analysis-media-card">
    <p><strong>Summary Image - Nightfox DV2</strong></p>
    <img src="/assets/images/rma/ANTThermalEmergence.jpg" alt="Thermal Bat Motion Summary" width="100%">
  </div>

  <div class="analysis-media-card analysis-media-card--wide">
    <p><strong>Flight Paths - Nightfox DV2</strong></p>
    <img src="/assets/images/rma/flight-paths/ANTThermalEmergence.jpg" alt="Flight paths drawn by Reflex Flight" width="100%" loading="lazy">
  </div>
</div>

#### Example 2: Infra-red Camera Detection

Bat emergence events from various buildings, several are difficult to see within the video but clearly displayed in the summary images. Bushes and clouds are moving in the field of view on several images but the bat emergence events are clear, this demonstrates the system’s high motion sensitivity and ability to distinguish between environmental movement and bat activity.

<div class="analysis-media-grid">
  <div class="analysis-media-card">
    <p><strong>IR Video 1 - Sony AX53</strong></p>
    <video controls preload="none" poster="/assets/images/rma/00001-00-04-15-noaudio-poster.png" width="1920" height="1080" playsinline>
      <source src="/assets/images/rma/00001-00-04-15-noaudio.mp4?v=20261009-faststart-2" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>

  <div class="analysis-media-card">
    <p><strong>Summary Image 1 - Sony AX53</strong></p>
    <img src="/assets/images/rma/00001-04-45.jpg" alt="Infra-red Bat Motion Summary 1" width="100%">
  </div>

  <div class="analysis-media-card analysis-media-card--wide">
    <p><strong>Flight Paths 1 - Sony AX53</strong></p>
    <img src="/assets/images/rma/flight-paths/00001-00-04-15-noaudio.jpg" alt="Flight paths drawn by Reflex Flight" width="100%" loading="lazy">
  </div>
</div>

<div class="analysis-media-grid">
  <div class="analysis-media-card">
    <p><strong>IR Video 2 - Sony AX53</strong></p>
    <video controls preload="none" poster="/assets/images/rma/00001-00-15-15-noaudio-poster.png" width="1920" height="1080" playsinline>
      <source src="/assets/images/rma/00001-00-15-15-noaudio.mp4?v=20261009-faststart-2" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>

  <div class="analysis-media-card">
    <p><strong>Summary Image 2 - Sony AX53</strong></p>
    <img src="/assets/images/rma/00001-15-15.jpg" alt="Infra-red Bat Motion Summary 2" width="100%">
  </div>

  <div class="analysis-media-card analysis-media-card--wide">
    <p><strong>Flight Paths 2 - Sony AX53</strong></p>
    <img src="/assets/images/rma/flight-paths/00001-00-15-15-noaudio.jpg" alt="Flight paths drawn by Reflex Flight" width="100%" loading="lazy">
  </div>
</div>

<div class="analysis-media-grid">
  <div class="analysis-media-card">
    <p><strong>IR Video 3 - Canon XA30</strong></p>
    <video controls preload="none" poster="/assets/images/rma/2025-03-11-09-20-43-poster.png" width="1880" height="1004" playsinline>
      <source src="/assets/images/rma/2025-03-11-09-20-43.mp4?v=20261009-faststart-2" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>

  <div class="analysis-media-card">
    <p><strong>Summary Image 3 - Canon XA30</strong></p>
    <img src="/assets/images/rma/2025-03-11-09-20-43.jpg" alt="Infra-red Bat Motion Summary 3" width="100%">
  </div>

  <div class="analysis-media-card analysis-media-card--wide">
    <p><strong>Flight Paths 3 - Canon XA30</strong></p>
    <img src="/assets/images/rma/flight-paths/2025-03-11-09-20-43.jpg" alt="Flight paths drawn by Reflex Flight" width="100%" loading="lazy">
  </div>
</div>

<div class="analysis-media-grid">
  <div class="analysis-media-card">
    <p><strong>IR Video 4 - Sony AX53</strong></p>
    <video controls preload="none" poster="/assets/images/rma/Emergence-0918-poster.png" width="1920" height="1080" playsinline>
      <source src="/assets/images/rma/Emergence-0918.mp4?v=20261009-faststart-2" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>

  <div class="analysis-media-card">
    <p><strong>Summary Image 4 - Sony AX53</strong></p>
    <img src="/assets/images/rma/Emergence-0918.jpg" alt="Infra-red Bat Motion Summary 4" width="100%">
  </div>

  <div class="analysis-media-card analysis-media-card--wide">
    <p><strong>Flight Paths 4 - Sony AX53</strong></p>
    <img src="/assets/images/rma/flight-paths/Emergence-0918.jpg" alt="Flight paths drawn by Reflex Flight" width="100%" loading="lazy">
  </div>
</div>


<div class="analysis-media-grid">
  <div class="analysis-media-card">
    <p><strong>Video 5 - Sony AX53</strong></p>
    <video controls preload="none" poster="/assets/images/rma/Emergence-3547-poster.png" width="3840" height="2160" playsinline>
      <source src="/assets/images/rma/Emergence-3547.mp4?v=20261009-faststart-2" type="video/mp4">
      Your browser does not support the video tag.
    </video>
  </div>

  <div class="analysis-media-card">
    <p><strong>Summary Image 5 - Sony AX53</strong></p>
    <img src="/assets/images/rma/Emergence-3547.jpg" alt="Infra-red Bat Motion Summary 5" width="100%">
  </div>

  <div class="analysis-media-card analysis-media-card--wide">
    <p><strong>Flight Paths 5 - Sony AX53</strong></p>
    <img src="/assets/images/rma/flight-paths/Emergence-3547.jpg" alt="Flight paths drawn by Reflex Flight" width="100%" loading="lazy">
  </div>
</div>

<!-- #### Example 3: Infra-red Footage Vegetation and Insect Movement

A tree branch moving on the edge of a building and a moth passing through the field of view recorded on an infra-red camera.  
This demonstrates the system’s high motion sensitivity and ability to distinguish between environmental movement and potential bat activity.

![Moth Motion Summary](/assets/images/rma/moth.png) -->

## Reviewing your results

### Reading an Image

Each image covers one section of video, 15 seconds unless you change it. The scene is drawn as a faint outline, and everything that moved is painted on top as coloured trails.

* **Bottom right:** when the section starts in the video, as minutes:seconds.
* **Bottom left:** the time of day, if the video's file name gives it.
* **Flight paths:** each animal's path in its own colour. A hollow circle marks the start, an arrow shows the direction at the end, and the number matches the CSV file and the viewer.
* **Tripwire boxes:** drawn in green, with **IN** and **OUT** counts at the top left.
* **Processing zones:** drawn in orange.

A flight that crosses from one section into the next is followed as one path, not cut in two.

### Identifying Species

* Moths appear as smooth, continuous trails.  
* Bats and birds show irregular trails due to wingbeats.  

With practice, you'll start to recognise these patterns more easily.

### The Results Viewer

The results viewer lets you flick through your images, select flight paths and watch them drawn over the video. Most sections have nothing in them, so you can move through a night's footage quickly and stop only where something moved.

* Press **←** and **→** to move between images. Images load ahead, so you can flick through quickly.
* Click a flight path, or press its number key, to select it. Press **A** to play the selected paths over the video, or **Space** to play the whole section.
* Slow playback down to ½×, ¼× or ⅒× for the fastest flights.
* Hold **H** to hide the flight paths and see the motion underneath.
* Press **C** to save a video clip of up to 90 seconds.

In the web app, the viewer is available for 48 hours after a job finishes, and watching video counts against the job's viewing allowance. The desktop app's viewer has no limit, because it plays your own copies of the videos.

### File Naming

Each image is named after its video, followed by when its section starts in the video: `clip01-02-30.jpg` is the section of `clip01.mp4` that starts 2 minutes 30 seconds in. This is the time within the video, not the time of recording.

If a video's file name contains a time span such as `21.53.05-22.29.11.mp4`, as some cameras name their files, Reflex Flight reads the start time from it and shows the time of day on each image.

### What's in Your Results

* **Images:** one per section, with flight paths drawn on, plus a `motion_trails` folder of the same images without them.
* **CSV files:** one per section, listing every point of every flight path, in pixels of the original video.
* **JSON files:** the settings used, times and a summary of each flight path, for your own analysis tools.
* **in_out_counts.csv:** in and out counts for each video, when tripwire boxes are on.
* **failed.txt:** any videos that couldn't be read, or could only be partly read.

## FAQs

**Has the software been tested, and how accurate is it?**

Yes. The system has been tested in real-world scenarios, including for thermal and infrared recordings. It has been used on emergence and full nights of video as well as crossing point surveys.

It has consistently demonstrated reliable detection of bat movements, including emergence events, re-entries and flight lines.

**How much does a two-hour survey cost to process?**

Two hours of footage cost £16 + VAT to process in the web app. With the Windows desktop app, processing is included in your annual subscription.

**What resolution should I record in?**

Standard-resolution video is sufficient for accurate analysis, so there is no requirement to record in high resolutions like 4K unless you specifically need that level of detail for your own review purposes.

Proper **lighting** and **camera positioning** are far more important factors, as they have a greater influence on the clarity and usefulness of the recorded footage.

**Which video files can I use?**

MP4, MTS, MOV, AVI, MKV, M4V and MXF, up to 4096 pixels on the longest side, so 4K is fine. In the web app, each video can be up to 50 GB and each job up to 100 GB. Keep one camera type per job, because the camera setting applies to every video in it.

**What happens to videos I upload to the web app?**

They are deleted automatically 3 days after upload, and your results ZIP is available to download for 48 hours after the job finishes. Always keep your own copy of your videos. For full details, see the [Privacy Notice](https://app.reflexcameras.co.uk/privacy).

**How do I get the best results?**

* Mount the camera firmly and point it at a steady background where you can, away from moving vegetation, water and cobwebs.
* For roost counts, place the camera so bats fly clearly across the entrance, with the entrance well inside the frame.
* Clean the lens or window: dirt and condensation blur small animals.
* Start with the default settings and use the free preview on a few of your own videos before processing.

## Windows desktop app

The Reflex Flight desktop app processes video on your own Windows PC, so nothing is uploaded. That suits large volumes of footage and long review sessions. It uses the same detection, the same settings and the same results viewer as the web app.

<div class="analysis-download">
  <p class="field-code">VERSION {{ page.desktop_version }} / WINDOWS 10 OR 11, 64-BIT</p>
  <a class="analysis-download__button" href="{{ page.desktop_download_base }}/ReflexFlight.exe">Download ReflexFlight.exe <span aria-hidden="true">↓</span></a>
  <p class="analysis-download__checksum"><span>SHA-256</span> <code>{{ page.desktop_sha256 }}</code></p>
</div>

### What you need

* Windows 10 or 11, 64-bit.
* The Microsoft Edge WebView2 runtime, which comes with Windows 10 and 11.
* No installer: Reflex Flight is a single program. Double-click ReflexFlight.exe to run it.

### Free trial and licences

Using the results viewer is free. To process video, start a free trial by signing in with your Google account at [app.reflexcameras.co.uk](https://app.reflexcameras.co.uk). The trial covers 20 minutes of video. Trial minutes are counted online, so you need an internet connection while processing.

After the trial, the app needs a licence key. Licences are managed at [app.reflexcameras.co.uk](https://app.reflexcameras.co.uk). A key works on one PC at a time: deactivate it in the app to move it to another PC. The app needs to go online at least once every 14 days to check the licence.

Results are saved in a folder beside your videos. You can stop a run and start it again later, and it carries on where it left off.

### If Windows shows a warning

The app isn't code-signed yet, so the first time you open it Windows SmartScreen may show "Windows protected your PC". To continue:

<ol class="structured-numbered-list">
  <li><span>Select <strong>More info</strong>.</span></li>
  <li><span>Check that the app name is <strong>ReflexFlight.exe</strong>.</span></li>
  <li><span>Select <strong>Run anyway</strong>.</span></li>
</ol>

Only do this for a copy of ReflexFlight.exe downloaded from this page.

### Terms and privacy

Use of the desktop app is covered by the [Terms](https://app.reflexcameras.co.uk/terms) (section 3a) and the [Privacy Notice](https://app.reflexcameras.co.uk/privacy). For anything else, [contact Reflex Cameras]({{ '/#contact' | relative_url }}).
