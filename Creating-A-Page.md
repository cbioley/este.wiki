Creating a page in Este involves two actions:

- Create the component of the page under `src/browser/<component-name>/Page.react.js`
- Add it to the routes in `src/browser/createRoutes.js`

For example, I'd like to add a `System Settings` page at route `/system-settings`.

## Create the component of the page

Create file `src/browser/system-settings/Page.react.js` with the following content:
```jsx
import Component from 'react-pure-render/component';
import React, {PropTypes} from 'react';

export default class Page extends Component {

  static propTypes = {
    msg: PropTypes.object
  }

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

