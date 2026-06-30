# Context in Odin

One of the interesting new languages, Odin, has an interesting feature called the context. Apparently Jai also has one. It is mainly used for local allocators and logging.

Specifically, it is defined by the language like this:

```
Context :: struct {
	allocator:              Allocator,
	temp_allocator:         Allocator,
	assertion_failure_proc: Assertion_Failure_Proc,
	logger:                 Logger,
	random_generator:       Random_Generator,

	user_ptr:   rawptr,
	user_index: int,

	// Internal use only
	_internal: rawptr,
}
```

As you can see, there are fixed set of variables that the language thinks useful. They are accessible with `context.` prefix, even if it was not explicitly passed as an argument.

It is supposed to be "pushed" to the stack with an idiom like below:

```
	c := context // copy the current scope's context

	context.user_index = 456
	{
		context.allocator = my_custom_allocator()
		context.user_index = 123
		supertramp() // the `context` for this scope is implicitly passed to `supertramp`
	}
```

It means making a temporary copy on the function's call stack. It is extremely useful for mechanisms like local memory allocators, such as arenas. It would be easily extended to a local span for the logger or such concepts.

Although I'm very intrigued, I don't like they are constrained to the language's supposed use cases.

# Generalized problem statement

The problem in general form is that we often have situations that passing the same context many times. Imagine a function `append` that concatenate 2 strings, but it also prints an error message to a logger. It would look like this:

```
fn append(a: str, b: str, logger: Logger) -> str {
    if a == "" || b == "" {
        log(logger, "a and b are both empty")
    }
    a + b
}
```

And all functions that call this append function would require this parameter.

It gets worse if there are multiple of such variables. In my case, a parser's context variables tend to be used in all related functions:

```rust
pub(crate) fn tc_expr_forward<'src, 'b, 'native>(
    e: &'b Expression<'src>,
    ctx: &mut TypeCheckContext<'src, 'native, '_>,
) -> Result<TypeSet, TypeCheckError<'src>>
where
    'native: 'src,
{
    // ...
}
```

The parameter is repeated for every related function. It encourages the programmer to write a very long function, which is usually not a good practice. If the logic requires a lot of recursive logic, like parsing or AST traversal, we can't help but splitting functions for recursion unit.

A typical solution to this is to define the logic as methods of the context.

```rust
impl TypeCheckContext<'src> {
    fn tc_expr_forward(&mut self, e: &Expression<'src>) -> Result<TypeSet, TypeCheckError<'src>>;
}
```

The good thing about this approach is that many languages support it, whether as OOP or overloading mechanics. However, it is not necessarily a "method" (an operation on the object `self`) and diverges from the mental model of the receiver as the object. Also, you cannot use mutiple context variables for different purposes in the same function, e.g. an allocator and a logger. Of course, you can abuse language features like multiple inheritance or mixins, but it gets messy quickly and ruins the point of reducing cognitive load of repeated parameters.

While my example is somewhat anecdotal, I believe this pattern shows up often in practice, and I would like to explore the possibility to provide a solution.

# Context variable declaration

In order to support context variables as first class objects, we need a way to specify them in a syntax. An obvious syntax would be something like this.

```
context c: i32 = 42;
```

It would mark a variable named `c` that is accessible without explicitly passing in an argument. Obviously, it would belong to the global namespace, so we need a way to constrain its scope.

A good approach would be to use the module as the namespace boundary.

```
mod a {
    context c: i32 = 42;

    fn use_c() -> i32 {
        c * 2
    }
}

mod b {
    fn cannot_use_c() -> i32 {
        c * 3 // would be an error with undefined identifier `c`.
    }
}
```


