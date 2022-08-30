The function signature has a dedicated syntax that every language has slightly different opinion about it.

We want to define the specification before implementing the details.

# Typed parameters

Currently we allow "untyped" parameters, but eventually we will require type declaration,
because my observation is that type safety tend to crumble as soon as you allow `any` type in the
function interface.

```
fn f(i: f64) -> f64 { ... }
```

# Default argument

Similar to Python or C++, you can define a default parameter as part of the function signature.
The default value shall be a constant expression; it cannot have a reference to a global variable, for example.

```
fn g(required: i32, optional: i32 = 123) { ... }
```

# Named argument in function call

One thing that is nice about Python is that it can specify the argument by name, so that you won't mess up with
the order of the parameters. However, I don't like `param=value` syntax, because `=` implies assignment.

```
g(optional: 42, required: 34);
```

# Variable number of arguments

Do we need it?
If we support the list type, the user can construct a list literal and pass it to the function.

```
fn h(fixed: i32, variable: list) {}

h(42, list[36, "Some text", 1e5]);
```

