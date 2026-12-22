# Collection Types

Dynamic containers implementing IEnumerable interface with comprehensive manipulation capabilities.

## Overview

Every collection type in Vlpp implements `IEnumerable<T>`, providing a unified interface for enumeration. The collection system works similarly to C# collections, with `IEnumerable<T>` and `IEnumerator<T>` providing consistent iteration patterns across all container types.

## Core Collection Types

### Array<T>

Fixed-size collection with random access capabilities.

An `Array<T>` provides random access to elements and can be initialized with a specific size or copied from existing data.

**Initialization:**
- `Array<T>(vint size)` - Creates array with specified size; non-trivial elements are default-constructed and trivial elements are left uninitialized
- `Array<T>(T* buffer, vint size)` - Creates array copied from buffer

**Access and Query:**
- Use `Count()` to know the size of the collection
- Use `Get(index)` or `[index]` to get the value from a specified position
- Use `Contains(value)` or `IndexOf(value)` to find a value

**Modification:**
- Use `Resize(size)` to resize an array and keep the values, if the new size is larger than the old size, new non-trivial elements are default-constructed and new trivial elements are left uninitialized
- Use `Set(index, value)` or `[index] = value` to set the value to a specified position

### List<T>

Dynamic array with insertion and removal operations.

A `List<T>` works like an `Array<T>` with dynamic size, providing efficient insertion and removal operations.

**Access and Query:**
- Use `Count()` to know the size of the collection
- Use `Get(index)` or `[index]` to get the value from a specified position
- Use `Contains(value)` or `IndexOf(value)` to find a value

**Modification:**
- Use `Add(value)` to add a value at the end
- Use `Insert(index, value)` to insert a value to a specified position, which means `l.Insert(l.Count(), value)` equivalents to `l.Add(value)`
- Use `Remove(value)` to remove the first equivalent value
- Use `RemoveAt(index)` to remove the value of the specified position
- Use `RemoveRange(index, count)` to remove consecutive values
- Use `Clear()` to remove all values
- Use `Set(index, value)` or `[index] = value` to set the value to a specified position

### SortedList<T>

Automatically ordered collection maintaining sort order.

A `SortedList<T>` works like a `List<T>` but it always keeps all values in order. It has everything a `List<T>` has except `Insert` and `Set` operations (which would break the ordering).

**Access and Query:**
- Use `Count()` to know the size of the collection
- Use `Get(index)` or `[index]` to get the value from a specified position
- Use `Contains(value)` or `IndexOf(value)` to find a value

**Modification:**
- Use `Add(value)` to insert a value while keeping all values in order
- Use `Remove(value)` to remove one equivalent value; binary search does not guarantee the first duplicate (`<Vlpp repo>/Source/Collections/List.h`)
- Use `RemoveAt(index)` to remove the value of the specified position
- Use `RemoveRange(index, count)` to remove consecutive values
- Use `Clear()` to remove all values

## Associative Collections

### Dictionary<Key, Value>

One-to-one key-value mapping with ordered keys.

A `Dictionary<K, V>` is an one-to-one map that keeps all values in the order of keys. It implements `IEnumerable<Pair<const K&, const V&>>` (`<Vlpp repo>/Source/Collections/Dictionary.h`).

**Access and Query:**
- Use `Count()` to know the size of the collection
- Use `Keys()` to get an immutable collection of keys
- Use `Values()` to get an immutable collection of values in the order of keys
- Use `Get(key)` or `[key]` to access a value by its key

**Modification:**
- Use `Add(key, value)` or `Add(pair)` to assign a value with a key, it crashes if the key exists
- Use `Set(key, value)` or `Set(pair)` to assign a value with a key, it overrides the old value if the key exists
- Use `Remove(key)` to remove the value with a key
- Use `Clear()` to remove all values

### Group<Key, Value>

One-to-many key-value mapping with ordered keys.

A `Group<K, V>` is an one-to-many map that keeps all values in the order of keys. It implements `IEnumerable<Pair<const K&, const V&>>` (`<Vlpp repo>/Source/Collections/Dictionary.h`).

**Access and Query:**
- Use `Count()` to know the size of keys
- Use `Keys()` to get an immutable collection of keys
- Use `Get(key)` or `[key]` to access all values by its key. `g.GetByIndex(index)` equivalents to `g.Get(g.Keys()[index])`
- Use `Contains(key)` to determine if there is any value assigned with the key
- Use `Contains(key, value)` to determine if the value is assigned with the key

**Modification:**
- Use `Add(key, value)` or `Add(pair)` to assign one more value with a key
- Use `Remove(key, value)` to remove the value with a key
- Use `Remove(key)` to remove all values with a key
- Use `Clear()` to remove all values

## Enumeration and Iteration

### IEnumerable<T> Interface

`IEnumerable<T>::CreateEnumerator()` returns a caller-owned `IEnumerator<T>*`. Call `Next()` before reading the first element. Each successful call exposes `Current()` and a zero-based `Index()`. Keep a reference from `Current()` only until the reader advances or is destroyed. Start another traversal by creating a new reader. See `<Vlpp repo>/Source/Collections/Interfaces.h`.

`LazyList<T>` and `CoroutineEnumerable<T>` also implement `IEnumerable<T>`. See [coroutine return types](./KB_Vlpp_LinqOperations.md#coroutine-return-types) for when readers share a producer and when they start a fresh computation.

**Range-based for loops:**
```cpp
List<vint> numbers;
// ... populate numbers ...

for (auto number : numbers)
{
    // Process each number
}
```

**Indexed enumeration:**
Use the `indexed` function from `<Vlpp repo>/Source/Collections/OperationForEach.h` to create a range wrapper yielding `Tuple<const T&, vint>` values, with the element before its index:

```cpp
for (auto [value, index] : indexed(collection))
{
    // Process value with its index
}
```

This pattern works with structured binding and provides both the index and value for each element.

## Integration with LINQ

All collection types can be used with LINQ operations through the `From(collection)` function, which creates a `LazyList<T>` for functional programming operations:

```cpp
List<vint> result;
CopyFrom(result, From(numbers)
    .Where([](vint x) { return x > 0; })
    .Select([](vint x) { return x * 2; }));
```

## Common Patterns

### Dictionary vs Group
- Use `Dictionary<K, V>` when each key maps to exactly one value
- Use `Group<K, V>` when keys can have multiple associated values

### Array vs List vs SortedList
- Use `Array<T>` for fixed-size collections with known size
- Use `List<T>` for dynamic collections with frequent insertions/removals
- Use `SortedList<T>` when you need automatic ordering without manual sorting

### Value Types vs Reference Types
Collections work with both value types and reference types:
- Value types are stored directly in the collection
- Reference types should use `Ptr<T>` for proper memory management

## Extra Content

### Memory Management
Collections handle memory management automatically. When storing reference types, use `Ptr<T>` for proper reference counting and automatic cleanup.

### Thread Safety
Collections are not thread-safe by default. For concurrent access, use appropriate synchronization primitives from VlppOS.

### Collection Copying
Use `CopyFrom(destination, source)` from `<Vlpp repo>/Source/Collections/OperationCopyFrom.h` to copy elements into an independent collection. Collection copy constructors and copy assignments are not generally available. Copied `Ptr<T>` elements still share their referenced objects.

### Comparison Operations
`SortedList` orders its elements, while `Dictionary` and `Group` order their keys. These containers use the types' comparison operators and do not accept custom comparator arguments (`<Vlpp repo>/Source/Collections/List.h` and `<Vlpp repo>/Source/Collections/Dictionary.h`).