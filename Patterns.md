Unsorted for now, feel free to add your own Este-like pattern.

- Stores are reducers
- Components are pure with strict top-down props passing 
- Flux is hot reloable
- Keys are alphabetically sorted (imports, css, enums, props, actions, etc.)
- Each top level key in initial state represents one app feature, app subdir contains actions, store, components.
- Async action via promisified value. Naming: login/loginError, save/saveError.
- UX: Form fields are only for adding. For edit, use editable.

Redirect on client side auth.
https://gist.github.com/steida/e78d5667d3639c1bd9ef