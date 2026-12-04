# Formatting Regex Matches

Use `vl::regex::regex_replacer::ParseReplacerExpression` to prepare a format once. For each successful match, pass the regex that produced it, the match, and the parsed expression to `FormatRegexMatch`. The result is a string in the input text's encoding.

```cpp
using namespace vl;
using namespace vl::regex;
using namespace vl::regex::regex_replacer;

Regex words(L"(?/w+)(/+(?/w+))*");
auto list = ParseReplacerExpression<wchar_t>(L"/[{(<$*>)$,}/]");
if (auto match = words.MatchHead(L"a+b+c"))
{
    WString formatted = FormatRegexMatch(words, *match.Obj(), list);
    // formatted contains "[a,b,c]".
}
```

Here `(?/w+)` captures each word. The replacer writes an opening bracket, joins the anonymous captures with commas, and writes a closing bracket.

## Capture references and lists

In the table, substitute a nonnegative decimal index for `i` and a capture name for `name`.

| Replacer syntax | Text it produces |
| --- | --- |
| `(<$i>)` | Anonymous capture at zero-based index `i`. For example, `(<$0>)` copies the first anonymous capture. |
| `(<$name>)`, `(<$name;i>)` | The first capture in `name`, or the capture at index `i` in that group. |
| `(<$*>)`, `(<$name;*>)` | The current anonymous or named capture inside an expansion body. These references are called list anchors. |
| `{body}`, `{body$separator}` | Repeat the body and optionally insert the separator between successive results. |

A fixed reference produces empty text if the group is missing, did not participate, or has no capture at that index. Each expansion body needs an anchor of its own. It runs once per capture in the shortest list it uses. With anonymous captures `a,b,c` and named captures `d,e` in `name`, `{(<$*>)-(<$name;*>)$,}` produces `a-d,b-e`. A missing anchor group gives zero iterations.

Repeating the same anchor in one body reads the same capture each time. An expansion nested in a body or separator starts again at capture zero, even when it shares an anchor name with the outer expansion. Anchors belong directly in expansion bodies. A separator can use a fixed reference or contain an expansion of its own.

Use `/` or `\` for literal escapes. For example, `/n` emits a newline and `/$` emits a dollar sign. Escape `(`, `)`, `<`, `>`, `{`, `}`, `?` and `$` to emit them as text. Regex character-class and wildcard escapes such as `/d` and `/.` raise a syntax error in a replacer.

## Encodings, buffers and errors

The replacer, match, and output share a code-unit type. The regex pattern can use a different one. For example, a `Regex` with a wide pattern can match a `U8String` and format that match with a `char8_t` replacer. Both roles support `wchar_t`, `char8_t`, `char16_t` and `char32_t`.

For caller-owned storage, `FormatRegexMatch<T>(regex, match, expression, nullptr)` returns the required count of `T` units, including the terminating zero. Allocate that many units and call `FormatRegexMatch(regex, match, expression, buffer)` to fill them. Even empty output requires one unit.

`ParseReplacerExpression` checks the expression before returning it. Call `CheckReplacerExpression` if you build or edit an expression yourself. Both functions report errors through `RegexReplacerException<T>`. For syntax errors, `GetCode()` returns the replacer and `GetPosition()` the zero-based code-unit offset of the error. A misplaced anchor or a body with no anchor of its own is a semantic error with empty code and position `-1`.

The grammar and parser are declared in `<VlppRegex repo>/Source/Regex/Replacer/RegexReplacerExpression.h`. The formatter overloads are in `<VlppRegex repo>/Source/Regex/Replacer/RegexReplacer.h`.
