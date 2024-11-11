# JS API

Instead of using the `best` CLI, you can run behaviors via a script that invokes
the `run` function programmatically. This can be useful if you need to provide
a custom `CoverageReporter`, `Reporter`, `OrderProvider`, or `Logger` -- or if you
need to do something before or after behaviors are run.

#### best-behavior/run

#### run

```
run(args: RunArguments): Promise<RunResult>
```

#### RunResult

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

#### RunArguments

```
interface RunArguments {
  config?: string // path to config relative to working dir
  behaviorGlobs?: Array<string>
  behaviorFilter?: string // regex to filter behaviors
  browserBehaviors?: BrowserBehaviorOptions
  collectCoverage?: boolean
  coverageReporter?: CoverageReporter
  failFast?: boolean
  runPickedOnly?: boolean
  viteConfig?: string // relative to working dir
  showBrowser?: boolean
  reporter?: Reporter
  orderProvider?: OrderProvider
  logger?: Logger
}
```

The `RunArguments` closely follows the general best-behavior config file format.
For more on `BrowserBehaviorOptions`, `Reporter`, `OrderProvider`, and `Logger`
see the [config file documentation](ConfigFile).

For more on `CoverageReporter` see the [code coverage documentation](Coverage).