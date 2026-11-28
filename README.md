# StormViewer 🌪️

An iOS storm image browser built with **UIKit** and **Storyboards** as part of Paul Hudson's **100 Days of Swift** (Projects 1 & 3).

StormViewer loads bundled storm photography from the app bundle using `FileManager`, displays them in a sorted, navigable list, and opens each photo in a full-screen detail view with tap-to-hide navigation bars and `UIActivityViewController` sharing.

---

## 📱 Preview

<table>
  <tr>
    <td align="center">
      <strong>Storm List &amp; Recommend Button</strong><br />
      <img src="screenshots/screenshot.png" alt="StormViewer List View" width="240" />
    </td>
    <td align="center">
      <strong>Detail View (&ldquo;Picture X of Y&rdquo;)</strong><br />
      <img src="screenshots/detail.png" alt="StormViewer Detail View" width="240" />
    </td>
  </tr>
  <tr>
    <td align="center">
      <strong>Recommend App Share Sheet</strong><br />
      <img src="screenshots/recommend.png" alt="StormViewer Recommend App Share Sheet" width="240" />
    </td>
    <td align="center">
      <strong>Share Photo &amp; Filename</strong><br />
      <img src="screenshots/share.png" alt="StormViewer Share Photo Sheet" width="240" />
    </td>
  </tr>
</table>

---

## ✨ Features & Challenges Completed

- **Bundle Resource Loading**: Reads `nssl*.jpg` storm images dynamically from `Bundle.main.resourcePath` using `FileManager`.
- **Master-Detail Navigation**: Uses `UINavigationController` with large titles (`prefersLargeTitles = true`) on the list screen and compact titles (`largeTitleDisplayMode = .never`) on the detail screen.
- **Full-Screen Photo Viewing**: Tapping the detail screen toggles `navigationController?.hidesBarsOnTap` via `viewWillAppear` / `viewWillDisappear` for distraction-free viewing.
- **Project 1 Challenges**:
  - Increased the prototype cell's `UILabel` font size to `22pt` in `Main.storyboard`.
  - Sorted the loaded image filenames alphabetically (`pictures.sort()`) from `nssl0033.jpg` through `nssl0091.jpg`.
  - Passed `selectedPictureNumber` (`indexPath.row + 1`) and `totalPictures` (`pictures.count`) to `DetailViewController` to display `"Picture X of Y"`.
- **Project 3 Challenges (Social Media)**:
  - Added `selectedImage` name (`imageName`) alongside the compressed JPEG data in `UIActivityViewController` (`shareTapped()`), with `NSPhotoLibraryAddUsageDescription` configured in `Info.plist` for saving photos.
  - Added a right bar button item to `ViewController` (`recommendTapped()`) presenting a `UIActivityViewController` to recommend StormViewer to friends.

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
│   ├── screenshot.png
│   ├── detail.png
│   ├── recommend.png
│   └── share.png
└── README.md                      # Project documentation
```

---

## 👤 Author

- **Selva Ganesh** - [GitHub](https://github.com/selva7378)
