
Each Micro Frontend would have the capability to maintain it's own Redux Store. Once a Redux Store has been created, the app will need to register that store with the Global Store. Each Micro Frontend will need to provide an unique name when registering the store. (Note: Incase 2 Micro Frontends have the same name then this would an unwanted clash. This is something that needs to be maintained via mutual trust and co-ordination among the various teams and generally depends on the team organization and structure).

## Registering Stores
Apps have 2 options, either pass the Reducer and ana array of middlewares to the `GlobalStore` and let it create the Store, or create the Redux store and pass the store to the `GlobalStore`.

### CreateStore
```javascript
this.globalStore = GlobalStore.Get();
this.store = this.globalStore.CreateStore("CounterApp", CounterReducer, []);
```
In this code snipped 'CounterApp' is the name of the Micro Frontend and `CounterReducer` is a pure Reducer. The third empty parameter represents the middlewares needed by the store (in this case no middlewares are required).

### RegisterStore
```javascript
this.globalStore = GlobalStore.Get();
this.globalStore = GlobalStore.Get();
this.store = createStore(TodoReducer);
this.globalStore.RegisterStore("TodoApp", this.store);
```
In this code snipped 'TodoApp' is the name of the Micro Frontend and `TodoReducer` is a pure Reducer.