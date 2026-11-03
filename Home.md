# Syntax

Here is a brief specification of the language syntax.

## Literals

There are following kinds of literals:

* Integer literal `123`
* Floating point literal `123.45`
* String literal `"Hello"`
* Array literal `[123]`
* Tuple literal `(42, "a", 3.14)`

## Expressions

### Variable reference

A normal identifiers like `a` will refer to a variable.

### Binary operators and expression

They work like most of C-derived languages, except `as` and `if`.
Here is a list of operators with descending order of precedence.

* Cast operator `as`
* Unary not operators `~`, `!`
* Postfix operators `[]`, `()`, `.` (tuple element)
* Binary multiplication operators `*`, `/`, `%`
* Binary addition operators `+`, `-`
* Pipe operator `|>`
* Comparison operators `<`, `>`, `<=`, `>=`, `==`, `!=`
* Bit operators `|`, `&`
* Logical operators `||`, `&&`
* Assignment operators `=`
* Conditional operator `if cond { true_case } else { else_case }`

### Cast operator

The cast operator `as` has the highest precedence, and works mostly like in Rust.

```
var a: i32 = 123;
print(a as i64);
```

### Conditional operator

The `if` in this language is not a statement, but an expression, like Rust.

You don't need parentheses around condition clause, but you need braces around branches, like Rust.

```
var a: str = if 1 < 2 { "true" } else { "false" };
```

## Statements

### Variable declaration

Variables can be declared with `var` keyword.

```
var x;
```

Variables can be declared with a type.

```
var x: i32;
```

It will force the variable to have certain type.

#### Variable initializer

You can initialize a variable within declaration.

```
var x: i32 = 123;
```


### For loop

A `for` loop is similar to Rust.
You need to provide the iteration variable, followed by `in`, and a range.
Currently, the range syntax is baked into `for` syntax and cannot occur outside `for` loop.

```
for iter in 0..255 {
    print(iter)
}
```

The last number of the range is exclusive, i.e. `A..B` means `[A, B)`.

### While loop

It is pretty straightforward.
`while` loop will repeat while the given condition is true (nonzero integer).

```
while i < 100 {
    i = i + 1;
}
```

### Loop

A plain infinite loop. It is equivalent to a `while` loop with constant `1` in the condition.

```
loop {
    i = i + 1;
    if 100 < i {
        break;
    }
}
```


### Function definition

We use similar syntax to Rust.
Currently, it can capture the outer scope variable if it was defined in a scope.
For example, you can reference global variable like below.

**Note that the bytecode doesn't support captured variables yet!**
I think it is possible since a simple interpreter like Python can, but it needs more development.

```
var x;
x = 123;

fn f(y: i32) -> i32 {
    x * y;
}

print(f(5 + 5));
```

The argument and the returned value can have types.
