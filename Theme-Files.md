BetterThemes uses JSON theme files. C-style comments are allowed. Any other type of comment, or anything GSON-specific should not be used. This is because the parser will likely change in the future.

\* = required

# `ThemeData`: Object

## Information

### `name`*: String
The name of the theme. Can contain any characters.

### `type`*: String
Light or dark.

### `variables`: Object
A list of all theme variables.

```json
{
    "red": "#F00",
    "green": "hsl(90deg 100% 50%)"
}
```

Can be referenced after declaration with the `@` symbol - including inside the variable declarations block itself.

```json
{
    "r": "255",
    "g": "255",
    "b": "255",
    "white": "rgb(@r, @g, @b)"
}
```

## Styles
The following are all `ThemeStyles`. `:` will be used to indicate inheritance from other properties.

### `foreground`
The editor foreground colour.

### `background`
The editor background colour.

### `selectionForeground` : `foreground`
The selection foreground colour.

### `selectionBackground` : `background`
The selection background colour.

### `currentLine` : `background`
The background used to indicate the current line.

### `lineNumber` : `foreground`
The line number colour.

### `error` : `foreground`
The style of errors.

### `occurence` : `currentLine`
The style of Eclipse occurences.

### `writeOccurrence` : `occurence`
The style of Eclipse write occurences.

### `textOccurrence` : `occurence`
The style of Eclipse text occurences.

### `addedLine` : `background`
The style of Quick Diff added lines. Exclude for the default.

### `modifiedLine` : `background`
The style of Quick Diff modified lines. Exclude for the default.

### `removedLine` : `background`
The style of Quick Diff removed lines. Exclude for the default.

### `matchingBracket` : `foreground`
The style of matching bracket outlines.

### `findScope` : `selectionBackground`
The background colour used to indicate the find scope - the scope on which the find and replace dialog will act.

### `searchResult` : `occurrence`
The colour used to indicate search results.

### `filteredSearchResult` : `searchResult`
The colour used to indicate filtered search results.

### `debugCurrentInstructionPointer` : `currentLine`
The colour used to indicate the current instruction being paused on in debug mode.

### `debugCallStack` : `debugCurrentInstructionPointer`
The colour used to indicate other parts of code in the stack trace.

### `comment` : `foreground`
The style of code comments.

### `multilineComment` : `comment`
The style of multiline code comments.

### `taskTag` : `comment`
The style of comment task tags such as `TODO`.

### `keyword` : `foreground`
The style of reversed keywords such as `public` and `int`.

### `number` : `foreground`
The style of number constants such as `42`.

### `string` : `foreground`
The style of string literals such as `"Hello, world"`.

### `bracket` : `foreground`
The style of brackets.

### `operator` : `foreground`
The style of operators, such as `+` and `-`.

### `class` : `foreground`
The style of class or struct names.

### `abstractClass` : `class`
The style of abstract class names.

### `interface` : `abstractClass`
The style of interface names.

### `enum` : `class`
The style of enum names.

### `method` : `foreground`
The style of method/function names.

### `staticMethod` : `method`
The style of static or global method names.

### `abstractMethod` : `method`
The style of abstract method names.

### `inheritedMethod` : `method`
The style of inherited method names.

### `methodDeclaration` : `method`
The style of method declarations.

### `field` : `foreground`
The style of fields/properties.

### `staticField` : `field`
The style of static or global fields.

### `constant` : `staticField`
The style of constants, or static constant (`final` in Java) fields.

### `inheritedField` : `field`
The style of inherited fields.

### `localVariable` : `foreground`
The style of local/automatic variables.

### `localVariableDeclaration` : `localVariable`
The style of local variable declarations.

### `argument` : `localVariable`
The style of method arguments/parameters.

### `annotation` : `class`
The style of annotations/decorators.

### `annotationKey` : `field`
The style of annotation fields.

### `templateParameter` : `class`
The style of template/type parameters.

### `templateArgument` : `class`
The style of template/type arguments (parameter values).

### `macro` : `method`
The style of macro names in languages like C and C++.

### `macroDeclaration` : `macro`
The style of macros declarations.

### `namespace` : `foreground`
The style of namespace names.

### `directive` : `keyword`
The style of directives - usually for preprocessors in languages like C or C++.

### `deprecated` : `foreground`
The style of deprecated members or globals.

### `doc` : `comment`
The style of documentation comments such as Javadoc or Doxygen.

### `docTag` : `doc`
The style of documentation tags or keywords - usually started with an `@`.

### `docLink` : `doc`
The style of documentation links - usually used to jump to another part of code.

### `docXmlTag` : `doc`
The style of documentation xml tags typically used for styling.

### `xmlDirective` : `directive`
The style of XML doctypes and declarations.

### `xmlTag` : `foreground`
The style of XML/HTML tags.

### `xmlAttribute` : `foreground`
The style of XML attributes.

### `key` : `field`
The style of object/data keys - such as in JSON.

# `ThemeStyle`: Object

If a ThemeStyle is a string, it will be automatically converted to
```json
{
    "color": "<string>"
}
```

### `color` / `colour`*: String
(both can be used)
A CSS colour value that will be used for this style. May contain variable references with `@`, or reference other styles with `&`.

### `bold`: Boolean
Applies bold to the style, if applicable.

### `italic`: Boolean
Applies italic to the style, if applicable.

### `strikethrough`: Boolean
Applies strikethrough to the style, if applicable.

### `underline`: Boolean
Applies underline to the style, if applicable.
