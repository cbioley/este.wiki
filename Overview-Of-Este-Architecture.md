## General Structure of Source

Este features the following directory structure:

```
├── browser
│   ├── app
│   ├── auth
│   │   └── __test__
│   ├── components
│   ├── home
│   ├── lib
│   ├── me
│   ├── notfound
│   └── todos
├── common
│   ├── app
│   ├── auth
│   ├── components
│   ├── device
│   ├── intl
│   │   └── messages
│   ├── lib
│   ├── todos
│   ├── ui
│   └── users
├── native
│   ├── app
│   ├── components
│   ├── home
│   └── todos
└── server
    ├── api
    ├── frontend
    └── lib
```

It is easily observed that `common` and `browser` share `app`, `auth`, `components` and `todos`, while `common`, `browser` and `server` share `lib`. The latter is obvious: `browser` and `server` each has their utility libs while `common` has the libs shared by both. The former group has more names in common, and forms the front-end core of Este. The directories of the same name in both `common` and `browser` forms a front-end module.

You've probably noticed that I ignored `native` in the paragraph above. That is because `native` is similar to `browser` and its structure would mirror `browser` in a large part. 

## A Front-End Module

```
browser/auth
├── __test__
│   └── Login.spec.js
├── Login.react.js
├── Login.styl
├── Logout.react.js
└── Page.react.js
common/auth
├── actions.js
├── form.js
└── reducer.js
```

`auth` is the most complete front-end module in the included examples. Obviously, `__test__` includes the tests of the current directory. `__test__` can be in any directory, and it will be detected and run by `gulp mocha`.

`common/auth` is a standard Redux architecture, with its actions and reducers. The data structure is in `form.js`, based on `Record` from `immutable`.

`browser/auth` contains the React components of the `auth` module. `Page.react.js` defines the entry point `Page` component of the module. All actions and texts are passed in by props to `Page`.