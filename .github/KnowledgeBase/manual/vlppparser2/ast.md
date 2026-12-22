# AST Definition

An AST definition file declares enums and classes. A declaration is private to its file by default. Use `@public` to make an enum or class visible to other AST files in the same group. A public class can also serve as a base throughout that group.

To restrict direct inheritance to the file that declares a public class, write `@public @sealed`. Other files in the group can still use the class as a field type or an array element. Class modifiers follow the order `[@public [@sealed]] [@ambiguous]`. Enums accept only the optional `@public` modifier.

Single line comments are allowed using **//**.

## Enum

```AST
// Nodes.txt
enum Season
{
    Spring,
    Summer,
    Autumn,
    Winter,
}
```

## Class

```AST
// Nodes.txt
@public @sealed class Base
{
    var name : token;
}

class Derived : Base
{
    var season : Season;
}

// Model.txt (same AST group)
class Model
{
    var root : Base;
    var baseArray : Base[];
}
```

`Derived` can inherit from `Base` because both are declared in `Nodes.txt`. In `Model.txt`, the fields can use `Base` and `Base[]`. Declaring `class Model : Base` there would report `BaseClassIsSealed`.

Here are a list of supported field types:
- **token**: vl::glr::ParsingToken
- **enum type**
- **class type**: vl::Ptr\<ClassType\>
- **array to class type**: vl::collections::List\<vl::Ptr\<ClassType\>\>

### Escaping token fields

Use `@escaping var field : token;` to keep the original text when you decode a token. For example, a JSON string can spell the letter `A` as `"\u0041"`.
```AST
class String
{
    @escaping var content : token;
}
```

Match the string with `STRING:content as String` as usual. The parser puts the original text, including the quotes, in `contentRaw.value` and leaves `content` empty. After parsing, copy `contentRaw` to `content` and set `content.value` to the decoded text.

The built-in JSON and XML parsers can do this for you. See [Raw and processed tokens](.././vlppparser2/apis.md) for a C++ example.

### Ambiguous classes

Put `@ambiguous` before a class to allow a rule of that type to return several possible parses. Read the alternatives from `var candidates : ClassType[];` on `ClassTypeToResolve`. A rule that returns a subclass must explicitly use the ambiguous base type to allow multiple results.

