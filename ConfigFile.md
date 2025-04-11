# Config File

You may specify options for best-behavior in a config file. By default, best-behavior will look
for a file called `best.config.(js|cjs|mjs|ts|mts)` in the current working directory.
Alternatively, a config file location may be specified via the `--config` CLI option.

The config file should have one default export of the type `BestBehaviorConfig`:

```
interface BestBehaviorConfig {

  // Customize the Playwright Browser
  browser?: PlaywrightBrowserGenerator

  // Customize the Playwright Browser Context
  browserContext?: PlaywrightBrowserContextGenerator

  // Specify behavior files
  behaviorGlobs?: Array<string>

  // Specify behaviors to run in the browser
  browserBehaviors?: BrowserBehaviorOptions

  // Specify a context that defines init and teardown
  // functions for the validation run. The context value
  // must be JSON-serializable for use with browser-based
  // behaviors and when validating behaviors in
  // parallel. (See below)
  context?: Context<any>

  // Validate behaviors in parallel
  parallel?: boolean

  // Stop test suite on first failure
  failFast?: boolean

  // Specify whether to collect code coverage data
  collectCoverage?: boolean

  // Provide a custom CoverageReporter
  coverageReporter?: CoverageReporter

  // Path to vite config file (relative to working dir)
  viteConfig?: string

  // Provide a custom Reporter (see below)
  reporter?: Reporter

  // Specify the order to be used in validating behaviors (see below)
  orderType?: OrderType

  // Provide a custom Logger (see below)
  logger?: Logger

}

type PlaywrightBrowserGenerator =
  (showBrowser: boolean) => Promise<Browser>

export type PlaywrightBrowserContextGenerator =
  (browser: Browser, localServerURL?: string) => Promise<BrowserContext>

interface BrowserBehaviorOptions {
  globs?: Array<string>
  html?: string
}
```

Use the `defineConfig` function to make specifying and exporting the config easy:

```
import { firefox } from "playwright"
import { defineConfig } from "best-behavior/run"

export default defineConfig({
  behaviorGlobs: [
    "./behaviors/**/*.behavior.ts`
  ],
  browser: (showBrowser) => firefox.launch({ headless: !showBrowser })
})
```

Use a config file to do custom configuration of the Playwright `Browser` or the default
Playwright `BrowserContext`. You can also use a config to supply a `Context<any>` that
defines setup or teardown logic for the validation run, a custom `Logger`,
a custom `CoverageReporter`, a custom `Reporter`, or a custom `OrderProvider`.


### Specifying a Context for the Validation Run

Sometimes you may need to do some setup or teardown logic for the validation
run as a whole. For example, if you need to start the application at the
beginning of some end-to-end tests, and tear it down after they have completed.

You may specify a `Context<T>` via the config file that defines 'global' setup
and teardown logic for the validation run as a whole. The `init` function of
this context will be called once before any behaviors are validated. If the `init`
function returns a value, that value will be available to examples via the
`runContext()` function, which generates a `Context<T>`. After all behaviors
have been validated or skipped, the `teardown` function of the context will be
called once (if it exists).

It can be helpful to use a `Context` defined via the config file to pass
runtime parameters to examples. You can use `useWithContext` to generate
a function that provides the initialized context value to other contexts
like so:

```
const useRunAttributes = useWithContext({
  runAttributes: runContext()
})

const myContext = useRunAttributes({
  init: ({ runAttributes }) => new TestApp(runAttributes)
})
```

Note that if you call `runContext()` in behaviors that are running in
the browser or in behaviors that are being validated in parallel, the value
of the context must be JSON-serializable.


### Specifying OrderType

By default, behaviors, examples, and effects are all evaluated in random order.
A seed is printed out by the default reporter which can be used with the
`--seed` flag from the command line to run again with a previous ordering.

You may override the default ordering by specifying an `OrderType` explicitly,
using functions from the `best-behavior/run` module.

Use the `randomOrder(seed: string)` function 
to specify a random ordering. Use the `defaultOrder()` function to specify that
behaviors, examples, and effects should be run in the order encountered.


### Custom CoverageReporter

Learn more about [code coverage and how to customize it](Coverage).


### Custom Reporter

Provide a custom reporter by implementing the `Reporter` interface:

```
interface Failure {
  message?: string
  operator?: string
  expected?: any
  actual?: any
  stack?: string
}

interface ValidClaim {
  type: "valid-claim"
  description: string
  durationInMillis?: number
  subsumedResults: Array<ClaimResult>
}

interface SkippedClaim {
  type: "skipped-claim"
  description: string
  durationInMillis?: number
  subsumedResults: Array<ClaimResult>
}

interface InvalidClaim {
  type: "invalid-claim"
  description: string
  durationInMillis?: number
  error: Failure
  subsumedResults: Array<ClaimResult>
}

type ClaimResult = ValidClaim | InvalidClaim | SkippedClaim

interface Reporter {
  start(orderDescription: string): void
  end(summary: Summary): void
  terminate(error: Failure): void

  startBehavior(description: string): void
  endBehavior(): void

  startExample(description?: string): void
  endExample(): void

  startScript(location: string): void
  endScript(): void

  recordPresupposition(result: ClaimResult): void
  recordAction(result: ClaimResult): void
  recordObservation(result: ClaimResult): void
}
```


### Custom Logger

The Logger provides the mechanism by which best-behavior writes output of all kinds.
By default, output is written to the console, but you can customize that by providing
an object that implements the `Logger` interface.

```
interface Logger {
  info(line: string, source?: string): void
  error(error: string, source?: string): void
}
```

Best-Behavior provides an implementation of `Logger` that writes to the console, which
you can configure to ignore certain log messages. Use the `consoleLogger` from `best-behavior/run`
and provide an optional array of RegExp expressions. Log messages that match one of the
provided expressions will be ignored.

```
defineConfig({
  logger: consoleLogger({
    ignore: [
      /React DevTools/
    ]
  })
})
```