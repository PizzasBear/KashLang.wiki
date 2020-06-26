## Normal Scope
A scope is a list of function calls that returns the result of the last call. All variables that are defined in a scope are deleted when it's closed. Overriding variables from out of scope is allowed. An example of a use of scope is:
```
let 'a "Out of scope"
println a (
    let 'a ", In scope ,"
    a
) a
println (mul 2 (add 3 5))


Output:
Out of scope , In scope , Out of scope
```
You may notice that `a` was called as a function at the end of that scope. This is normal because calling non lambda values will just return the value itself, so in this example calling the string `", In scope ,"` returns itself (`"In scope"`). If you want to return a lambda that way you can call the special function `@` which will just return its input without calling it. It is defined as `fn '@ ['a] { ret a }` but that's not important.
```
(@ println) "Return function from scope"


Output:
Return function from scope
```

## Math Scopes
A math scope is a special scope which allows the use of normal arithmetic and logical operators. It's syntactic sugar for regular function calls.

```
let 'a $(1 + 3 * 2)
println a
println $(2 = 4 / 2 || 2 + 4 = 2 * 3)


Output:
7
true
```