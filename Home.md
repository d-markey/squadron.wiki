**[Squadron][pub_s] is a multithreading library for Dart and Flutter applications, providing cross-platform workers and worker pools to offload CPU-bound and long running tasks.**

Squadron takes care of all plumbing aspects to have your code run in platform threads while keeping it callable from your app's main thread seamlessly.

Developers simply focus on implementing the services that need to run in Squadron [Workers][doc_w].

Squadron comes with annotations leveraged by companion package [squadron_builder][pub_sb] to automatically generate boilerplate code. This code is necessary to initialize and wrap custom services into workers and worker pools. It can be written manually, but using `squadron_builder` instead is highly recommended.

Typical use-cases:

* **fight UI jank**: execute code that creates UI jank in a single [Worker][doc_w] -- it will not run faster, but will help keep the app responsive to user actions!

* **parallelize computations**: distribute workloads to a set of [Workers][doc_w] or to a [WorkerPool][doc_wp] -- this will help get results quicker!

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

[dart_i]: https://api.dart.dev/dart-isolate/Isolate-class.html
[dart_w]: https://api.dart.dev/dart-html/Worker-class.html
