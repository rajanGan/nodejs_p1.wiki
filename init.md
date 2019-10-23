## package.json

### Ref: 
* https://docs.npmjs.com/creating-a-package-json-file
* https://nodesource.com/blog/the-basics-of-package-json-in-node-js-and-npm/
* https://nodesource.com/blog/semver-a-primer/

#### interactively create package.json file
npm init

> Customize init questionnaire with .npm-init.js (file)

>  e.g 
> module.exports = { 
>     customField: 'Example custom field',
>     otherCustomField: 'This example field is really cool'
> }

Default package.json file
> npm init --yes 

set default config options for the init command
> npm set init.author.email "example-user@example.com"

> npm set init.author.name "example_user"

> npm set init.license "MIT"