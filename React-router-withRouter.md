Version 3 of react-router
```
import React from 'react';
import { withRouter } from 'react-router';

export class Example extends React.Component {
  gotoURL = (event) => {
    this.props.router.push('/url');
  }

  render() {
    return (
      <div>
        <button onClick={this.gotoURL}>Back</button>
      </div>
    );
  }
}

export default withRouter(Example);
```js

Version 4 of react-router
```
import React from 'react';
import { withRouter } from 'react-router';

export class Example extends React.Component {
  gotoURL = (event) => {
    this.props.history.push('/url');
  }

  render() {
    return (
      <div>
        <button onClick={this.gotoURL}>Back</button>
      </div>
    );
  }
}

export default withRouter(Example);
```js