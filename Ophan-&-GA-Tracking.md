The `AnalyticsTracker` component in `app/client/components/analytics.tsx` adds the tracking logic to component tree, which uses the Reach Router `Location` component to send [client-side URL changes](https://github.com/guardian/manage-frontend/wiki/Client-side-routing) to BOTH Ophan and GA. 

Notably the file also exports `trackEvent` and `trackEventInOphanOnly` which are used across the codebase for ad-hoc event tracking.

#### Ophan
Since `manage-frontend` is a 'Single Page App' it required changes to the default tracking mechanism in Ophan (which only tracks url onload) and so manage uses a [custom tracker script](https://github.com/guardian/ophan/blob/master/tracker-js/assets/coffee/ophan/manage-my-account.coffee) in the [`ophan-tracker-js` npm package](https://www.npmjs.com/package/ophan-tracker-js), which is loaded in `app/client/user.ts` (where the [client-side React hydration after SSR](https://github.com/guardian/manage-frontend/wiki/Server-side-rendering) takes place and the [client-side Sentry](https://github.com/guardian/manage-frontend/wiki/Client-side-Sentry) initialisation occurs) with...
```typescript
import "ophan-tracker-js/build/ophan.manage-my-account";
```

D&I teams have built interesting dashboards from the page views and component events, but it's less good for ad-hoc bits of insight.

#### GA (Google Analytics)
Rather than being loaded via Google Tag Manager (GTM), manage is loaded directly (primarily to ensure engineering oversight about exactly what scripts are added on manage.theguardian.com) in `app/server/html.ts` (the main html template) then is initialised in the constructor of `AnalyticsTracker`. 

#### Google Optimize
