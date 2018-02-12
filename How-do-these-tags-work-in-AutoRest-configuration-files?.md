ARM specs have additional settings so that we can support multiple API versions and provide support for generating many SDKs from a single OpenAPI spec.

Tags are just a cosmetic way of identifying some settings that belong together. 

In the literate configuration file (`readme.md`) you will see settings like:

~~~ markdown

``` yaml
openapi-type: arm
tag: package-2018-03-stable
```

### Tag: package-2018-03-stable

These settings apply only when `--tag=package-2018-03-stable` is specified on the command line.

``` yaml $(tag) == 'package-2018-03-stable'
input-file: 
- Microsoft.BatchAI/stable/2018-03-01/BatchAI.json
```
~~~

The first `YAML` section shows the 'current' tag we use to generate SDKs. In SDKs that support only as single API version at a time, that's the version we will generate for (in this case `tag: package-2018-03-stable`)

The second `YAML` section shows the actual configuration that we're using for a particular API version.  If you add a new API version, duplicate this section and make changes. A given section for a particular version SHOULD NEVER BE DELETED -- this is required to generate the older API version. 

