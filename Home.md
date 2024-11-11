# Best Behavior

Best-behavior is a test runner for the [esbehavior](https://www.npmjs.com/package/esbehavior)
test framework. Write your tests with esbehavior and use best-behavior to run them in
Node or a real web browser.

## Getting Started

Best-behavior works best with Typescript.

Best-behavior uses esbehavior as well as [Vite](https://vitejs.dev) and
[Playwright](https://playwright.dev). These are all peer dependencies of
best-behavior so you can install them explicitly in order to control their
versions.

In addition, esbehavior requires a matcher library. We recommend also installing
[great-expectations](https://www.npmjs.com/package/great-expectations) for this purpose.

```
$ npm install --save-dev best-behavior esbehavior great-expectations vite playwright
```

### Writing a Test

Let's write a simple esbehavior test.

```
import { behavior, example, effect } from "esbehavior"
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

Each of your test file should be structured like the example here, with a default
export of an esbehavior `Behavior`.

[Learn more about writing tests here.](./WritingTests.md)

To run this test with best-behavior, use the `best` cli and provide a glob that
matches the file. So suppose you save the file as `./behaviors/fun.behavior.ts`, you
could run the file, like so:

```
$ best --behaviors './behaviors/**/*.behavior.ts'
```

[Learn more about the cli here.](./Cli.md)

Use a config file for capturing common cli flags or for more advanced customization
of best-behavior. [Learn more about the best-behavior config file here.](./ConfigFile.md)

Best-behavior can also be run via a script.
[Learn more about the best-behavior JS API here.](./Api.md)

### Running Tests in a Web Browser

By default, best-behavior will run tests in Node. However, if you are building a
browser-based application, you should run your tests in a real web browser so that
you are confident your code will work where it runs in production.

Best-behavior makes it easy to use a real web browser during your tests. For example,
you can run all test files inside a browser environment with the following command.

```
$ best --behaviors './behaviors/**/*.behavior.ts'
       --runInBrowser '**/*'
```

[Learn more about using a web browser during your tests here.](./Browser.md)