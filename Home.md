<table><tr>
<td valign="top">
  <img src="https://raw.githubusercontent.com/d-markey/squadron/main/squadron_logo.svg" width="120" alt="Squadron logo" />
</td>
<td>

**Squadron**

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

**Squadron is a multithreading library for Dart and Flutter applications, providing cross-platform workers and worker pools to offload CPU-bound or long running tasks.**

Squadron takes care of all plumbing aspects to have your code run in platform threads ([Isolates][ext1] or [Web Workers][ext2]) while keeping it callable from your main app code seamlessly. Developers simply focus on implementing the services that will run in separate threads, and on wrapping those services in Squadron [Workers][2].

Even better, Squadron comes with annotations leveraged by companion package [squadron_builder][pub1] to automatically generate the boilerplate code necessary to initialize and wrap custom services into workers and worker pools!

Typical use-cases:

* **fight UI jank**: execute code that creates UI jank in a single [Worker][2] -- it will not run faster, but will help keep the app responsive to user actions.

* **parallelize computations**: execute parallelizable algorithms by distributing workloads to a set of [Workers][2] or to a [WorkerPool][3] and get results quicker.



[1]: https://pub.dev/documentation/squadron/latest/squadron_service/WorkerService-class.html
[2]: https://pub.dev/documentation/squadron/latest/squadron_worker/Worker-class.html
[3]: https://pub.dev/documentation/squadron/latest/squadron_worker/WorkerPool-class.html

[ext1]: https://api.dart.dev/dart-isolate/Isolate-class.html
[ext2]: https://api.dart.dev/dart-html/Worker-class.html

[pub1]: https://pub.dev/packages/squadron_builder