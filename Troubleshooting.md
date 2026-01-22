# Troubleshooting

## Common Issues

### 1. Program Doesn't Exit
**Symptom**: You run your simple console app, it finishes the work, but the terminal hangs and doesn't return to the prompt.
**Cause**: Active Isolates keep the Dart VM process alive.
**Solution**: Ensure you call `worker.stop()` or `pool.stop()` in a `finally` block or at the end of your `main` function.

### 2. "Method Not Found" or "NoSuchMethodError"
**Symptom**: Calling a worker method crashes.
**Cause**: The generated code (`.g.dart` files) is out of sync with your service definition.
**Solution**: Run `dart run build_runner build` again.

### 3. Web Worker 404
**Symptom**: In the browser console, you see GET errors for `.js` files.
**Cause**: incorrect `baseUrl` in `@SquadronService` or the worker files were not compiled/copied to the correct web directory.
**Solution**:
*   Check `@SquadronService(baseUrl: '/path/to/workers')`.
*   Ensure you compiled the `.web.g.dart` file to `.js` and placed it in `/path/to/workers`.

### 4. Data Type Errors on Web
**Symptom**: `type 'double' is not a subtype of type 'int'` or properties missing.
**Cause**: Missing Marshaler or Converter.
**Solution**:
*   If it's a list/map, ensure `CastConverter` is implicitly working or check your logic.
*   If it's a number, remember JS numbers are doubles; check `NumConverter`.
*   If it's a custom class, implement a `SquadronMarshaler`.

### 5. `UnimplementedError` in generated code
**Cause**: Sometimes happens if `squadron_builder` version is mismatched with `squadron` package.
**Solution**: Run `dart pub upgrade` to ensure versions are compatible.
