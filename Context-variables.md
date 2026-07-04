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

Of course, the scope is orthogonal to the lifetime of the context variable, so the user should not necessarily mind the existence of them.

```
mod logger {
    context log_file: File;

    fn init_log() { ... }
    fn log(s: str) { ... }
}

mod some_work {
    fn main() {
        logger::init_log();
    }

    fn calc() {
        // ...
        logger::log("calc done");
    }
}
```

Note that unlike the method solution, it does not need an explicit parameter. This would make a lot of code transparent to the context variables that may be used in the libraries.

There are group of people that don't like the idea of hidden mechanism (like Zig users), but an abstraction is a way to hide ugly details. We assume we want a mechanism to hide the context from the surface.

## Accessing context variables from outside is forbidden

Unlike global variables, you cannot reference the context variables from outside, even if they are marked as public.

```
mod a {
    pub context c: i32 = 42;
}

mod b {
   use super::a::c; // Not allowed!
}
```

It is because the context may not be initialized if the function using the context is never called.
It is a tricky question when to initialize the context variables, while they are supposed to be implicit.
One thing we want for sure is that a context variable that is never used by a function should not be initialized.
I hope we can ensure this by compile time analysis by traversing the call graph.
It would be important for library codes, which would contain a lot of unused code in the final application.

Timing of initialization is also tricky. We don't want a `LazyLock` check for every function call that references the variable, but also don't want an explicit call.

One idea is to add a (potentially hidden) type parameter to the functions which context variables it uses and initializes.
The function that uses the specific context variable can only be called by a function that initializes it or uses it.

Conceptually, it would look like below (the syntax should be massaged):

```
context c: i32;

fn with_context() context(c: 42) {
    let _ = use_context(1);
}

fn without_context() {
    let _ = use_context(1); // Error: a function using context called by a function without one
}

// This function does not explicitly states that it uses a context variable, but it is
// inferred by the presence of `c`, which is declared as `context` at the toplevel.
// This syntax allows many functions to share the same context variable without repeating
// arguments and parameters, while only allows calling them with one.
fn use_context(arg: i32) -> i32 {
    c + arg
}
```

This looks very much like closures, which captures variables outside, but there is a key difference:
They have to be initialized by the calling function (marked with `context(...)`), otherwise it won't compile.
It also allows pushing context stack by calling functions with `context(...)` recursively.
It is very intuitive and closely ties to the mental model of the call stack.

The possible downside is that the programmer may use a context variable unintentionally and make it unusable from normal functions.
It may be confusing especially because it looks like captured variables in lambdas.

Another positive side is that the context variables for common applications like in Odin can be provided by a prelude, so it doesn't require compiler support specifically for the "default" context.

# Pushing context stack

So far the context is just a global variable. The goal is to use it like a stack, so that it can be used as localized allocators or loggers.

One option is to make the push operation explicit:

```
context c: i32 = 42;

fn use_c(a: i32) -> i32 {
    a + c
}

context.push(c, 24);

print(use_c(1)); // Should print 25

context.pop(c);

print(use_c(1)); // Should print 43
```

It is slightly more ergonomic than Odin's idiom, but it is still very manual. We have another stack that we subconsciously use all the time, which is the function call stack. What if we can push it like the stack, but only when we wanted? We don't want to push all the context for all the functions.

Semantically, we want something like this.

```
fn use_cc() -> i32 {
    context.push(c);
    defer context.pop(c);
    c = 100;
    // c will restore after the function is returned
}
```

We need to implement `defer` statement to make sure `context.pop` is called in early returns.

Another way is to invent a new syntax that does it automatically.

```
fn use_context() context(c) -> i32 {
    c = 100;
    ...
}
```

This is very concise and clean, but its semantics is not obvious. Also, the programmer has less control on when to push it.

However, it allows very interesting use cases:

```
fn critical_code() context(logger) -> i32 {
    set_log_level(logger, "CRITICAL");
    ...
}
```
