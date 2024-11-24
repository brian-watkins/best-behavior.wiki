# Code Coverage

Best-behavior uses
[monocart-coverage-reports](https://www.npmjs.com/package/monocart-coverage-reports)
to produce code coverage reports, by default. So, if you want to use the default code
coverage capability, you will need to install monocart-coverage-reports:

```
$ npm install --save-dev monocart-coverage-reports
```

Enable code coverage by passing the `--coverage` flag to the `best` cli.

By default, code coverage metrics will be collected for all code exercised in the browser
or in Node, and a report will be generated using monocart-coverage-reports. You can configure
monocart-coverage-reports in two ways:

1. Create a monocart-coverage-reports config file. See the monocart-coverage-reports package
for more details on the filename and contents. Best-behavior will pick up this config file
automatically.

2. In your best-behavior config file, create an instance of
`MonocartCoverageReporter` and pass the configuration to the constructor:
  ```
  import { defineConfig } from "best-behavior/run"
  import { MonocartCoverageReporter } from "best-behavior/coverage"

  export default defineConfig({
    behaviorGlobs: [
      "./behaviors/**/*.behavior.ts`
    ],
    collectCoverage: true,
    coverageReporter: new MonocartCoverageReporter({ ...<monocart config> })
  })
  ```

Note: For best results with code coverage, use a version of Node >= 22.8. This will
ensure that code coverage for modules exercised both in node and the browser can be
properly merged.

You can override the default code coverage capability by providing an object
that conforms to the `CoverageReporter` interface via the best-behavior config
file `coverageReporter` attribute.

```
interface CoverageReporter {
  start(): Promise<void>
  recordData(coverageData: Array<V8CoverageData>): Promise<void>
  end(): Promise<void>
}
```

where `V8CoverageData` is coverage data in the format produced by Playwright
when calling the `page.coverage.stopJSCoverage()` function.

For example, if you need coverage data in Istanbul format, then you could write
a custom `CoverageReporter` that uses [v8-to-istanbul](https://www.npmjs.com/package/v8-to-istanbul)
to transform the `V8CoverageData`, save it to a file, and then generate
reports with `nyc`. 

Note that when validating behaviors in parallel, the `CoverageReporter` will have its
`start` and `end` methods called on the main thread and on each worker thread. You can
use the `isMainThread` property from the node `worker_threads` module to determine
which thread is calling the function.