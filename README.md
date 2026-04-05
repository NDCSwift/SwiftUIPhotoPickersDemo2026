# 🖼️ Photo Pickers — PhotosUI + SwiftUI (2026)

A SwiftUI demo showing how to use `PhotosPicker` to select single and multiple photos and videos from the user's library — with async image loading and a `MediaItem` model.

---

## 🤔 What this is

This project demonstrates the modern `PhotosUI` framework's `PhotosPicker` — Apple's recommended way to access the photo library without requesting full photo access. It covers single-item selection, multi-select, filtering by media type (photos vs. video), and loading the selected assets asynchronously into SwiftUI views using `PhotosPickerItem`.

## ✅ Why you'd use it

- **`PhotosPicker` over `UIImagePickerController`** — the modern API that doesn't require photo library permission for basic picking
- **Async loading pattern** — shows how to `loadTransferable` from `PhotosPickerItem` into `Image` and video correctly
- **`MediaItem` model** — clean wrapper around `PhotosPickerItem` for use in lists and grids
- **Multi-select ready** — selection binding pattern works for both single and multiple items with one small change

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/cPTmGVY4xrM)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97). Subscribe for weekly SwiftUI tutorials.

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/SwiftUIPhotoPickersDemo2026.git
cd SwiftUIPhotoPickersDemo2026
```

### 2. Open in Xcode
Double-click `PhotoPickersDemo2026.xcodeproj`.

### 3. Set Your Development Team
**TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier.

### 5. Run
Select a simulator or connected device and hit **Run**.

---

## 🛠️ Notes

- `PhotosPicker` does **not** require `NSPhotoLibraryUsageDescription` for basic picking
- No third-party dependencies
- If you see a code signing error, check that Team and Bundle ID are set

## 📦 Requirements

- Xcode 15+
- iOS 17+
