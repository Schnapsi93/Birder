# Birder 🐦

An Android app for learning to recognise birds by their songs and calls.
Birder downloads recordings from [xeno-canto](https://xeno-canto.org), plays them in a
shuffled "flashcard" stream that announces each species by voice, and tests you with a
timed multiple-choice quiz. Species names can be shown and spoken in **Slovenian**,
**English** or **scientific** (Latin) form.

---

## Features

### 🎧 Random Learn
- Plays all recordings in your library in a random order.
- Each recording plays for a set **listening time** (default 15 s, configurable 0–300 s),
  then moves on to the next one.
- **Hands-free mode**: after each recording, text-to-speech says the species name
  (Slovenian, English or scientific), so you can learn without looking at the screen.
  Handy for walks, driving or cycling.
- Shows species names, sound type (song, call, alarm call…), recording quality,
  recordist, country and date.
- Play/pause, previous/next and a seek bar. The screen stays on while the app is in use.

### ❓ Quiz
- Plays a recording, then gives you **5 seconds** to pick the right species from
  **6 options**.
- +10 points per correct answer, with sound feedback for right and wrong answers.
- After each answer the app shows the species in all three name forms.
- Pause/resume at any time, and see your final score and percentage at the end.

### 🗂 Species management
- **Download species**: fetch recordings from the xeno-canto API v3, filtered by
  - country and/or continent,
  - an optional list of species (scientific names, one per line or comma-separated),
  - recording quality (A–E, default A + B),
  - sound types (song, call, alarm call, flight call, drumming…),
  - maximum recordings per species (best quality is downloaded first).
  Files that are already there are skipped, and `metadata.json` is updated automatically.
- **Set species to train**: turn individual species on or off for Learn and Quiz
  without deleting them. Includes search and a toggle for the name language.
- **Remove species**: delete the selected species' recordings from the phone and from
  `metadata.json`.
- **Slovenian names**: if `slovenian_names.xlsx` is present, Slovenian names are
  added to the metadata automatically after each download (or on demand).

### ⚙️ Settings
- Listening duration, hands-free mode, TTS volume and TTS language.
- Your own xeno-canto API key (under advanced settings).

---

## Requirements

| | |
|---|---|
| Android | 8.0 (API 26) or newer, targets API 36 |
| Build | Android Studio, Gradle 8.13, AGP 8.11, Kotlin 2.0, JDK 11+ |
| Network | Needed only to download recordings |
| TTS | A text-to-speech engine with the chosen language installed (for hands-free mode) |

---

## Getting started

### 1. Build and install

```bash
git clone https://github.com/Schnapsi93/Birder.git
cd Birder
./gradlew installDebug          # or open in Android Studio and press Run
```

### 2. Grant storage access
Birder reads and writes audio in the shared `Music` folder. The first time you start
**Random Learn** or **Quiz**, the app sends you to the system settings:

- **Android 11+**: enable **"Allow access to manage all files"** for Birder.
- **Android 10 and older**: accept the storage permission prompt.

### 3. Get some recordings
Open **Set species → Download species**, pick a country (for example *Slovenia*),
choose your quality and sound-type filters and start the download. You can use
**Test API** first to check the connection.

### 4. (Optional) Add Slovenian names
Copy `slovenian_names.xlsx` to `Music/Birder/` on the phone. The first sheet is read
with:
- column **I** (9th column) = scientific name
- column **J** (10th column) = Slovenian name
- row 1 = header (skipped)

Names are filled in after every download, or you can run the patch manually from the
download screen.

---

## Data layout on the device

```
/storage/emulated/0/Music/Birder/
├── slovenian_names.xlsx              # optional, Slovenian name lookup
└── bird_sounds/
    ├── metadata.json                 # recording info, grouped by species and sound type
    ├── Turdus merula/
    │   ├── song/
    │   │   ├── XC123456.mp3
    │   │   └── XC234567.mp3
    │   └── call/
    │       └── XC345678.mp3
    └── Erithacus rubecula/
        └── song/
            └── XC456789.mp3
```

You can also copy recordings onto the phone yourself. Use the same
`<Scientific name>/<sound type>/` structure (`.mp3` and `.wav` are supported).
Entries in `metadata.json` are matched to files in **alphabetical filename order**
within each sound-type folder.

<details>
<summary><code>metadata.json</code> format</summary>

```json
{
  "Turdus merula": {
    "song": [
      {
        "xc_id": "123456",
        "scientific_name": "Turdus merula",
        "common_name": "Common Blackbird",
        "slovenian_name": "kos",
        "quality": "A",
        "length": "0:45",
        "recordist": "…",
        "country": "Slovenia",
        "date": "2024-04-12",
        "license": "//creativecommons.org/licenses/by-nc-sa/4.0/",
        "xc_url": "https://xeno-canto.org/123456"
      }
    ]
  }
}
```
</details>

---

## Project structure

```
app/src/main/java/com/yourname/birder/
├── MainActivity.kt            # Home screen, storage permissions, starts Learn / Quiz
├── PlayerActivity.kt          # Random Learn player with hands-free TTS
├── QuizActivity.kt            # Timed multiple-choice quiz
├── SettingsActivity.kt        # User settings and advanced settings (API key)
├── SpeciesMenuActivity.kt     # Menu: train / download / remove species
├── SpeciesSelectActivity.kt   # Turn species on/off for training
├── DownloadActivity.kt        # Download UI, API test, Slovenian name patch
├── RemoveSpeciesActivity.kt   # Delete species from disk and metadata
├── XenoCantoDownloader.kt     # xeno-canto API v3 client and file downloader
├── MetadataPatcher.kt         # Adds Slovenian names from xlsx (Apache POI)
├── BirdRepository.kt          # Scans the library, reads metadata, shuffles and filters
├── BirdSong.kt                # Data model for one recording
└── BirdAdapter.kt             # RecyclerView adapter

photos/
└── photo_downloader.py        # Helper script: gets bird images from Wikipedia / Wikimedia Commons
```

**Libraries:** AndroidX (AppCompat, ConstraintLayout, RecyclerView), Material Components,
Kotlin Coroutines, OkHttp 4, Apache POI 5.

---

## xeno-canto API key

The xeno-canto API v3 needs a personal key. Get one by signing up at
[xeno-canto.org](https://xeno-canto.org) (your key is shown on your account page), then
enter it in **Settings → Advanced → API key**.

---

## Credits and licensing of recordings

- Bird recordings come from **[xeno-canto](https://xeno-canto.org)** and belong to
  their recordists. Each one has its own Creative Commons license, which is saved in
  `metadata.json` (`license` field). Please follow those terms, and **do not commit
  downloaded recordings to this repository**.
- Bird images (from `photo_downloader.py`) come from Wikipedia / Wikimedia Commons and
  carry their own licenses.

## Roadmap ideas
- Show bird photos in Learn and Quiz
- Quiz settings (number of options, answer time)
- Statistics on which species you mix up most
