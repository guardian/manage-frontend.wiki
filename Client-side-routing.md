_Also see [wiki/Server-side-routing](https://github.com/guardian/manage-frontend/wiki/Server-side-routing)._

For client-side routing we use [Reach Router](https://reach.tech/router) (made by Ryan Florence, one of the key engineers from the original React Router team) primarily as it allows nested routers - which facilitate the hierarchal URL structures we use for our [wiki/Client-side-'Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows')).

#### `app/client/components/user.tsx`
The `User` component in this file, contains all the components which represent the different pages of our system, each with a `path` attribute and all wrapped in a `Router` component. Note that there is a second `Router` component just for the Consent Banner - see [wiki/Cookie-Consent-Banner](https://github.com/guardian/manage-frontend/wiki/Cookie-Consent-Banner).

Where these components are nested the `path` is relative to the parent, as explained in [wiki/Client-side-'Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows').

You will notice lots of looping over `ProductType`s, typically to produce the routes for the ['Flows'](https://github.com/guardian/manage-frontend/wiki/Client-side-'Flows') which have the `urlPart` of the product as part of the `path` (e.g. `/payment/membership`)

Note that we don't have a 'not found' page and instead just redirect back to the root (`/`) - which hosts [Account Overview](https://github.com/guardian/manage-frontend/wiki/Account-Overview).

This file exports...
* **`BrowserUser`** - brings together `User` from above and [`AnalyticsTracker`](https://github.com/guardian/manage-frontend/wiki/Ophan-&-GA-Tracking). It's used in `user.ts` which is loaded in `app/client/user.ts` where the [client-side React hydration after SSR](https://github.com/guardian/manage-frontend/wiki/Server-side-rendering) takes place.

* **`ServerUser`** - takes in a `url` param (see [wiki/Server-side-routing](https://github.com/guardian/manage-frontend/wiki/Server-side-routing)) and wraps the `User` component in a `ServerLocation` which facilitates [wiki/Server-side-rendering](https://github.com/guardian/manage-frontend/wiki/Server-side-rendering).