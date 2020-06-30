The `AnalyticsTracker` component in `app/client/components/analytics.tsx` adds the tracking logic to component tree, which uses the Reach Router `Location` component to send [client-side URL changes](https://github.com/guardian/manage-frontend/wiki/Client-side-routing) to Ophan & GA. 

Notably the file also exports `trackEvent` and `trackEventInOphanOnly` which are used across the codebase for ad-hoc event tracking.

#### Ophan


#### GA (Google Analytics)


#### Google Optimize
