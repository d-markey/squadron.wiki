<table><tr>
<td style="width: 180px;">
  <img src="https://raw.githubusercontent.com/d-markey/squadron/main/squadron_logo.svg" style="object-fit: cover;" />
</td>
<td>

## **Squadron**

Multithreading and worker pools in Dart.

Offload CPU-bound and long running tasks and give your mobile and Web apps some air!

[![Pub Package](https://img.shields.io/pub/v/squadron)](https://pub.dev/packages/squadron)
[![Dart Platforms](https://badgen.net/pub/dart-platform/squadron)](https://pub.dev/packages/squadron)
[![Flutter Platforms](https://badgen.net/pub/flutter-platform/squadron)](https://pub.dev/packages/squadron)

[![License](https://img.shields.io/github/license/d-markey/squadron)](https://github.com/d-markey/squadron/blob/master/LICENSE)
[![Null Safety](https://img.shields.io/badge/null-safety-brightgreen)](https://dart.dev/null-safety)
[![Dart Style](https://img.shields.io/badge/style-lints-40c4ff)](https://pub.dev/packages/lints)
[![Pub Points](https://img.shields.io/pub/points/squadron)](https://pub.dev/packages/squadron/score)
[![Likes](https://img.shields.io/pub/likes/squadron)](https://pub.dev/packages/squadron/score)
[![Popularity](https://img.shields.io/pub/popularity/squadron)](https://pub.dev/packages/squadron/score)

[![Last Commit](https://img.shields.io/github/last-commit/d-markey/squadron?logo=git&logoColor=white)](https://github.com/d-markey/squadron/commits)
[![Dart Workflow](https://github.com/d-markey/squadron/actions/workflows/dart.yml/badge.svg?logo=dart)](https://github.com/d-markey/squadron/actions/workflows/dart.yml)
[![Code Lines](https://img.shields.io/badge/dynamic/json?color=blue&label=code%20lines&query=%24.linesValid&url=https%3A%2F%2Fraw.githubusercontent.com%2Fd-markey%2Fsquadron%2Fmain%2Fcoverage.json)](https://github.com/d-markey/squadron/tree/main/coverage/html)
[![Code Coverage](https://img.shields.io/badge/dynamic/json?color=blue&label=code%20coverage&query=%24.lineRate&suffix=%25&url=https%3A%2F%2Fraw.githubusercontent.com%2Fd-markey%2Fsquadron%2Fmain%2Fcoverage.json)](https://github.com/d-markey/squadron/tree/main/coverage/html)

</td>
</tr></table>

# Introduction

Dart is a programming language developed by Google, designed for building high-performance, cross-platform applications. Applications built with Dart can run in various environments, including Web browsers, mobile devices, desktops, and servers.

<table style="width:100%;border-collapse:collapse;padding:0px;margin:0px;border:0px;"><tr><td>

When running a Dart application, especially in asynchronous scenarios, an event loop plays a crucial role in managing and coordinating the execution of tasks within the program. The event loop is a fundamental concept in event-driven programming, allowing an application to handle multiple concurrent tasks without blocking or waiting for each task to complete before moving on to the next one. Instead, the event loop continuously monitors and dispatches events and tasks, ensuring efficient and non-blocking execution.

In the context of Dart, the event loop is provided by the underlying Dart runtime which is responsible for executing Dart code. Typically, when a Dart program is started, the Dart runtime executes the program's entry point (the `main()` function), and then handles all pending events queued to the event-loop before exiting. It is important to note that when a block of code starts executing, it will not be interrupted; instead, it may trigger events or tasks that will be picked up by the event-loop at a later point in time.

</td><td style="text-align:center;">

[![Dart's main Isolate](https://dart.dev/language/concurrency/images/basics-main-isolate.png)][ext3]
<nobr>Dart's main Isolate<nobr>

</td></tr></table>

Dart also implements the concept of isolates: execution units that have their own private memory space. On native platforms, isolates are implemented in Dart's [Isolate][ext1] class; on Web platforms, isolates map to [Web Workers][ext2]. While [Isolates][ext1] and [Web Workers][ext2] are conceptually the same, they are not interchangeable at code level and require specific attention.

This dichotomy makes it hard to write code that will run happily on both native and Web platforms.

**Squadron is here to bridge that gap.**


[ext1]: https://api.dart.dev/dart-isolate/Isolate-class.html
[ext2]: https://api.dart.dev/dart-html/Worker-class.html
[ext3]: https://dart.dev/language/concurrency#the-main-isolate