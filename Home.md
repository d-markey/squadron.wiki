[![Pub Package](https://badgen.net/pub/v/squadron)](https://pub.dev/packages/squadron)
[![Dart Platforms](https://badgen.net/pub/dart-platform/squadron)](https://pub.dev/packages/squadron)
[![Flutter Platforms](https://badgen.net/pub/flutter-platform/squadron)](https://pub.dev/packages/squadron)

[![License](https://img.shields.io/github/license/d-markey/squadron)](https://github.com/d-markey/squadron/blob/master/LICENSE)
[![Null Safety](https://img.shields.io/badge/null-safety-brightgreen)](https://dart.dev/null-safety)
[![Dart Style](https://img.shields.io/badge/style-lints-40c4ff)](https://pub.dev/packages/lints)
[![Pub Points](https://badgen.net/pub/points/squadron)](https://pub.dev/packages/squadron/score)
[![Likes](https://badgen.net/pub/likes/squadron)](https://pub.dev/packages/squadron/score)
[![Popularity](https://badgen.net/pub/popularity/squadron)](https://pub.dev/packages/squadron/score)

[![Last Commit](https://img.shields.io/github/last-commit/d-markey/squadron?logo=git&logoColor=white)](https://github.com/d-markey/squadron/commits)
[![Dart Workflow](https://github.com/d-markey/squadron/actions/workflows/dart.yml/badge.svg?logo=dart)](https://github.com/d-markey/squadron/actions/workflows/dart.yml)
[![Code Lines](https://img.shields.io/badge/dynamic/json?color=blue&label=code%20lines&query=%24.linesValid&url=https%3A%2F%2Fraw.githubusercontent.com%2Fd-markey%2Fsquadron%2Fmain%2Fcoverage.json)](https://github.com/d-markey/squadron/tree/main/coverage/html)
[![Code Coverage](https://img.shields.io/badge/dynamic/json?color=blue&label=code%20coverage&query=%24.lineRate&suffix=%25&url=https%3A%2F%2Fraw.githubusercontent.com%2Fd-markey%2Fsquadron%2Fmain%2Fcoverage.json)](https://github.com/d-markey/squadron/tree/main/coverage/html)

**Squadron is a multithreading library, providing cross-platform workers and worker pools in Dart to offload CPU-bound or long running tasks.**

Squadron takes care of all plumbing aspects between your code running in the main app, and your code running in platform threads.

All you have to do is implement the services you want to run in a separate thread as a [WorkerService](https://pub.dev/documentation/squadron/latest/squadron_service/WorkerService-class.html) class, then wrap that service class in a [Worker](https://pub.dev/documentation/squadron/latest/squadron_worker/Worker-class.html).

You can then use [Workers](https://pub.dev/documentation/squadron/latest/squadron_worker/Worker-class.html) straight away, or use a [WorkerPool](https://pub.dev/documentation/squadron/latest/squadron_worker/WorkerPool-class.html) to parallelize multiple tasks.
