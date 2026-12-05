# Extended Lexer Tokens

Use an extended token to read a block comment or a tagged raw string as one token, even across line breaks. Give `RegexLexer` an ordered list of `RegexTokenDefinition` values. The first field is the opening regular expression. The second is a replacer expression that produces the literal closing delimiter. Leave the second field empty for an ordinary token such as a number.

This lexer keeps raw strings and numbers and filters out block comments.
```C++
using namespace vl;
using namespace vl::collections;
using namespace vl::regex;

List<RegexTokenDefinition> rules;
rules.Add({ L"R\"(?[^(]*)/(", L"/)(<$0>)\"" });
rules.Add({ L"///*", L"/*//" });
rules.Add({ L"/d+", L"" });
RegexLexer lexer(rules);

WString input = L"R\"tag(a)other\"b)tag\"/*skip*/7";
List<RegexToken> tokens;
lexer.Parse(input).ReadToEnd(tokens, [](vint id) { return id == 1; });
```

The first rule captures the tag between `R"` and `(`. In the replacer, `/)` emits a literal closing parenthesis and `(<$0>)` copies the first anonymous capture. For the tag `tag`, the lexer searches for `)tag"`, so `)other"` stays inside the string. The comment rule always closes at `*/`. The predicate skips its token ID, leaving `R"tag(a)other"b)tag"` and `7` in the list.

The longest matching opener wins. Equal lengths go to the earliest rule in the list. The token includes the opener, the body and the first occurrence of the closing delimiter after the opener. If the delimiter is missing, `Parse` reports an unrecognized token at the opener.

When writing a VlppParser2 lexer file, express the same rules with paired `begin` and `end` declarations. See [Lexer Definition](.././vlppparser2/lexer.md).

