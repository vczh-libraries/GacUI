# Generate correctly typed Workflow literals from GacUI resource text

Fix numeric property conversion in `<GacUI repo>/Source/Compiler/WorkflowCodegen/GuiInstanceLoader_WorkflowParser.cpp`. A numeric value accepted by the resource compiler should produce a Workflow expression that preserves the property type and value when printed, parsed and compiled again.

## 1. Reproduce the spelling mismatch

- [ ] Use the existing `<ez:Fill Percentage="2">` in `<GacUI repo>/Test/Resources/App/FullControlTest/EasyLayoutTabPage.xml` near line 18. The property is a `Double` even though the XML uses digits only. Keep that input as a regression case.
- [ ] Inspect the result of `Workflow_ParseTextValue` and the assignment to `Percentage` in `<GacUI repo>/Test/GacUISrc/Generated_FullControlTest/Resource_x64/FullControlTest.InstanceClass.UI.txt`. The current floating node stores `2` and prints `2 of (::system::Double)`. Reparsing produces an integer child. Require `2.0 of (::system::Double)` with a floating child and the same numeric value.
- [ ] Repeat with negative integer and floating inputs. The source lexer in `<Workflow repo>/Source/Parser/Syntax/Lexer.txt` treats a sign as a separate token. A printed minus can hide an invalid literal node, so inspect the tree before printing.

## 2. Construct the expression from its declared type

In `Workflow_ParseTextValue` near lines 89–139, cover all eight signed and unsigned integer branches and both `float` and `double`. Keep the outer `WfInferExpression` and the type derived from the selected descriptor. Build the expression inside it according to `<Workflow repo>/Source/Parser/Syntax/Syntax/Expressions.txt`.

| XML text and target | Required expression inside the type annotation |
| --- | --- |
| `2` as an integer | `WfIntegerExpression("2")` |
| `-7` as `Int8` | `WfUnaryExpression(Negative, WfIntegerExpression("7"))` |
| `2` as `Double` | `WfFloatingExpression("2.0")` |
| `-2` as `Single` | `WfUnaryExpression(Negative, WfFloatingExpression("2.0"))` |
| `-0.25` as `Double` | `WfUnaryExpression(Negative, WfFloatingExpression("0.25"))` |

- [ ] Store digits only for `INTEGER` and digits on both sides of the decimal point for `FLOAT`. For a permitted leading sign, build the corresponding unary operator over the magnitude. Preserve already valid decimal spellings where possible. Avoid overflow when splitting the minimum signed integer.
- [ ] Apply type inference to the complete signed value. For example, `(-7) of (::system::Int8)` types the negative expression. Moving the annotation onto the magnitude changes the range check for `-128`. Verify the expected-type fix described in `<Workflow repo>/TODO_TASK2.md` is present in the Workflow dependency used by GacUI.
- [ ] Check the current resource serializer's behavior for decimal-point variants, exponents, explicit plus signs, invalid input and overflow. Preserve accepted finite values without losing precision. For example, if `1e-3` is accepted, emit an equivalent decimal such as `0.001`. Keep rejected input rejected and preserve the resource diagnostic and location. Never store an invalid Workflow token or silently substitute zero.
- [ ] Keep the existing paths for strings, booleans, serializable objects, enums and structs. Keep synthetic compiler identifiers and printer policy outside this change.

## 3. Exercise both property conversion paths

Follow descriptor selection and validation in `<GacUI repo>/Source/Compiler/WorkflowCodegen/GuiInstanceLoader_WorkflowCollectReferences.cpp` near lines 156–181. Then inspect `GetArgumentInfo` in `<GacUI repo>/Source/Compiler/WorkflowCodegen/GuiInstanceLoader_WorkflowGenerateCreating.cpp`.

- [ ] At the direct call near line 92 use the resolved property type. Verify integer-looking floating values and signed values reach the property assignment with their declared types.
- [ ] At the call near line 85 use the descriptor returned by `IGuiInstanceDeserializer::DeserializeAs`. Verify the expression passed into `Deserialize` already has the expected type, sign and token shape. Use a small test deserializer returning a numeric type if the built-in string-based deserializers cannot reach this branch with numeric input. Check that string-based deserialization still receives text.
- [ ] Preserve the XML value position passed to conversion and deserialization, and the existing `Workflow_RecordScriptPosition` mapping. Include a malformed or out-of-range property and verify its diagnostic still points to the source resource.

## 4. Add regression tests and regenerate the resource

- [ ] Add ordinary compiler tests alongside `<GacUI repo>/Test/GacUISrc/UnitTest/TestResource.cpp`. Check zero, positive, negative and fractional values, signed limits, an unsigned value and a rejected unsigned negative. Cover both floating types and the integer widths. Include a nonnumeric property as a control.
- [ ] Inspect each expression, print it with `WfPrint` and reparse it with `vl::workflow::ParseExpression`. Compare the type annotation, literal kind, unary operator and magnitude. Compile representative assignments and verify the resulting property values. Use isolated expressions where unrelated synthetic names such as `<precompile>6` prevent a whole-module reparse.
- [ ] Run `GacUI_Compiler` and inspect the `Percentage` assignment in both `Resource_x86` and `Resource_x64` under `<GacUI repo>/Test/GacUISrc/Generated_FullControlTest`. Verify the generated C++ and resource outputs retain the same numeric behavior. Diagnose any `*.UI.errors.txt` files or unexpected snapshot changes. Use the generators for all output changes.

## Acceptance

Run both stages for this task, in order, on the final implementation. Record the commands, configurations and results. If a fix changes the implementation, repeat the affected tests and the final build.

1. **Pass the full Debug x64 unit tests.** Follow `<GacUI repo>/Project.md` and the repository build and execution wrappers for `<GacUI repo>/Test/GacUISrc/GacUISrc.sln`.
   - Prepare the metadata for resource generation. Build Debug Win32 and run `Metadata_Generate`, then build Debug x64 and run `Metadata_Generate` and `Metadata_Test` on x64.
   - Run the Debug x64 `GacUI_Compiler` for both resource targets and perform the checks above. Rebuild Debug x64 after generation and run the complete `UnitTest` project without a filter. Review the build and execution logs.
2. **Then pass `<Tools repo>/Tools/Build.ps1 -Project GacUI`** without `-Fast`. Invoke the script with `&` and its resolved absolute path. It refreshes the Workflow dependency. Verify the complete run succeeds with the intended release. The explicit resource compilation and Debug run above are required even when this build passes.
