You can do that by putting a few things in a `readme.md` literate configuration file:

~~~ markdown 
# Scenario: Models Only

> see https://aka.ms/autorest

``` yaml
input-file: petstore.json

directive:
  # removes all the operations from the code generation (leaves behind empty serviceclient though)
  - from: "code-model-v1" 
    where: $.operations[*]
    transform: return undefined
  
  # removes all the rest of the files that we don't want. (ie, if they say "using Models") 
  - from: source-file-csharp
    where: $
    transform: if ($.includes("using Models;")) return "";
```
~~~