# Internal Cancelation Mechanism

Cancellation in a multi-threaded environment is complex. Squadron implements a **cooperative cancellation** model that works across thread boundaries (Isolates and Web Workers).

This document explains how Squadron propagates cancellation signals from the Main Thread (Client) to the Worker Thread, and eventually to your Service code.

## The Architecture

Dart's `CancelationToken` (from the `cancelation_token` package) is not naturally transferable between threads. Squadron wraps and manages these tokens to ensures that when you call `token.cancel()` on the main thread, the signal reaches the code running in a background thread.

### 1. `SquadronCancelationToken` and Serialization

When you pass a `CancelationToken` to a `@SquadronMethod`, Squadron doesn't send it directly. Instead:
1.  The generated code wraps it in a **`SquadronCancelationToken`** (if it isn't one already).
2.  This wrapper assigns a unique **ID** to the token.
3.  When the `WorkerRequest` is serialized, the `SquadronCancelationToken` is serialized as a simple `List` containing the **ID**.

### 2. `CancelationTokenReference` (Worker Side)

On the Worker side, the `WorkerRunner` (the loop managing the worker) deserializes the request.
1.  It sees the Token ID.
2.  It looks up or creates a **`CancelationTokenReference`** for that ID.
3.  This reference implements the `CancelationToken` interface but is "controlled" by the `WorkerRunner`.

This `CancelationTokenReference` is what is finally passed to your service method implementation.

### 3. The Control Messages

Normal methods use positive Command IDs (e.g., `1`, `2`, `3`). Squadron reserves negative Command IDs for internal control messages.

When you call `token.cancel()` on the main thread:
1.  The `Worker` (Client) sends a special **Control Request** with `command = -3` (`_cancelTokenCommand`) to the platform worker.
2.  This request contains the Token ID and the exception message.
3.  This request is **OOB (Out-Of-Band)** or prioritized where possible, but still needs to travel through the platform channel (Port/postMessage).

### 4. Propagation

When the `WorkerRunner` receives the `_cancelTokenCommand`:
1.  It finds the `CancelationTokenReference` associated with the ID.
2.  It updates the reference status to `canceled`.
3.  It completes the `onCanceled` future of that reference.

**Crucially**: Your service method, which holds this reference, must explicitly check `token.throwIfCanceled()` to notice this change.

## The Flow

```
Main Thread                                     Worker Thread
-----------                                     -------------
   |                                                 |
[User calls token.cancel()]                          |
   |                                                 |
   | --- (Control Msg: Cancel ID=123) ------------> [WorkerRunner]
   |                                                 |    |
   |                                                 |  [Update TokenRef ID=123]
   |                                                 |    |
   |                                            [Service Method Loop]
   |                                            checks token.throwIfCanceled()
   |                                            < THROW CanceledException >
   |                                                 |
   | <--- (Response: Error CanceledException) ------ |
   |                                                 |
[Future throws CanceledException]                    |
```

## Caveats and Limitations

### 1. Cancellation is Cooperative
Squadron **cannot** force-stop a running function in Dart.
*   **Caveat**: If your service method enters an infinite loop or a long synchronous calculation without checking `token.throwIfCanceled()`, the cancellation signal will be received by the `WorkerRunner` but **ignored** by your method.
*   **Best Practice**: Check the token frequently in loops or between heavy compute steps.

### 2. `pool.cancel(task)` vs `token.cancel()`
There is a subtle but important difference between cancelling a Task object and cancelling a Token. Please refer to [Task Cancellation: Comparison of Approaches](Task-Cancellation.md#3-comparison-of-approaches) for a detailed comparison.

### 3. Serialization Boundaries
Because Dart Isolates do not share memory, the "Exception" thrown on the worker side is reconstructed on the main thread.
*   It will be a `SquadronCanceledException`, mimicking the original `CanceledException`.
*   Stack traces might be split across the thread boundary.
