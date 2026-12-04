# VlppRegex Knowledge Base

Project introduction remains in [Index.md](./Index.md#vlppregex).

The formatting and delimited-token examples use `<VlppRegex repo>/Source/Regex/Regex.h`. For a single-file build, use a generated header and source pair that includes `FormatRegexMatch` and `RegexTokenDefinition`.

### Choosing APIs

#### Pattern Matching Operations

Text pattern matching and searching operations with support for different UTF encodings between pattern definitions and input text.

- Use `Regex_<T>` for pattern definition with `ObjectString<T>` encoding
- Use `MatchHead<U>` for matching a prefix, with longest-match behavior in pure mode and pattern-controlled priority in rich mode
- Use `Match<U>` for finding earliest substring matching the pattern
- Use `TestHead<U>` for boolean prefix matching without detailed results
- Use `Test<U>` for boolean substring matching without detailed results
- Use `Search<U>` for appending all non-overlapping successful matches to `RegexMatch_<U>::List`
- Use `Split<U>` for appending delimiter-separated unmatched fragments to `RegexMatch_<U>::List`
- Use `Cut<U>` for appending both successful and failed fragments in order

[API Explanation](./KB_VlppRegex_PatternMatching.md)

#### Formatting Regex Matches

Turn a match into text by selecting individual captures or joining repeated captures.

- Use `regex_replacer::ParseReplacerExpression` to prepare a reusable format.
- Use `regex_replacer::FormatRegexMatch` to format a match into a string or a caller-supplied buffer.

[API Explanation](./KB_VlppRegex_MatchFormatting.md)

#### Lexer Tokens and Delimiters

Recognize ordinary tokens, comments with fixed delimiters, and quoted text whose closing delimiter depends on its opener.

- Use `RegexTokenDefinition_<T>` for an opener pattern and an optional trailing replacer.
- Use `RegexLexer_<T>::Parse` and `RegexTokens_<U>::ReadToEnd` to enumerate or collect tokens in the input encoding.
- Use `RegexLexer_<T>::Serialize` and the stream constructor to save and reload lexer definitions.

[API Explanation](./KB_VlppRegex_LexerTokens.md)

#### Incremental Lexing and Coloring

Check whether the first token has ended, step through its opener and delimiter, or color text one buffer at a time.

- Use `RegexLexerWalker_<T>::IsClosedToken` to query a token boundary.
- Use `RegexLexerWalker_<T>::WalkDFA` and `WalkExtended` to recognize a token one input code unit at a time.
- Use `RegexLexerColorizer_<T>` to color successive buffers and resume from a saved position.

[API Explanation](./KB_VlppRegex_IncrementalLexing.md)

#### Type Aliases

Convenient type aliases for common character encodings to simplify regex usage.

- Use `RegexString` instead of `RegexString_<wchar_t>`
- Use `RegexMatch` instead of `RegexMatch_<wchar_t>`
- Use `Regex` instead of `Regex_<wchar_t>`
- Use `RegexToken` instead of `RegexToken_<wchar_t>`
- Use `RegexProc` instead of `RegexProc_<wchar_t>`
- Use `RegexTokens` instead of `RegexTokens_<wchar_t>`
- Use `RegexTokenDefinition` for lexer rules written with `WString`
- Use `RegexLexerWalker` instead of `RegexLexerWalker_<wchar_t>`
- Use `RegexLexerColorizer` instead of `RegexLexerColorizer_<wchar_t>`
- Use `RegexLexer` instead of `RegexLexer_<wchar_t>`

[API Explanation](./KB_VlppRegex_TypeAliases.md)

### Design Explanation
