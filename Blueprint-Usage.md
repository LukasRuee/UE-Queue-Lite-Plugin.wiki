# Blueprint Usage Guide

This section explains how to use the QueueLite plugin (UnrealTArrayQueue) directly in Blueprints.

The plugin provides **Blueprint-accessible queue objects** that behave like Unreal’s native containers (e.g., `TArray`), but operate as **FIFO queues** (first-in, first-out).  
Each wrapper class exposes methods to enqueue, dequeue, clear, and inspect elements.

### Example Blueprint Queue Export
You can copy the full Blueprint export here:
[ExampleNumberQueue.txt](https://github.com/user-attachments/files/23494364/ExampleNumberQueue.txt)
This will download a .txt file with a BP code snippet. Copy all of it and just paste it inside youre Blueprint.

The Queue supports in Blueprint those functions:
### 1. Initialization

| **Name** | **Function** |
|----------|--------------|
| `Initialize(int32 InitialCapacity = 32, int32 InGrowthSize = 32)` | Initializes the queue with optional capacity and growth size. Minimum = 1. |
| `SetGrowthSize(int32 InGrowthSize = 32)` | Changes the growth size. Minimum = 1. |

### 2. Adding / Removing Elements

| **Name** | **Function** |
|----------|--------------|
| `Enqueue(T Value)` | Adds a value to the back of the queue. |
| `Dequeue(T& OutValue)` | Removes and outputs the front value. Returns `false` if empty. |
| `PopOut(T& OutValue, int32& OutLogicalIndex)` | Removes and outputs the last value along with its logical index. Returns `false` if empty. |
| `Pop()` | Removes the last element without output. Returns `false` if empty. |

### 3. Query / Modify Elements

| **Name** | **Function** |
|----------|--------------|
| `GetIndexOfElement(T Value)` | Returns the logical index of the value, or -1 if not found. |
| `OverwriteInQueue(int32 TargetIndex, T Value)` | Overwrites the element at the given index. Returns `false` if invalid. |
| `PeekAt(T& OutValue, int32 Index)` | Copies the element at the specified index without removing it. Returns `false` if index invalid. |

### 4. Access / Information

| **Name** | **Function** |
|----------|--------------|
| `ToArray() const` | Returns all elements in logical order as a `TArray<T>`. |
| `Num() const` | Returns the number of elements currently in the queue. |
| `Capacity() const` | Returns the number of allocated slots (underlying array capacity). |
| `IsEmpty() const` | Returns `true` if the queue has no elements. |
| `PeekFront(T& OutValue) const` | Copies front element without removing. Returns `false` if empty. |
| `PeekBack(T& OutValue) const` | Copies last element without removing. Returns `false` if empty. |

### 5. Clearing / Resetting

| **Name** | **Function** |
|----------|--------------|
| `Clear()` | Clears all elements but keeps allocated memory. |
| `Empty()` | Clears all elements and frees underlying memory. |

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
Both nodes return a **Boolean** (success) and an **Out Item** value.
This is useful for checking what’s next to process without modifying the queue state.

## 5. Removing the Last Element (Pop Last)

Unlike Dequeue, which removes from the *front*,  
**Pop Last** removes from the *back*.

Example:
Before: [10, 15, 20]
Pop Last → OutItem = 20
After: [10, 15]

## 6. Typical Blueprint Workflow Example

Example setup for managing actors in a gameplay system:

1. Add an **Int Queue Object** variable named `NumberQueue`.
2. During game initialization *(Begin Play)*:
    - Construct Queue
    - Set as `NumberQueue`
3. Enqueue
4. Dequeue

## 7. Using With Classes (TSubclassOf<AActor>)

When using the **Class Queue Object**, you can enqueue **Blueprint classes** or **native actor subclasses**.

Example:
- Create variable: `Class Queue Object`
- Enqueue node: input type is `Actor Class Reference`
- Use `Spawn Actor From Class` node with the dequeued result.

## 8. Notes and Best Practices

- Queues are not thread-safe; use only in the game thread.
- Avoid enqueuing destroyed or invalid `AActor` references.
- When the owning Blueprint is destroyed, its queue objects are cleaned up automatically.

## 9. Example Use Cases

- Sequencing delayed actions or commands.
- Handling AI task queues.
- Managing spawn orders.
- Queuing up audio or visual effects.
- Processing event pipelines or network messages in order.

This covers full runtime usage.  
For more advanced integration (like exposing queue data in C++ or creating type-specific utility nodes), refer to the C++ API documentation.