Version 3 of React
```
import React from 'react';
import { withRouter } from 'react-router';

export class TradeActions extends React.Component {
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

export default withRouter(TradeActions);
```

Version 4 of React
```
import React from 'react';
import { withRouter } from 'react-router';

export class TradeActions extends React.Component {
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

export default withRouter(TradeActions);
```