# Incremental Lexing and Coloring

Use `lexer.Colorize(proc)` to highlight successive buffers, such as lines in an editor. Use `lexer.Walk<TInput>()` when you need to query a boundary or consume input one code unit at a time. Both use the same ordered definitions as `Parse`. The examples below use the raw string, block comment and number rules from [lexer tokens and delimiters](./KB_VlppRegex_LexerTokens.md).

## Color successive buffers

Set `RegexProc_<TInput>::colorizeProc` to receive `(argument, start, length, token)`. Each span is relative to the buffer in the current `Colorize` call. Keep the colorizer between calls so that an opener, the token body, or part of the closing delimiter can carry over to the next buffer.

```cpp
using namespace vl;
using namespace vl::regex;

RegexProc proc;
proc.colorizeProc = [](void*, vint start, vint length, vint token)
{
    // Paint [start, start + length) in the current buffer using token's color.
};
auto colorizer = lexer.Colorize(proc);
colorizer.Colorize(L"/*text*", 7);
auto afterStar = colorizer.GetInternalState();
colorizer.Colorize(L"/7", 2);
```

The first call colors all seven units as a comment. In the second call, the slash at offset `0` completes `*/` and the digit at offset `1` starts a number. Use `SetInternalState(afterStar)` to resume from the saved prefix, for example after editing the second buffer. Use `Pass(unit)` to consume a line ending or other input that should advance recognition silently. It suppresses the color callback for that unit and can still complete a token.

An unfinished delimited token receives provisional colors. An empty buffer preserves the pending token. If `extendProc` is installed, it receives the whole extended token once the closer arrives, even if the opener was in an earlier buffer. A callback that changes the ID affects the spans reported from then on. Repaint earlier buffers if they need the new color.

## Check whether the first token has ended

`walker.IsClosedToken(text)` checks whether the opener boundary is settled. Pass `true` for `processExtendedToken` to include the formatted closing delimiter. A prefix that can grow remains open, and an unrecognized first scalar counts as closed. The probe preserves any walk already in progress.

| Input | `IsClosedToken(text)` | `IsClosedToken(text, true)` |
| --- | --- | --- |
| `/*` | `true` | `false` |
| `/*x*/7` | `true` | `true` |
| `7` | `false` | `false` |
| `7!` | `true` | `true` |

For a bounded buffer, call `walker.IsClosedToken(buffer, length, true)` with the length in input code units. For a zero-terminated wide pointer, use `walker.IsClosedToken(WString::Unmanaged(pointer), true)`.

## Walk an opener and its delimiter

1. Create a walker with `lexer.Walk()` for `wchar_t` input or `lexer.Walk<char8_t>()` for UTF-8. Start at `walker.GetStartState()`. Call `state = walker.WalkDFA(unit, state)` for each opener unit. Migrate existing `walker.Walk(...)` calls to `walker.WalkDFA(...)`.
2. To find the longest opener, use `walker.WalkDFA(unit, state, token, finalState, previousTokenStop)`. While `previousTokenStop` is false, save the state and end offset each time `finalState` is true. When `previousTokenStop` becomes true, use the last acceptance from **before** that call. The returned state may already describe the next token. `GetFinalToken(state)` gives the winning ID at an accepting state and `-1` otherwise. Check the start state too if an opener can be empty. `GetRelatedToken(state)` can identify a unique token while its opener is still incomplete.
3. `HasExtendedTokens()` reports whether any rule has a trailing replacer. When `walker.IsExtendedFinalState(acceptedState)` is true, construct `typename RegexLexerWalker_<TInput>::ExtendedState search(walker, acceptedState, opener, openerLength)` from the exact accepted slice. Different tags can share a token ID and still require different delimiters.
4. If `search.delimiter.Length() == 0`, the token ends at the opener. Otherwise, starting immediately after that opener, call `walker.WalkExtended(unit, acceptedState, search)` until it returns `true`. That unit completes the first delimiter. Resume tokenization at the following unit.

Feed `WalkDFA` and `WalkExtended` one encoded input unit per call. A partial UTF-8 or UTF-16 scalar leaves recognition pending until its last unit arrives. To branch a walk mid-scalar, copy the walker along with the current state and any active `ExtendedState`.

The public walker and colorizer contracts are in `<VlppRegex repo>/Source/Regex/RegexLexerWalker.h` and `<VlppRegex repo>/Source/Regex/RegexLexerColorizer.h`.
