# DRAFT - still editing

## Purpose
To provide additional context to code generators to make changes 
to the code generated based on supplemental information passed in a seperate file (instead 
of passed on the command line, or embedded in the swagger input file)

Like all content files, can be `json` or `yaml`.

Passing settings on the command line will be continue to be supported for continutity, the 
preference going forward would be to build an accompanying `autorest.<language>.yaml` file
to drive the execution.

##

``` yaml
Generator: CSharp.Azure
Namespace: MyApp.MyNameSpace
Modeler : Swagger
OutputFolder : Foo
OpenApiSpecs:

```