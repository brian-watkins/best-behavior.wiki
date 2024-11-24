
# Command Line Interface

Use the `best` cli to execute your tests with best-behavior.

```
best --behaviors <glob>

Options:
  --help          Show help
  --version       Show version number
  --config        path to best behavior config file
  --behaviors     globs that match behaviors; relative to working dir; may specify multiple
  --runInBrowser  globs that match behaviors to run in browser; subset of behaviors; may specify multiple
  --parallel      run behaviors in parallel
  --failFast      stop on first invalid claim
  --picked        run only picked behaviors and examples
  --seed          specify seed for random ordering
  --showBrowser   make the browser visible and keep it open
  --coverage      collect code coverage metrics and generate a report with monocart-coverage-reports
  --viteConfig    path to vite config file; relative to working dir
```

For example, to run some behaviors in the browser and open the browser
during the test run and only run those behaviors that have explicitly been
picked (via the esbehavior pick functionality):

```
$ best --behaviors 'tests/**/*.behavior.ts' \
       --behaviors 'otherTests/**/*.behavior.ts' \
       --runInBrowser '**/*.browser.behavior.ts' \
       --showBrowser \
       --picked
```

Note the quotes around the globs ... if you forget those then the shell may
interpret them itself and you may get unexpected results.

### Validating Behaviors in Parallel

As the set of behaviors grows, you may want to consider validating behaviors
in parallel by setting the `parallel` flag. Running with the `parallel` flag will start
a number of worker threads equal to `(os.availableParallelism() / 2) + 1`.

Note that when validating behaviors in parallel, the `failFast` flag does nothing.
In other words, when validating behaviors in parallel, all behaviors will be
validated even if invalid claims are encountered.