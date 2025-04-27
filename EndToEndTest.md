# End-to-end Testing

When writing end to end tests, it's usually necessary to start one or more
services at the beginning of the test suite run, and shut these down at the end.
These services could include a database, the application server, other local
services etc. Using a tool like Docker compose can be helpful if you have many
dependencies, but best-behavior provides some tools to handle this kind of
complex setup and teardown.

Let's consider a particular end-to-end test suite that has these
characteristics:

1. A PostgreSQL database
2. A full-stack web application (e.g. a Next.js app)that should be configured
   via an environment variable with the database url.
3. Authentication

Our tests should exercise the application by interacting with it via a browser
page.

We will run these end-to-end tests as a standalone test suite with their own
config file. This allows us to create a global context that encapsulates the
setup and teardown logic for the database and web server, and a global browser
context that configures the base url we'll be using.

### best-behavior config file

Let's begin with the best-behavior config file:

```
import { consoleLogger, defineConfig } from "best-behavior/run"
import { appContext } from "./helpers/appContext"

export default defineConfig({
  behaviorGlobs: ["./behaviors/app/**/*.behavior.ts"],
  browserContext: async (browser) => {
    return browser.newContext({
      baseURL: "http://localhost:3000",
      storageState: "./behaviors/.browserStorageState/state.json",
    })
  },
  context: appContext(),
  logger: consoleLogger({
    ignore: [
      /Fast Refresh/,
      /React DevTools/,
      /Clerk has been loaded with development keys/
    ],
  }),
})
```

Notice a few things.

1. The `browserContext` attribute sets the baseURL for all browser pages
   provided by the `browserContext()` context, which we will use in our
   examples. It also configures the Playwright BrowserContext to read its
   storage state from a file. This is how we will ensure that our application is
   properly authenticated with a test user without having to automate login
   flows.
2. The global app context is set via the `context` attribute. We'll get to the
   `appContext()` in a moment.
3. We've also provided a logger and specified some regular expressions to ignore
   certain lines of output. By default, best-behavior will print the browser's
   console log, but some of the messages that show up there when we run our web
   application are just debug messages left by the frameworks we're using -- so
   they can be safely ignored.

### Global Context configuration

Now let's look at the global context definition:

```
import { Context, contextMap } from "best-behavior"
import { databaseContext, TestPostgresDB } from "../helpers/dbContext"
import { serverContext } from "best-behavior/server"
import { clerkAuthContext } from "./clerkAuthContext"
import { consoleLogger, LogLevel } from "best-behavior/run"

export type AppContextType = { database: TestPostgresDB }

export function appContext(): Context<AppContextType> {
  return contextMap({
    database: databaseContext()
  })
    .thenSet("server", ({ database }) => {
      return serverContext({
        command: "npm run local:test:app",
        resource: "http://localhost:3000",
        env: {
          DATABASE_URL: database.getConnectionUri()
        },
        logger: consoleLogger({ level: LogLevel.Error }),
      })
    })
    .thenSet("auth", () => {
      return clerkAuthContext({
        storageStateFile: "./behaviors/.browserStorageState/state.json",
        refreshTimeMillis: 3 * 24 * 60 * 60 * 1000,
      })
    })
}
```

We've exported a function called `appContext` that returns a `Context` with a
value like so:

```
{
  database: TestPostgresDB,
  server: void
  auth: void
}
```

Since the server context and auth contexts don't actually provide a value that
the examples need, we've typed the context as `{ database: TestPostgresDB }` for
simplicity.

Now, when the test suite begins, the database context will be initialized first.
We assume this is a context that starts a PostgreSQL database inside a container
image, using TestContainers or some other related technology. This context
provides a value (`TestPostgresDB`) which is then consumed in the next `thenSet`
function to generate the server context. Here, we are using the built-in
best-behavior `serverContext` function to run a command and wait for a certain
url to be available. We also specify a custom logger to only print error
messages from this process. Once the server context is initialized, the next
`thenSet` function will run to set up authentication. This context will do
whatever is necessary to log in a user to the application and then save the
storage state into a file that can later be used to configure the browser
context that provides a Playwright page for interacting with the application in
the browser.

When all examples have been executed, this context will be torn down in reverse
order: first the auth context `teardown` function will be called, then the
server, and finally the database.

### A Behavior

Now let's look at what a behavior with an example would look like.

First we should create a context that our examples can use. This context will
depend on the global context (for access to the database) and also a browser
context (for access to a page to exercise the app). We can encapsulate page and
example specific helper functions in a `TestableApp` class that will be provided
to each example using this context.

```
export const testableApp: Context<TestApp> = use(
  contextMap({
    global: globalContext<AppContextType>(),
    browser: browserContext(),
  }),
  {
    init({ global, browser }) {
      return new TestApp(global.database.prisma, browser)
    },
  },
)

class TestableApp {
  constructor (private prisma: PrismaClient, browser: BrowserTestInstrument) { }

  // ... helper functions ...
}
```

Here, we are using the TestablePostgresDB provided by our database context in
the global context; we assume it provides a reference to a `PrismaClient` we can
use to interact with the database during our test (for example-specific setup).
And we are using `browserContext()` to get access to a browser page that has
been configured according to the `browserContext` attribute of the best-behavior
config file.

Now we can write a behavior using our testableApp context:

```
export default behavior("An App Behavior", [
  example(testableApp)
    .description("The app does something cool")
    .script({
      ...
    })
])
```

### Summary

We've created an end to end test suite that starts and stops all the
dependencies necessary to run our app and exercise it in a real web browser.
