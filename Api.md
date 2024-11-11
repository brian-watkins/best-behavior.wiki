# JS API

Instead of using the `best` CLI, you can run behaviors via a script that invokes
the `run` function from the `best-behavior/run` module. This can be useful if you
need to provide a custom `CoverageReporter`, `Reporter`, `OrderProvider`, or
`Logger` -- or if you need to do something before or after behaviors are run.


### run

```
run(config: RunConfig): Promise<RunResult>
```

Use this function to validate behaviors according to the specific `RunConfig`.


### RunResult

```
enum RunResult {
  OK,
  NO_BEHAVIORS_FOUND,
  ERROR,
  NOT_OK
}
```

A run is `OK` if after successfully running the behaviors, all behaviors were
found to be valid. A run is `NOT_OK` if some behaviors were skipped or invalid.


### RunConfig

```
interface RunConfig {
  
  // path to best-behavior config file relative to working dir
  config?: string

  // Specify behavior files
  behaviorGlobs?: Array<string>

  // Specify a regex to filter behavior files
  behaviorFilter?: string

  // Specify behaviors to run in the browser
  browserBehaviors?: BrowserBehaviorOptions

  // Specify whether to collect code coverage data
  collectCoverage?: boolean

  // Provide a custom CoverageReporter
  coverageReporter?: CoverageReporter

  // Specify whether to terminate the test run after the first failure
  failFast?: boolean

  // Specify whether to only run examples or behaviors that are picked
  runPickedOnly?: boolean

  // Specify path to the vite config, relative to the working dir
  viteConfig?: string

  // Specify whether to show the browser
  showBrowser?: boolean

  // Provide a custom Reporter
  reporter?: Reporter

  // Provide a custom OrderProvider
  orderProvider?: OrderProvider

  // Provide a custom Logger
  logger?: Logger

}
```

The `RunConfig` closely follows the general best-behavior config file format.
For more on `BrowserBehaviorOptions`, `Reporter`, `OrderProvider`, and `Logger`
see the [config file documentation](ConfigFile).

For more on `CoverageReporter` see the [code coverage documentation](Coverage).