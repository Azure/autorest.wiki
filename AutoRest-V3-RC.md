# <img align="center" src="https://github.com/Azure/autorest/raw/v3/docs/images/logo.png">  AutoRest

## AutoRest V3 RC
AutoRest 3.0 introduces a large number of internal changes to support new scenarios. 

Node version 13 brings some serious performance improvements, and after a handful of fixes in autorest-cli and core, I think it's definitely worth updating your version of NodeJS.

On top of that we've done a handful of small things that offered up significant improvements in processing speed as well.

I regenerated bunch of PS modules over the last few days, and in most cases we now see a better than doubling of speed on large inputs.

| | last week, node 10|this week, node 13|
|----|---|---|
|DNS| 1:05 | 21 seconds| 
|Compute|10:10|5:46|
|Network|24:33|13:30|

## Features

### OpenAPI3 support! 
AutoRest 3.0 finally supports OpenAPI3 files as an input format, with the following caveats:
- existing AutoRest v2 generators may not support all features from OpenAPI3. (see next section)
- `anyOf`, `oneOf` are not currently supported 
- other OpenAPI3 specific features may not be entirely supported.

### Generators

A new set of language generator plugins are being written that adopt the lighter-weight patterns for Azure Core libraries.<br>
Existing V2 generators will default to processing with the AutoRest 2 pipeline. <br>
If you want to force it to use the v3 (to get support for OpenAPI3 ) add `--v3` to the command line:
> `autorest --v3 --csharp ...`

| Generator | Command | Notes |
|----|---|---|
|PowerShell| `autorest --powershell ...` |Fully V3 Supported - use to generate powershell modules |   
|CSharp|`autorest --csharp ...` |v2 generator, may use OpenAPI3 with `--v3` switch (may be some differences) - v3 generator in progress | 
|Python|`autorest --python ...` |v2 generator, may use OpenAPI3 with `--v3` switch (may be some differences) - v3 generator in progress| 
|Java|`autorest --java ...` |v2 generator, may use OpenAPI3 with `--v3` switch (may be some differences) - v3 generator in progress | 
|TypeScript|`autorest --typescript ...` |v2 generator, may use OpenAPI3 with `--v3` switch (may be some differences) - v3 generator in progress | 
|Go|`autorest --go ...` |v2 generator, may use OpenAPI3 with `--v3` switch (may be some differences) - v3 generator in progress | 
|Ruby|`autorest --ruby ...` |v2 generator - does not support v3 feature, no OpenAPI3 support | 

#### New V3 Pipeline

In AutoRest v3, the pipeline has been drastically rebuilt, which allows support for:
- OpenAPI3 inputs
- Supporting merging multiple API versions 
- Model Deduplication and Subset reduction across multiple API versions
- Azure Profile support (v3 generator required)

<hr>

If y'all can give it a shot and yell if something breaks, 

to update to this build: 

``` powershell
# install the CLI 
npm install -g https://github.com/Azure/autorest/releases/download/autorest-3.0.6182/autorest-3.0.6182.tgz

# reset the plugins
autorest --reset

# use the specific autorest-core (just run it once and it'll install the build)
autorest --version:3.0.6223  
```

That build should also work for regular v2 autorest work (ie, v2 csharp, python, java, typescript, etc) 

G