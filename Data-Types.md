## Str
There are two ways to write a string, put it in double quotes `"Hello World"`
or write a mini-string. A mini-string is used primarily for names, it has a
single quote at its beginning and it will close automatically at the
first space or at block opening/closing.
```
println "Full string"
#       ^           ^-- ends here because of the double quote
#       begins here


println 'Mini          'string
#       ^    ^-------  ^      ^-- ends here because of the new line
#       begins here |  begins here
#                   ends here because of the space

println (typeof ')


Output:
Full String
Mini string
Str
```
String escape characters are used for representing special characters. To
use them write a backslash and then the escape character. Here is the escape
character chart:

Escape Char | String Type | Representing
:---------: | :---------: | ------------
`\n`        | All         | New Line
`\\`        | All         | Backslash
`\"`        | Full String | Double quotes
`\t`        | All         | Tab
`\r`        | All         | Carriage Return
`\0`        | All         | Null
`\SPACE`    | Mini String | Space
`\(`        | Mini String | Open parenthesis
`\)`        | Mini String | Close parenthesis
`\[`        | Mini String | Open square bracket
`\]`        | Mini String | Close square bracket
`\{`        | Mini String | Open curly brace
`\(`        | Mini String | Close curly brace

## Int
A signed 32 bit integer. Looks like a normal number.
```
println 2 -6 (typeof 4)


Output:
2 -6 Int
```

## UInt
An unsigned 32 bit integer. It always has a `u` suffix to indicate that it is
a uint.
```
println 2u 7u (typeof 5u)


Output:
2
7
UInt
```

## Float
A 32 bit floating point number. If the number doesn't include a dot then you
can add an `f` or a `.` suffix for the number to become a float.
```
println 2.6 -3. 2f (typeof 0.4)


Output:
2.6 -3.0 2.0 Float
```

## Lambdas
A callable function type, all of the functions are of this type. Creating lambdas will be explored in a later section.
```
println print typeof (typeof println)


Output:
lambda lambda Lambda
```

## Bool
A Boolean value which is used in logical functions like `if` and `while`.
```
println false true (typeof true)


Output:
false true Bool
```

## None
A none type, it's used as a return value of some functions (e.g. `println`) and a placeholder value of some variables.
```
println none (typeof none)


Output:
none None
```

## List
A list is a dynamically sized collection of values. The values going into a list are written as a space-separated list inside square brackets. To index a list you call the function `idx` with an `int`/`uint` index. If the index is negative then it's indexes from the end of the list. An example of a list is:
```
println [1 2] [0f true] (typeof [])
println (idx [ 1 "Hello" 2.4 ] 0u) (idx [ 1 "Hello" 2.4 ] -1)


Output:
[ 1, 2 ] [ 0.0, true ] List
1 2.4
```