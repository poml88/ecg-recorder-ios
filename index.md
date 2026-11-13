---
title: "ECG Recorder App for Polar H10 (iOS)"
title_tagline: "Record, Review & Export ECG"
subtitle: "Record Polar H10 data, review live and saved ECG, and share 30-second PDF excerpts on iPhone and iPad."
description: "Record ECG, HR, RR and HRV with Polar H10. Review live ECG, reopen saved recordings, and export selected 30-second ECG excerpts as PDF, plus CSV and EDF data."
screenshots_string: "Screenshots"
screenshots_intro: "Explore recording, live ECG review, saved recordings, PDF export, and Apple Health. Tap any screenshot to enlarge it."
lang: en
app_icon: "/assets/img/app-icon.png"
permalink: /
---

<section class="landing-intro">
  <p class="eyebrow">Built for Polar H10 users who want their data on iPhone and iPad</p>
  <p class="lead">Record ECG, heart rate, RR intervals, and HRV from the Polar H10. Look back through live ECG while recording continues, reopen saved recordings, and share the 30 seconds that matter as a PDF.</p>

  <div class="value-grid">
    <div class="value-card">
      <h3>Capture complete sessions</h3>
      <p>Record ECG, HR, RR, and HRV data from the Polar H10 with timestamps and elapsed time.</p>
    </div>
    <div class="value-card">
      <h3>Review live and saved ECG</h3>
      <p>Scroll and zoom through the last five minutes of live ECG or open a saved recording in the built-in file viewer.</p>
    </div>
    <div class="value-card">
      <h3>Share a 30-second ECG PDF</h3>
      <p>Export the latest live ECG or a selected excerpt from live review or a saved recording. Keep full-session data as CSV, EDF, and legacy text files.</p>
    </div>
  </div>

  <div class="trust-strip" aria-label="Key features">
    <span>130 Hz ECG capture</span>
    <span>CSV, EDF, PDF export</span>
    <span>Apple Health for HR, RR, and HRV</span>
    <span>Live review and file viewer</span>
  </div>
</section>

{% include screenshots.html %}

## Why people use this app

- Record ECG from the Polar H10 without needing a Mac or PC.
- Export data in formats that work well for analysis, sharing, or archiving.
- Review ECG, HR, RR, and HRV charts while recording continues.
- Revisit saved ECG recordings, jump between markers, and export selected 30-second excerpts as PDF.

## Live review without interrupting recording

Tap the pause button in a live chart to inspect the data while recording continues in the background. For ECG, you can scroll and pinch to zoom through a snapshot of the last five minutes, adjust the paper speed and amplitude gain, and use the centre cursor to locate a moment. Tap the play button to return to the live trace. HR, RR, and HRV charts also support scrolling and zooming during review.

Set markers as you record, or place a marker at the cursor during ECG review. Markers placed during review are saved in the EDF+ recording when they fall within the active recording.

## Open saved ECG recordings

The built-in file viewer lets you browse ECG recordings stored on your device or in iCloud Drive when enabled. Open the app’s EDF, CSV, or legacy TXT recordings directly on iPhone or iPad, scroll through the waveform, pinch to zoom, and adjust the amplitude gain. Use the position slider to move through a session, or jump to a marker using the previous/next buttons or marker list.

## Export the 30 seconds you choose

From the live ECG chart, export the most recent 30 seconds directly. To choose an earlier moment, enter live review or open a saved recording, move the centre cursor to the moment you want, tap **Select 30 s**, then **Save PDF**. The selection is centred on the cursor where possible and shifts inward near the start or end. If fewer than 30 seconds are available, it uses the available duration.

PDFs use an A4 ECG-style grid at 25 mm/s and 10 mm/mV, ready to view, share, or print. Each PDF contains the selected excerpt; full recordings remain available as data files for further analysis. PDF export requires premium access.

## How it works
Connect the Polar H10 over Bluetooth, start a recording, and view the incoming data live on iPhone or iPad. The app records ECG, heart rate (HR), and R-R interval (RR) data and can calculate HRV from accepted RR intervals. **Minimum H10 firmware for ECG is 3.0.35.**

With premium access through a subscription or one-time purchase, recordings are saved to the ECG Recorder App’s directory on your device or in iCloud Drive when enabled, accessible in the Files app. File names are based on the recording start time. ECG is exported as `.csv`, `.edf`, and a legacy ASCII text file. HR and RR are exported as `.csv` plus legacy ASCII text files. HRV is exported as `.csv`. The CSV files include local timestamps and elapsed seconds, so in most cases there is no need to create a separate time column manually. Premium features also include live charts of ECG, HR, RR, and HRV with review, plus PDF export from live ECG and saved recordings.

## Export and analysis
- `ECG`: sampled at about 130 Hz in microvolts (`uV`), exported as `.csv`, `.edf`, and legacy ascii text.
- `HR`: about one value per second, exported as `.csv` and legacy ascii text.
- `RR`: beat-to-beat timing in milliseconds, exported as `.csv` and legacy ascii text.
- `HRV`: calculated from accepted RR intervals and exported as `.csv` with RMSSD and SDNN.

The ECG CSV export contains timestamps and elapsed seconds. Open saved recordings in the app’s file viewer, or use `.edf` files in [EDFbrowser](https://www.teuniz.net/edfbrowser) and CSV files in Numbers or Excel. For sharing or printing, export a selected 30-second ECG excerpt as an A4 PDF from live review or the file viewer, or export the latest 30 seconds directly from the live chart. Some [sample ECG data](/ecg-examples/examples.html) and [demo videos](/demo-video/videos.html) are available for import into Apple Numbers and EDFbrowser.

## App support and contact
Please email **ecg-recorder [ a t ] cmdline [ d o t ] net** with all questions and comments. Or open an issue on [GitHub](https://github.com/poml88/ecg-recorder-ios).

## Note on Apple Health Support
Apple does not allow third-party apps to write ECG waveforms to Apple Health, except for ECGs recorded by Apple Watch. This app can, however, export three other data types to Apple Health when enabled in Settings: heart rate, beat-to-beat timing, and HRV (SDNN).

## Demo videos
Have a look at the demo videos and sample data for opening recordings in Apple Numbers or EDFbrowser.
- [Demo how to open txt ascii ECG data file in numbers on iphone](https://youtu.be/N58LFXaAeIQ)
- [Demo convert txt file with EDFbrowser](https://youtu.be/dLscFwdWxSE)

### ECG DATA
According to specifications ECG data is collected at a rate of 130 Hz (my device works at 130.061 Hz) in microvolts (µV). That means that there is one value every 7.692 milliseconds (ms). For a 10 minute recording that is about 78000 values. When importing the data into e.g. Microsoft Excel or Apple Numbers, you can divide all ECG values by 1000 to receive millivolts (mV). The ECG CSV export already contains timestamp and elapsed_seconds columns.
The marker button in the live ECG chart adds a point marker, with a legacy value of 2000 µV in CSV and TXT data and an annotation in EDF+. Markers appear as flags in live review and the file viewer. A marker placed at the cursor during review is saved in EDF+ only, without changing existing ECG samples.

ECG recordings are also exported directly as `.edf` files, which can be opened in the app’s file viewer or the open source software [EDFbrowser](https://www.teuniz.net/edfbrowser). PDF export covers the latest 30 seconds of live ECG or a selected excerpt from live review or a saved recording, on an A4 ECG-style grid (25 mm/s, 10 mm/mV). Some [sample ECG data](/ecg-examples/examples.html) and [demo videos](/demo-video/videos.html) for import into Apple Numbers and EDFbrowser are available.

### HR DATA
There is about one HR value (average beats per minute, bpm) recorded per second. HR CSV exports include local timestamps and elapsed seconds.

### RR DATA
The RR interval is the time elapsed between two successive R-waves of the QRS signal on the electrocardiogram (the reciprocal is the HR). RR intervals are recorded in ms. RR CSV exports include local timestamps and elapsed seconds.

### HRV DATA
HRV is calculated from accepted RR intervals and exported as RMSSD and SDNN in milliseconds. To reduce obvious artifacts, RR intervals outside 300-2000 ms are ignored, intervals that differ by more than 200 ms from the previous accepted interval are rejected, and once a short baseline is available, intervals must stay within 20% of the recent median. HRV CSV exports include local timestamps, elapsed seconds, window length, RR count, RMSSD, and SDNN.

## TERMS OF SERVICE
Please note: This app is for informational purpose only. Use of the app and site is not intended to be a substitute for professional medical advice and you should promptly contact your own health care and/or provider regarding any medical conditions or medical questions that you have. THE APP AND WEB SITE DO NOT OFFER MEDICAL ADVICE, AND NOTHING CONTAINED IN THE CONTENT IS INTENDED TO CONSTITUTE PROFESSIONAL ADVICE FOR MEDICAL DIAGNOSIS OR TREATMENT.

## Why did I make this app?
I am a passionate runner and was looking for a heart rate monitor for sports application. I came across the Polar H10 and was intrigued by the possibility to obtain real ECG data from this device. To my surprise in late 2019 there was no iOS app on the App Store which offered recording or displaying of the data. There was one exception, but it was quite costly and not clear what was offered. Since I saw no other options and Polar provides a very good SDK vor the H10, I decided to develop my own app.

## Why an app with subscriptions?
It turned out very soon that development of this app will consume a significant amount of time and in the end also costed money. I hope that the small fee asked will compensate a little bit for the invested time and money.\
The app is free to download to get a first impression and connect to a device. It is possible to see a few seconds of the live charts. To activate the premium features, please make one of the available IN-APP purchases. Each subscription has a one week free trial, so all features can be tried free of charge. I found that a model of subscriptions of various durations with a one week free trial will be the most fair. It is also possible to do a one time payment without any recurring subscriptions.

This App uses the excellent Purchase and PolarBle SDKs.

> **Note:** The German versions of the [Impressum]({{ site.de_impressum_path | relative_url }}) and the [Privacy Policy]({{ site.de_privacy_path | relative_url }}) are the legally binding versions.
