<img src=".github/banner.jpg" alt="NeruTalk, a chat app interface in Flutter, as two overlapping speech bubbles" width="100%">

# NeruTalk

The whole interface of a chat app, from onboarding to settings, in five languages and in light and dark. It is a prototype in Flutter: the people, messages and calls are mock data, and what you send stays on your device.

## The screens, in the order you meet them

1. **Splash and onboarding.** Three pages, then login.
2. **Login and register.** Any email address and a password of six characters or more.
3. **Home.** Four tabs: chats, contacts, calls and settings. The menu in the top corner opens your profile and the full settings.
4. **Chats.** A list, and a conversation you can type into.
5. **Calls.** The call history.
6. **Settings.** Light, dark or system theme, language (English, Indonesian, Chinese, Japanese, Korean), privacy, security and notification preferences.
7. **Profile and notifications.**

The video call screen, media gallery, stickers and location sharing are built too. They have a page and a route, and no button that opens them yet.

## Trying it

```bash
flutter pub get
flutter run
```

If the build complains about assets, `pubspec.yaml` lists `assets/images/` and `assets/icons/`, which are not in the repo. Create them or remove those lines.

## The server

[nerutalk-backend](https://github.com/nerufuyo/nerutalk-backend) is the API. The app looks for it at `http://localhost:8000/api/v1`, set in `lib/core/constants/app_strings.dart`. Profile, settings and notifications already call it, though the backend has no settings routes. Login, chats and calls are not connected yet.

## Still to do

- The contacts tab, the settings tab, and login with Google and Facebook show "coming soon"
- These buttons have no page yet: new chat, new call, forgot password, and in the settings storage, account, backup, help, feedback and about
- `test/widget_test.dart` is still the Flutter counter template

This project is licensed under the MIT License.
