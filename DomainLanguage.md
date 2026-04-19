# Domain Language

`Documentation` is composed of a set of `Behaviors`, which are
evaluated in random order (by default). If all `Behaviors` are
valid, then the `Documentation` is valid, otherwise it is invalid.

A `Behavior` has a description and one or more `Examples`, which
are evaluated in random order (by default). If all `Examples`
are valid, then the `Behavior` is valid, otherwise it is invalid.

An `Example` may have a `Context`, which provides a value.

A `Context` is best thought of as the subject under test. In complex cases, the
`Context` might be a wrapper around the subject under test which exposes various
functions to make it easy to control and observe the subject. For example, the
Context might be a Page Object, when following the page object model for browser
based testing.

An `Example` may also have a description.

An `Example` must have at least one `Script`.

A `Script` is a sequence of claims. 

A claim has a description and a function that will be evaluated.
If a `Context` is defined, the first argument of the function will
be the value provided by the `Context`. A claim is evaluated by
executing its associated function, which may cause side effects
(by configuring the environment or acting upon the subject under
test). In any case, if an exception is thrown when the function
is executed, then the claim is invalid, otherwise it is valid.

There are three types of claims -- `Facts`, `Steps`, and `Effects` --
which compose a `Script`.
- `Facts` describe the presuppositions that must be true for the example to be
valid. 
- `Steps` describe actions that are taken to exercise the subject under
test. 
- `Effects` describe changes in the subject or the environment that are
expected to be the observable results of performing the `Steps`.

Each `Script` provides an order by which its claims are evaluated:

1. Any `Facts` are evaluated in the order provided.
2. Any `Steps` are evaluated in the order provided.
3. Any `Effects` are evaluated in random order (by default).

If a `Fact` is invalid, then the `Example` is invalid and the remaining
claims in the `Script` are skipped.

If a `Step` is invalid, then the `Example` is invalid and the remaining
claims in the `Script` are skipped.

If an `Effect` is invalid, then the `Example` is invalid, but,
nevertheless, an attempt is made to evaluate the remaining `Effects`.

An `Example` may have more than one `Script`. If all the claims
in a `Script` are valid, then the claims in the next `Script` will
be evaluated, until there are no more `Scripts`. If an invalid claim
is encountered, then any remaining `Scripts` are skipped.

An `Example` is valid if all claims in all `Scripts` are valid,
otherwise it is invalid.

If any `Example` or `Behavior` is skipped, then the `Documentation`
is invalid.