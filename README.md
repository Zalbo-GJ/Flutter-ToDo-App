<div align="center">

# Flutter To-Do App

**A simple to-do list that keeps your tasks on the device between sessions.**

<a href="https://flutter-todo-app-beryl.vercel.app"><img src="https://img.shields.io/badge/Live_demo-flutter--todo--app--beryl.vercel.app-000?style=for-the-badge&logo=vercel" alt="Live demo"></a>

<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter"> <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart"> <img src="https://img.shields.io/badge/Hive-FFB300?style=flat-square&logo=hive&logoColor=black" alt="Hive">

</div>

<br>

<p align="center"><a href="https://flutter-todo-app-beryl.vercel.app"><img src="docs/screenshot.jpg" alt="To-do list with two tasks" width="320"></a></p>

## About

A small Flutter app for adding, completing and deleting tasks. Tasks are stored locally with Hive, so they are still there after you close the app. It runs on Android, iOS, desktop and the web.

## Features

- Add a task from a dialog
- Tick a task to mark it done
- Swipe a task to delete it (flutter_slidable)
- Tasks saved on the device with Hive

## Run it locally

```bash
git clone https://github.com/Zalbo-GJ/Flutter-ToDo-App.git
cd Flutter-ToDo-App
flutter pub get
flutter run
```

## Tech stack

| Layer | Tools |
| --- | --- |
| UI | Flutter, Material 3 |
| Storage | Hive, hive_flutter |
| Gestures | flutter_slidable |

---

<sub>Built by <a href="https://github.com/Zalbo-GJ">Zalbo</a>.</sub>
