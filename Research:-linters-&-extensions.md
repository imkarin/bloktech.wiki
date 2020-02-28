## Linters
A program that helps you follow specific set of coding style rules. It analyzes source code, flags programming errors, bugs, stylistic errors and suspicious constructs. You can configure this yourself (.eslintc or .editorconfig (useful to put in your repo if multiple people work on a project) file, check eslint.org). Also useful to debug common errors.
Checkout Typescript.

Setup as extension in your editor, or as npm script in your package.json. You can also do both (recommended).


### JSLint
Pros:
* Comes configured and good to go (with own set of rules)

Cons:
* There is no config file, hard to change settings
* Few configuration options, some rules can't be disabled
* No option to add custom rules
* Undocumented features

### JSHint
Pros:
* Supports config file, easier in large projects
* Most settings can be changed
* Supports many popular libraries like NodeJS, jQuery, QUnit, Mocha etc.
* Basic ES6 Support

Cons:
* Has an enforcing and relaxing option, which can be confusing
* No custom rule support

### JSCS
Pros:
* Supports custom reporters (easier to integrate with other tools)
* Presets and ready-made config files available
* Can include rule names in reports, so it’s easy to figure out which rule is causing which error
* You can add custom plugins

Cons:
* Only detects coding violations, not potential bugs (like unused vars etc.)
* Runs slowly, but this is not very noticable in use.

### ESLint
Pros:
* Very flexible: rules can be turned on/off, and have extra & tweakable settings
* Extensible, many available plugins
* Output is easy to understand, user friendly
* Has many rules not available in other linters, more useful for detecting problems
* Best ES6 support, and the only tool to support JSX
* Supports custom reporters

Cons:
* Needs some configuration
* Slow, but not noticable

ESLint seems to be the most useful for this dating app project. It's a very flexible linter with many advantages and very few, small disadvantages. It's also very clear and easy to use, which comes in hand as I'm only a beginner.

Sources:
* https://www.sitepoint.com/comparison-javascript-linting-tools/
* https://codeburst.io/javascript-linting-tools-comparison-ebcb4aa23c49

## Extensions