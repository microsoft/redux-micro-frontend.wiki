`GlobalStore` is a singleton, and is created the first time any of the apps try to get an instance of `GlobalStore`.

```javascript
import { GlobalStore } from 'redux-micro-frontend';

let globalStore = GlobalStore.Get();
```

This `globalStore` object now needs to be used to registering stores, dispatching actions or subscribing to state changes.