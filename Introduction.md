<table style="width:100%;border-collapse:collapse;padding:0px;margin:0px;border:0px;"><tr><td>

[Dart][dart] is a programming language developed by Google, designed for building high-performance, cross-platform applications. Applications built with Dart can run in various environments, from Web browsers to mobile devices to servers, from Windows to Linux and Android to iOS.

Dart application are asynchronous in essence: the Dart runtime is built upon an event loop that runs pieces of code one after another. The event loop is a fundamental concept in event-driven programming, managing and coordinating the execution of tasks within the program without blocking or waiting for each task to complete before moving on to the next one.

Instead, the event loop continuously monitors and dispatches events and tasks, ensuring efficient and non-blocking execution of code.

In the context of Dart, the event loop is provided by the underlying Dart runtime which is responsible for executing Dart code. Typically, when a Dart program is started, the Dart runtime executes the program's entry point (the `main()` function), and then handles all pending events queued to the event-loop before exiting. It is important to note that when a block of code starts executing, it will not be interrupted; instead, it may trigger more events and tasks that will be picked up by the event-loop at a later point in time.

As a result, tasks and events posted to an event-loop will execute *one at a time*.

Dart also implements the concept of isolates: execution units that have their own private memory space. On native platforms, isolates are implemented in Dart's [Isolate][dart_i] class; on Web platforms, isolates map to [Web Workers][dart_w]. Each isolate manages its own event-loop. While `Isolates` and Web `Workers` are conceptually the same, they are not interchangeable at code level and require specific attention.

This dichotomy makes it hard to write multithreaded code that will run happily on both native and Web platforms.

**[Squadron][pub_s] is here to bridge that gap.**

Squadron supports all platforms: native and Web including Web Assembly.

</td><td style="text-align:center;">

[![Dart's main Isolate](https://dart.dev/assets/img/language/concurrency/basics-main-isolate.png)][dart_mi]
<nobr>Dart's main Isolate<nobr>

</td></tr></table>

---

<table><tr>
<td valign="top">
  <img src="https://raw.githubusercontent.com/d-markey/squadron/main/squadron_logo.svg" width="120" alt="Squadron logo" />
</td>
<td>

**Squadron - Multithreading and worker pools in Dart.**

*Offload CPU-bound and long running tasks and give your mobile and Web apps some air!*

[![Pub Package](https://img.shields.io/pub/v/squadron)](https://pub.dev/packages/squadron)
[![Dart Platforms](https://badgen.net/pub/dart-platform/squadron)](https://pub.dev/packages/squadron)
[![Flutter Platforms](https://badgen.net/pub/flutter-platform/squadron)](https://pub.dev/packages/squadron)

[![License](https://img.shields.io/github/license/d-markey/squadron)](https://github.com/d-markey/squadron/blob/master/LICENSE)
[![Null Safety](https://img.shields.io/badge/null-safety-brightgreen)](https://dart.dev/null-safety)
[![Dart Style](https://img.shields.io/badge/style-lints-40c4ff)](https://pub.dev/packages/lints)
[![Pub Points](https://img.shields.io/pub/points/squadron)](https://pub.dev/packages/squadron/score)
[![Likes](https://img.shields.io/pub/likes/squadron)](https://pub.dev/packages/squadron/score)
[![Popularity](https://img.shields.io/pub/popularity/squadron)](https://pub.dev/packages/squadron/score)

</td>
</tr></table>


[doc_w]: https://pub.dev/documentation/squadron/latest/squadron_worker/Worker-class.html
[doc_wp]: https://pub.dev/documentation/squadron/latest/squadron_worker/WorkerPool-class.html

[pub_s]: https://pub.dev/packages/squadron
[pub_sb]: https://pub.dev/packages/squadron_builder

[dart]: https://dart.dev/
[dart_i]: https://api.dart.dev/dart-isolate/Isolate-class.html
[dart_w]: https://api.dart.dev/dart-html/Worker-class.html
[dart_mi]: https://dart.dev/language/concurrency#the-main-isolate
