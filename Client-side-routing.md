_Also see [wiki/Server-side-routing](https://github.com/guardian/manage-frontend/wiki/Server-side-routing)_

For client-side routing we use [Reach Router](https://reach.tech/router) (made by Ryan Florence, one of the key engineers from the original React Router team) primarily as it allows nested routers - which facilitate the hierarchal URL structures we use for our ).

#### `app/client/components/user.tsx`
This file contains all the components which represent the different pages of our system, each with a `path` attribute and all wrapped in a `Router` component. 

Where these components are nested the `path` is relative to the parent, as explained in [wiki/Client-side-'Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows').

This file also defines 