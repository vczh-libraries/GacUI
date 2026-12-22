# LINQ Operations

`vl::collections::LazyList<T>` implements `IEnumerable<T>` and adds chainable queries. Use `From(collection)` to query an existing sequence, `Range(start, count)` for consecutive values, or a C++20 coroutine to produce values on demand. The examples use `vl` and `vl::collections`.

```cpp
void QueryNumbers()
{
    vint numbers[] = { 1, 2, 3, 4, 5 };
    auto squares = From(numbers)
        .Where([](vint x) { return x % 2 == 0; })
        .Select([](vint x) { return x * x; });

    List<vint> result;
    CopyFrom(result, squares); // 4, 16
}
```

You can also iterate any `IEnumerable<T>` with a range-based `for`. Use `for (auto [value, index] : indexed(squares))` to get the element followed by its zero-based index. The wrapper yields `Tuple<const T&, vint>` (see `<Vlpp repo>/Source/Collections/OperationForEach.h`).

## Coroutine return types

Choose a return type according to what a second traversal should do. All three types are defined in `<Vlpp repo>/Source/Collections/OperationEnumerable.h`.

| Return type of a function containing `co_yield` | How to consume it | What a second traversal does |
| --- | --- | --- |
| `LazyList<T>` | Call query operators directly or iterate it. | Replays the values already produced and resumes the same producer as needed. |
| `CoroutineEnumerable<T>` | Iterate it or call `From(source)` for query operators. | Shares the same replay behavior as a directly yielded `LazyList<T>`. |
| `CoroutineEnumerator<T>` | Advance this move-only reader with `Next()`. Pass a factory returning a new reader to `CoroutineEnumerable<T>` for repeated use. | Each call to the factory starts a separate traversal. |

These are synchronous generators. The coroutine body starts on the first `Next()`, suspends at each `co_yield` and finishes at `co_return;` or the end of the function. They do not support `co_await`.

### Share one producer

```cpp
LazyList<vint> Squares(vint count)
{
    for (vint i = 1; i <= count; i++)
    {
        co_yield i * i;
    }
}

CoroutineEnumerable<vint> Neighbors(vint n)
{
    co_yield n - 1;
    co_yield n + 1;
}

void Example()
{
    auto xs = Squares(4);
    auto first = xs.First();          // Produces 1.
    auto third = xs.Take(3).Last();   // Reuses 1, then produces 4 and 9.

    auto ys = From(Neighbors(5));
    List<vint> result;
    CopyFrom(result, ys.Repeat(2));   // 4, 6, 4, 6 from one producer.
}
```

Each call to `Squares` or `Neighbors` creates one suspended producer. Copies of its result and readers over that result share the longest prefix requested so far. Each reader starts at the beginning and advances independently, so `xs.Pairwise(xs)` pairs each value with itself. If the producer throws, each reader can still read the prefix and encounters the same exception at the same position.

The prefix stays in memory while a query or reader retains it. For a long stream that should start over on each pass, use a reader factory.

### Run a fresh coroutine per reader

```cpp
CoroutineEnumerable<vint> MakeNeighbors(vint n)
{
    return CoroutineEnumerable<vint>([n]() -> CoroutineEnumerator<vint>
    {
        co_yield n - 1;
        co_yield n + 1;
    });
}
```

Here `MakeNeighbors` returns an enumerable with a factory. The `co_yield` statements belong to the lambda. Each `CreateEnumerator()` calls the factory, and each reader owns its suspended frame and keeps the factory closure alive. Enumerating `From(MakeNeighbors(5)).Repeat(2)` produces the same `4, 6, 4, 6` as above, running the lambda body twice. Readers share no replay buffer.

For manual iteration, take ownership with `auto reader = Ptr(source.CreateEnumerator());`. A coroutine reader starts with `Index() == -1`. The first successful `Next()` sets the index to zero. Read `Current()` only after `Next()` returns `true`. Its `const T&` remains valid until that reader advances or is destroyed.

A `CoroutineEnumerator<T>` can yield a reference, so keep the referenced value alive across the suspension. Moving the reader transfers its frame. Finishing, failing or destroying the reader releases the frame. After completion `Next()` keeps returning `false`. After an unhandled coroutine exception it keeps rethrowing that exception.

## Query evaluation and lifetime

The operators and entry points are implemented in `<Vlpp repo>/Source/Collections/Operation.h`. Copying a query shares its definition. Ordinary filters and projections run again for each traversal, even over a source that replays its own values.

| Operations | When they read input |
| --- | --- |
| `Where`, `Select`, `SelectMany`, `Cast`, `FindType`, `Take`, `Skip`, `Concat`, `Pairwise`, `Distinct`, `Union` | As the reader requests results. `Take(0)` consumes nothing. |
| `Repeat(count)` | Traverses the source once per pass. Use `query.Evaluate(true).Repeat(count)` to compute a finite query once and repeat its saved values. |
| `Intersect`, `Except` | Save the right input when called and filter the left input during traversal. |
| `GroupBy` | Reads the full source on the first request for a group, then yields groups in order of first appearance. |
| `OrderBy`, `OrderByKey`, `OrderBySelf`, `Reverse` | Materialize the input when called. |
| `First`, `Last`, `Count`, `IsEmpty`, `Any`, `All`, `Min`, `Max`, `Aggregate` | Return a scalar immediately. `First`, `Any` and `All` can stop early. |

- `From(list)` borrows an ordinary collection. `From(array)`, `From(begin, end)` for pointers and `FromIterator<T>::Wrap(begin, end)` for iterators depend on the underlying storage. Keep it valid through the last traversal.
- `From` retains a `LazyList<T>` or `CoroutineEnumerable<T>` definition even through a `const IEnumerable<T>&`. Construct `LazyList<T>` from a `Ptr<C>` to keep a compatible container alive for the query and its readers.
- Pass coroutine inputs by value when the frame should own them. Reference parameters, captures by reference and pointers still depend on their targets. If a coroutine lambda uses captures, keep its closure alive too. Passing it as the reader factory above does this automatically.
- `Evaluate()` can reuse an already evaluated source, including a borrowed collection. The optional second argument to `CoroutineEnumerable<T>(factory, evaluated)` defaults to `false`. Setting it to `true` marks the source as already evaluated and still calls the factory per reader.
- Use `Evaluate(true)` while the source is alive to force a snapshot. It copies the elements. References inside them, such as the members of `Pair<const K&, const V&>` from a dictionary, still refer to the original objects.
