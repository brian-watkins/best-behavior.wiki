# Config File

You may specify options for best-behavior in a config file. By default, best-behavior will look
for a file called `best.config.(js|cjs|mjs|ts|mts)` in the current working directory.
Alternatively, a config file location may be specified via the `--config` CLI option.

The config file should have one default export of the type `BestBehaviorConfig`:

```
interface BestBehaviorConfig {
  browser?: PlaywrightBrowserGenerator
  context?: PlaywrightBrowserContextGenerator
  behaviorGlobs?: Array<string>
  browserBehaviors?: BrowserBehaviorOptions
  failFast?: boolean
  collectCoverage?: boolean
  coverageReporter?: CoverageReporter
  viteConfig?: string
  reporter?: Reporter
  orderProvider?: OrderProvider
  logger?: Logger
}

interface BrowserBehaviorOptions {
  globs?: Array<string>
  html?: string
}
```

Use the `defineConfig` function to make specifying and exporting the config easy:

```
import { firefox } from "playwright"
import { defineConfig } from "best-behavior/config"

export default defineConfig({
  behaviorGlobs: [
    "./behaviors/**/*.behavior.ts`
  ],
  browser: (showBrowser) => firefox.launch({ headless: !showBrowser })
})
```

Use a config file to do custom configuration of the Playwright `Browser` or the default
Playwright `BrowserContext`. You can also use a config to supply a `Logger`, a custom
`CoverageReporter`, or a custom esbehavior `Reporter` or `OrderProvider`.
