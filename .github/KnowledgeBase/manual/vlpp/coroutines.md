# Generating Sequences with Coroutines

In C++20, return `LazyList<T>` or `CoroutineEnumerable<T>` from a function and use `co_yield` for each value. You can read either sequence with a `for` loop.

Here `CountTo` counts from 1 to `n` and `Squares` squares each number. Use `Take(3)` to print just the first three squares.
```C++
#include <Vlpp.h>
#include <iostream>

using namespace vl;
using namespace vl::collections;

CoroutineEnumerable<vint> CountTo(vint n)
{
    for (vint i = 1; i <= n; i++)
    {
        co_yield i;
    }
}

LazyList<vint> Squares(vint n)
{
    for (auto i : CountTo(n))
    {
        co_yield i * i;
    }
}

int main()
{
    for (auto square : Squares(5).Take(3))
    {
        std::cout << square << '\n';
    }
}
```

This prints `1`, `4` and `9` on separate lines. To take the first three numbers from `CountTo` directly, use `From(CountTo(5)).Take(3)`.

