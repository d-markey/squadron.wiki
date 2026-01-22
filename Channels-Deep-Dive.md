# How Channels Work

The **Channel** is the core abstraction in Squadron that handles communication between the Main Thread and the Worker. It normalizes the differences between `Isolate` (Dart VM) and `Web Worker` (Browser), providing a unified API.

## The Concept

A `Channel` represents a bidirectional pipe:
1.  **Request**: Sending a command + arguments from the Client (Main Thread) to the Worker.
2.  **Response**: Receiving a result or error from the Worker back to the Client.

## Platform Implementation

Squadron uses conditional imports to use the correct implementation at runtime.

### Native: `_VmChannel`
*   **Mechanism**: Wraps a `SendPort` (to send requests) and creates a temporary `ReceivePort` for each request to receive the response.
*   **Serialization**: Relies on Dart VM's port communication.
*   **Sharing**: A channel can be effectively "serialized" by sending its `SendPort`.

### Web: `_WebChannel`
*   **Mechanism**: Wraps a `MessagePort` (usually the dedicated worker global scope or a `SharedWorker` port).
*   **Serialization**: Uses `postMessage`.
*   **Sharing**: Uses `MessageChannel` API to create entangled ports. It sends one port (`port2`) to the worker as a transferable object, while keeping `port1` to listen for responses.

## Channel Serialization

This is the "special sauce" that allows passing a Worker to another Worker.

When you call `channel.share()` or `channel.serialize()`, Squadron prepares a platform-specific handle that can be sent to another worker.

*   **VM**: It sends the `SendPort`.
*   **Web**: It sends the `MessagePort` (transferable object).

When the receiving worker calls `Channel.deserialize(arg)`, it re-hydrates a working `Channel` object that connects directly back to the original listener.

## The Loop

1.  **Client** creates a `ForwardCompleter`.
2.  **Client** calls `channel.sendRequest(commandID, args)`.
3.  **Channel** assigns a unique `requestId` to this call.
4.  **Worker** receives the raw message.
5.  **Worker** looks up the `commandID` in its `operations` map.
6.  **Worker** executes the method.
7.  **Worker** sends a `WorkerResponse` back with the same `requestId`.
8.  **Client** matches `requestId` to the pending `ForwardCompleter` and completes the Future.

## Low-Level Message Structure

To optimize for performance and transferability (especially with `postMessage`), Squadron uses `List` (Arrays) to structure its internal messages.

Both `WorkerRequest` and `WorkerResponse` are implemented using **Dart Extension Types** (new in Dart 3.3). This allows them to wrap the underlying raw `List` with zero runtime cost while providing:
*   **Efficiency**: They are just `List` objects at runtime, so serialization is straightforward and fast.
*   **Type Safety & Readability**: The code interacts with named properties (e.g., `request.command`) rather than raw indices (e.g., `list[2]`).

### Request Structure (`WorkerRequest`)

A `WorkerRequest` is a fixed-size `List` containing:

1.  **Travel Time**: Timestamp for metrics.
2.  **Channel Info**: (Optional) For channel setups.
3.  **Command ID**: The `int` identifier for the method to call.
4.  **Arguments**: A `List` of arguments for the method.
5.  **Cancelation Token**: (Optional) For request cancelation.
6.  **Stream ID**: (Optional) For stream cancelation requests.
7.  **Inspect Response**: Boolean flag for Web Worker ownership transfer.

### Response Structure (`WorkerResponse`)

A `WorkerResponse` is a fixed-size `List` containing:

1.  **Travel Time**: Timestamp for metrics.
2.  **Result**: The return value (success) or `null`.
3.  **Error**: Exceptions (if any) serialized.
4.  **End of Stream**: Boolean flag for stream completion.
5.  **Log Message**: (Optional) Log event data forwarding.

