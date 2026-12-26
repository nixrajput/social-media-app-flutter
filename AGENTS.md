# AI agent guidelines

## Project

**social-media-app-flutter** is Rippl, a social media app for Android: posts, comments, likes, followers, chat and push notifications. It uses Flutter 3.50, GetX and a REST API. The Dart package is `social_media_app`, and the Android id is `com.nixlab.rippl`.

| Path | What it does |
| --- | --- |
| `lib/main.dart` | Starts the app |
| `lib/modules/` | The screens, one folder per feature, with their controllers |
| `lib/apis/` | The models, and the providers that call the API |
| `lib/app_services/`, `lib/services/` | Login state, notifications and other services |
| `lib/app_widgets/` | Shared widgets |
| `lib/constants/` | Colours, sizes, texts and URLs. `urls.dart` has the address of the API |
| `lib/e2ee/` | Encryption for the chat |
| `lib/routes/`, `lib/translations/` | Routes, and the texts in English and Hindi |
| `test/` | All tests |

## Commands

Use the Flutter version in `.fvmrc`.

```bash
flutter pub get --enforce-lockfile
flutter analyze --no-fatal-infos
flutter test
dart run build_runner build   # after a change to a model with a .g.dart file
```

Run the analyzer and the tests before you call a change done. CI runs the same ones.

## Things that are easy to break

- **Nothing builds the app today.** The Android Gradle files are too old for Flutter 3.50, so `flutter build apk` fails. CI only analyzes and tests, so a green CI does not prove that the app starts.
- **Never commit** `google-services.json`, `key.properties`, a keystore or `lib/constants/secrets.dart`. This repo is public.
- **`--dart-define` values are part of the app.** Everybody can read them. Never pass an API secret.
- **People download the APK from the newest GitHub release.** Never publish a release without an APK.

## Dependencies and CI

- Pin every package to an exact version and commit `pubspec.lock`.
- `build` and `version bumped` are required checks. Never rename those jobs.
- Pin each action to a full commit SHA, with the version in a comment.
- `.github/workflows/actions.lock` is generated. If you change a `uses:` line, run `gh actions-lock --no-narrow` and commit both files. Without `--no-narrow`, the tool replaces the SHA pins with tags. Install it with `gh extension install github/gh-actions-lock`.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout. Never use `pull_request_target`.

## Conventions

- Write Conventional Commits. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- Raise `version` in `pubspec.yaml` and add an entry to `CHANGELOG.md`, unless the PR changes only `.github/`, `.fvmrc` or agent docs. Raise the number after the `+` too, because Android compares only that one.
- A merge releases nothing. The `Release` workflow starts by hand and makes a draft.
- Write one line per paragraph and per list item in Markdown. Never use an em dash.
