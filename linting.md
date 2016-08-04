# Linting

There are a number of validation messages that AutoRest will output when deserializing the spec file.

## Running linter (command line options)
Simply run AutoRest.exe against your spec file. Any errors will be in the console output.

If you want to see any other messages (e.g. Warnings or Info messages), use the `-Verbose` flag.

If you want AutoRest.exe to fail with an error code if any Warnings are found, use the `-ValidationLevel Warning` flag.

If you want to simply see that validation messages output, use `-CodeGenerator None` to suppress outputting code.

## Using linting in VS Code
Download the VS Code extension here: [https://github.com/Azure/openapi-lint-extension](https://github.com/Azure/openapi-lint-extension). The extension helps see each validation rule in situ, as well as providing other useful quality-of-life features for writing OpenAPI specs.

## Current list of rules
These pages describe each rule in detail and how to fix the issue. They also show the effect that each issue has on the generated code, to make it easier to understand the rational behind the rule.
- [AnonymousParameterTypes](anonymous-parameter-types)
- [AvoidNestedProperties](avoid-nested-properties)
- [DefaultInEnum](default-in-enum)
- [DescriptiveDescriptionRequired](descriptive-description-required)
- [ModelTypeIncomplete](model-type-incomplete)
- [NonEmptyClientName](non-empty-client-name)
- [OperationDescriptionRequired](operation-description-required)
- [OperationIdNounInVerb](operation-id-noun-in-verb)
- [OperationIdSingleUnderscore](operation-id-single-underscore)
- [ParameterDescriptionRequired](parameter-description-required)
- [RequiredPropertiesMustExist](required-properties-must-exist)
- [ResponseRequired](response-required)
- [ValidFormats](valid-formats)
- [XmsPathsInPath](xms-paths-in-path)

## Semantic Rules
- Type property as an enum
  If a Model Property has the name "type" in it or the name or description indicates that it is "some kind/type of" an artifact, then we must ensure that at least one of the following criterion is satisfied
    - is is possible to create an enum with the set of allowed values
    - if the above things is not possible then can the values be documented in the description
    - if the set of allowed values is too large, then can the description point to a link or an MSDN doc that the customer can refer to. 
- ClientFlattening applied correctly
  It is very easy for anyone to get confused about where the "x-ms-client-flatten" extension needs to be applied. Following tips will help you decide:

- [ClientName&DiscriminatorValueNotSameAsPropertyName]
- [ResourceModelHasLocationRequired]
- [ResourceModelIsTaggedAzureResource]
- [ListNListByResourceGroup]
- [SubscriptionIdApiVersionGlobalParametersForClientProperty]
- [ResourceGroupNameGlobalParameterWithParameterLocationExtension]
- [LongRunningOperationShouldHaveTerminalSuccessStatusCodesInResponses]
- [ApplyPageableExtensionwithNextLinkNullIfOperationReturnsSinglePage]
- [DefineDefaultIfErrorResponseHasMorePropertiesThanCode&Message]
- [VersioninSwaggerSpecMatchesApi-versionFolderInPath]
- [SwaggerFolderPresentInPath]
- [AllResourceLikeModelsInheritFromResource]
- [CreateOrUpdate&UpdateDifferenceExplainedInDescription]
- [EnsureUnitsSpecifiedInDescriptionForSizeLikeProperties]
- [LinkToMSDNRestApiDocsIfPossible]
