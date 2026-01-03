# 📱 ElectroTech App

A cross-platform mobile application built with Flutter for electronics and technology enthusiasts.

## 🚀 Overview

ElectroTech is a Flutter-based mobile application designed to provide electronics and technology solutions. The app leverages Flutter's cross-platform capabilities to deliver a seamless experience across multiple platforms.

## ✨ Features

- **Cross-Platform Support**: Built with Flutter for Android, iOS, Linux, macOS, and Windows
- **Modern UI**: Clean and intuitive user interface
- **Responsive Design**: Optimized for various screen sizes and devices
- **Native Performance**: Leverages platform-specific features for optimal performance

## 🛠️ Tech Stack

- **Framework**: Flutter
- **Language**: Dart
- **Platforms**: Android, iOS, Linux, macOS, Windows

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- [Flutter SDK](https://flutter.dev/docs/get-started/install) (latest stable version)
- Dart SDK (comes with Flutter)
- [Android Studio](https://developer.android.com/studio) (for Android development)
- [Xcode](https://developer.apple.com/xcode/) (for iOS development, macOS only)
- [VS Code](https://code.visualstudio.com/) or Android Studio with Flutter extensions

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/pranavraok/ElectroTech-App.git
   cd ElectroTech-App
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Verify Flutter installation**
   ```bash
   flutter doctor
   ```

4. **Run the app**
   ```bash
   # For development
   flutter run

   # For specific platform
   flutter run -d android
   flutter run -d ios
   flutter run -d linux
   flutter run -d macos
   flutter run -d windows
   ```

## 📱 Building for Production

### Android
```bash
flutter build apk --release        # For APK
flutter build appbundle             # For Play Store
```

### iOS
```bash
flutter build ios --release
```

### Desktop Platforms
```bash
flutter build linux --release
flutter build macos --release
flutter build windows --release
```

## 📂 Project Structure

```
ElectroTech-App/
├── android/          # Android-specific code
├── ios/              # iOS-specific code
├── linux/            # Linux-specific code
├── macos/            # macOS-specific code
├── windows/          # Windows-specific code
├── lib/              # Main Flutter application code
│   ├── main.dart     # App entry point
│   ├── screens/      # UI screens
│   ├── widgets/      # Reusable widgets
│   ├── models/       # Data models
│   ├── services/     # Business logic & services
│   └── utils/        # Helper functions & constants
├── test/             # Unit and widget tests
├── assets/           # Images, fonts, and other assets
│   ├── images/
│   └── fonts/
├── pubspec.yaml      # Project dependencies
├── .gitignore        # Git ignore rules
└── README.md         # Project documentation
```

## 🎨 App Features

### Home Screen
- Quick access to common tools
- Recent activity
- Featured components

### Tools
- Resistor Color Code Calculator
- LED Resistor Calculator
- Voltage Divider Calculator
- Ohm's Law Calculator
- Capacitor Code Calculator

### Components Library
- Browse electronic components
- Search functionality
- Component specifications
- Datasheets and pinouts

### Profile
- User settings
- App preferences
- Theme selection
- About section

## 🧪 Testing

Run all tests:
```bash
flutter test
```

Run tests with coverage:
```bash
flutter test --coverage
```

## 👨‍💻 Author

**Pranav Rao K**
- GitHub: [@pranavraok](https://github.com/pranavraok)
- Email: pranavraok18@gmail.com
- LinkedIn: [Pranav Rao K](https://linkedin.com/in/pranavraok)

## 🎥 Demo Video

Watch the app in action:

[![ElectroTech Demo](https://img.shields.io/badge/Watch-Demo%20Video-red?style=for-the-badge&logo=youtube)](https://drive.google.com/file/d/1XBdiMlDdBZO2Votf4Uk-wfegONG4oECz/view?usp=sharing)


## 🗺️ Roadmap

- [x] Initial project setup
- [x] Basic UI implementation
- [ ] Add core calculator tools
- [ ] Implement user authentication
- [ ] Add offline support
- [ ] Component database integration
- [ ] Integrate external APIs for component data
- [ ] Add comprehensive testing
- [ ] Dark mode optimization
- [ ] Add multi-language support
- [ ] Publish to Play Store
- [ ] Publish to App Store
- [ ] Desktop releases

## 📊 Version History

- **v1.0.0** - Initial release
    - Basic app structure
    - Home screen implementation
    - Navigation setup

## 🔗 Useful Links

- [Flutter Documentation](https://flutter.dev/docs)
- [Dart Documentation](https://dart.dev/guides)
- [Material Design Guidelines](https://material.io/design)

<div align="center">

⭐ **Star this repository if you find it helpful!** ⭐

Made with ❤️ by [Pranav Rao K](https://github.com/pranavraok)

</div>