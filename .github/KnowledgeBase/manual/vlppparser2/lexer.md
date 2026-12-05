# Lexer Definition

A lexer definition gives each token a name and a pattern. Use the name of a retained token in a syntax rule.

Start a comment line with `//` in the first column.

A token can be defined by:
```Lexer
TokenName           :REGEX
```
 You can align declarations with spaces before the colon. Everything after the colon belongs to the expression, including spaces.

A discarded token can be defined by:
```Lexer
discard TokenName   :REGEX
```
 Such token will be recognized and removed from the input. You can use it for comments or whitespaces.

A token fragment can be defined by:
```Lexer
$FragmentName       :REGEX
```
 This is not a token, but it can be used in other regular expressions using **{$FragmentName}**, to paste the fragment at that position and avoid repeating the same pattern everywhere. Here is an example of defining integer, hex and binary literal in C++:
```Lexer
$CPP_NUMBER_POSTFIX  :[uU]|[lL]|[uU][lL]|[lL][uU]|[lL][lL]|[uU][lL][lL]|[lL][uU][lL]|[lL][lL][uU]|i8|ui8|i16|ui16|i32|ui32|i64|ui64
INT                  :(/d+('/d+)*)({$CPP_NUMBER_POSTFIX})?
HEX                  :0[xX][0-9a-fA-F]+({$CPP_NUMBER_POSTFIX})?
BIN                  :0[bB][01]+({$CPP_NUMBER_POSTFIX})?
```
 Token fragments are just simply copy-pasted, that's why **"()"** is needed here.

## Extended Tokens

Use an extended token for a tagged string or a block comment whose body can span lines. Write one `begin NAME:REGEX` and one `end NAME:REPLACER` on separate lines. The two lines share a unique token name and may appear in either order, even with other declarations between them. Put `discard` on both lines to skip the whole token.

These rules keep raw strings and skip block comments.
```Lexer
begin STRING:R"(?[^(]*)/(
end STRING:/)(<$0>)"
discard begin COMMENT:///*
discard end COMMENT:/*//
```

The `STRING` opener captures the tag between `R"` and `(`. The ending copies it with `(<$0>)`, so `R"tag(` closes at the first literal `)tag"`. An empty tag gives the closing delimiter `)"`. The `COMMENT` pair skips from `/*` through the first `*/`. If the closing delimiter is missing, the lexer reports an unrecognized token at the opener.

Use `STRING:value` in a syntax rule to store the whole token, including both delimiters, in a token field. See the [calculator grammar](.././vlppparser2/syntax.md) and the [VlppRegex delimiter rules](.././vlppregex/extended-tokens.md).

