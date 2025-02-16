See also: [Static Type Checker](https://github.com/msakuta/mascal/wiki/Static-Type-Checker)

# Overview

Type inference works as a transformer of AST. In its simplest form, it could infer this code below:

```
var i: i32 = 0;
var j = i;
```

into this:

```
var i: i32 = 0i32;
var j: i32 = i;
```

Note that it annotates `j`'s type as well as `0`'s. Numeric literals has types as well, and you need to determine it.

It can work in the opposite way from code flow. It should be able to infer the correct type exactly the same with this code below:

```
var i = 0;
var j: i32 = i;
```

Basically, type inference works as solving constraints by related nodes in the AST. It doesn't need to be one direction.

There is a famous algorithm called [Hindley-Milner](https://web.archive.org/web/20090101030825/http://www.codecommit.com/blog/scala/what-is-hindley-milner-and-why-is-it-cool) type inference, but it's not really an idea that deserves the inventor's names. If you think about "how to fill omitted type annotations", you will end up in the same idea.

# Type sets

In order to represent possible types that each node can have, we need to define such a data structure. The most naive way to do it is to make a set of flags like this:

```rust
pub struct TypeSet {
    pub i32: bool,
    pub i64: bool,
    pub f32: bool,
    pub f64: bool,
    pub void: bool,
    pub string: bool,
}
```

Note that we have `void` as a possible flag, because it is a valid type as a returned type of a function.

In this way, we can say `TypeSet::Any` by setting all flags to true.

However, it's not so simple.

## Challenges in TypeSet

It works for simple languages, but as soon as you introduce structured types (e.g. arrays, tuples and structs), it will fail to scale. Imagine you introduced an array type to the language (which you would most likely need in practical languages). You may add a flag like this, which contains the inner type (note that you need to wrap it in a `Box` to avoid infinite sized struct):

```rust
pub struct TypeSet {
	// ...
    pub array: Option<Box<TypeSet>>,
}
```

But this is not sufficient, because it can represent only one kind of array. If a given node in AST may have 2 different array types, this `TypeSet` cannot represent it. Then, is the solution to have array of types?

```rust
pub struct TypeSet {
	// ...
	pub arrays: Vec<TypeSet>,
}
```

Well, not really, because if you try to represent `Any` type, it will explode to infinite sized struct. `arrays` must contain a set of all possible types, including the `arrays` that contains all possible types.

Therefore, we need to treat `Any` type specially.

```rust
#[derive(Default, Debug, Clone, PartialEq, Eq)]
pub enum TypeSet {
    /// "Any" type set is used to avoid infinite recursion of nested array types.
    #[default]
    Any,
    Set(TypeSetFlags),
}
```

You may think of it as a terminal node if a nested type has `Any` in the node.

## Annotating omitted types

When the source code has type annotation omitted, it should translate to `Any` type in the AST. It is pretty simple if you use `nom`.

```rust
pub(crate) fn type_spec(input: Span) -> IResult<Span, TypeDecl> {
    let (r, type_) = opt(delimited(ws(char(':')), type_decl, multispace0))(input)?;
    Ok((r, type_.unwrap_or(TypeDecl::Any)))
}
```

If you have a numeric literal, it's not `Any`, but it can be any of the numeric types. I happened to separate integer and float types in literals, so they will have different initial types. However, integer can be either `i32` or `i64`, and float can be either `f32` or `f64`, so there is still an ambiguity that needs to be resolved.

```rust
fn decimal_value(i: Span) -> IResult<Span, (Value, Span)> {
    let (r, v) = recognize(pair(opt(one_of("+-")), decimal))(i)?;
    let parsed = v.parse().map_err(/* ... */)?;
    Ok((r, (Value::I64(parsed), v)))
}

fn float_value(i: Span) -> IResult<Span, (Value, Span)> {
    let (r, v) = float(i)?;
    let parsed = v.parse().map_err(/* ... */)?;
    Ok((r, (Value::F64(parsed), v)))
}

fn double_expr(input: Span) -> IResult<Span, Expression> {
    let (r, (value, value_span)) = alt((float_value, decimal_value))(input)?;
    let ts = match value {
        Value::I64(_) => TypeSet::int(),
        _ => TypeSet::float(),
    };
    Ok((
        r,
        Expression::new(ExprEnum::NumLiteral(value, ts), value_span),
    ))
}
```

It's difficult to comprehend the code, but you can think that decimal types yields this `TypeSet`

```rust
pub struct TypeSet {
    i32: true,
    i64: true,
    ..TypeSet::default()
}

```

and float yields this:

```rust
pub struct TypeSet {
    f32: true,
    f64: true,
    ..TypeSet::default()
}
```

## Storing variable types

The types can propagate through variables, and the AST itself doesn't know that. For example, in the code below, the type of `s` should resolve to `str` and `i` for `i32`, but their order is mixed.

```
var s;
var i;
s = "str";
i = 0i32;
```

So we need to keep track of types for each local variable. We can reuse the variables table in the `TypeCheckerContext`.

```rust
pub struct TypeCheckContext<'src, 'native, 'ctx> {
    /// Variables table for type checking.
    variables: HashMap<&'src str, TypeSet>,
    // ...
}
```

## Scanning AST forward

Now that the AST has built, it's time to resolve ambiguities (types with multiple possibilities). If we could not figure out one possible type for all nodes, it is a type error. The failure can be 0 possible types or more than 1. The former is incompatible types and the latter is ambiguous types.

We can come up with a strategy to apply these constraints. In Hindley-Milner type inference, you would build a set of constraints (type annotations that are related with AST) and resolve them, but we can go with a simpler approach: just scan the tree.

In fact, it is very similar to type checker that we have implemented before. It is a natural extension to the type checker, except that it can modify the AST itself.

When we see `VarDecl` node in scanning the AST forward, we can store the type into `TypeCheckerContext::variables`. This information will be used later in the reverse pass.

## Scanning AST in reverse

As I mentioned in the beginning, type inference can propagate in reverse, meaning the use of value _later_ can determine the type _before_. We can simply traverse the tree in reverse.

## Assignment operators and lvalues

The forward and reverse 2-pass scanning works pretty well, but there is one issue. If the left hand side of an assignment is a complex expression, like array indexing, the type propagation won't flow in one direction.

For example, in the code below, we want to constrain the elements of the array `a` to be an integer.

```
a[0] = 1;
```

However, if we traverse the AST forward, it will scan the AST from inner parentheses below, so it cannot "go back" and apply the type constraint.

```
((a)[0]) = 1
```

It may not seem a big issue until you realize that array indexing can be nested:

```
a[0][1] = 1;
```

or mixed with other expressions that yields lvalues.

```
f().a.0[1] = 1;
```

Revese pass won't be able to fix it either, because it can't determine the type of right hand side:

```
a[0] = 1 + 2;
```

The solution is to define a special method to traverse lvalue, which yields a path to the lvalue, not the actual value of it (rvalue).

```rust
enum VarRef<'src> {
    Variable(&'src str),
    Array(Box<VarRef<'src>>),
    Tuple(Box<VarRef<'src>>, usize),
}

fn forward_lvalue<'src, 'b, 'native>(
    ex: &'b Expression<'src>,
    ctx: &mut TypeCheckContext<'src, 'native, '_>,
) -> Result<Option<(VarRef<'src>, TypeSet)>, String>;
```

The `VarRef` type works as a path to the variable, because it will be used to constrain the type in the variables table later.

## Type inference among functions

If you infer function parameter types by its use from other functions, it can get more complicated. It's not just forward/reverse scanning anymore, because functions can be called in arbitrary order, including each other. If you imagine a dependency graph, it is a graph with cycles (recursive calls).

I think this is the moment we would need Hindley-Milner type inference to extract constraints first and resolve them as a whole. However, we still have issues how to reflect it back to AST, because there is no easy way to identify which type constraint came from which part of the AST.

In Rust, `Rc<RefCell<_>>` can represent mutable shared references to the same node, so the type resolver can have copies of them, but it's not a great solution. I would like to try array buffer and node indices as pointers, because the AST will only ever grow and never shrink, so we can easily apply a bump allocator.

Another approach is to sort dependency graph with topological sorting, so you can infer the dependents before dependers, but again, it won't work with cycles.

## Optimizations

Now that we have basic working implementation of type inference, it's time to think about possible optimizations.

First, do we really even need the ability to represent arbitrary set of types? This ability can significantly reduce space efficiency. In fact, we have seen that we need special representation for `Any` type to avoid infinite sized data structure.

The only cases that a node can have multiple possible types are:
* the annotation is omitted so `Any` is assigned or
* a numeric literal having `i32`, `i64`, `f32` or `f64`.
If there are multiple possible types other than that, it is already an error, because the code is trying to assign a value of type with incompatible sets. So we can fail early by returning without actually constructing `TypeSet` that contains multiple possibilities.

Therefore, we can simplify the `TypeSetFlags` a bit, by having only one or zero type for an array.

```rust
#[derive(Default, Debug, Clone, PartialEq, Eq)]
pub struct TypeSetFlags {
    pub i32: bool,
    pub i64: bool,
    pub f32: bool,
    pub f64: bool,
    pub void: bool,
    pub string: bool,
    pub array: Option<Box<TypeSet>>,
}
```

This simplifies the implementation a lot and probably helps speed, but it relies on the possible types in language specification. For example, if the language supports omitted types in certain parts of the type declaration syntax (like Rust), you need a data structure that can represent it. A hypothetical syntax below has underscore `_` as the placeholder of "things to be inferred".

```
var a: [_; 3];
var b: [i32; _] = [1, 2, 3];
```
