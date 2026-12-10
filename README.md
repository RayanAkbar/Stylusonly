# Stylus Only — a notes app with palm rejection

A drawing and notes app that only responds to your stylus tip. It ignores your palm, the side of your hand and resting fingers.

## How it decides what is the stylus

- **Real pens** (S Pen, USI, or any pen that Android reports as a "stylus") are always accepted. Once the app sees one, it can ignore every finger and palm touch.
- **Passive rubber or disc styluses** look exactly like a finger to Android. For these, the app goes by **contact size**. Calibration measures your stylus, fingertip and palm. After that, anything bigger than the stylus tip is ignored.
- **Palms that start small:** a new stroke is held back for about 60 ms. If the contact grows in that time, it is thrown away. If a stroke that is already drawing grows a lot later, it is removed.
- **Fingers resting near your palm** are ignored. The default distance is 30 mm.
- **Touches Android cancels itself** are dropped.

## Build the APK

### Option A: GitHub, no PC needed
1. Create a new GitHub repository and upload every file in this folder, including `.github/workflows/build.yml`.
2. Open the **Actions** tab. The "Build APK" workflow runs on its own, or you can run it with **Run workflow**.
3. When it finishes (about 4 minutes), open the run and download **StylusOnly-apk**. Unzip it to get `app-debug.apk`.

### Option B: Android Studio on a PC
Open this folder in Android Studio, then choose **Build → Build App Bundle(s)/APK(s) → Build APK(s)**.

## Install on the tablet
Open `app-debug.apk` on the tablet. Allow "Install unknown apps" for your browser or file manager when Android asks.

## First use
1. Tap **Calibrate** and follow the 3 steps: stylus tip, then fingertip, then palm.
2. Turn **Debug** on to see each touch. Green means it is drawing, yellow means it is being checked, red means it is ignored. Each touch also shows its size and the reason it was judged that way.
3. Use **Settings** to fine-tune the size limit, the palm distance and the delay.

Your drawings are saved as PNG files in `Pictures/StylusOnly`.

## Limits
- This works only inside this app. Android doesn't let a normal app filter touches for the whole system or for other apps.
- With a passive stylus, the size check works only if the stylus tip looks smaller to the screen than your fingertip. Fine-tip disc styluses usually do. Thick rubber-dome styluses often don't. Calibration tells you which kind you have. Palms are rejected either way.
