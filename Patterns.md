Unsorted for now, feel free to add your own Este-like pattern.

- All stores are state-less with mappers and reducers only.
- All components are state-less with strict top-down props passing. Component is not allowed to read data directly from store or cursor, unless value is defacto constant. 
- All keys are alphabetically sorted (imports, css, enums, props, actions, etc.)
- Each top level key in initial state represents one app feature, app subdir with its actions, store, components.
- Async action uses promisified value. Naming: login/loginError, save/saveError.
- Each action has a `pending` boolean property that's true when a promise in the given action is being resolved. Please do not access this value directly, use `pendingActions` cursor instead.

Redirect on client side auth.
https://gist.github.com/steida/e78d5667d3639c1bd9ef