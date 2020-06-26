function | arguments | behavior
:--|:--|:--
`let` | `[['name str] 'val]` | Defines a variable with the name `name` and value `val`.
`set` | `[['name str] 'val]` | Assigns `val` to the variable with the name `name`.
`if` | `[['cond bool] ['case lambda] 'etc]` | The `if` expression is discussed in [Control Flow](https://github.com/PizzasBear/KashLang/wiki/Control-Flow).
`into` | `[['t type] 'val]` | Converts `val` into type `t`.
`ret` | `['val]` | Returns `val` from a lambda.
`println` | `['etc]` | Prints the values in `etc` separated by space to the terminal, adds a new line at the end.
`print` | `['etc]` | Prints the values in `etc` separated by space to the terminal, doesn't add a new line at the end.
`typeof` | `['val]` | Gets the type of `val`.
`@` | `['val]` | Returns its input, used for returning lambdas from scopes.
`idx` | `[['l list str] ['i int uint]]` | Indexes `l` with `i`.
`lam` | `[['custom list] ['l lambda]]` | Customizes lambda `l` with `custom`.
`fn` | `[['name str] ['custom list] ['l lambda]]` | Defines a variable with the name `name` and the value of the customized lambda `l` with `custom`.
`while` | `[['cond lambda] ['rep lambda]]` | The `while` expression is discussed in [Control Flow](https://github.com/PizzasBear/KashLang/wiki/Control-Flow).
`neg` | `[['n int float]]` | Returns negative `n`.
`not` | `[['b bool]]` | Returns not `b`.
`mul` | `[['a int uint float] ['b int uint float]]` | Multiplies `a` and `b`.
`div` | `[['a int uint float] ['b int uint float]]` | Divides `a` by `b`.
`mod` | `[['a int uint float] ['b int uint float]]` | Returns the modulo of `a` and `b`.
`add` | `[['a int uint float] ['b int uint float]]` | Adds `a` and `b`.
`sub` | `[['a int uint float] ['b int uint float]]` | Subtracts `a` by `b`.
`shift_left` | `[['a int uint] ['b int uint]]` | Shifts the bits of `a` left by `b`.
`shift_right` | `[['a int uint] ['b int uint]]` | Shifts the bits of `a` right by `b`.
`less` | `[['a int uint float] ['b int uint float]]` | Checks if `a` is smaller than `b`.
`less_eq` | `[['a int uint float] ['b int uint float]]` | Checks if `a` is smaller or equals to `b`.
`greater` | `[['a int uint float] ['b int uint float]]` | Checks if `a` is larger than `b`.
`greater_eq` | `[['a int uint float] ['b int uint float]]` | Checks if `a` is larger or equals to `b`.
`eq` | `['a 'b]` | Checks if `a` equals to `b`.
`neq` | `['a 'b]` | Checks if `a` is doesn't equal to `b`.
`bit_and` | `[['a int uint] ['b int uint]]` | Computes the binary and of `a` and `b`.
`bit_xor` | `[['a int uint] ['b int uint]]` | Computes the binary xor of `a` and `b`.
`bit_or` | `[['a int uint] ['b int uint]]` | Computes the binary or of `a` and `b`.
`and` | `[['a bool] ['b bool]]` | Returns the logical and of `a` and `b`.
`or` | `[['a bool] ['b bool]]` | Returns the logical or of `a` and `b`.