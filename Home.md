Welcome to the rusty-parser wiki!

# Syntax

## Variable declaration

Variables can be declared with `var` keyword.

```
var x;
```

Variables can be declared with a type.

```
var x: i32;
```

It will force the variable to have certain type.

### Variable initializer

You can initialize a variable within declaration.

```
var x: i32 = 123;
```

## Function definition

We use similar syntax to Rust.
Currently, it can capture the outer scope variable if it was defined in a scope.
For example, you can reference global variable like below.

```
var x;
x = 123;

fn f(y: i32) -> i32 {
    x * y;
}

print(f(5 + 5));
```

The argument and the returned value can have types.