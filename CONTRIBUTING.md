# `Contributing Guidelines`

This documentation contains a set of guidelines to help you during the contribution process.

We are happy to welcome all the contributions from anyone willing to improve/add new scripts to this project. Thank you for helping out and remember, **no contribution is too small.**

Please follow the [`Code of Conduct`](https://github.com/nixrajput/.github/blob/main/CODE_OF_CONDUCT.md).

### Before contributing please ensure your **pull request** adheres to the following guidelines

## STEP-0 : Key Points to remember

- *Make a new branch for each pull request.*
- *The pull request and commit should have a useful title.*
- *The pull request should have a useful description.*
- *Look at the project structure and follow the same.*
- *Files should be in the proper folder.*
- *Check your spelling and grammar.*
- *Make sure your text editor is set to remove trailing whitespace.*
- *New categories, or improvements to the existing categorization are welcome.*
- *Don't add a link to your personal blog or company's website.*
- *Don't remove/delete any existing file or folder.*
- *Don't add any License under your work. This repo already under `GPL-3.0 License`.*

## STEP-1 : Project Structure

### `Folder Structure`

```bash
.
├── .github
│   └── workflows
|
├── android
|
├── assets
│   ├── fonts
│   ├── images
│   ├── rive
│   └── svgs
|
├── ios
|
├── lib
│   ├── apis
│   ├── app_services
│   ├── app_widgets
│   ├── constants
│   ├── e2ee
│   ├── extensions
│   ├── helpers
│   ├── modules
│   ├── routes
│   ├── services
│   ├── translations
│   ├── utils
│   └── main.dart
|
├── screenshots
|
├── test
|
├── .fvmrc
|
├── .gitignore
|
├── .gitmessage
|
├── .metadata
|
├── AGENTS.md
|
├── CHANGELOG.md
|
├── CLAUDE.md
|
├── CONTRIBUTING.md
|
├── LICENSE.md
|
├── README.md
|
├── analysis_options.yaml
|
├── flutter_launcher_icons.yaml
|
├── flutter_native_splash.yaml
|
├── pubspec.lock
|
└── pubspec.yaml
```

## STEP-2 : `Contributing`

We'd love your contributions! Kindly follow the steps below to get started:

- Star [this](https://github.com/nixrajput/social-media-app-flutter) repository.

- Fork [this](https://github.com/nixrajput/social-media-app-flutter) repository.

- Clone the forked repository.

```css
git clone https://github.com/<your-github-username>/social-media-app-flutter
```

- Create a new branch.

```css
git checkout -b <your_branch_name>
```

- Make changes. Raise `version` in `pubspec.yaml` and add an entry to `CHANGELOG.md`, unless you change only `.github/`, `.fvmrc`, `AGENTS.md` or `CLAUDE.md`.

- Run `flutter analyze --no-fatal-infos` and `flutter test`. CI runs the same.

- Stage your changes and commit

```css
git add -A
git commit -m "<your_commit_message>"
```

- Push your local commits to the remote repo.

```css
git push -u origin <your_branch_name>
```

- Create a [Pull-Request](https://github.com/nixrajput/social-media-app-flutter/pulls).

- Congratulations! 🎉 Sit and relax, you've made your contribution to [Rippl! - A Social Media App](https://github.com/nixrajput/social-media-app-flutter). ✌️ ❤️ 💥

## **Note**

- New categories, or improvements to the existing categorisation, are always welcome.
- If you have any idea or suggestions then check this [Discussion Tab](https://github.com/nixrajput/social-media-app-flutter/discussions). and put your [idea](https://github.com/nixrajput/social-media-app-flutter/discussions/categories/ideas) or [suggestions](https://github.com/nixrajput/social-media-app-flutter/discussions/categories/ideas)🏆

### [`Welcome to Discussions!`](https://github.com/nixrajput/social-media-app-flutter/discussions)

[Discussion Tab](https://github.com/nixrajput/social-media-app-flutter/discussions)

## Need more help?🤔

You can refer to the following articles on basics of Git and Github and also contact the Project [Admin](https://github.com/nixrajput), in case you are stuck:

- [Forking a Repo](https://help.github.com/en/github/getting-started-with-github/fork-a-repo)
- [Cloning a Repo](https://help.github.com/en/desktop/contributing-to-projects/creating-an-issue-or-pull-request)
- [How to create a Pull Request](https://opensource.com/article/19/7/create-pull-request-github)
- [Getting started with Git and GitHub](https://towardsdatascience.com/getting-started-with-git-and-github-6fcd0f2d4ac6)
- [Learn GitHub from Scratch](https://www.youtube.com/watch?v=BCQHnlnPusY&list=PLozRqGzj97d02YjR5JVqDwN2K0cAiT7VK)  
