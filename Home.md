# Best Behavior

Best-behavior is a domain-specific language for writing *executable documentation*
and a command line tool that can validate all the claims made in that
documentation (i.e. "tests") in Node or a real web browser.

## Getting Started

Best-behavior works best with Typescript. Note that best-behavior is an
ECMAScript module with defined package exports. So, you'll need to
[configure typescript to use a `moduleResolution` algorithm
that supports this](https://www.typescriptlang.org/tsconfig/#moduleResolution).

Best-behavior uses [Vite](https://vitejs.dev) and
[Playwright](https://playwright.dev). These are all peer dependencies of
best-behavior so you can install them explicitly in order to control their
versions.

In addition, best-behavior requires a matcher library. We recommend installing
[great-expectations](https://www.npmjs.com/package/great-expectations) for this purpose.

```
$ npm install --save-dev best-behavior great-expectations vite playwright
```

## Writing a Behavior

Let's write a simple behavior.

```
import { behavior, example, effect } from "best-behavior"
import { expect, is, stringContaining } from "great-expectations"

export default behavior("My first behavior", [

  example()
    .description("My first example")
    .script({
      observe: [
        effect("it works", () => {
          expect("funny", is(stringContaining("fun")))
        })
      ]
    })

])
```

Each of your test files should be structured like the example here, with a default
export of a `Behavior`.

[Learn more about writing behaviors](WritingBehaviors).

[Read an overview of the domain language](DomainLanguage).

To validate this behavior, use the `best` cli and provide a glob that
matches the file. So suppose you save the file as `./behaviors/fun.behavior.ts`, you
could run the file, like so:

```
$ best --behaviors './behaviors/**/*.behavior.ts'
```

[Learn more about the cli](Cli).

Use a config file for capturing common cli flags or for more advanced customization
of best-behavior. [Learn more about the best-behavior config file](ConfigFile).

Best-Behavior can also be run via a script.
[Learn more about the best-behavior JS API](Api).

## Running Tests in a Web Browser

By default, best-behavior will run tests in Node. However, if you are building a
browser-based application, you should run your tests in a real web browser so that
you are confident your code will work where it runs in production.

Best-Behavior makes it easy to use a real web browser during your tests, via Playwright.
For example, you can run all test files inside a browser environment with the
following command.

```
$ best --behaviors './behaviors/**/*.behavior.ts'
       --runInBrowser '**/*'
```

[Learn more about using a web browser during your tests](Browser).