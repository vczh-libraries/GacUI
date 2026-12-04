# Lexer Tokens and Delimiters

Construct `vl::regex::RegexLexer` from an ordered list of `RegexTokenDefinition` values. Each entry has a `tokenRegex` and a `trailingReplacer`. An empty replacer makes the pattern an ordinary token rule. A nonempty replacer formats the opener's captures into a literal closing delimiter. This handles tagged strings and multiline comments with the same API.

```cpp
using namespace vl;
using namespace vl::collections;
using namespace vl::regex;

List<RegexTokenDefinition> definitions;
definitions.Add({ L"L?R\"(?[a-z]*)/(", L"/)(<$0>)\"" });  // 0  raw string
definitions.Add({ L"///*", L"/*//" });                    // 1  block comment
definitions.Add({ L"/d+", L"" });                         // 2  number
RegexLexer lexer(definitions);

WString input = L"R\"tag(body)tag\"/*ok*/7";
List<RegexToken> tokens;
lexer.Parse(input).ReadToEnd(tokens);
```

The three token texts are `R"tag(body)tag"`, `/*ok*/` and `7`, with IDs `0`, `1` and `2`. The first rule accepts `R` or `LR` and a tag of zero or more lowercase letters. It captures `tag` in the opener, so `/)(<$0>)"` produces `)tag"`. The comment rule always produces `*/`. [Replacer syntax](./KB_VlppRegex_MatchFormatting.md)

## Choosing and completing a token

The longest matching opener wins. Equal lengths go to the earliest definition. For an extended token, the lexer takes the first literal occurrence of the formatted delimiter **after** the winning opener. The token includes the opener, intervening text, and delimiter. A nonempty replacer that formats to empty text closes the token at the end of its opener.

Ordinary rules accept pure regex features. An extended opener may also use anonymous or named captures. Lookahead, backreferences and lazy repetition in an opener raise `vl::regex_internal::RegexException` at lexer construction. An invalid trailing replacer raises `vl::regex::regex_replacer::RegexReplacerException<TDefinition>`. A list of pattern strings is still a valid constructor argument for an all-ordinary lexer.

If the closing delimiter is missing, or the complete token would have zero length, whole-input `Parse` marks the first Unicode scalar at the token start unrecognized and resumes at the next scalar. Consecutive unrecognized scalars can form one token with ID `-1`. A partial opener that uniquely identifies a token can carry that ID with `completeToken == false`. For example, with a single rule `ABC`, input `AB` yields an incomplete token for `AB`.

## Reading tokens

`Parse` returns a lazy token sequence. Iterate it directly, or call `ReadToEnd(tokens)` to append to a list. With `ReadToEnd(tokens, discard)`, a `true` result from the predicate discards that token ID. During enumeration, an optional `RegexProc_<TInput>::extendProc` receives an extended token once its delimiter has been consumed. The callback sees the entire token and can change its ID or extend its length.

`RegexToken_<TInput>::start` and `length` count input code units. Rows and columns are zero-based, and the end coordinates identify the last unit of the token. Keep the input string alive while using a token's `reading` pointer, and keep the lexer alive while enumerating or using its walker or colorizer.

`RegexLexer_<TDefinition>` accepts `wchar_t`, `char8_t`, `char16_t` or `char32_t` definitions. `Parse`, `Walk` and `Colorize` accept each of the same four input types independently. For example, `lexer.Parse(U8String(u8"/*ok*/7"))` returns `RegexTokens_<char8_t>` from the wide definitions above. Code that formerly took `RegexLexerBase_` can take `const RegexLexer&` for wide definitions, or `const RegexLexer_<TDefinition>&` for a generic helper.

## Saving lexer definitions

Call `lexer.Serialize(stream)` to save the definitions, then construct a lexer from the stream positioned at the start of that data. The round trip preserves IDs, capturing openers, and trailing replacers. Regenerate lexer streams saved with the older format, including streams containing only ordinary rules.

Lexer construction is declared in `<VlppRegex repo>/Source/Regex/RegexLexer.h`. Token fields, callbacks and `ReadToEnd` are declared in `<VlppRegex repo>/Source/Regex/RegexTokens.h`. For buffer-by-buffer input, see [incremental lexing and coloring](./KB_VlppRegex_IncrementalLexing.md).
