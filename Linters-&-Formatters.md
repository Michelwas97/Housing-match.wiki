# Linters :wrench:

Linters are automated tools that help you debug your code and prevent issues. They scan the source code for common programmatic and stylistic errors, upon which they will send you a report back on how to fix them.

Using a linter will improve your code quality and makes sure your  code is readable and easy to maintain. So, for my project I looked at the followingJavascript linters and wrote down their pros and cons:

## ES lint

Pros | Cons
-- | --
Fully customizable - every rule can be added, changed and or deleted if we want | easy to overconfigurate if you don't know what you are doing 
Easily expandable we are able to create our own rules | Can be a bit slow at times
Includes some of the best practices set of rules | Needs to be configured a bit at the start
Full support of ES6 and React (this can be nice for the future as this is something I dont use in this project) | -
Rules are documented perfectly and explained | -
Configurable through configuration file (json/yaml/js), Easily shareable file so that every projectmember has the same settings | -

## JS Lint
Pros | Cons
-- | --
It is pre-configured and ready when installed | The user cannot customize configuration
-- | Hard to figure out what went wrong as it updates automatically

## JS Hint (successor of JS Lint)

Pros | Cons
-- | --
Configurable - rules are easy to configure and the lint is easy to disable if neccesary | Unable to expand — cannot create custom rules
Good community who help the users | Hard to figure out what went wrong as it updates automatically
Supports libraries such as jQuery, QUnit, NodeJS, Mocha |  
Supports basic ES6 | Doesnt support React (which does not matter much for me as it isn't used in this project.)

## My choice
My choice here is definetly eslint, not only do most people speak highly about it. It also has very good documentation which helps me to understand it quite well. What I like best about the eslint is the fact it creates a .eslintrc.json file that has all the configuration u set up which then can be shared easily between colleagues.

## Formatters
As for formatters I already used Prettier because of my former study of ICT. As for researching the difference I noticed that Prettier has more options regarding configuration.