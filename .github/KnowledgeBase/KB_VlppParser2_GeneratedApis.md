# Generated APIs

## Parsing a rule

Mark a [syntax rule](./manual/vlppparser2/syntax.md) with `@parser` to generate `ParseRuleName` on the parser class named by `<Syntax name="...">` in `<owning repo>/<syntax folder>/Parser.xml`. Its overloads accept a `const vl::WString&` or a `vl::collections::List<vl::regex::RegexToken>&` and an optional `codeIndex`. The result is a `vl::Ptr<T>` for the rule's AST type.

The parser reports errors through `OnError`. For an unexpected input token or incomplete input, setting `args.throwError = false` in the handler lets the parse return null. During tokenization, unrecognized tokens are skipped by default after notification. See `<VlppParser2 repo>/Source/SyntaxBase.h`.

## Raw and processed tokens

Use [`@escaping var field : token;`](./manual/vlppparser2/ast.md#escaping-token-fields) when the source spelling and the text used by your application can differ. The grammar still assigns `TOKEN:field`. The generated assembler stores the matched token in `fieldRaw` and leaves `field` at its default. Your code supplies the decoding step.

Only `token` fields accept `@escaping`. The grammar cannot assign `TOKEN:fieldRaw`. Declaring `fieldRaw` again in the same class, a base class or a subclass reports `DuplicatedClassProp`.

In the [calculator example](./manual/vlppparser2/syntax.md#calculator-example), change the declaration in `StringExpr` to `@escaping var value : token;` and keep `STRING:value as StringExpr`. For `R"tag(a)other"/*kept*/)tag"`, the parser fills `valueRaw` with the whole literal. A [decoding visitor](#decoding-in-a-visitor) can then put `a)other"/*kept*/` in `value.value`.

The built-in XML grammar illustrates both kinds of token in one node. See `<VlppParser2 repo>/Source/Xml/Syntax/Ast.txt` and `<VlppParser2 repo>/Source/Xml/Syntax/Syntax.txt`.

```AST
class Attribute
{
    var name : token;
    @escaping var value : token;
}
```

```SYNTAX
XAttribute
  ::= NAME:name "=" ATTVALUE:value as Attribute
  ;
```

For `<p a='&amp;'/>`, the generated parser and the XML wrapper expose the following `vl::glr::xml::XmlAttribute` values.

| Entry point | `name.value` | `valueRaw.value` | `value.value` |
| --- | --- | --- | --- |
| `parser.ParseXElement(input)` | `a` | `'&amp;'` | Empty, unassigned |
| `XmlParseElement(input, parser)` | `a` | `'&amp;'` | `&` |

Both members for `value` share one grammar field ID, `XmlFields::Attribute_value`. `XmlFieldName` reports `Attribute::value` and `XmlCppFieldName` reports `vl::glr::xml::XmlAttribute::valueRaw`. The generated class declares `valueRaw` and `value` as `vl::glr::ParsingToken` members. See `<VlppParser2 repo>/Source/Xml/Generated/Xml_Assembler.cpp` and `<VlppParser2 repo>/Source/Xml/Generated/XmlAst.h`.

### Decoding in a visitor

For a custom parser, override the node's `Traverse` method and run the visitor with `InspectInto(root.Obj())` after parsing. Copy the whole token first, then change only the processed token's `value`. This example uses the XML attribute logic from `<VlppParser2 repo>/Source/Xml/GlrXml.cpp`.

```cpp
class DecodeAttributes : public vl::glr::xml::traverse_visitor::AstVisitor
{
    void Traverse(vl::glr::xml::XmlAttribute* node) override
    {
        node->value = node->valueRaw;
        const auto& raw = node->valueRaw.value;
        node->value.value = vl::glr::xml::XmlUnescapeValue(raw.Sub(1, raw.Length() - 2));
    }
};

void ReadAttribute()
{
    vl::glr::xml::Parser parser;
    auto root = parser.ParseXElement(L"<p a='&amp;'/>");
    DecodeAttributes().InspectInto(root.Obj());
}
```

The copy preserves `codeRange`, the token-list `index` and the token kind `token` even when the decoded text is empty. `ParsingToken::operator bool()` tests the length of `value`, so a decoded `""` can test false and still have a valid source range. See `<VlppParser2 repo>/Source/AstBase.h`.

### Built-in JSON and XML parsers

The generated `ParseJRoot`, `ParseXDocument` and `ParseXElement` methods fill only the raw member of each `@escaping` field. Use the wrappers to get both forms in one call.

- `vl::glr::json::JsonParse(input, parser)` decodes `JsonString::content` and `JsonObjectField::name`, keeping the quoted spellings in `contentRaw` and `nameRaw`. `JsonNumber::content` is an ordinary token. See `<VlppParser2 repo>/Source/Json/GlrJson.cpp`.
- `vl::glr::xml::XmlParseDocument(input, parser)` and `XmlParseElement(input, parser)` decode attribute values and merge adjacent text fragments before decoding entities in the combined text. For CDATA and comments they remove the delimiters and keep entity text literal. See `<VlppParser2 repo>/Source/Xml/GlrXml.cpp`.

`JsonToString` and `XmlToString` print the current processed text and apply the escaping rules of the output language. For the example above, setting `attribute->value.value = L"";` makes `XmlToString` produce `<p a=""/>`. The original `valueRaw.value` still holds `'&amp;'`. Use [AST JSON](#ast-json-and-typescript) to preserve both strings.

## Building, visiting and copying nodes

A base class exposes `IVisitor` and `Accept` for dispatch to the concrete node's `Visit` overload. The following utilities are generated by default in the AST group's C++ namespace. The examples use the XML group name `Ast` and namespace `vl::glr::xml`. See [generated files and optional utilities](./KB_VlppParser2_Design_GlrParserGen.md#ast-group-artifacts).

| API | How to use it |
| --- | --- |
| `builder::MakeAttribute` | Chain setters and assign the result to a `vl::Ptr<XmlAttribute>`. The `value(...)` setter fills `value.value` and leaves `valueRaw` empty. Reflection also exposes only the declared field. |
| `empty_visitor::NodeVisitor` | Override the `Visit` methods for the node types of interest. Other visits do nothing. |
| `traverse_visitor::AstVisitor::InspectInto` | Runs `Traverse` from base to derived, visits fields, then runs `Finishing` in reverse order. `Traverse(ParsingToken&)` sees the declared token once. Access the raw member in the node overload. |
| `copy_visitor::AstVisitor::CopyNode` | Returns a deep copy of the subtree, preserving both tokens and their source metadata. |

## AST JSON and TypeScript

Use `json_visitor::AstVisitor` with a `vl::stream::StreamWriter&` and call `Print(node)`. To produce the compact format, keep `printAstType = true` and set `printAstCodeRange = false` and `printTokenCodeRange = false`. The generated TypeScript interface includes both token properties as strings. The XML attribute above becomes the following AST JSON.

```json
{"$ast":"Attribute","name":"a","value":"&","valueRaw":"'&amp;'"}
```

`json_reader::AstVisitor::ReadJson(vl::glr::json::JsonObject*)` uses the required `$ast` string to choose a concrete class and returns a `vl::Ptr<vl::glr::ParsingAstBase>`. It reads each string independently. Older input without `valueRaw` leaves that token empty. A supplied `valueRaw` must be a string. The compact format carries no source positions. Missing ordinary fields keep their defaults. Unknown fields, malformed values and incompatible child types throw `vl::Exception`.
