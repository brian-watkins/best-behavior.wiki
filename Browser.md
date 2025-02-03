# Using a Web Browser

This section assumes that you are already familiar with writing behaviors.
See [this page](WritingBehaviors) for more info.

If you are writing an application that will run in a web browser, then you should
also test your application in a real web browser. Best-Behavior makes it easy!

There are two ways to use a browser when executing behaviors with best-behavior.

1. Run behaviors in the browser.
2. Run behaviors in Node and exercise code in the browser.

### Running Behaviors in the Browser

Best-Behavior can run entire behaviors in the browser. Specify a glob pattern
matching the behaviors you want to run in the browser when you run best-behavior.
For example, this command will run all behaviors in the browser.

```
$ best --behaviors "./behaviors/**/*.behavior.ts"
       --runInBrowser "**/*"
```

You can also specify a glob to match behaviors that should be run in the browser
via the [best-behavior config file](ConfigFile).

Note that all behaviors matching the given glob will be excuted in a single
page in the web browser. Just as when running behaviors in Node, each example
is responsible for its own setup and teardown to avoid any test pollution.

You can provide HTML for the page that behaviors are executed within via the
config file's `browserBehaviors` option. This would be helpful if, for example, 
you want to load CSS or otherwise prepare the environment within which behaviors
are executed.


#### Use Playwright from a Behavior running in the Browser

This is a niche use case. Sometimes you might run your tests in a browser
environment but also want those test to be able to access the Playwright `Page`
that controls the browser. This can be useful if, for example, the tests
manipulate the DOM and you'd like to use the Playwright Page API to
interact with or make assertions about the DOM.

In such a case, leverage the `usePage` function from the `best-behavior/page` module
to interact with the Playwright Page object from within a browser-based test.

```
usePage<T, S = void>(pageFunction: (page: Page, args: S) => Promise<T>, args?: S): Promise<T>
```

Call this function from a browser-based test to interact with the current
Playwright Page. You may only specify a serializable argument to pass to the
function, and the function may only return a serializable result. Do not
attempt to close over any other values in your pageFunction; these will not be
available in the scope where the function is executed.


### Running Behaviors in Node; Exercising Code in the Browser

Most of the time, it's not necessary to actually run tests in the browser.
What you really want is to *exercise your code* in the browser. Best-Behavior
manages a Vite development server to load content into the browser
environment and an instance of Playwright that you can use to interact with
that content from your tests.

To access a Playwright Page in an example, use the `browserContext` function from
the `best-behavior/browser` module to create a context.

```
export interface BrowserContextOptions {
  contextGenerator?: PlaywrightBrowserContextGenerator
}

type PlaywrightBrowserContextGenerator =
  (browser: Browser, localServerURL?: string) => Promise<BrowserContext>

// With no context specified, T is a BrowserTestInstrument
browserContext(options: BrowserContextOptions): Context<BrowserTestInstrument>

interface BrowserTestInstrument {

  // A Playwright Page
  page: Page

  // Whether the browser is open and visible (ie not headless)
  isVisible: boolean

}
```

`browserContext` is a normal best-behavior `Context` that provides a
`BrowserTestInstrument`, which provides access to a Playwright
`Page` object.

For advanced use cases, you can customize the Playwright `BrowserContext`
by supplying a `PlaywrightBrowserContextGenerator`. 

Once your example has access to a `BrowserTestInstrument`, there are
several approaches you can take:


#### Load HTML

Sometimes you might write a test that loads an HTML page into a web browser,
interacts with that web page, and then observes the results. Typically, such
tests integrate large parts of a web application (or even the entire application)
to describe high-level behaviors.

With Best-Behavior, there's no need to run another local development server
for this purpose; best-behavior manages Vite to do that for you.

You may load local HTML pages in the Playwright browser via the `goto` method of
the `BrowserTestInstrument`'s `page` object. Specify the path to the HTML page
on disk, relative to the current working directory, and the HTML will be served
and processed by Vite.

For example:

```
import { behavior, example, fact, effect } from "best-behavior"
import { expect, is } from "great-expectations"
import { browserContext } from "best-behavior/browser"

export default behavior("my behavior", [

  example(browserContext())
    .description("a cool example")
    .script({
      suppose: [
        fact("the page is loaded", async (browser) => {
          await browser.page.goto("/tests/fixtures/testPage.html")
        })
      ],
      observe: [
        effect("the title is on the page", async (browserTestInstrument) => {
          const titleText = await browserTestInstrument.page.locator("h1").innerText()
          expect(titleText, is("Hello!"))
        })
      ]
    })

])
```

If you need to load any other (non-local) web page, just supply a full url to the
`goto` method of the `page` object.


#### Render a Component for Testing

Often it's easier and faster to test parts of your browser-based appliction in
isolation. You might, for example, divide the user interface into sub-components
or sub-views that you'd like to test individually. 

With Best-Behavior, you can write a test that runs in node, but exercises a
component that has been mounted in the browser's DOM. This gives you full access to
Playwright's API for interacting with the DOM, while allowing the subject
under test (the component) to be exercised in a real browser environment.

Follow these steps to write this kind of example:

1. Create a file (for example, `./myTestableComponent.js`, relative to the test
file) that exports a function called `render`. The `render` function should
mount the component we want to test into the DOM.

2. Create an example with a `Context` provided by `useBrowser` to get access
to the Playwright `Page`, then use the `page.evaluate` function to import
the `./myTestableComponent.js` module within the browser and call the `render`
function. Note that there's nothing special about the `render` function -- it
can be called anything or take any arguments.

Here's an example behavior that follows this pattern:

```
export default behavior("view behavior", [

  example(browserContext())
    .description("exercise a view")
    .script({
      suppose: [
        fact("the view is rendered", async (browser) => {
          await browser.page.evaluate(() => {
            const module = await import("./myTestableComponent.js")
            module.render()
          })
        })
      ],
      observe: [
        effect("the text is there", async (browser) => {
          const text = await browser.page.locator("H1").innerText()
          expect(text, is("This is cool!"))
        })
      ]
    })

])
```

Once the view is rendered into the DOM, you can use the Playwright page's
methods to exercise the component or observe its properties. The next time
`useBrowser` is called, a fresh browser context will be generated, so
there's no need to worry about tearing down the component. Of course, you can
also pass arguments to the `render` function via the `page.evaluate` method,
if necessary. Local files that are imported in this way will
be served and processed by the Vite dev server, so they can contain
Typescript or other things that Vite knows how to handle.

Note: The function provided to `page.evaluate` will be executed in
the browser. So, it is safe to include code in that function that
references objects only available in that environment (eg `window`).
However, the *example* will run in Node and so you should not import code
into the module containing that example that references
objects only available in the browser environment. The best way to handle this is
just to put the code that renders the component into its own module
which you can then import inside the `page.evaluate` function, as the example
above shows.
