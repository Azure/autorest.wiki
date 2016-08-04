# Linting

There are a number of validation messages that AutoRest will output when deserializing the spec file.

## Running linter (command line options)
Simply run AutoRest.exe against your spec file. Any errors will be in the console output.

If you want to see any other messages (e.g. Warnings or Info messages), use the `-Verbose` flag.

If you want AutoRest.exe to fail with an error code if any Warnings are found, use the `-ValidationLevel Warning` flag.

If you want to simply see that validation messages output, use `-CodeGenerator None` to suppress outputting code.

## Using linting in VS Code
Download the VS Code extension here: [https://github.com/Azure/openapi-lint-extension](https://github.com/Azure/openapi-lint-extension). The extension helps see each validation rule in situ, as well as providing other useful quality-of-life features for writing OpenAPI specs.

## Current list of rules displayed by the VS Code extension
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

## Semantic Rules (checked by hand by reviewers)
- Type property as an enum
  If a Model Property has the name "type" in it or the name or description indicates that it is "some kind/type of" an artifact, then we must ensure that at least one of the following criterion is satisfied
    - is is possible to create an enum with the set of allowed values
    - if the above things is not possible then can the values be documented in the description
    - if the set of allowed values is too large, then can the description point to a link or an MSDN doc that the customer can refer to. 
- Client flattening must be applied correctly
  It is very easy for anyone to get confused about where the "x-ms-client-flatten" extension needs to be applied. Following tips will help you decide:
    - Flattening can only happen on a Composite Model Type (in the SwaggerModeler language). It cannot be applied on any collection (Arrays, Dictionaries) as one does not know at compile time what needs to be flattened.
    - Flattening will bring the properties of the **referenced Composite Type** one level up, as a result the referenced property dies and gives way to the inner properties that it was composed of. The best example can be found [here](https://github.com/Azure/azure-rest-api-specs/blob/master/arm-storage/2016-01-01/swagger/storage.json#L763).
- ClientName & DiscriminatorValue should not be same as the PropertyName
  The value of "x-ms-client-flatten" and "x-ms-discriminator-value" should not be the same as the name of the ModelProperty or the Model it is being applied on. Otherwise, the purpose is defeated.
- Checks on the Resource Model
    - Every "Resource" Model should have "location" as a "required" property as per the mandate from ARM team; no exceptions are allowed over here.
    - Every "Resource" Model should be tagged with "x-ms-azure-resource". This will cause the Resource to inherit from the Resource definition in the client runtime.
- Consistency in the naming of list methods
    - Operations that provide resources in a resource group should be named as "OperationGroup_ListByResourceGroup"
    - Operations that provide resources in a subscription should be named as "OperationGroup_List"
    - If the ListByResourceGroup is overloaded "i.e. if the resourcegroup is null then the operation lists all resources in the subscription" then, such operations should not be allowed.
- Global Parameters
   - SubscriptionId & ApiVersion should always be defined in the global parameters section, **for them to be properties on the client**.
   - ResourceGroupName can also be defined in the global parameters section with the extension ["x-ms-parameter-location": "method"](https://github.com/Azure/autorest/blob/master/Documentation/swagger-extensions.md#x-ms-parameter-location). This will not make it a client property and it reduces repetition.
- Terminal SuccessStatusCodes in responses for a LongRunning Operation
  A longrunning operation should have a terminal success status code. At least 200 for PUT/POST/PATCH and "204 or 200 or both" for delete. This will tell us how should we deserialize the final success response after the polling is done.
- Paging
  - Single page pageable operations: Operations that return a single page and have the response schema `{"value": [Array of items] }`, should apply the paging extension with it's nextLinkName property explicitly set to "null". This will ensure that value property get's unwrapped into an IEnumerable<underlyingItemType>.
  - If the nextLinkName property of the "x-ms-pageable" extension is defined with a value, then the Model definition should also have a property named with the same value for nextLink.
 - If a swagger spec has a fully pageable operation and a single page pageable operation then the generated code in C# will generate Page1.cs and Page.cs. They will differ on nextLink. To avoid this it is best advised that all the operations are defined as fully pageable in the spec.
- [DefineDefaultIfErrorResponseHasMorePropertiesThanCode&Message]
- [VersioninSwaggerSpecMatchesApi-versionFolderInPath]
- [SwaggerFolderPresentInPath]
- [AllResourceLikeModelsInheritFromResource]
- [CreateOrUpdate&UpdateDifferenceExplainedInDescription]
- [EnsureUnitsSpecifiedInDescriptionForSizeLikeProperties]
- [LinkToMSDNRestApiDocsIfPossible]
