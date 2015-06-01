Unsorted for now, feel free to add your own Este-like pattern.

- All stores are state-less with mappers and reducers only.
- All components are state-less, and only top-down props passing is allowed.
- All keys are alphabetically sorted (imports, css, enums, props, actions, etc.)
- Each top level key in initial state represents one app feature, app subdir with its actions, store, components.
- Async action uses promisified value. Naming: login/loginError, save/saveError.