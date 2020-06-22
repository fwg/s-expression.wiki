<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [@lilusoft/s-expression](#lilusofts-expression)
- [S-expression parser](#s-expression-parser)
    - [Example](#example)
    - [Errors](#errors)
    - [Contributing](#contributing)
- [Classes](#classes)
  - [Class: SParser](#class-sparser)
    - [Hierarchy](#hierarchy)
    - [Index](#index)
    - [Constructors](#constructors)
    - [Methods](#methods)
  - [Class: SyntaxError](#class-syntaxerror)
    - [Hierarchy](#hierarchy-1)
    - [Index](#index-1)
    - [Constructors](#constructors-1)
    - [Properties](#properties)
- [@lilusoft/s-expression](#lilusofts-expression-1)
  - [Index](#index-2)
    - [Modules](#modules)
- [Modules](#modules-1)
  - [Module: "index"](#module-index)
    - [Index](#index-3)
  - [Module: "SyntaxError"](#module-syntaxerror)
    - [Index](#index-4)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


<a name="readmemd"></a>

[@lilusoft/s-expression](#readmemd) › [Globals](#globalsmd)

# @lilusoft/s-expression

S-expression parser
===================

[Recursive descent parser] [1] for [S-expressions] [2]. It takes a string and
returns the value that corresponds to one complete expression, or an `Error`.

Atoms are parsed to strings. String literals delimited by `"` are parsed into 
`String` objects to make them distinct from the other atoms. Escape sequences 
`\"`, `\\`, `\n`, `\r`, `\t`, `\f`, and `\b` are supported. Lists are parsed 
to `Array`s. Note this means that the result is not a binary tree. This also
means there are no pairs or cons cells, and the expression `(a . b)` is parsed
to `['a', '.', 'b']`.

Supports `quote`, `quasiquote`, `unquote`, and `unquote-splicing`, with `'`, `` ` ``,
`,`, and `,@` respectively.

### Example

    var parse = require('s-expression');

    console.log(parse('a')); // 'a'
    console.log(parse('(a b "c")')); // ['a', 'b', [String: 'c']]
    console.log(parse("'(a `(b ,c))")); // ['quote', ['a', ['quasiquote', ['b', ['unquote', 'c']]]]]

### Errors

The returned `Error`s have two additional properties: `line` and `col`, which
give you the line number and character column of the parse error in your input.
Line means either LF or CRLF and column means one "character" as understood by
javascript, so if you try to parse emoji, it will count them as two characters.

There are four kinds of errors:

1. An unterminated string literal.
2. Not an atom or string after a quote (`'`, `` ` ``, `,`, `,@`).
3. The input ends before the expression is complete.
4. There is more input after the expression is complete.

### Contributing

Contributions are welcome but please note that this project is meant to be a 
one-file parser without dependencies that is not too hard to understand. 

#### License

This software is licensed under MIT, see `LICENSE`.

[1]: https://en.wikipedia.org/wiki/Recursive_descent_parser "Recursive descent parser"
[2]: https://en.wikipedia.org/wiki/S-expression "S-expressions"

# Classes


<a name="classes_index_sparsermd"></a>

[@lilusoft/s-expression](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md) › [SParser](#classes_index_sparsermd)

## Class: SParser

S-Expression Parser

### Hierarchy

* **SParser**

### Index

#### Constructors

* [constructor](#constructor)

#### Methods

* [atom](#atom)
* [consume](#consume)
* [expr](#expr)
* [list](#list)
* [peek](#peek)
* [quoted](#quoted)
* [string](#string)
* [until](#until)
* [parse](#static-parse)

### Constructors

####  constructor

\+ **new SParser**(`stream`: string): *[SParser](#classes_index_sparsermd)*

*Defined in [src/index.ts:50](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L50)*

Instantiates a new SParser

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`stream` | string | s-expression string  |

**Returns:** *[SParser](#classes_index_sparsermd)*

### Methods

####  atom

▸ **atom**(): *string*

*Defined in [src/index.ts:166](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L166)*

Returns the next atom

**Returns:** *string*

___

####  consume

▸ **consume**(): *string*

*Defined in [src/index.ts:72](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L72)*

Returns the next character and advances the counter, if a new line is detected, return it as well

**Returns:** *string*

___

####  expr

▸ **expr**(): *string[] | string*

*Defined in [src/index.ts:217](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L217)*

returns the next expression

**Returns:** *string[] | string*

___

####  list

▸ **list**(): *string[] | string[][]*

*Defined in [src/index.ts:236](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L236)*

returns the next list

**Returns:** *string[] | string[][]*

___

####  peek

▸ **peek**(): *string*

*Defined in [src/index.ts:64](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L64)*

Returns the next character

**Returns:** *string*

___

####  quoted

▸ **quoted**(): *string | string[][]*

*Defined in [src/index.ts:192](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L192)*

Returns the next quoted

**Returns:** *string | string[][]*

___

####  string

▸ **string**(): *string*

*Defined in [src/index.ts:112](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L112)*

parse until string section ends and return the string

**Returns:** *string*

___

####  until

▸ **until**(`regex`: RegExp): *string*

*Defined in [src/index.ts:99](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L99)*

Parse the string until a regex is encountered and return the parsed substring

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`regex` | RegExp | matcher look for  |

**Returns:** *string*

___

#### `Static` parse

▸ **parse**(`stream`: string): *string | string[]*

*Defined in [src/index.ts:21](https://github.com/LiluSoft/s-expression/blob/88903ce/src/index.ts#L21)*

Recursively parses s-expressions into arrays

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`stream` | string | s-expression string  |

**Returns:** *string | string[]*


<a name="classes_syntaxerror_syntaxerrormd"></a>

[@lilusoft/s-expression](#readmemd) › [Globals](#globalsmd) › ["SyntaxError"](#modules_syntaxerror_md) › [SyntaxError](#classes_syntaxerror_syntaxerrormd)

## Class: SyntaxError

Syntax Error for s-expression parsing
contains message, line and column

### Hierarchy

* [Error](#static-error)

  ↳ **SyntaxError**

### Index

#### Constructors

* [constructor](#constructor)

#### Properties

* [col](#col)
* [line](#line)
* [message](#message)
* [name](#name)
* [stack](#optional-stack)
* [Error](#static-error)

### Constructors

####  constructor

\+ **new SyntaxError**(`message`: string, `line`: number, `col`: number): *[SyntaxError](#classes_syntaxerror_syntaxerrormd)*

*Defined in [src/SyntaxError.ts:5](https://github.com/LiluSoft/s-expression/blob/88903ce/src/SyntaxError.ts#L5)*

**Parameters:**

Name | Type |
------ | ------ |
`message` | string |
`line` | number |
`col` | number |

**Returns:** *[SyntaxError](#classes_syntaxerror_syntaxerrormd)*

### Properties

####  col

• **col**: *number*

*Defined in [src/SyntaxError.ts:6](https://github.com/LiluSoft/s-expression/blob/88903ce/src/SyntaxError.ts#L6)*

___

####  line

• **line**: *number*

*Defined in [src/SyntaxError.ts:6](https://github.com/LiluSoft/s-expression/blob/88903ce/src/SyntaxError.ts#L6)*

___

####  message

• **message**: *string*

*Inherited from [SyntaxError](#classes_syntaxerror_syntaxerrormd).[message](#message)*

Defined in node_modules/typescript/lib/lib.es5.d.ts:974

___

####  name

• **name**: *string*

*Inherited from [SyntaxError](#classes_syntaxerror_syntaxerrormd).[name](#name)*

Defined in node_modules/typescript/lib/lib.es5.d.ts:973

___

#### `Optional` stack

• **stack**? : *string*

*Inherited from [SyntaxError](#classes_syntaxerror_syntaxerrormd).[stack](#optional-stack)*

Defined in node_modules/typescript/lib/lib.es5.d.ts:975

___

#### `Static` Error

▪ **Error**: *ErrorConstructor*

Defined in node_modules/typescript/lib/lib.es5.d.ts:984


<a name="globalsmd"></a>

[@lilusoft/s-expression](#readmemd) › [Globals](#globalsmd)

# @lilusoft/s-expression

## Index

### Modules

* ["SyntaxError"](#modules_syntaxerror_md)
* ["index"](#modules_index_md)

# Modules


<a name="modules_index_md"></a>

[@lilusoft/s-expression](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md)

## Module: "index"

### Index

#### Classes

* [SParser](#classes_index_sparsermd)


<a name="modules_syntaxerror_md"></a>

[@lilusoft/s-expression](#readmemd) › [Globals](#globalsmd) › ["SyntaxError"](#modules_syntaxerror_md)

## Module: "SyntaxError"

### Index

#### Classes

* [SyntaxError](#classes_syntaxerror_syntaxerrormd)


<a name="single-pagemd"></a>

