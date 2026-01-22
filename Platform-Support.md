Squadron embraces Dart's "Write once, run everywhere" philosophy, but the underlying threading mechanisms differ significantly between Native and Web.

---

## Native (VM)

*   **Technology**: `Isolate`.
*   **Memory**: Isolates do not share memory. Data is passed via ports.
*   **Serialization**: The Dart VM handles copying. Most standard objects can be sent directly.

## Web (Browser)

*   **Technology**: `Web Worker`.
*   **Memory**: Completely separate global scope.
*   **Serialization**: Uses the browser's `postMessage` system.
    *   **Dart Types are lost in-transit**: Objects are effectively serialized to JS objects/primitives and must be reconstructed (cast or converted) on the other side. Squadron handles this automatically for primitive types. [Marshaling](Marshaling) is required for custom types.
    *   **`int` vs `double`**: JavaScript (and by extension `postMessage`) treats all numbers as doubles. Squadron handles casting this back to `int` for you, but be aware of the underlying transformation.

## Building for Web

When targeting the web, you must compile your worker entry points. Squadron generates specific files for this.

If your service is `hello.dart`, Squadron generates `hello.web.g.dart` in your `lib` folder. **This is the entry point**.

You must compile this file to a JS or Wasm asset and place it where your web server can serve it.

### Compile to JavaScript
```bash
dart compile js "lib/hello.web.g.dart" -o "web/workers/hello.web.g.dart.js"
```

### Compile to WebAssembly
```bash
dart compile wasm "lib/hello.web.g.dart" -o "web/workers/hello.web.g.dart.wasm"
```

*Ensure your `@SquadronService(baseUrl: ...)` matches the folder where you output these files (e.g. `~/workers`).*

Next Step: Learn more about [Data Transfer and Types](Data-Transfer-and-Types).
