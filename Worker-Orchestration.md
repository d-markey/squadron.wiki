# Worker Orchestration

Worker Orchestration is the process of making multiple workers collaborate to solve a task. In Squadron, this is achieved by passing one worker instance to another.

## How it Works

You can design your services to depend on other services. When a worker is passed as an argument to another worker's constructor or method, they can communicate and share resources.

### Using `@sharedService`

To enable orchestration, you simply need to decorate the worker parameter in your service's constructor or method with the `@sharedService` annotation.

```dart
@SquadronService()
class ParentService {
  ParentService(@sharedService ChildService child) : _child = child;

  final ChildService _child;

  @SquadronMethod()
  Future<void> doSomethingComplex() async {
    // ParentService can now use _child to offload sub-tasks
    await _child.subTask();
  }
}
```

### Key Considerations

1.  **Thread-Safe Communication**: `squadron_builder` automatically generates the plumbing code required to share the communication channel between your worker and the shared service worker.
2.  **State Sharing**: The shared service instance continues to run in its own thread. Orchestration enables multiple workers to access this single instance, effectively creating a shared, singleton-like resource.
3.  **Routing and Type Safety**: Squadron ensures that all calls to the shared service are correctly routed across thread boundaries, preserving both type safety and asynchronous execution patterns.

Orchestration is a powerful pattern for building complex background processing pipelines where different specialized workers need to coordinate their efforts.

## Example Use-Cases

*   **Shared Logging**: Implement a logger that runs in the main thread (or a dedicated worker) and share it across all other workers to centralize logs.
*   **Centralized Cache**: Pass a shared cache service to a pool of worker threads to ensure they all operate on the same data set and reduce redundant computations or fetches.
*   **Main-Thread API Access**: Use orchestration to access APIs or resources that are restricted to the main thread (such as UI components or specific platform-specific plugins) from within a background worker.

### Visualizing Orchestration

The following diagram illustrates a common scenario where a **Main Thread** manages a **Pool of workers** that all communicate with a **shared cache worker** via orchestration.

```mermaid
graph TD
    Main[Main Thread]
    
    subgraph "Worker Pool"
        W1[Background Worker 1]
        W2[Background Worker 2]
        WN[Background Worker N]
    end
    
    Cache[Shared Cache Worker]
    
    Main -->|spawn| Cache
    Main -->|spawn+inject cache| W1
    Main -->|spawn+inject cache| W2
    Main -->|spawn+inject cache| WN
    
    W1 -->|request/update| Cache
    W2 -->|request/update| Cache
    WN -->|request/update| Cache
```
