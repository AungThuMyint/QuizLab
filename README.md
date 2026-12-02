# QuizLab

**QuizLab** is an offline-first exam simulator for Windows, Android and the web.
Create or import your own question banks, take timed mock exams, practise in
training mode, and review detailed results — everything runs on your device.

**Current version: v0.1.1**

---

## Download

### Windows (x64)

| Build | Download |
| --- | --- |
| Installer (recommended) | [QuizLab_0.1.1_x64-setup.exe](https://github.com/AungThuMyint/QuizLab/releases/latest/download/QuizLab_0.1.1_x64-setup.exe) |
| MSI package | [QuizLab_0.1.1_x64_en-US.msi](https://github.com/AungThuMyint/QuizLab/releases/latest/download/QuizLab_0.1.1_x64_en-US.msi) |
| Portable (no install) | [QuizLab_0.1.1_x64_portable.exe](https://github.com/AungThuMyint/QuizLab/releases/latest/download/QuizLab_0.1.1_x64_portable.exe) |

### Android

| Build | Download |
| --- | --- |
| Universal APK (Android 7.0+) | [QuizLab_0.1.1.apk](https://github.com/AungThuMyint/QuizLab/releases/latest/download/QuizLab_0.1.1.apk) |

> On Android, allow installing apps from unknown sources for your browser or
> file manager, then open the APK to install.
>
> **Upgrading from v0.1.0:** v0.1.1 is signed with a new Android key, so uninstall
> the old app first, then install v0.1.1. Your exams are stored on the device and
> must be exported as a backup before uninstalling and imported again afterwards.

### Web

Use QuizLab instantly in the browser: **https://quizlab.syscloudmyanmar.com**

---

## Features & Capabilities

### Create and organise exams
- Build exams from scratch with a rich-text question editor
- Organise questions into multiple sections
- Five question types: single choice, multiple choice, true/false,
  fill-in-the-blank, and ordering/sequence
- Add explanations and images to questions
- Set passing score, time limit, shuffle questions and shuffle options
- Edit, duplicate, reorder and delete questions and sections

### Two study modes
- **Exam Mode** — timed simulation with a countdown timer, question palette,
  flagging, and a submit confirmation
- **Training Mode** — untimed practice with instant feedback and explanations
- Resume an unfinished session from the Home screen

### Import and export
- Import question banks from `.json` files (single exam, array of exams, or a
  full QuizLab backup)
- Drag-and-drop import with clear validation messages
- Export individual exams or a complete backup of all exams and results

### Offline text-to-speech
- Read questions aloud with an offline voice — no internet required
- Choose a voice or let QuizLab pick the best one automatically
- Android TTS engine selection and voice preview

### Results and progress
- Score, pass/fail status and comparison against the pass mark
- Time spent per session and accuracy by question type
- Full answer review with correct answers and explanations
- Session history with sorting by date or best score
- Per-exam history, best score and average performance

### Private by design
- All exams, sessions and settings stay on your device (IndexedDB)
- No account, no cloud sync and no tracking
- Works fully offline after installation

### Built for every screen
- Native-feeling Windows desktop app with custom title bar and window controls
- Android app with hardware back-button handling and safe-area support
- Responsive web app for desktop and mobile browsers
- Light, dark and system themes
- Keyboard shortcuts on desktop (Alt+1…5 for navigation, Ctrl/Cmd+K to create)

---

## Platform support

| Platform | Requirements |
| --- | --- |
| Windows | Windows 10/11, 64-bit |
| Android | Android 7.0 (API 24) or newer |
| Web | Any modern browser (Chrome, Edge, Firefox, Safari) |

---

## Version history

### v0.1.1
- Removed duplicate “Create Exam / Import” buttons from the empty Exams page
- Version 0.1.1 builds for Windows, Android and web

### v0.1.0
- First public release for Windows, Android and web
- Exam creation, JSON import/export, exam and training modes
- Offline text-to-speech, results review and session history
- Light, dark and system themes

---

## License

[MIT](LICENSE)
