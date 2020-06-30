As with the `theguardian.com` domain & all sub-domains we must present a cookie consent banner.

Currently we have a custom implementation of the basic 'consent banner' (as all sub-domains did at the time) however things have moved on and much more is required of the consent banner, see [wiki/Major-TODOs#replace-custom-consent-banner-with-that-from-cmp-library](https://github.com/guardian/manage-frontend/wiki/Major-TODOs#replace-custom-consent-banner-with-that-from-cmp-library).

The `ConsentsBanner` component can be found in `app/client/components/consent/consentsBanner.tsx` and contains both the JSX to display the banner and the code for checking the `GU_TK` cookie and writing it if needs be.

#### Payment Flows exemption
Currently the consent banner does not display for the payment flows (achieved using an additional `Router` [in the client-side routing](https://github.com/guardian/manage-frontend/wiki/Client-side-routing#appclientcomponentsusertsx)) to avoid drop-off on our most critical journey (especially as some users will be coming to the payment flows via [payment failure magic link](https://github.com/guardian/manage-frontend/wiki/Payment-Failure-Magic-Links)). **This decision probably needs to be revisited to ensure compliance with necessary regulations.**