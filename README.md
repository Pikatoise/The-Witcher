<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">The-Witcher</h1>
<p align="center">A Russian-language Windows study guide to The Witcher universe with timed quizzes.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Code license: MIT"></a>
  <img src="https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat-square" alt=".NET Framework 4.8">
</p>
<p align="center"><a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#getting-started">Getting started</a></p>

<p align="center"><img src="docs/assets/screenshots/course-progress.png" alt="Learner dashboard showing all five chapters completed, their grades, and the final quiz result"></p>

## Overview

Built for a summer 2022 student placement, The-Witcher combines illustrated readings with quizzes about the setting, the three games, and the TV series. Learners can follow their own progress, and instructors can review results by group.

## Features

- Five chapters with timed multiple-choice quizzes and a final assessment.
- Sequential chapter unlocking, with grades, progress, and lists of correctly and incorrectly answered questions.
- Local accounts for learners and administrators, with an option to resume the last session.
- Account management, group-level charts, and question file editing and export for administrators.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, .NET Framework with Windows Forms">
</picture>

## Technical Highlights

### Editable questions

The app loads quizzes from its embedded resources by default. A local file named `T1.txt` through `T5.txt`, or `F.txt` for the final assessment, overrides the corresponding question set. Administrators can export the bundled sets as a starting point for editing.

## Screenshots

<p align="center"><img src="docs/assets/screenshots/chapter.png" alt="The first chapter on the history of The Witcher universe, with a button to start its quiz"></p>

*Chapter reading view.*

<p align="center"><img src="docs/assets/screenshots/timed-quiz.png" alt="A timed quiz with a countdown and multiple-choice answers"></p>

*Chapter quiz.*

<p align="center"><img src="docs/assets/screenshots/group-results.png" alt="Two charts showing chapter completion and grade counts"></p>

*Administrator view of completion and grades.*

## Getting Started

You need Windows, Git, and Visual Studio with the **.NET desktop development** workload and **.NET Framework 4.8 targeting pack**.

In the Visual Studio Developer PowerShell, clone and build the solution:

```powershell
git clone https://github.com/Pikatoise/The-Witcher.git
cd The-Witcher
msbuild .\TheWitcher.sln /t:Rebuild /p:Configuration=Release
.\TheWitcher\bin\Release\TheWitcher.exe
```

The app opens to the Russian sign-in screen and creates its data files in `Documents\TheWitcherBook`, under your Windows Documents folder. On a clean launch, close the app and add this synthetic learner record as one line in the newly created, empty `db.txt`:

```text
demo-student demo-local user true AnnaSokolova DEMO-2022
```

Reopen the app and sign in with `demo-student` and `demo-local`. Choose **1: История вселенной** to open the first chapter. Account data, including passwords, is stored in plain text. Use synthetic data for demos.

## License

The project's original source code is licensed under the [MIT License](LICENSE). Third-party artwork and materials about The Witcher retain their respective rights. The repository does not document their reuse terms.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
