Audience
----- |
Contributors

**IN PROGRESS**

## Supported Browsers
See [[Compatibility|Compatibility#browser-support]] for list of supported browsers.
The following resources are useful when determining JavaScript compatibility.

* [caniuse.com](http://caniuse.com/)
* "Browser Compatibility" sections of MDN documentation.

## ES6+
You have access to modern JavaScript language features, because we use webpack/rollup + babel to compile assets to ES2015/ES5 syntax.

## Basic Formatting
- [ ] TODO: Create a section for each bullet point below.

* 4 spaces for indentation. No tabs.
* Semicolons at the end of every functional line.
* Single quotes, not double.
* Spaces in function declarations
* Spaces around operators

## Best Practices
### Complexity
complexity caps the amount of cyclomatic complexity allowed in a program

### Curly 
curly ensures that block statements are wrapped in curly braces

### Eqeqeq
eqeqeq require the use of === and !==

### Guard For In
guard for in requires for-in loops to include an if statement

### No Caller
disallow the use of `arguments.caller` or `arguments.callee`

### No Unused Expressions
no unused expressions disallows unused expressions

### Wrap Iife
wrap iife requires parentheses around immediate function invocations

## Stylistic Conventions
### Brace Style
brace style enforces the opening brace of a block is placed on the same line as its corresponding statement or declaratio

### Camel Case
camel case enforces camelcasing definitions and assignments but not function calls (variable names)

### Comma Dangle
comma dangle enforces consistent use of trailing commas in object and array literals

### Comma Style
comma style enforces commas after the value in a multi-line list (rather than before each item)

### Eol Last
eol last enforces at least one newline (or absence thereof) at the end of non-empty files

### Indent
indent enforces a consistent indentation style. The default style is 4 spaces.

### Keyword Spacing
keyword spacing enforces consistent spacing before and after keywords 

### Max Depth
max depth enforces a maximum depth that blocks can be nested to reduce code complexity

### Max Len
max len enforces a maximum line length to increase code readability and maintainability. The length of a line is defined as the number of Unicode characters in the line.

### New Cap
new cap enforces constructor names to begin with a capital letter

### No Bitwise 
do not use bitwise operators

### No Multiple Empty Lines
no multiple empty lines aims to reduce the scrolling required when reading through your code and  will warn when the maximum amount of empty lines has been exceeded

### Object Curly Spacing 
object curly spacing enforces consistent spacing inside braces of object literals, destructuring assignments, and import/export specifiers

### Quotes
quotes enforces the consistent use of single quotes

### Space Before Function Paren
space before function paren enforces consistent spacing before function parentheses and as such, will warn whenever whitespace doesn’t match the preferences specified

### Space in Parens
space in parens enforces consistency of spacing directly inside of parentheses, by disallowing spaces to the right of ( and to the left of )

### Space Infix Ops
space infix ops enforces there are spaces around infix operators

### Space Unary Ops
space unary ops enforces consistency regarding the spaces after words unary operators and after/before nonwords unary operators

## Possible Errors
### No Empty
no empty disallows empty block statements

## Strict Mode
### Strict
strict ignores strict mode directives

## Variable Conventions
* Variable names should be `lowerCamelCase`
* Constants should be `UPPER_CASE`

### No Undef
no undef disallows the use of undeclared variables unless mentioned in `/*global */` comments

### No Unused Vars
no unused vars disallows unused variables

### No Use Before Define
no use before dine disallows the use of variables before they are defined

## Other
* Wrap javascript behavior in immediately-invoked function expressions (IIFE).
