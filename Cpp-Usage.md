# C++ Usage Guide

This page explains how to use the **QueueLite** plugin in native Unreal C++ code.

The plugin provides the `TArrayQueue<T>` template — a simple, circular-buffer-based queue with `O(1)` enqueue and dequeue operations.  
It behaves similarly to `TQueue`, but supports random access and iteration with range-based `for` loops.

The Queue supports in Blueprint those functions:
| **Name**                                                 | **Function**                                                                                |
| -------------------------------------------------------- | ------------------------------------------------------------------------------------------- 
| `TArrayQueue()`                                          | Default constructor. Initializes an empty queue.                                            
| `TArrayQueue(int32 InitialCapacity, int32 InGrowthSize)` | Constructs a queue with reserved capacity and growth size.                                  
| `~TArrayQueue()`                                         | Destructor. Calls `Empty()` to free memory.                                                 
| `Empty()`                                                | Removes all elements and releases allocated memory.                                         
| `Enqueue(const ElementType& Item)`                       | Adds an element to the back (tail) of the queue. Amortized O(1).                            
| `Dequeue(ElementType& OutItem)`                          | Removes and outputs the element at the front (head). O(1). Returns `false` if empty.        
| `PopLast(ElementType& OutItem)`                          | Removes and outputs the element at the back (tail). O(1). Returns `false` if empty.         
| `Append(TArrayQueue&& Other)`                            | Moves all elements from another queue into this one. Efficiently merges queues.             
| `ToArray() const`                                        | Returns all elements as a `TArray<ElementType>`, in logical order.                          
| `Clear()`                                                | Clears all elements but keeps the allocated memory for reuse.                               
| `IsEmpty() const`                                        | Returns `true` if the queue is empty.                                                       
| `Num() const`                                            | Returns the number of elements currently in the queue.                                      
| `Capacity() const`                                       | Returns the number of allocated slots in the underlying array (queue capacity).             
| `SetGrowthSize(int32 InGrowthSize)`                      | Sets the queue’s growth size, with a minimum of 1.                                          
| `Front() const`                                          | Returns a const reference to the front element. Crashes if empty.                           
| `Back() const`                                           | Returns a const reference to the last element. Crashes if empty.                            
| `PeekFront(ElementType& OutItem) const`                  | Copies the front element to `OutItem` without removing it. Returns `false` if empty.        
| `PeekBack(ElementType& OutItem) const`                   | Copies the last element to `OutItem` without removing it. Returns `false` if empty.         
| `Swap(TArrayQueue& Other)`                               | Swaps contents with another `TArrayQueue`. O(1).                                            
| `begin() const`                                          | Returns an iterator to the first (front) element for range-based `for` loops.               
| `end() const`                                            | Returns an iterator past the last (back) element for range-based `for` loops.               
| `InternalIndex(int32 Index) const`                       | Converts a logical index to its physical index in the circular buffer. Used internally.     
| `Grow()`                                                 | Expands the underlying array and reorders elements to maintain continuity. Used internally. 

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