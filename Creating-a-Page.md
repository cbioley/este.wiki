Creating a page in Este involves three actions:

- Create the component of the page under `src/browser/<component-name>/Page.react.js`
- Add it to the routes in `src/browser/createRoutes.js`
- Add it to the navigation in `src/browser/app/Header.react.js`

For example, I'd like to add a `System Settings` page at route `/system-settings`.

## Create the component of the page

Create file `src/browser/system-settings/Page.react.js` with the following content:
```jsx
import Component from 'react-pure-render/component';
import React, {PropTypes} from 'react';

export default class Page extends Component {

  static propTypes = {
    msg: PropTypes.object
  };

  render() {
    const {msg} = this.props;

    return (
        <div className="system-settings-page">
          <h1>System Settings</h1>
        </div>
    );
  }

}
```

Some variables are unused for now: 
- `React` is imported for its implicit usage of composing the JSX in `return`.
- `msg` is for internationalization, and is defined in `src/common/intl/messages/<country-code>.js`

## Add it to the routes

Import the component we just created into `src/browser/createRoutes.js`:

```jsx
import SystemSettings from './system-settings/Page.react';
```

Add a route inside the `<Route component={App}>`:

```jsx
<Route component={App} path="/">
  <Route component={SystemSettings} path="system-settings" />
</Route>
```

## Add it to the navigation

The navigation is defined in `src/browser/app/Header.react.js`, and is added to the beginning of every page of the application.

```jsx
// Inside the Header class
const {msg: {app: {links: msg}}, viewer} = this.props;
// Destructure props passed in to get the i10n strings only of the links

<header>
  <h1>
    <Link to="/">{msg.home}</Link>
  </h1>
  <ul>
    <li><Link activeClassName="active" to="/system-settings">{msg.systemSettings}</Link></li>
  </ul>
</header>
```

Accordingly the link text must be added at `src/common/intl/messages/<country-code>.js`, `en.js` by default:

```jsx
export default {
  app: {
    //...,
    links: {
      //...,
      systemSettings: 'System Settings',
      //...
    }
  },
  //...
}
```