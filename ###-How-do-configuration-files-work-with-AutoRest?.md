AutoRest uses **Literate Configuration** files, which are `Markdown` files with `yaml/json` code blocks. 

<br>This allows us to richly document the process for generating SDKs for an OpenAPI Schema, and provide complex options to AutoRest in a single format.

<br>An AutoRest configuration file is recognized when it has the magic string inside the file `> see https://aka.ms/autorest` (which also tells the consumer where to get the tools to use AutoRest itself)

<br> Configuration options and command line options are processed the same way, so any command line option that starts with double dash (ie, `--`) can also be expressed as a configuration option (just drop the double dash). 

<br>See: 
- general information about [literate files](https://github.com/Azure/autorest/tree/master/docs/proposals/generator-specific-settings) 
- original docs about [literate configuration files](https://github.com/Azure/autorest/blob/master/docs/proposals/generator-specific-settings/literate-configuration.md)
- plenty of examples of using [literate configuration files](https://github.com/Azure/autorest/tree/master/Samples)
