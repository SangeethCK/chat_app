# 💬 Chat App (Flutter)

A Flutter chat application built with **feature-first Clean Architecture** and **BLoC** state management. It covers OTP login, a home screen and a chat module, backed by a REST (JSON:API) backend.

## ✨ Features

- 🔐 **OTP authentication** with a PIN-style input (`pinput`)
- 💬 **Chat module** for messaging between users
- 🏠 **Home screen** with shimmer loading states and cached images
- 🔒 **Secure token storage** with `flutter_secure_storage`
- 🔁 **Resilient networking**: Dio with automatic retry (`dio_smart_retry`)
- 📐 **Responsive UI** with `flutter_screenutil` and the Poppins font

## 🧱 Architecture

```
lib/
├── features/
│   ├── splash/   # Startup & session check
│   ├── auth/     # OTP login flow
│   ├── home/     # Home screen
│   └── chat/     # Chat & messaging
├── shared/       # Theme, widgets, network, DI, utils
└── main.dart
```

Each feature keeps its own **data → domain → presentation** layers, with BLoC handling the presentation state.

## 🛠️ Tech stack

| Area | Packages |
|---|---|
| State management | `flutter_bloc`, `bloc`, `equatable` |
| Dependency injection | `get_it`, `injectable`, `injectable_generator` |
| Networking | `dio`, `dio_smart_retry`, `japx` (JSON:API parsing) |
| Models | `json_annotation`, `json_serializable`, `build_runner` |
| Storage | `flutter_secure_storage`, `path_provider` |
| UI | `flutter_screenutil`, `flutter_svg`, `shimmer`, `cached_network_image` |
| Device info | `device_info_plus`, `package_info_plus` |

## 🚀 Getting started

```bash
git clone https://github.com/SangeethCK/chat_app.git
cd chat_app
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter run
```

Requires Flutter with Dart SDK `^3.8.1`.

## 👤 Author

**Sangeeth CK** · Senior Flutter Developer
[LinkedIn](https://www.linkedin.com/in/sangeeth-ck-b9944712b) · [GitHub](https://github.com/SangeethCK)
