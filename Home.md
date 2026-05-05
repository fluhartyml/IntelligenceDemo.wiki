<p align="center">
  <img src="images/icon-light.png" alt="IntelligenceDemo icon" width="180">
</p>

# IntelligenceDemo — Page Capture

A teaching app for Apple's on-device intelligence frameworks. Pick a photo of a page, sign, receipt, or note, and the app reads the text on it using Apple's Vision framework — no servers, no accounts, no network. iOS-first.

This wiki has two halves. The **User's Manual** explains how to use the app and what it does. The **Developer's Manual** opens the hood — architecture, source files, frameworks, build steps, and the roadmap for the upcoming chapters.

This is the companion app for the *Claude's X26 Swift6 Bible* chapter that teaches Vision, NaturalLanguage, and CoreML. Phase 1 ships the Vision portion; later phases land NaturalLanguage entity extraction, a CoreML page-type classifier, and SwiftData persistence.

---

# User's Manual

## About

IntelligenceDemo (codename *Page Capture*) is a tiny utility that turns a photo of any page into selectable, copyable text. Point your camera at a sign, receipt, recipe card, business card, or handwritten note; pick the photo from your library; the app extracts the text using Apple's on-device OCR.

IntelligenceDemo is not a document scanner — the system Photos library is the input, with no scan crop or perspective correction. For perspective-corrected document scanning, see the companion app *Snap&ScanKeeper* — taught in the book's evolution chapter and documented at [github.com/fluhartyml/Snap-ScanKeeper/wiki](https://github.com/fluhartyml/Snap-ScanKeeper/wiki). IntelligenceDemo focuses on the OCR pipeline itself.

## What you'll see

When you open the app, you'll see a single screen with the title **Page Capture**, a "Pick a photo" button, and a short hint about what the app does.

<p align="center">
  <img src="images/01-launch-empty-state.png" alt="Empty launch state" width="360">
</p>

Tap **Pick a photo** and the system Photos picker opens. Notice the "Private Access to Photos" banner — IntelligenceDemo can only see the items you select, not your entire library.

<p align="center">
  <img src="images/02-photos-picker-private-access.png" alt="Photos picker with private access" width="360">
</p>

Pick any photo with text on it. IntelligenceDemo shows the photo and runs OCR.

<p align="center">
  <img src="images/03-photo-picked-displayed.png" alt="Picked photo displayed" width="360">
</p>

The extracted text appears below the photo. Tap-and-hold to select and copy.

<p align="center">
  <img src="images/04-extracted-text.png" alt="Extracted text" width="360">
</p>

If a photo has no readable text, IntelligenceDemo says so. If recognition fails for some reason, the error is shown inline.

## How to use

1. Tap **Pick a photo**.
2. The system Photos picker opens. Choose any photo with text on it.
3. IntelligenceDemo displays the photo, then runs OCR.
4. The extracted text appears below the photo. Tap-and-hold to select and copy.

That's the whole loop in Phase 1.

## Permissions

None required. Phase 1 uses Apple's `PhotosPicker` control, which lets you pick a photo without granting the app blanket access to your photo library. iOS hands the picked image to the app and nothing else.

If you're surprised the app didn't ask "Allow access to Photos?" — that's intentional, and the architecture is explained in **Developer's Manual → [Why no permission prompt?](Home#why-no-permission-prompt)**.

Future phases that add a live camera-capture mode will request `NSCameraUsageDescription` at that time.

## Privacy

Everything happens on-device. Vision OCR runs locally; no image, no extracted text, and no metadata leaves your phone. The app makes no network calls and has no analytics, advertising SDK, or telemetry.

Read the project privacy statement at [fluharty.me/privacy](https://fluharty.me/privacy).

## Send feedback

Bugs, feature requests, and feedback land via the GitHub repo at [github.com/fluhartyml/IntelligenceDemo](https://github.com/fluhartyml/IntelligenceDemo).

## Roadmap

| Phase | Capability |
|---|---|
| **Phase 1 (current)** | Vision OCR on a picked photo |
| Phase 2 | NaturalLanguage entity extraction (people, places, dates) |
| Phase 3 | CoreML page-type classifier (receipt, recipe, business card, document, sign) |
| Phase 4 | SwiftData persistence — save captured pages as a searchable library |
| Phase 5 | AVFoundation camera capture — alternative input |

---

# Developer's Manual

## Identification

| Field | Value |
|---|---|
| App name | IntelligenceDemo |
| Display name | IntelligenceDemo |
| Repo | [github.com/fluhartyml/IntelligenceDemo](https://github.com/fluhartyml/IntelligenceDemo) |
| Bundle ID | `com.Claudes-X26-Swift-Bible.IntelligenceDemo` |
| Platform | iPhone + iPad (iOS family) — Mac support deferred to a later phase |
| Min deployment target | iOS 26 |
| Version | v0.1 (Phase 1 of 5) |

## Quick reference

Phase 1 is intentionally minimal. Two source files (`IntelligenceDemoApp.swift`, `ContentView.swift`) plus the Xcode-wizard scaffolding. No SwiftData, no NaturalLanguage, no CoreML, no networking. The whole OCR pipeline lives in `ContentView.recognizeText(in:)`.

## Architecture

Single SwiftUI view. State lives in `@State` properties on `ContentView`:

- `pickedItem: PhotosPickerItem?` — what the user picked from the system picker
- `pickedImage: UIImage?` — the loaded image data, used both for display and OCR input
- `extractedText: String` — what Vision returned
- `isProcessing: Bool` — drives the spinner

The flow is one async chain. `PhotosPicker` selection fires `onChange`, which calls `load(item:)`, which loads the picked photo's `Data` via `loadTransferable`, decodes to `UIImage`, then calls `recognizeText(in:)`. That method wraps `VNRecognizeTextRequest` with `.accurate` recognition level and `usesLanguageCorrection` enabled, then returns the joined top candidates.

No service layer, no view models, no coordinators. The chapter teaches OCR as a library function, not as a layered architecture.

## Source file index

| File | Purpose |
|---|---|
| `IntelligenceDemoApp.swift` | App entry point. Single `WindowGroup` with `ContentView()`. |
| `ContentView.swift` | The whole Phase 1 surface — picker, image display, OCR call, extracted-text display. |

## Frameworks and APIs

| Framework | What it provides |
|---|---|
| `SwiftUI` | View hierarchy, `@State`, `NavigationStack`, `ScrollView`, `Image` |
| `PhotosUI` | `PhotosPicker` system picker control + `PhotosPickerItem.loadTransferable(type:)` |
| `Vision` | `VNRecognizeTextRequest`, `VNImageRequestHandler` for on-device OCR |

## Entitlements and Info.plist

None added in Phase 1. `PhotosPicker` does not require `NSPhotoLibraryUsageDescription` because iOS hands the chosen photo to the app via the system picker without granting library-wide access.

The wizard's stock `IntelligenceDemo.entitlements` and `Info.plist` are left as-is.

## Why no permission prompt?

Long-time iOS developers expect a "Photos" permission alert any time an app touches the photo library. IntelligenceDemo doesn't trigger one — and that's by design, not an oversight. The reason is which framework the app uses.

**Two doors into the photo library:**

| Framework | What it gives | Permission needed? |
|---|---|---|
| `PhotosUI` (used here) | `PhotosPicker` — a system-process picker that runs outside the app's sandbox | **No** |
| `Photos` (not imported) | `PHPhotoLibrary`, `PHAsset` — direct access to the photo library | **Yes** — `NSPhotoLibraryUsageDescription` required |

**The architecture: user-mediated access.**

`PhotosPicker` doesn't run inside the app. When the user taps "Pick a photo," iOS launches a system process (Apple's code, not the app's) that displays the photo library. That process knows which photo the user picked. Only the picked photo's data is then copied into the app's sandbox. The app itself never read the library.

The sandbox is intact — actually more strictly enforced than the old way. What changed is that Apple built an architecture where the app doesn't need to *ask* permission for what it never *sees*. The user's deliberate pick *is* the permission grant. Apple calls this "user-mediated access."

**The librarian analogy.** Imagine the photo library as a locked archive. The old way: you (the app) ask the building manager (the user) for the master key, and once you have it you can browse every aisle. The new way: a librarian (`PhotosPicker`) stands inside the locked room. You hand the librarian a request slip ("show the user their library"); the user points to the file they want; the librarian carries that one file out to you. The archive was never opened to you, so no master key was ever needed.

**Same pattern, other frameworks:**
- `DocumentPicker` — pick a file from anywhere, no Files-app permission required
- `ShareSheet` — send content to a recipient, no Contacts permission required
- Drag-and-drop from another app — no special permission

The pattern: a system-process intermediary handles user input, the app receives only what the user explicitly chose to share.

**Receipts (verifiable in this repo):**

- `Info.plist` contains no `NSPhotoLibraryUsageDescription` key
- `ContentView.swift` imports `PhotosUI`, not `Photos`
- No call to `PHPhotoLibrary.requestAuthorization` exists anywhere
- The screenshot sequence (figures 01 → 02) shows the picker opening directly with no intervening permission alert

Apple's docs: see [PhotosPicker](https://developer.apple.com/documentation/photoskit/photospicker) and the iOS privacy guidance in the [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/privacy).

**When you'd choose the other path.** `PHPhotoLibrary` (with permission) is the right call when an app needs library-wide queries — for example, "find every photo taken at a given GPS location" or "build a thumbnail grid of recent photos with custom UI." For OCR-on-one-photo, the picker is the right fit; the chapter teaches OCR, and the picker keeps the privacy story clean.

## Build and distribute

```
cd ~/Developer.complex/ClaudesX26Swift6BibleApps/IntelligenceDemo
xcodebuild -project IntelligenceDemo.xcodeproj \
           -scheme IntelligenceDemo \
           -destination 'generic/platform=iOS Simulator' \
           -configuration Debug build
```

Phase 1 has not been distributed. App Store submission waits for Phases 2–4 to land — a single-feature OCR utility is too thin for App Review's "complete and final" guideline (Apple Guideline 2.1). Distribution gates open after Phase 4 (persistence) when there's a real captured-pages library to populate.

## Symptom → recovery

**"Recognition failed: …" appears in the text area.** Vision could not read the image. Common causes: the photo has no text, the photo is too low-resolution, the text is rotated more than 45° from horizontal. Try a clearer photo or rotate it to roughly upright before recognizing.

**The app shows "No text found in this photo."** Vision ran successfully but returned zero observations. The photo is text-free or the text is too small / blurry to be read.

**Build error referencing `Item.swift`.** The Xcode wizard's `Item.swift` was deleted in Phase 1. If a stale derived-data cache references it, clean the build folder (Product → Clean Build Folder).

## Decision log

| Decision | Why |
|---|---|
| Phase 1 = Vision only | Each chapter section maps to one framework; Vision is the entry point. NaturalLanguage and CoreML land in their own phases so the chapter narrative stays one-thing-at-a-time. |
| `PhotosPicker` as input, not camera | Simpler — chapter focuses on OCR, not capture pipeline. Camera input is a Phase 5 follow-on. |
| Inline OCR call (no `OCRService` extracted) | Premature abstraction. The OCR call is small and the chapter teaches it inline before any refactor. A service layer can be extracted later if a second consumer needs the same pipeline. |
| Stock wizard `Item.swift` deleted | Unrelated to the OCR app. `IntelligenceDemoApp.swift` and `ContentView.swift` rewrote in place since they're required project members. |
| Tinted icon slot left empty | iOS auto-generates a tinted variant from the light icon. Same call as OPerationsHOS. A tinted-specific PNG can be added later. |

## Version history

| Version | Date | Notes |
|---|---|---|
| v0.1 | 2026-05-05 | Phase 1: Vision OCR on a picked photo. |

## Future work

- **Phase 2 — NaturalLanguage.** Add `NLTagger` to find people, places, dates, and organizations in the extracted text. Highlight entities inline.
- **Phase 3 — CoreML.** Bundle a small `.mlmodel` page-type classifier. Tag captures as receipt / recipe / business card / document / sign.
- **Phase 4 — SwiftData persistence.** Save captures with their photo, extracted text, entities, and class. Browse and search the library.
- **Phase 5 — Camera capture.** Add `AVFoundation` single-shot camera as an alternative to `PhotosPicker`. Adds `NSCameraUsageDescription`.

---

# Companion figures

| # | Figure | File |
|---|---|---|
| — | Icon — light variant | `images/icon-light.png` |
| — | Icon — dark variant | `images/icon-dark.png` |
| 01 | Empty launch state | `images/01-launch-empty-state.png` |
| 02 | Photos picker (Private Access) | `images/02-photos-picker-private-access.png` |
| 03 | Photo picked and displayed | `images/03-photo-picked-displayed.png` |
| 04 | Extracted text | `images/04-extracted-text.png` |

<p align="center">
  <img src="images/icon-light.png" alt="Light variant" width="180">
  &nbsp;&nbsp;
  <img src="images/icon-dark.png" alt="Dark variant" width="180">
</p>

Phase 1 verified on iPad (1488×2266) — `PhotosPicker`, `VNRecognizeTextRequest`, and the SwiftUI layout all worked unchanged on the iPad form factor.
