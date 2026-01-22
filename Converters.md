# Converters

Converters are low-level helpers in Squadron that handle type coercion when data arrives from another thread. You rarely interact with them directly unless writing custom Marshalers, but understanding them helps debug Web issues.

## Types of Converters

### 1. `CastConverter` (Default)
Used on Native platforms and basic Web scenarios.
*   It assumes the incoming data is already mostly correct and primarily performs a `as T` cast.
*   On Web, it handles `List` -> `List<T>` casting (e.g. `incomingList.cast<String>()`).

### 2. `NumConverter` (Web Assembly / Advanced Web)
Specifically addresses the **Number** problem on Web.
*   **The Problem**: In JavaScript, all numbers are `double`. When sending an `int` 42 via `postMessage`, it arrives as `42.0` (double).
*   **The Solution**: `NumConverter` checks if the expected type is `int` but the value is `double`. If so, it casts/rounds it back to `int`.

## Usage in Marshalers

When implementing `unmarshal`, always use the provided context's converter to be safe on all platforms.

```dart
// BAD (might fail on Wasm if age comes in as double)
final age = data[1] as int; 

// GOOD (handles int-as-double cases automatically)
final age = context.converter.value<int>()(data[1]); 
```
