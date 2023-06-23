You're now ready to write your first Squadron service. It can be as simple as:

```dart
// file hello_world.dart
import 'dart:async';
import 'package:squadron/squadron.dart';
import 'package:squadron/squadron_annotations.dart';
import 'hello_world.activator.g.dart';

part 'hello_world.worker.g.dart';

@SquadronService()
class HelloWorld {
    @SquadronMethod()
    Future<String> hello([String? name]) async {
        name = name?.trim();
        if (name == null || name.isEmpty) {
            return 'Hello, World!';
        } else {
            return 'Hello, $name!';
        }
    }
}
```

Use `build_runner` to generate the worker code:

```shell
dart run build_runner build
```

You're now ready to execute the service in a separate thread and call it from your application's main thread:

```dart
// file main.dart
import 'hello_world.dart';

void main() async {
    final worker = HelloWorldWorker(); // instantiate a worker thread for HelloWorld
    await worker.start(); // optional - Squadron will automatically start workers as necessary
    print(await worker.hello());
    print(await worker.hello('Mary'));
    print(await worker.hello('John'));
    worker.stop(); // required to terminate the worker and stop the program
}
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
