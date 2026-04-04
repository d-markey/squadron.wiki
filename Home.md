# 🚀 Welcome to the Squadron Wiki

<table><tr>
<td valign="top">
  <img src="https://raw.githubusercontent.com/d-markey/squadron/main/squadron_logo.svg" width="120" alt="Squadron logo" />
</td>
<td>

[![Pub Package](https://img.shields.io/pub/v/squadron)](https://pub.dev/packages/squadron)
[![Dart Platforms](https://badgen.net/pub/dart-platform/squadron)](https://pub.dev/packages/squadron)
[![Flutter Platforms](https://badgen.net/pub/flutter-platform/squadron)](https://pub.dev/packages/squadron)
[![License](https://img.shields.io/github/license/d-markey/squadron)](https://github.com/d-markey/squadron/blob/master/LICENSE)
[![Null Safety](https://img.shields.io/badge/null-safety-brightgreen)](https://dart.dev/null-safety)
[![Dart Style](https://img.shields.io/badge/style-lints-40c4ff)](https://pub.dev/packages/lints)
[![Pub Points](https://img.shields.io/pub/points/squadron)](https://pub.dev/packages/squadron/score)
[![Likes](https://img.shields.io/pub/likes/squadron)](https://pub.dev/packages/squadron/score)
[![Downloads](https://img.shields.io/pub/dm/squadron)](https://pub.dev/packages/squadron/score)
[![Last Commit](https://img.shields.io/github/last-commit/d-markey/squadron?logo=git&logoColor=white)](https://github.com/d-markey/squadron/commits)
[![Dart Workflow](https://github.com/d-markey/squadron/actions/workflows/dart.yml/badge.svg?logo=dart)](https://github.com/d-markey/squadron/actions/workflows/dart.yml)
[![Code Lines](https://img.shields.io/badge/dynamic/json?color=blue&label=code%20lines&query=%24.linesValid&url=https%3A%2F%2Fraw.githubusercontent.com%2Fd-markey%2Fsquadron%2Fmain%2Fcoverage.json)](https://github.com/d-markey/squadron/tree/main/coverage/html)
[![Code Coverage](https://img.shields.io/badge/dynamic/json?color=blue&label=code%20coverage&query=%24.lineRate&suffix=%25&url=https%3A%2F%2Fraw.githubusercontent.com%2Fd-markey%2Fsquadron%2Fmain%2Fcoverage.json)](https://github.com/d-markey/squadron/tree/main/coverage/html)

</td>
</tr></table>

**Squadron** is a powerful Dart library designed to simplify multithreading and worker thread pools. It allows you to offload CPU-bound and long-running tasks to background threads, keeping your application responsive and smooth. ✨

## 🌟 Key Features

*   **🌍 Cross-Platform**: Works on native platforms (Windows, Linux, macOS, Android, iOS) using **Isolates** and on Web platforms (JavaScript, Web Assembly) using **Web Workers**.
*   **🎯 Type Safety**: Strong typing support with automatic code generation to handle the complexities of crossing thread boundaries.
*   **🏗️ Worker Pools**: Easily manage pools of workers to handle concurrent tasks efficiently.
*   **⚡ Easy Integration**: Powered by [**squadron_builder**](https://pub.dev/packages/squadron_builder) and [**build_runner**](https://pub.dev/packages/build_runner) to generate boilerplate code for you.

## 📑 Documentation Index

### 👋 1. Introduction
*   [Getting Started](Getting-Started) - Set up your first Squadron project.
*   [Installation and Generation](Installation-and-Generation) - Configuring `build_runner` and generating worker code.

### ⚛️ 2. Core Concepts
*   [Defining Services](Defining-Services) - How to write `@SquadronService` classes and `@SquadronMethod`s.
*   [Annotations](Annotations) - Reference for `@SquadronService`, `@SquadronMethod`, and others.
*   [Workers and Pools](Workers-and-Pools) - Managing `Worker` instances and `WorkerPool` scalability.
*   [Platform Support](Platform-Support) - Details on compiling for Web (JS/Wasm) vs Native.

### 🎯 3. Data & Type Safety
*   [Data Transfer and Types](Data-Transfer-and-Types) - Understanding how data moves between threads.
*   [Marshaling](Marshaling) - Handling custom objects and complex data structures.
*   [Converters](Converters) - Handling platform-specific type differences (e.g. `int` vs `double` on Web).

### 🚀 4. Advanced Topics
*   [Worker Orchestration](Worker-Orchestration) - Making workers collaborate with `@sharedService`.
*   [Stateful Workers](Stateful-Workers) - Preserving state across calls with a worker pool.
*   [Service Setup](Service-Setup) - Initializing services and configuring threads.
*   [Task Cancellation](Task-Cancellation) - Cancelling running tasks gracefully.
*   [Streams and Events](Streams-and-Events) - Streaming data from background workers.
*   [Observability and Logging](Observability-and-Logging) - Debugging and logging from background threads.
*   [Exception Management](Exception-Management) - Handling and customizing exceptions across threads.

### 💀 5. The Gory Details
*   [Manual Implementation](Manual-Implementation) - Understanding the inner workings without generation.
*   [Channels Deep Dive](Channels-Deep-Dive) - How Squadron abstracts Isolates and Web Workers.
*   [Internal Logging Mechanism](Internal-Logging-Mechanism) - How Squadron captures and forwards log output from worker threads.
*   [Internal Cancelation Mechanism](Internal-Cancelation-Mechanism) - How signals are propagated appropriately to workers.
*   [Internal Exception Handling](Internal-Exception-Handling) - How exceptions are caught, serialized and propagated back.

### 🛠️ 6. Reference
*   [Troubleshooting](Troubleshooting) - Common issues and solutions.
*   [Report an Issue](https://github.com/d-markey/squadron/issues) - Found a bug? Let us know on GitHub!
*   [Squadron on pub.dev](https://pub.dev/packages/squadron) - Version history and package scores.
*   [API Documentation](https://pub.dev/documentation/squadron/latest/) - Detailed API reference on [pub.dev](https://pub.dev).


