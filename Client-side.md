## React
TODO

#### State Management
In `manage-frontend` we have so far managed to **avoid the need for complex state management frameworks** like Redux. Instead, getting by with a combination of...
* standard react state ([both older style class based components and newer style hooks](https://github.com/guardian/manage-frontend/wiki/Major-TODOs#replace-all-react-class-based-components-with-hooks-based-functional-components)) with [prop drilling](https://kentcdodds.com/blog/prop-drilling) 
* when needing to make bigger leaps across the React component tree we use **[React Contexts](https://reactjs.org/docs/context.html)** (mixture of component/JSX `Provider`/`Consumer` approach and the `useContext` hook) often used between different stages of the ['Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows')
* we also make use of ['browser history state' ](https://developer.mozilla.org/en-US/docs/Web/API/History/state) to pass a specific [`ProductDetail`](https://github.com/guardian/manage-frontend/wiki/ProductDetail) into the ['Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows') (to avoid unnecessary re-fetching of that information).

## TypeScript
As with the entire codebase we use TypeScript. 

You will observe a convention for defining the shape of _props_ and _state_ with interfaces of the same name as the component plus `Props` or `State` respectively (e.g. `MyStatefulComponent` will have interfaces defined somewhere near called `MyStatefulComponentProps` and `MyStatefulComponentState`).

TODO

## Emotion 💅 (styled components / CSS)
TODO