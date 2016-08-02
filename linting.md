# Linting

There are a number of validation messages that AutoRest will output when deserializing the spec file.

## Running linter (command line options)
Simply run AutoRest.exe against your spec file. Any errors will be in the console output.

If you want to see any other messages (e.g. Warnings or Info messages), use the `-Verbose` flag.

If you want AutoRest.exe to fail with an error code if any Warnings are found, use the `-ValidationLevel Warning` flag.

If you want to simply see that validation messages output, use `-CodeGenerator None` to suppress outputting code.

## Using linting in VS Code
Download the VS Code extension

## Current list of rules
These pages describe each rule in detail and how to fix the issue. They also show the effect that each issue has on the generated code, to make it easier to understand the rational behind the rule.
- [AnonymousParameterTypes](validation-rules/anonymous-parameter-types.md)
- [AvoidNestedProperties](validation-rules/avoid-nested-properties.md)
- [DefaultInEnum](validation-rules/default-in-enum.md)
- [DescriptiveDescriptionRequired](validation-rules/descriptive-description-required.md)
- [ModelTypeIncomplete](validation-rules/model-type-incomplete.md)
- [NonEmptyClientName](validation-rules/non-empty-client-name.md)
- [OperationDescriptionRequired](validation-rules/operation-description-required.md)
- [OperationIdNounInVerb](validation-rules/operation-id-noun-in-verb.md)
- [OperationIdSingleUnderscore](validation-rules/operation-id-single-underscore.md)
- [ParameterDescriptionRequired](validation-rules/parameter-description-required.md)
- [RequiredPropertiesMustExist](validation-rules/required-properties-must-exist.md)
- [ResponseRequired](validation-rules/response-required.md)
- [ValidFormats](validation-rules/valid-formats.md)
- [XmsPathsInPath](validation-rules/xms-paths-in-path.md)
