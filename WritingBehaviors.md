# Writing Behaviors

Best-Behavior is a test framework that provides a domain specific language for
writing _executable documentation_. A best-behavior test suite is divided up
into _behaviors_, each of which is illustrated by a list of _examples_. Each
example is defined by one or more _scripts_, and each script has three parts:

1. Suppose some _facts_ are true
2. Perform some _steps_
3. Observe some _effects_

This DSL provides a consistent scaffold for each example and when combined with
appropriate descriptions, makes it easy to understand what an example is trying
to show.

This guide will show you how to write esbehavior behaviors, one step at a time.

In addition, you can read an [overview of the domain language](DomainLanguage).

### The Simplest Example

Let's consider the simplest example, with a script that describes a single
_effect_ we expect to _observe_.

```
import { behavior, example, effect } from "best-behavior"
import { expect, is, equalTo } from "great-expectations"
import { CustomSet } from "../src/customSet.js"

export default behavior("Custom Set", [

  example()
    .description("a new set")
    .script({
      observe: [
        effect("a new set is empty", () => {
          const set = new CustomSet()
          expect(set.size(), is(equalTo(0)))
        })
      ]
    })

])
```

Notice that each example can have one or more effects that we expect to observe.
Each effect should describe one thing, and should have a clear human-readable
description, which will be output when the test runs.

### Pick or Skip Examples

Your test suite will have many behaviors and each behavior will have many
examples. To run particular examples only, run best-behavior with the `--picked`
flag and use the `pick` function to identify which examples to run:

```
export default behavior("Custom Set", [

  (m) => m.pick() && example()
    .description("a new set")
    .script({
      observe: [
        effect("a new set is empty", () => {
          const set = new CustomSet()
          expect(set.size(), is(equalTo(0)))
        })
      ]
    })

])
```

To skip an example, use the `skip` function:

```
export default behavior("Custom Set", [

  (m) => m.skip() && example()
    .description("a new set")
    .script({
      observe: [
        effect("a new set is empty", () => {
          const set = new CustomSet()
          expect(set.size(), is(equalTo(0)))
        })
      ]
    })

])
```

Note that if any examples are skipped, best-behavior will consider this a failed
test run and terminate with a non-zero exit code.

You can also pick or skip behaviors by using the same syntax applied at the
behavior level.

### A script with steps

Most examples will involve some actions that must take place before the expected
effects will be observed. In esbehavior, these actions are defined using the
`step` function.

```
import { behavior, example, effect, step } from "best-behavior"
import { expect, is, equalTo } from "great-expectations"
import { CustomSet } from "../src/customSet.js"

const set = new CustomSet()

export default behavior("Custom Set", [

  example()
    .description("adding elements")
    .script({
      perform: [
        step("add an element", () => {
          set.add("1")
        }),
        step("add another element", () => {
          set.add("2")
        })
      ],
      observe: [
        effect("it has the correct size", () => {
          expect(set.size(), is(equalTo(2)))
        }),
        effect("it contains the elements", () => {
          expect(set.contains("1"), is(equalTo(true)))
          expect(set.contains("2"), is(equalTo(true)))
        })
      ]
    })

])
```

Steps always run in the order they are given; effects run in a random order (by
default) after all the steps are completed. Steps can contain assertions, if it
makes sense, and the test will fail if there is an exception inside a step --
just as it would if there is an exception inside an effect.

If you run this behavior, you'll notice that the descriptions for the behavior,
example, steps, and effects are all printed to the console. In this way,
best-behavior allows you to generate a human-readable specification that you
could share with others.

Once there are several steps or effects in an example, you may find that you'd
like to group these with a label in order to explain their significance. You can
use the `procedure` function to group an array of steps and apply a label; use
the `outcome` function to do the same thing with an array of effects. These
functions only affect how the test output is displayed on the console.

### An Example with a Context

There is one major problem with our example so far. The subject under test in
this case is the module-scoped variable `set`. As our example runs, this object
will be updated and it will maintain its state, which could cause other examples
to operate under unexpected conditions. Indeed, best-behavior will execute
examples in random order (by default) so we should not count on the examples
running in any specific order.

In best-behavior, use a `Context` to create and set up (and optionally teardown)
an isolated instance of the subject under test.

A context is an object that conforms to this interface:

```
interface Context<T> {
  init: () => T | Promise<T>
  teardown?: (context: T) => void | Promise<void>
}
```

The `init` method is called at the start of the example, and the generated value
is passed to each claim that's part of the script. No matter what happens during
the script, if the `teardown` method is defined, it will be called at the end of
the example. If the `init` method or the `teardown` method fails, then the
validation run will be terminated with an error. The value of the context (the
result of the `init` function) is passed as an argument to the function
associated with each step and effect.

Let's update our previous example to use a context that provides a new
CustomSet.

```
import { behavior, example, effect, step } from "best-behavior"
import { expect, is, equalTo } from "great-expectations"
import { CustomSet } from "../src/customSet.js"

const customSetContext = {
  init: () => new CustomSet()
}

export default behavior("Custom Set", [

  example(customSetContext)
    .description("adding elements")
    .script({
      perform: [
        step("add an element", (set) => {
          set.add("1")
        }),
        step("add another element", (set) => {
          set.add("2")
        })
      ],
      observe: [
        effect("it has the correct size", (set) => {
          expect(set.size(), is(equalTo(2)))
        }),
        effect("it contains the elements", (set) => {
          expect(set.contains("1"), is(equalTo(true)))
          expect(set.contains("2"), is(equalTo(true)))
        })
      ]
    })

])
```

Now, each example that uses our new `customSetContext` will get a new instance
of `CustomSet` to work with. Notice that each step and effect gets a reference
to the newly created CustomSet via the first argument of its associated
function.

Each example should be considered as an isolated unit that exercises the code
under test independently. Examples are, by default, run in random order in an
attempt to ensure that this is the case. And, for this reason, examples should
never share state. Instead, examples that share the same setup or teardown logic
should simply use the same _context_.

### Describing Presuppositions

Use a `Context` to create and teardown the subject under test. Contexts should
be general and reusable across many examples. Often, however, an example will
need more specific setup. You can specify _facts_ as part of your script to
describe conditions that are specific to an example. For example:

```
import { behavior, example, effect, fact, step } from "best-behavior"
import { expect, is, equalTo } from "great-expectations"
import { CustomSet } from "../src/customSet.js"

const customSetContext = {
  init: () => new CustomSet()
}

export default behavior("Custom Set", [

  example(customSetContext)
    .description("removing elements")
    .script({
      suppose: [
        fact("the set has three elements", (set) => {
          set.add("1")
          set.add("2")
          set.add("3")
        })
      ]
      perform: [
        step("an element is removed", (set) => {
          set.remove("2")
        })
      ],
      observe: [
        effect("the size decreases by 1", (set) => {
          expect(set.size(), is(equalTo(2)))
        }),
        effect("it does not contain the removed element", (set) => {
          expect(set.contains("2"), is(equalTo(false)))
        }),
        effect("it still contains the other elements", (set) => {
          expect(set.contains("1"), is(equalTo(true)))
          expect(set.contains("3"), is(equalTo(true)))
        })
      ]
    })

])
```

Facts, like steps, run in the order they are listed, and all the facts must
complete successfully before any steps are run. Facts may contain assertions, if
it makes sense, but in any case if a fact throws an error, the test suite run
will stop with an error. Like both steps and effects, the function associated
with each fact will receive the value of the context as its first argument.

You can also group an array of facts under a label for cleaner output using the
`situation` function.

### An Example with Multiple Scripts

Sometimes, an example might involve performing some steps, observing some
effects, _and then_ performing more steps and observing more effects, etc. Chain
together scripts in one example, using `andThen`.

```
import { behavior, example, effect, fact, step } from "best-behavior"
import { expect, is, equalTo } from "great-expectations"
import { CustomSet } from "../src/customSet.js"

const customSetContext = {
  init: () => new CustomSet()
}

export default behavior("Custom Set", [

  example(customSetContext)
    .description("ignores duplicates")
    .script({
      suppose: [
        fact("the set has one element", (set) => {
          set.add("1")
        })
      ]
      observe: [
        effect("the size is 1", (set) => {
          expect(set.size(), is(equalTo(1)))
        }),
        effect("the set contains the element", (set) => {
          expect(set.contains("1"), is(equalTo(true)))
        })
      ]
    }).andThen({
      perform: [
        step("add the same element again to the set", (set) => {
          set.add("1")
        })
      ],
      observe: [
        effect("the size is still 1", (set) => {
          expect(set.size(), is(equalTo(1)))
        }),
        effect("the set still contains the element", (set) => {
          expect(set.contains("1"), is(equalTo(true)))
        })
      ]
    })

])
```

The `andThen` function just takes another script which will run after the
preceding one, if the preceding one is successful. The value of the context at
the end of the preceding script will be used in this script.

### A Behavior with a Context

If you need to do any setup or teardown for each _example_ in a behavior, you
should put this logic in a `Context` and supply it to each example. Sometimes,
however, you may find that you want to do setup or teardown operations for the
Behavior as a whole. For example, suppose there is a containerized database that
will be used by all the examples in a behavior, and suppose it is slow to start
and stop this container for each example. In this case, create a context that
starts and stops the database and wrap it with `behaviorContext`:

```
const databaseContext: Context<Database> = behaviorContext({
  init: () => return new Database(),
  teardown: (database) => database.close()
})
```

Here, `databaseContext` will be scoped to the behavior within which it is
referenced. This means that the context's `init` function will be called once,
the first time an example in a behavior references it; the `teardown` function
will be called after all examples in the behavior have been validated (or
skipped). If the context is referenced by an example in another behavior, the
process will begin again.

Use behavior contexts sparingly. The value of a behavior context is shared
across examples, which can lead to test pollution. Prefer putting setup and
teardown logic in example contexts if possible; reserve behavior contexts for
situations in which it is too costly to do setup or teardown processes on a
per-example basis.

### Contexts that depend on other contexts

Use contexts to encapsulate initialization and teardown logic for test
dependencies; each context should manage a single test dependency. When an
example depends on multiple dependencies, you can combine these into a
`ContextMap`.

Use the `contextMap` function to generate a map of dependencies that you can
then use with particular examples. For example, suppose you have a context that
starts and stops a web service used by your test, and another context that
starts and stops a database. You can combine the web service and database
contexts like so:

```
const appContext = contextMap({
  database: databaseContext(),
  webService: webServiceContext()
})
```

Then, you can use these to generate a context based on these dependencies for
your example:

```
const myExampleContext = use(appContext, {
  init: ({ database, webService }) => new TestApp(database, webService),
})

behavior("my behavior", [

  example(myExampleContext)
    .script({ ... })

])
```

The `contextMap` function takes a `Record<string, Context<any>>` and produces a
context that will provide a `Record<string, contextValue>` where the
`contextValue` is the type of the value provided by the associated context.

Best-behavior provides some built-in contexts. For example, you could use
`browserContext()` to provide a browser page for use during an example:

```
const myContext = use(browserContext(), {
  init: (broswer) => new TestApp(browser)
})
```

For complex setup and teardown logic, use the `thenSet` function on a context
map. For example, suppose we need to start our test database first, and then
pass the connection string to our web server when we start it. You can
accomplish that like so:

```
const appContext = contextMap({ database: databaseContext() })
  .thenSet("server", ({ database }) => {
    return new ServerContext(database.connectionString)
  })
```

`appContext` will then provide an object containing `database` and `server`
entried, which you can use just like any other context; best-behavior will take
care of initializing the ContextMap's contexts in the appropriate order.

### Executable Documentation

Best-Behavior asks you to structure your tests in a specific way -- in terms of
behaviors and examples -- and structure your examples in terms of scripts, with
facts, steps, and effects as small functions each with their own descriptions.
This might seem like extra work compared with other testing tools, but the
result is _executable documentation_ that is easy to read, understand, and
update as your software evolves.

### But wait, there's more!

By default, best-behavior executes behaviors and examples in Node. But often
javascript applications are run in a web browser. If your code will ultimately
run in a web browser, then you should also test it in a web browser.

[Learn more about how best-behavior makes it easy to test your code in a real web browser.](Browser)
