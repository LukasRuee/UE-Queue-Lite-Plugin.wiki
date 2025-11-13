# Blueprint Usage Guide

This section explains how to use the QueueLite plugin (UnrealTArrayQueue) directly in Blueprints.

The plugin provides **Blueprint-accessible queue objects** that behave like Unreal’s native containers (e.g., `TArray`), but operate as **FIFO queues** (first-in, first-out).  
Each wrapper class exposes methods to enqueue, dequeue, clear, and inspect elements.

### Example Blueprint Queue Export
You can copy the full Blueprint export here:
[ExampleNumberQueue.txt](https://github.com/user-attachments/files/23494364/ExampleNumberQueue.txt)
This will download a .txt file with a BP code snippet. Copy all of it and just paste it inside youre Blueprint.

The Queue supports in Blueprint those functions:
| **Name**                                                          | **Function**                                                                                           |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Initialize(int32 InitialCapacity = 32, int32 InGrowthSize = 32)` | Initializes the queue with a custom initial capacity and growth size. Minimum value is 1.              |
| `SetGrowthSize(int32 InGrowthSize = 32)`                          | Sets the queue’s growth size. Minimum value is 1.                                                      |
| `Enqueue(T Value)`                                                | Adds a value to the back of the queue.                                                                 |
| `Dequeue(T& OutValue)`                                            | Removes and outputs the front value. Returns `false` if queue is empty.                                |
| `PopOut(T& OutValue, int32& OutLogicalIndex)`                     | Removes and outputs the last value. Also returns its logical index. Returns `false` if queue is empty. |
| `Pop()`                                                           | Removes the last element without output. Returns `false` if queue is empty.                            |
| `GetIndexOfElement(T Value)`                                      | Returns the logical index of the given value in the queue. Returns `INDEX_NONE` if not found.          |
| `OverwriteInQueue(int32 TargetIndex, T Value)`                    | Overwrites the element at `TargetIndex` with `Value`. Returns `false` if index is invalid.             |
| `ToArray() const`                                                 | Returns all values as a `TArray<T>` in logical order.                                                  |
| `Clear()`                                                         | Clears all elements but keeps allocated memory for reuse.                                              |
| `Empty()`                                                         | Clears all elements and frees underlying memory.                                                       |
| `Num() const`                                                     | Returns the number of elements currently in the queue.                                                 |
| `Capacity() const`                                                | Returns the number of allocated slots in the underlying array (queue capacity).                        |
| `IsEmpty() const`                                                 | Returns `true` if the queue has no elements.                                                           |
| `PeekFront(T& OutValue) const`                                    | Copies the front value to `OutValue` without removing it. Returns `false` if empty.                    |
| `PeekBack(T& OutValue) const`                                     | Copies the last value to `OutValue` without removing it. Returns `false` if empty.                     |
| `PeekAt(T& OutValue, int32 Index) const`                          | Copies the element at `Index` to `OutValue` without removing it. Returns `false` if index is invalid.  |

---

## 1. Creating a Queue Variable

1. Open any Blueprint (for example, your `Character`, `GameMode`, or a dedicated manager Blueprint).
2. In the **Variables** panel, click **+** to create a new variable.
3. In the **Variable Type** dropdown, search for one of the supported types:

   | Blueprint Type | Internal Type |
   |----------------|----------------|
   | `Int Queue Object` | `UIntQueueObject` |
   | `Float Queue Object` | `UFloatQueueObject` |
   | `Actor Queue Object` | `UActorQueueObject` |
   | `Vector Queue Object` | `UVectorQueueObject` |
   | `Rotator Queue Object` | `URotatorQueueObject` |
   | `Transform Queue Object` | `UTransformQueueObject` |
   | `String Queue Object` | `UStringQueueObject` |
   | `Object Queue Object` | `UObjectQueueObject` |
   | `Class Queue Object` | `UClassQueueObject` (for `TSubclassOf<AActor>`) |

4. Compile the Blueprint.\
The queue **Does Not** automatically initializes itself — you need to “Construct Object” manually.
[QueueConstruction.png]

## 2. Adding Elements (Enqueue)

Use the **Enqueue** node to push elements into the queue.

Example:
- Drag your queue variable into the graph.
- From it, drag off and search for **Enqueue**.
- Connect a value input matching the queue’s type.

Each call adds an element to the **back** of the queue.

IntQueue.Enqueue(5)
IntQueue.Enqueue(10)
IntQueue.Enqueue(15)

Resulting logical order:
Front → [5, 10, 15] → Back

## 3. Removing Elements (Dequeue)

Use the **Dequeue** node to remove and retrieve the front element.

- The node returns a **Boolean** (`true` if successful, `false` if the queue is empty).
- The **Out Item** pin returns the dequeued value.

Example Blueprint flow:
Branch → (Dequeue Success)
True → Use OutItem (the value dequeued)
False → Handle empty queue

After dequeuing once:
Before: [5, 10, 15]
After: [10, 15]
OutItem = 5

## 4. Peeking Without Removing

Use **Peek Front** or **Peek Back** if you want to inspect an element without removing it.

| Function | Description |
|-----------|--------------|
| `Peek Front` | Reads the first element in the queue |
| `Peek Back` | Reads the last element in the queue |

Both nodes return a **Boolean** (success) and an **Out Item** value.

This is useful for checking what’s next to process without modifying the queue state.

## 5. Removing the Last Element (Pop Last)

Unlike Dequeue, which removes from the *front*,  
**Pop Last** removes from the *back*.

Example:
Before: [10, 15, 20]
Pop Last → OutItem = 20
After: [10, 15]

## 6. Checking Queue State

| Node | Description |
|------|--------------|
| `Is Empty` | Returns `true` if the queue contains no elements |
| `Num` | Returns the current number of elements |
| `Clear` | Resets the queue |
| `Empty` | Resets the queue and frees memory |

> **Note:**  
> use `Clear` if you just refill circa the same amount again\
> use `Empty()` if you want to clear, but the size will be smaller

## 7. Typical Blueprint Workflow Example

Example setup for managing actors in a gameplay system:

1. Add an **Int Queue Object** variable named `NumberQueue`.
2. During game initialization *(Begin Play)*:
    - Construct Queue
    - Set as `NumberQueue`
3. Enqueue
4. Dequeue

## 8. Using With Classes (TSubclassOf<AActor>)

When using the **Class Queue Object**, you can enqueue **Blueprint classes** or **native actor subclasses**.

Example:
- Create variable: `Class Queue Object`
- Enqueue node: input type is `Actor Class Reference`
- Use `Spawn Actor From Class` node with the dequeued result.

## 9. Notes and Best Practices

- Queues are not thread-safe; use only in the game thread.
- Avoid enqueuing destroyed or invalid `AActor` references.
- When the owning Blueprint is destroyed, its queue objects are cleaned up automatically.

## 10. Example Use Cases

- Sequencing delayed actions or commands.
- Handling AI task queues.
- Managing spawn orders.
- Queuing up audio or visual effects.
- Processing event pipelines or network messages in order.

This covers full runtime usage.  
For more advanced integration (like exposing queue data in C++ or creating type-specific utility nodes), refer to the C++ API documentation.