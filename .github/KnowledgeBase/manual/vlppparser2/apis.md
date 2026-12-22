# Generated APIs

## Parsing a rule

Mark a [syntax rule](.././vlppparser2/syntax.md) with `@parser` to generate a parsing function. For example, `@parser JRoot` gives you `parser.ParseJRoot(input)`. Pass a string or a list of tokens to get the root of the syntax tree. Use the parser's `OnError` event to handle errors.

## Raw and processed tokens

Use `JsonParse`, `XmlParseDocument` or `XmlParseElement` to get both the original text and the decoded value. This JSON array contains one string. Read `content.value` for the letter `A` or `contentRaw.value` for its exact spelling in the input.
```C++
using namespace vl::glr::json;

Parser parser;
auto array = JsonParse(LR"(["\u0041"])", parser).Cast<JsonArray>();
auto text = array->items[0].Cast<JsonString>();

auto value = text->content.value;    // A
auto raw = text->contentRaw.value;   // "\u0041"
```

To keep both forms in your own parser, declare an [@escaping token field](.././vlppparser2/ast.md).

## Building, visiting and copying nodes

With the default settings in `Parser.xml`, you can use these helpers in your AST group's namespace. These examples use `vl::glr::json`.
- Use `builder::MakeString` to create a `JsonString` and set its content.
- Call `Accept` with a `JsonNode::IVisitor` to visit a node. Derive from `empty_visitor::NodeVisitor` to handle just the node types you need.
- Call `traverse_visitor::AstVisitor::InspectInto` to walk the tree. Override `Traverse` to work on a node before its children and `Finishing` to work on it afterward.
- Use `copy_visitor::AstVisitor::CopyNode` to copy a tree with both forms of each token.
- Use `json_visitor::AstVisitor::Print` to write the tree as JSON. Keep `$ast` and turn off source ranges to read it back with `json_reader::AstVisitor::ReadJson`.

