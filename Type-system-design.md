As a statically typed language, we want to define formal structure of the type system.
This is an attempt to design a specification from lessons in other languages.

These type checking are not implemented yet, but I will make a grand design first
before implementing type checker.

# Scalar types

The interpreter has dynamic types internally like below.

```
pub enum Value {
    F64(f64),
    F32(f32),
    I64(i64),
    I32(i32),
    Str(String),
    Array(TypeDecl, Vec<Rc<RefCell<Value>>>),
    Ref(Rc<RefCell<Value>>),
}
```

We will provide a type declaration to bind a type to a variable, function parameters or function return values.

```
var a: i32;
fn f(i: i64) -> f64 { ... }
```

# Aggregate types

Aggregate types are those with more than one elements inside.
In the type theory, they are called product types.

First, I will summarize the overview of the various kinds of aggregate types.
Each row means if the element type is specified and each element is identified by a name.
Each column means anonymous (literal constructed) objects or type defined separately.

```
                | Anonymous    | Named         |
================|==============|===============|
Untyped &       | List         | -             |
Sequenced       |              |               |
----------------|--------------|---------------|
Homogeneously   |              |               |
typed &         | Array /      | -             |
Sequenced       | Slice        |               |
----------------|--------------|---------------|
Heterogeneously |              |               |
Typed &         | Tuple        | -             |
Sequenced       |              |               |
----------------|--------------|---------------|
Untyped &       | Dictionary   | -             |
Named           |              |               |
----------------|--------------|---------------|
Heterogeneously |              |               |
Typed &         | Anonymous    | Struct        |
Named           | Struct       |               |
```

## List

A list is an untyped sequence of objects.
It is provided to allow interoperability with Python lists, but generally
discouraged to use, because type checking won't work.

```
var l = list[1, "a", 3.14];
```

## Array

An array is a sequence type with single type allowed in the elements.
They shall be represented as contiguous block of memory, at least for elementary types,
which should be compatible with numpy arrays and is the most efficient format for the
CPU to process.

```
var a: [i32; 3] = [1, 2, 3];
```

## Multidimensional array

Multidimensional arrays are distinguished from array of arrays.
They can have only rectangular shape.
It will have a compatible internal data storage with numpy multidimensional arrays.

```
var aa: [i32; 2, 2] = [1, 2; 3, 4];
```

## Slices

Slices are ranged view to an array.
It has size of the view as the part of the value.
If the underlying array has changed, it will be visible from the slice.

```
var a: [i32; 3] = [1, 2, 3];
var s: &[i32] = &[0..2];
```

## Dynamically sized arrays

An array with its size determined at runtime.
Element access is range checked at runtime, so it has a little more overhead than fixed size arrays.
The ranges can be lower-bounded, upper-bounded or both.
An array with a wider range type can be assigned to a narrower ranged type.

```
var a: [i32; ..] = [1, 2, 3];
var b: [i32; 2..] = [1, 2, 3];
var c: [i32; ..10] = [1, 2, 3];
var c: [i32; 3..5] = [1, 2, 3, 4, 5];
a = b;
```

## Tuple

A immutable sequence of values.
The element order and types are part of the type definition, and an attempt to
assign incompatible tuples will be a compile error.

It can be used to return multiple values from a function.

```
var t = (1, "a", 3.14);
```

Tuple type can be annotated with a syntax similar to Rust.

```
var t: (i32, str, f64) = (1, "a", 3.14);
```

A tuple member can be accessed with `.0`, `.1`, ... and so on, similar to Rust.

```
var t = (1, "a", 3.14);
print(t.1); // prints "a"
```

You can also nest tuples.

```
var a = (1, (2, 3), 4);
print(a.1.1); // prints 3
```

It could be ambiguous in lexing when they are chained, e.g. `.0.1`, but so far our parser works.

## Dictionary

A dictionary is like Python dict type.
It can hold any key-value pairs that can be freely added or removed at runtime.
It is simlar to `HashMap` in Rust or `unordered_list`, but the keys and values are not
typed in order to allow interoperability with Python dict.
It is generally discouraged to use in favor of structs, because it does not offer type checking.

```
var d = dict{ "a": "b", "c": "d" };
```

## Struct

A struct is like any other language. It should not have any surprises.
Unlike Python or JavaScript, the member fields are fixed at compile time, and you can't
add a new field at runtime. It will be a compile eror if you try to access an undefined field name.

```
struct A {
  i: i32,
  s: str,
}

var a = A{ i: 123, s: "aaa" };
a.i = 321;
```

## Anonymous struct

An anonymous struct is convenient to return a set of values from a function.
It is similar to a tuple in the sense that those with same named fields and types are compatible,
i.e. assignable to each other.
But it is not compatible with a named struct with the same structure.
In other words, named structs always create "new types".

```
fn gets_many_stuff() -> { apple: i32, orange: u32, banana: f32 } {
}
```

# Sum types

I'm not sure if we want to add user-defined sum types, but at least we should have the following:

## Option type

An option type is like Rust's option or Haskell's Maybe, it can have a value or None.
Since it is very frequently used type, we will add a dedicated syntax to write a type:
prefix by a `?`.

```
fn maybe_get() -> ?i32 { ... }
```

## Result type

A Result type is like an Option, but can have error information if the result was not a success.

```
fn maybe_fail() -> !<i32, RangeError> { ... }
```

Note: Zig defines this type with a syntax like `error!u64`.
While it has more concice notation, I find it hard to read, especially when nested with Options.
I want to follow left-to-right composition rule for type declaration syntax, so you can write Result of Option as
`!<?i32, Error>` and Option of Result as `?!<i32, Error>` in easily distinguishable way.

## How to match the Option or Result type to extract the content?

TBD