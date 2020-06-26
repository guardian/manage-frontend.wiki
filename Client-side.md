`manage-frontend` client-side is primarily a single page **React** app, but with '[client-side routing](https://github.com/guardian/manage-frontend/wiki/Client-side-routing)' and some minimal '[server-side-rendering](https://github.com/guardian/manage-frontend/wiki/Server-side-rendering)'.

It makes lots of [AJAX/Async API calls](https://github.com/guardian/manage-frontend/wiki/AJAX---AsyncLoader) to various different services (the vast majority of which are [proxied via the node backend](https://github.com/guardian/manage-frontend/wiki/Server-side-Proxying) with the exception of the [Identity tabs](https://github.com/guardian/manage-frontend/wiki/Identity-Tabs) which go direct to identity APIs).

#### State Management
In `manage-frontend` we have so far managed to **avoid the need for complex state management frameworks** like Redux. Instead, getting by with a combination of...
* standard react state ([both older style class based components and newer style hooks](https://github.com/guardian/manage-frontend/wiki/Major-TODOs#replace-all-react-class-based-components-with-hooks-based-functional-components)) with [prop drilling](https://kentcdodds.com/blog/prop-drilling) 
* when needing to make bigger leaps across the React component tree we use **[React Contexts](https://reactjs.org/docs/context.html)** (mixture of component/JSX `Provider`/`Consumer` approach and the `useContext` hook) often used between different stages of the ['Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows')
* we also make use of ['browser history state' ](https://developer.mozilla.org/en-US/docs/Web/API/History/state) to pass a specific [`ProductDetail`](https://github.com/guardian/manage-frontend/wiki/ProductDetail) into the ['Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows') (to avoid unnecessary re-fetching of that information).

## TypeScript
As with the entire codebase we use TypeScript. 

You will observe a convention for defining the shape of _props_ and _state_ with interfaces of the same name as the component plus `Props` or `State` respectively (e.g. `MyStatefulComponent` will have interfaces defined somewhere near called `MyStatefulComponentProps` and `MyStatefulComponentState`).

Notable TypeScript features that you will see used a fair bit are...
* '[optional chaining](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-7.html#optional-chaining)'
* the beautiful ['`is` predicate functions'](https://www.typescriptlang.org/docs/handbook/advanced-types.html#using-type-predicates) which mean we can write functions which not only allow us define our own conditions to confirm if the parameter adheres to a particular type/interface but also performs an implicit cast on the variable(s) in question on subsequent usages, for example given this function...
  ```typescript
  function hasContactId(
    productDetail: ProductDetail
  ): productDetail is ProductDetailWithContactId {
    return !!productDetail.subscription.contactId;
  }
  ```
  * notice the different types on `before` and `after` when using the above function (given `productDetail:ProductDetail`)...
    ```typescript
    const before: string | undefined = productDetail.subscription.contactId;
    if( hasContactId(productDetail) ){
      const after: string = productDetail.subscription.contactId; // because productDetail has been cast to ProductDetailWithContactId
    }
    ```
  * this works really nicely with in-built functions like `filter`...
    ```typescript
    const before: ProductDetail[] = []; // imagine this was full of ProductDetail (some of which had .subscription.contactId defined)
    const after: ProductDetailWithContactId[] = before.filter( hasContactId ) // notice the array is now an array of ProductDetailWithContactId
    ```

## Emotion 💅 (styled components / CSS)
`manage-frontend` takes a 'styled components' approach to CSS achieved with [Emotion](https://emotion.sh/). 

Standard HTML react components all accept a `css` attribute, and we use a blend of 'object style' and 'literal style', see...
| | object style | literal style |
| --- | --- | --- |
| **Example** | ```<div css={textAlign: "right"}></div>```| ```<div css={css`text-align: right`}></div>``` |
| **Benefits** | <ul><li>Type checked CSS 😍</li><li>more familiar if in a JS mindset, which the engineer will be</li><li>leveraging spread and destructing works really nicely to combine styles - useful for re-use</li></ul> | <ul><li>Standard CSS, so more familiar to everyone and more accessible to designers etc.</li><li>Copy/paste from designs or existing CSS is easier (although IDE plugins can do translation to/from 'object style'</li></ul> |

... we've not yet found a need to standardise on one approach (as they're both straight-forward) so it's personal preference currently.


There is one exception to this styling approach; in the ['Holiday Stops Flow'](https://github.com/guardian/manage-frontend/wiki/Holiday-Stops-Flow) where we had to use [`raw-loader`](https://github.com/guardian/manage-frontend/commit/3069c762859f1e06842e503ec342cdd25668f82c) to use the css file from the date picker library.