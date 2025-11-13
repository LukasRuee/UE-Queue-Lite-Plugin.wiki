# C++ Usage Guide

This page explains how to use the **QueueLite** plugin in native Unreal C++ code.

The plugin provides the `TArrayQueue<T>` template — a simple, circular-buffer-based queue with `O(1)` enqueue and dequeue operations.  
It behaves similarly to `TQueue`, but supports random access and iteration with range-based `for` loops.

The Queue supports in Blueprint those functions:


### 1. Constructors & Destructors

| **Signature** | **Function** |
|---------------|--------------|
| `TArrayQueue()` | Default constructor. |
| `TArrayQueue(int32 InitialCapacity, int32 InGrowthSize)` | Constructs with initial capacity and growth size (minimum growth = 1). |
| `~TArrayQueue()` | Destructor; calls `Empty()`. |

### 2. Capacity & Status

| **Signature** | **Function** |
|---------------|--------------|
| `int32 Num() const` | Returns the number of elements currently in the queue. |
| `int32 Capacity() const` | Returns the number of allocated slots in the underlying array. |
| `bool IsEmpty() const` | Returns `true` if the queue has no elements. |
| `void SetGrowthSize(int32 InGrowthSize)` | Sets the queue’s growth size (minimum = 1). |

### 3. Modification (Add/Remove/Move)

| **Signature** | **Function** | **Performance** |
|---------------|--------------|----------------|
| `void Empty()` | Clears all elements and frees underlying memory. | O(n) for destructor of elements |
| `void Clear()` | Clears all elements but keeps allocated memory. | O(1) |
| `void Enqueue(const ElementType& Item)` | Adds element to back. | O(1) amortized |
| `bool Dequeue(ElementType& OutItem)` | Removes front element and outputs it. Returns `false` if empty. | O(1) |
| `bool PopOut(ElementType& OutItem, int32& OutLogicalIndex)` | Removes last element, outputs it + logical index. Returns `false` if empty. | O(1) |
| `bool Pop()` | Removes last element without output. Returns `false` if empty. | O(1) |
| `int32 GetIndexOfElement(const ElementType& Value)` | Returns logical index of value, or `INDEX_NONE` if not found. | O(n) |
| `bool OverwriteInQueue(int32 TargetIndex, const ElementType& NewValue)` | Overwrites element at `TargetIndex`. Returns `false` if invalid. | O(1) |
| `void Append(TArrayQueue&& Other)` | Moves elements from another queue and clears `Other`. | O(n) (but avoids unnecessary copies) |
| `void Swap(TArrayQueue& Other)` | Swaps contents with another queue. | O(1) |

### 4. Access / Peek

| **Signature** | **Function** | **Performance** |
|---------------|--------------|----------------|
| `const ElementType& Front() const` | Returns reference to front element. Check fails if empty. | O(1) |
| `const ElementType& Back() const` | Returns reference to back element. Check fails if empty. | O(1) |
| `bool PeekFront(ElementType& OutItem) const` | Copies front element without removing. Returns false if empty. | O(1) |
| `bool PeekBack(ElementType& OutItem) const` | Copies back element without removing. Returns false if empty. | O(1) |
| `bool PeekAt(ElementType& OutItem, int32 Index) const` | Copies element at `Index` without removing. Returns false if invalid index. | O(1) |
| `TArray<ElementType> ToArray() const` | Returns all elements as a `TArray` in logical order. | O(n) |

### 5. Iterators

| **Signature** | **Function** |
|---------------|--------------|
| `auto begin() const` | Returns an iterator for range-based for loops (handles wrap-around). |
| `auto end() const` | Returns end iterator for range-based loops. |

---

## 1. Including the Header

Add the following include in any `.cpp` or `.h` file that needs to use the queue:

```cpp
#include "TArrayQueue.h"
```

If you’re using it from another module, make sure your module’s .Build.cs file\
lists QueueLite under PublicDependencyModuleNames:
```cpp
PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "QueueLite" });
```

## 2. Creating and Using a Queue
Example with integers:

```cpp
TArrayQueue<int32> IntQueue;

// Enqueue items
IntQueue.Enqueue(10);
IntQueue.Enqueue(20);
IntQueue.Enqueue(30);

// Dequeue front
int32 Value;
if (IntQueue.Dequeue(Value))
{
    UE_LOG(LogTemp, Log, TEXT("Dequeued value: %d"), Value);
}

// Peek without removing
int32 Peeked;
if (IntQueue.PeekFront(Peeked))
{
    UE_LOG(LogTemp, Log, TEXT("Front element: %d"), Peeked);
}
```
Resulting logical order after one dequeue:

Before: [10, 20, 30]\
After:  [20, 30]\

## 3. Using With UObject or AActor Pointers
You should use pointers for UObject-derived types (AActor*, UObject*, etc.), but you must only if you want the queue to store actual Unreal objects safely.

```cpp
TArrayQueue<AActor*> ActorQueue;
ActorQueue.Enqueue(SomeActor);

AActor* OutActor = nullptr;
if (ActorQueue.Dequeue(OutActor) && IsValid(OutActor))
{
    OutActor->Destroy();
}
```
## 4. Using With Structs
You can create your own data types and store them directly in a queue:

```cpp
// Custom struct (no Blueprint wrapper needed)
struct Numbers
{
    int32 NumberA;
    int32 NumberB;

    Numbers(int32 InA, int32 InB) : A(0), B(0) {}
};

// Create a queue for this struct
TArrayQueue<Numbers> NumberQueue;

// Enqueue some elements
NumberQueue.Enqueue(Numbers(1, 14));
NumberQueue.Enqueue(Numbers(37, 74);
NumberQueue.Enqueue(Numbers(83, 2);
NumberQueue.Enqueue(Numbers(12, 81);

// Dequeue and use
Numbers OutData;
if (NumberQueue.Dequeue(OutData))
{
    UE_LOG(LogTemp, Log, TEXT("Dequeue: Number A: %i, Number B: %i"), OutData.NumberA, OutData.NumberB);
}
```

## 5. Range-Based For Example

The range-based for loop allows you to **iterate over all elements currently in the queue** without modifying it.  
This is equivalent to peeking at every element in order — **nothing is removed from the queue**.

```cpp
for (const auto& Value : IntQueue)
{
    UE_LOG(LogTemp, Log, TEXT("Value: %d"), Value);
}
```

## 6. Clearing and Resetting

Clear empties the queue but retains memory for reuse.
Empty empties the queue and frees all allocated memory.

```cpp
IntQueue.Clear();  // Resets count and head index
IntQueue.Empty();  // Resets count, head index and frees memeory
```
## 7. Swapping Queues

`Swap` exchanges the contents of two queues **without copying elements individually**.  
It swaps their internal arrays, head indices, and count — making it an **O(1) operation**.\
Both queues must be of the same type (TArrayQueue<T> for the same T).

```cpp
TArrayQueue<int32> IntQueue;
OtherQueue.Enqueue(10);
OtherQueue.Enqueue(20);
OtherQueue.Enqueue(30);

TArrayQueue<int32> OtherQueue;
OtherQueue.Enqueue(99);

IntQueue.Swap(OtherQueue);
```
What happens in this example:
IntQueue and OtherQueue exchange all stored elements.

If IntQueue previously had [10, 20, 30] and OtherQueue had [99], after Swap():\
IntQueue now contains [99]\
OtherQueue now contains [10, 20, 30]

When to use Swap:
Quickly exchanging queues between objects or functions.\
Avoiding expensive element-by-element copying.\
Resetting one queue while preserving another’s data.

> Important Notes:\
Only the internal storage is swapped, so all references, iterators, or pointers to the original queues remain valid but point to the swapped contents.

## 8. Notes & Best Practices
Not thread-safe, use only on the game thread.\
Copy vs reference: Enqueue copies elements; for large structs, consider pointers.\
Memory behavior: Capacity doubles automatically when full; Clear() keeps allocated space.\
Empty state: After the last element is removed, the head index resets to 0.

## 9. Example Integration in a Gameplay System

This example demonstrates how you can use a `TArrayQueue` to manage a **spawn queue** for enemies.  
It shows enqueueing multiple enemies and spawning them over time in the `Tick` function.

```cpp
// In your EnemySpawner.h
UPROPERTY()
TArrayQueue<TSubclassOf<AActor>> SpawnQueue;

// Add enemies to the queue
void AEnemySpawner::QueueEnemy(TSubclassOf<AActor> EnemyClass)
{
    if (EnemyClass)
    {
        SpawnQueue.Enqueue(EnemyClass);
    }
}

// Tick function processes the spawn queue
void AEnemySpawner::Tick(float DeltaTime)
{
    Super::Tick(DeltaTime);

    // Only spawn one enemy per tick
    if (!SpawnQueue.IsEmpty())
    {
        TSubclassOf<AActor> EnemyClass;
        if (SpawnQueue.Dequeue(EnemyClass) && EnemyClass)
        {
            FVector SpawnLocation = GetActorLocation();
            FRotator SpawnRotation = FRotator::ZeroRotator;

            AActor* SpawnedEnemy = GetWorld()->SpawnActor<AActor>(EnemyClass, SpawnLocation, SpawnRotation);
            if (SpawnedEnemy)
            {
                UE_LOG(LogTemp, Log, TEXT("Spawned enemy: %s"), *SpawnedEnemy->GetName());
            }
        }
    }
}
```