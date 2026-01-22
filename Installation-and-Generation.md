# Installation and Generation

Squadron relies on code generation to create the "plumbing" code that allows your services to communicate across Isolate (Native) or Web Worker (Browser) boundaries transparently.

## Dependencies

Ensure you have the following in your `pubspec.yaml`:

```yaml
dev_dependencies:
  build_runner: ^2.4.0 # or latest
  squadron_builder: ^9.0.0 # check for latest version
```

## Running the Builder

To generate the worker code, run:

```bash
dart run build_runner build
```

Or, if you want the builder to watch for changes and rebuild automatically:

```bash
dart run build_runner watch
```

## Generated Files

For a service file named `my_service.dart`, Squadron intends to generate:

1.  **`my_service.worker.g.dart`**: Contains the `MyServiceWorker` and `MyServiceWorkerPool` classes. This is the code you interact with in your main app.
    *   *Usage*: You must include `part 'my_service.worker.g.dart';` in your service file.
2.  **`my_service.activator.g.dart`**: Contains platform-specific bootstrap code (`SquadronActivators`).
    *   *Usage*: You must import this file: `import 'my_service.activator.g.dart';`.

## Configuration

You can configure the builder in `build.yaml` if you need to customize output directories, though the defaults work for most standard project structures.

### Formatting

To ensure generated code is formatted, you can use the `--delete-conflicting-outputs` flag if you run into conflicts, or simply run `dart format .` after generation.

```bash
dart run build_runner build --delete-conflicting-outputs
```
