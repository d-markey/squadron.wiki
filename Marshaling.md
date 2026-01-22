**Marshaling** is the process of converting a Dart object into a format that can be transferred across threads (usually a `List` or `Map` of primitives), and reconstructing it on the other side. This is essential for Web support.

---

## Implementing `SquadronMarshaler`

Implement `SquadronMarshaler<T, S>` where `T` is your type and `S` is the serialized type (e.g., `List`).

```dart
class Person {
  final String name;
  final int age;
  Person(this.name, this.age);
}

class PersonMarshaler implements SquadronMarshaler<Person, List> {
  const PersonMarshaler();

  @override
  List marshal(Person data, [MarshalingContext? context]) {
    return [data.name, data.age];
  }

  @override
  Person unmarshal(List data, [MarshalingContext? context]) {
    // Rehydrate
    return Person(
      data[0] as String, 
      context?.converter.value<int>()(data[1]) ?? data[1] as int
    );
  }
}
```

## Applying Marshalers

You can apply the marshaler in two ways:

1.  **On the Class** (Recommended for DTOs you own):
    ```dart
    @PersonMarshaler()
    class Person { ... }
    ```

2.  **On the Service Method**:
    ```dart
    @SquadronService()
    class MyService {
      @SquadronMethod()
      Future<void> savePerson(@PersonMarshaler() Person p) async { ... }
    }
    ```

## MarshalingContext

The `MarshalingContext` is optional but powerful. It is used to:
1.  **Preserve Identity**: If the same object instance appears twice in the graph, it is sent once and referenced thereafter.
2.  **Handle Cycles**: Circular references (A -> B -> A) are supported if context is used.

To enable it, typically you don't need to do anything special; Squadron manages the context if your marshaler accepts it.

Next Step: Learn more about [Converters](Converters).
