# StormViewer 🌪️

An iOS storm image browser built with **UIKit** and **Storyboards** as part of Paul Hudson's **100 Days of Swift** (Project 1).

StormViewer loads bundled storm photography from the app bundle using `FileManager`, displays them in a sorted, navigable list, and opens each photo in a full-screen detail view with tap-to-hide navigation bars.

---

## 📱 Preview

<p align="center">
  <img src="screenshots/screenshot.png" alt="StormViewer List View" width="280" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="screenshots/detail.png" alt="StormViewer Detail View" width="280" />
</p>

---

## ✨ Features & Challenges Completed

- **Bundle Resource Loading**: Reads `nssl*.jpg` storm images dynamically from `Bundle.main.resourcePath` using `FileManager`.
- **Master-Detail Navigation**: Uses `UINavigationController` with large titles (`prefersLargeTitles = true`) on the list screen and compact titles (`largeTitleDisplayMode = .never`) on the detail screen.
- **Full-Screen Photo Viewing**: Tapping the detail screen toggles `navigationController?.hidesBarsOnTap` via `viewWillAppear` / `viewWillDisappear` for distraction-free viewing.
- **Challenge 1 — Larger Table Cell Typography**:
  - Increased the prototype cell's `UILabel` font size to `22pt` in `Main.storyboard` for improved readability.
- **Challenge 2 — Sorted Picture List**:
  - Sorted the loaded image filenames alphabetically (`pictures.sort()`) so `nssl0033.jpg` appears first in order through `nssl0091.jpg`.
- **Challenge 3 — Dynamic `"Picture X of Y"` Title**:
  - Passed `selectedPictureNumber` (`indexPath.row + 1`) and `totalPictures` (`pictures.count`) to `DetailViewController` so the navigation title displays `"Picture X of Y"` (1-based).

---

## 🛠 Tech Stack & Concepts

- **Language:** Swift 5
- **Framework:** UIKit & Interface Builder (`Main.storyboard`)
- **Key Concepts:**
  - `UITableViewController`, prototype cells (`dequeueReusableCell(withIdentifier:for:)`), and `UITableViewDelegate` / `UITableViewDataSource`
  - `UINavigationController` stack navigation (`instantiateViewController(withIdentifier:)`, `pushViewController(_:animated:)`)
  - View controller lifecycle (`viewDidLoad`, `viewWillAppear`, `viewWillDisappear`)
  - Auto Layout constraints & `@IBOutlet` connections
  - `FileManager` & `Bundle.main` resource discovery

---

## 🚀 Getting Started

### Prerequisites

- macOS with Xcode installed
- iOS Simulator or physical iOS device

### Installation

1. **Clone the repository:**
   ```bash
   git clone git@github.com:selva7378/StormViewer.git
   cd StormViewer
   ```

2. **Open the project in Xcode:**
   ```bash
   open StormViewer.xcodeproj
   ```

3. **Run the App:**
   - Select your target simulator or connected iOS device in Xcode.
   - Press `Cmd + R` to build and run.

---

## 📂 Project Structure

```text
StormViewer/
├── StormViewer.xcodeproj          # Xcode project configuration
├── StormViewer/                   # Source files
│   ├── AppDelegate.swift          # Application lifecycle delegate
│   ├── SceneDelegate.swift        # Scene lifecycle delegate
│   ├── ViewController.swift       # Storm list (UITableViewController)
│   ├── DetailViewController.swift # Full-screen storm image viewer
│   ├── Base.lproj/
│   │   ├── Main.storyboard        # Interface Builder screens & constraints
│   │   └── LaunchScreen.storyboard
│   ├── Assets.xcassets            # App icon and accent color
│   ├── Content/                   # Bundled storm images (nssl*.jpg)
│   └── Info.plist                 # Scene & bundle configuration
├── screenshots/                   # App screenshots for documentation
└── README.md                      # Project documentation
```

---

## 👤 Author

- **Selva Ganesh** - [GitHub](https://github.com/selva7378)
