# Sass
Sass makes CSS a bit more _"programmable"_. Sass is a CSS extension that adds nested rules, variables, mixins, selector inheritance, and other features. The command line tool or a plugin for your build system is used to convert it to well-formatted, standard CSS. 

Sass is slightly different to CSS. You can't just start punching CSS parameters in your stylesheet. The shortcomings of SASS, which apply to almost any preprocessor, stem from the fact that the generated code must first be compiled. This is an additional phase in the development process. As a result, the process takes a little longer. Instead of making changes directly in the CSS file and seeing the results immediately on the website, changes in the design must first be translated into CSS. This permits errors to enter the system and makes troubleshooting more complex.

## SCSS vs. SASS
While researching SASS I found that these words are being used interchangeably. After researching I discovered that they mean the same thing.. but not really. SASS can be used in not one, but two different syntaxes: 

One is the original form, which is known as "indented syntax" or simply "SASS" for short. However, there is a new form that is more tightly geared to CSS standards and is known as sassy CSS (SCSS) – hence, SASS-style CSS. SCSS is the official syntax of SASS version 3. The most notable distinction is the use of parentheses and semicolons. I personally prefer this syntax, because it's more similar to regular CSS, which I'm already familiar with. I find that using parentheses and semicolons makes the code more readable and less sensitive to errors. Although I could see how SASS can save time for skilled programmers.

### SASS syntax
```sass
nav
  ul
    margin: 0
    padding: 0
    list-style: none

  li
    display: inline-block

  a
    display: block
    padding: 6px 12px
    text-decoration: none
```

### SCSS syntax 
```scss
nav {
  ul {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  li { display: inline-block; }

  a {
    display: block;
    padding: 6px 12px;
    text-decoration: none;
  }
}
```

### CSS syntax
```css
nav ul {
  margin: 0;
  padding: 0;
  list-style: none;
}
nav li {
  display: inline-block;
}
nav a {
  display: block;
  padding: 6px 12px;
  text-decoration: none;
}
```


## Getting started with SASS

### Standalone install
To install Sass as standalone application and without any external dependency, you will have to download Sass package as .zip or .tar from [official GitHub](https://github.com/sass/dart-sass/releases/latest) account and add it to your path. Here is how you can [add a package or executable to path of your OS](https://katiek2.github.io/path-doc/). Since we're in a team we won't be using this method. We will be using the command line to install and use Sass. 

### Installing SASS with node.js and npm
Installing Sass using NPM is easy! Simply type `npm install -g sass` and the package will be added to your project. 
Using `-g` in your command will install sass as a global package, allowing you to use it with any project or directory on your machine in the future. However, if you do not want to install it globally and have previously made a practice project or directory for this. You can omit the `-g` parameter from the command.

To check if the installation has been successful, just type `sass --version` in the command line. If Sass has been installed successfully, this command will display the current version of Sass on your machine.

## Compiling SASS
Because our browser only understands conventional CSS, we can't use Sass code and files directly in our web application. Preprocessing or compiling is needed first. 

1. If the installation is done correctly, you can create a simple text file that ends with (.scss). Example stylesheet.scss
2. Type some code in this text file using the syntax mentioned above.
3. Now let's turns this into conventional CSS. To do this you simply need to type the following command.

```terminal
sass stylesheet.scss stylesheet.css
```
Congratulations, you have compiled your first Sass file. If Sass has successfully compiled your file without any issues. The following three files will be visible in your directory, where your stylesheet.scss is located.

* stylesheet.css
* stylesheet.css.map
* stylesheet.scss

Programming is all about saving time. If you don't want to keep running the sass command after making changes to your source file. When you save your source Sass file, you may use the `-—watch` flag to instruct the Sass compiler to watch or monitor your source file for changes and re-compile your CSS automatically.

```terminal
sass --watch practice.scss practice.css
```

## Our project
### Nesting
![](https://puzzleweb.ru/en/images/css/1_1.png)

_I will be using CSS terminology to explain what is going on in the example below._

If you're not familiar with SASS you can see something strange happening after the last declaration `border: 0.075rem solid transparent;`. Instead of closing the declaration block, we start a new rule by using the `&` sign to select a couple of pseudo elements: `&:not(.secondary)` and `&:hover:not(.secondary)`. This principle is called nesting, and it's amazing! What we just did is, we basically created a scope just like in Javascript. Inside this scope, which I previously referred to as a rule in CSS terminology, we can select everything associated with the parent element, including it's children. We can do this by using the `&` sign followed by a space and the child we want to select. for example `& div` 


```SCSS
button,
input[type="submit"],
input[type="button"],
.link-button {
  will-change: auto;
  all: initial;
  cursor: pointer;
  font-family: inter, Helvetica, Arial, sans-serif;
  font-weight: 400;
  font-size: 90%;
  display: grid;
  align-items: center;
  text-align: center;
  border-radius: $radius_md;
  background-color: $primary_clr;
  color: $base_clr;
  height: 3.5rem;
  transition: 0.3s;
  border: 0.075rem solid transparent;

  &:not(.secondary) {
    background-color: $third_clr;
    color: $primary_clr;
  }

  &:hover:not(.secondary) {
    background-color: $primary_clr--hover;
  }
}
```

### Variables
Sass variables are straightforward: you assign a value to a name that begins with `$` and then refer to that name rather than the value itself. Despite their simplicity, they are one of the most useful tools Sass provides. Variables allow you to reduce duplication, perform sophisticated math, configure libraries, and accomplish a variety of other things. 

```SCSS
$primary_clr: hsl(22, 98%, 50%);
$radius_md: 0.5rem;

button {
  border-radius: $radius_md;
  background-color: $primary_clr;
}
```
This not a totally new concept to me, as I'm already familiar with CSS Variables. Which brings me to the disappointing part. All the SCSS variables I declared are used as regular values in the CSS after compiling. It would be slightly better if these could convert to CSS variables after compiling. 

### @mixin and @include

Mixins allow you to specify styles that may be reused across your CSS. Mixins are defined using the `@mixin` at-rule followed by the name of the mixin, `@mixin <name>`. A mixing is simply a declaration block that can be used over and over in other declaration blocks, alongside other declarations. In our project we use the following mixins.

```SCSS
@mixin input-default {
  border: 0.1rem solid hsla(0, 0%, 0%, 0.15);
  border-width: .1rem;
}
@mixin input-hover {
  border: 0.1rem solid hsla(0, 0%, 0%, 1);
  &::placeholder {
    opacity: .1;
    transition: 1s;
  }
}
@mixin space-between {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
}
```
Mixins are included into the current context using the `@include` at-rule, `@include <name>` or @include <name>(<arguments...>), with the name of the mixin being included. Since we haven't used the argument part in our project. I won't be explaining that in details, but what an argument is, is basically a variable inside the mixin that can be changed for each individual element. 

```SCSS
input {
  &:not(input[type="range"], input[type="submit"], input[type="button"]) {
    @include input-default();
    border-radius: 0.5rem;
    height: 3.5rem;
    padding: $select_padding;
    will-change: border;
    transition: 0.3s;
    &:hover,
    :focus {
      @include input-hover();
    }
  }
}
```


