## Quick Start

```javascript
let nodeswork = require('nodeswork');

let devConfig = require('./dev-config.json');

nodeswork
  .config(devConfig)
  .process(async function(ctx) => {
  })
  .start();
```
