# Linters :wrench:

Linters are automated tools that help you debug your code and prevent issues. They scan the source code for common programmatic and stylistic errors, upon which they will send you a report back on how to fix them.

Using a linter will improve your code quality and makes sure your code is readable and easy to maintain. So, for our team project, we looked at the different linters members of our team were using for their individual part. We compared these to decide which one we were all going to use.

## ES lint

Pros | Cons
-- | --
Fully customizable - every rule can be added, changed and or deleted if we want | easy to overconfigurate if you don't know what you are doing 
Easily expandable we are able to create our own rules | Can be a bit slow at times
Includes some of the best practices set of rules | Needs to be configured a bit at the start
Full support of ES6 and React (this can be nice for the future as this is something we don't use in this project) | -
Rules are documented perfectly and explained | -
Configurable through configuration file (json/yaml/js), Easily shareable file so that every projectmember has the same settings | -

## StandardJS

|Pros              | Cons  |
|---               |---    |
|It is easy to install, because there is no configuration   |Not customizable, you can't change any preferences/rules|
|It is well documented                                      |Has incorrect errors sometimes  |
|It has a 'high quality standard'                           | -  |


## Our choice

Our choice here is definitely Eslint. This is because not only do most people speak highly about it, it also has very good documentation, which makes it easy to use. What we like best about the Eslint is the fact it creates a .eslintrc.json file that has all the configuration you set up, which then can be shared easily between us as a team, and that we can edit to what we like. StandardJs does not have configuration so you're stuck with what the linter says to do.  


## Formatters
As for formatters we all already used Prettier, so we decided to stick with it. 