# JS API

Instead of using the `best` CLI, you can run behaviors via a script that invokes
the `validateBehaviors` function from the `best-behavior/run` module. This can be
useful if you need to do something before or after behaviors are run.


### validateBehaviors

```
validateBehaviors(config: ValidationRunOptions): Promise<ValidationRunResult>
```

Use this function to validate behaviors according to the specific `ValidationRunOptions`.


### RunResult

```
enum ValidationRunResult {
  OK,
  NO_BEHAVIORS_FOUND,
  ERROR,
  NOT_OK
}
```

A run is `OK` if after successfully running the behaviors, all behaviors were
found to be valid. A run is `NOT_OK` if some behaviors were skipped or invalid.


### ValidationRunOptions

```
interface ValidationRunOptions {
  
  // path to best-behavior config file relative to working dir
  configFile?: string

  // Specify behavior files
  behaviorGlobs?: Array<string>

  // Specify a regex to filter behavior files
  behaviorFilter?: string

  // Specify behaviors to run in the browser
  browserBehaviors?: BrowserBehaviorOptions

  // Validate behaviors in parallel
  parallel?: boolean

  // Specify whether to terminate the test run after the first failure
  failFast?: boolean

  // Specify whether to only run examples or behaviors that are picked
  runPickedOnly?: boolean

  // Specify path to the vite config, relative to the working dir
  viteConfig?: string

  // Specify whether to show the browser
  showBrowser?: boolean

  // Specify the order to be used in validating behaviors
  orderType?: OrderType

  // Specify whether to collect code coverage data
  collectCoverage?: boolean

}
```

The `ValidationRunOptions` closely follows the general best-behavior config file format.
For more on `BrowserBehaviorOptions` and `OrderType`
see the [config file documentation](ConfigFile).
