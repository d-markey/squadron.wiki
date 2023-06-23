### Add `squadron` to your project's dependencies

This documentation is based on [Squadron][pub_s] version 5.1.2. To use Squadron in your project, make sure you reference the `squadron` package from your `pubspec.yaml` file:

```yaml
dependencies:
  squadron: ^5.1.2
  # ...
  # other dependencies used by your app
  # ...
```

### Use `squadron_builder` -- highly recommended!

For the best development experience, it is highly recommended to use [squadron_builder][pub_sb] along with `squadron`. While Squadron provides all the building blocks to implement truely cross-platform multithreading, using Squadron on its own requires writing a fair amount of boilerplate code.

Luckily, Squadron comes with a set of annotations that can be used to decorate service classes and methods intended to run in their own threads. These annotations will be used at build time by `squadron_builder` to generate the boilerplate code automatically.

To enable code generation, the first step is to add a development dependency to `build_runner` and `squadron_builder`:

```yaml
dev_dependencies:
  build_runner: ^2.4.5
  squadron_builder: ^2.3.1
  # ...
  # other dev dependencies used by your app
  # ...
```

The next step is to create a `build.yaml` file to activate code generation by `squadron_builder`:

```yaml
targets:
  $default:
    builders:
      squadron_builder:worker_builder:
        enabled: true
      # ...
      # other builder configurations, eg. json_serializable
      # ...
```

The build process is handled by [build_runner][pub_br]. The following command will have the code generated:

```shell
dart run build_runner build
```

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
[pub_br]: https://pub.dev/packages/build_runner

[dart_i]: https://api.dart.dev/dart-isolate/Isolate-class.html
[dart_w]: https://api.dart.dev/dart-html/Worker-class.html
[dart_mi]: https://dart.dev/language/concurrency#the-main-isolate
