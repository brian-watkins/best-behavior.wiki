# Domain Language

`Documentation` is composed of a set of `Behaviors`, which are
evaluated in random order (by default). If all `Behaviors` are
valid, then the `Documentation` is valid, otherwise it is invalid.

A `Behavior` has a description and one or more `Examples`, which
are evaluated in random order (by default). If all `Examples`
are valid, then the `Behavior` is valid, otherwise it is invalid.

An `Example` may have a `Context`, which provides a value.
An `Example` may have a description.
An `Example` must have at least one `Script`.

A `Script` is a sequence of claims. 

A claim has a description and a function that will be evaluated.
If a `Context` is defined, the first argument of the function will
be the value provided by the `Context`. If the function associated
with a claim is evaluated without any exceptions, then the claim
is valid, otherwise it is invalid.

There are three types of claims -- `Facts`, `Steps`, and `Effects` --
which compose a `Script`.

First, a `Script` supposes that zero or more `Facts` are valid.
Then, it performs zero or more `Steps`.
Finally, it observes zero or more `Effects`.

`Facts` and `Steps` are executed in the order provided.
`Effects` are executed in random order (by default).

If a `Fact` is invalid, then the `Example` is invalid and the
remaining claims in the `Script` are skipped.

If a `Step` is invalid, then the `Example` is invalid and the
remaining claims in the `Script` are skipped.

If an `Effect` is invalid, then the `Example` is invalid,
but, nevertheless, an attempt is made to observe the remaining `Effects`.

An `Example` may have more than one `Script`. The `Scripts` are
executed in order so long as no claims are invalid. If an invalid
claim is encountered, then any remaining `Scripts` are skipped.

An `Example` is valid if all claims in all `Scripts` are valid,
otherwise it is invalid.

If any `Example` or `Behavior` is skipped, then the `Documentation`
is invalid.