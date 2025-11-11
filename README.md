## **Watch Store – Flutter App**
A modern e-commerce Flutter application for browsing, viewing, and exploring premium watches with a clean and elegant interface.

---

### Overview

**Watch Store** is a mobile Flutter application designed to deliver a smooth and stylish shopping experience for watch enthusiasts.
The app features an elegant home screen, product categories, detailed product views, and interactive UI components.

---

### Screenshots

<p align="center">
  <img src="assets/readme/welcome.png" width="220"/>
  <img src="assets/readme/home.png" width="220"/>
  <img src="assets/readme/addtocart.png" width="220"/>
</p>

---

### Features

* **Beautiful Home UI** — clean layout with categories and modern typography
* **Product Search UI** — elegant bar with icons and responsive width
* **Product Details Page** — bottom sheet with colors, details, and price
* **Custom Widgets** — reusable components like `CustomCard` and `CustomContainer`
* **Stateful UI** — simple but efficient `setState` management for selection
* **Consistent Styling** — powered by `GoogleFonts` and neutral white theme

---

### Installation

```bash
# Clone the repository
git clone github

# Go to project directory
cd watch_store

# Get all dependencies
flutter pub get

# Run on emulator or device
flutter run
```

---

### 📦 Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  gap: ^3.0.1
  google_fonts: ^6.3.2
```