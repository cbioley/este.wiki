Unsorted for now, feel free to add your own Este-like pattern.

- Store is only mapper and reducer. No state, no getters, no problems.
- All keys are alphabetically sorted (imports, css, enums, props, actions, etc.)
- Each top level key in initial state represents one app feature, app subdir with its actions, store, components.
- All components are state-less and only top-down props passing is allowed.
- Async actions with promisified value naming: login/loginError, save/saveError.