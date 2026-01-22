# Streams and Events

Squadron supports `Stream<T>` as a return type for service methods, allowing workers to emit multiple events over time (e.g., progress updates, continuous data feeds).

## Defining a Stream Method

Simply return a `Stream` from your service.

```dart
@SquadronMethod()
Stream<int> countdown(int start) async* {
  for (var i = start; i >= 0; i--) {
    yield i;
    await Future.delayed(Duration(seconds: 1));
  }
}
```

## Consuming the Stream

The generated worker will also return a `Stream<int>`.

```dart
final worker = MyWorker();
worker.countdown(10).listen(
  (val) => print('T-Minus $val'),
  onDone: () => print('Lift off!'),
);
```

## Error Handling

Exceptions thrown inside the `async*` generator are propagated as errors in the stream on the client side.

```dart
worker.badStream().listen(
  (val) => ...,
  onError: (e) => print('Worker Error: $e'),
);
```
