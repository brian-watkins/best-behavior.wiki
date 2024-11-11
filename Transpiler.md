# Transpiling code during tests

Sometimes, you might need to load and transpile a module during your tests.
For example, you might be testing some code that handles server-side rendering
and so needs to dynamically import modules at runtime based on the incoming
request. In such cases, best-behavior provides access to the vite transpiler
via the `useModule` function in the `best-behavior/transpiler` module.

```
function useModule(path: string): Promise<any>
```

Provide the path to the module you'd like to load *relative to the project
root*.

While there are other ways to load modules dynamically during a test -- either
by using vite's `ssrLoadModule` function directly or simply a dynamic
`import` -- prefer using `useModule` as this will ensure the most accurate
code coverage metrics.
