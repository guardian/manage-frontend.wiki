## WARNING: Do not cache routes serving personal data!

As MMA displays sensitive information, only static assets are cached both in 
* Fastly, and in 
* application itself via the `Cache-Control` header in `server.ts`. Make sure to put sensitive route **under** `disableCache` middleware call.

As of [this date](https://github.com/guardian/manage-frontend/pull/814), static assets are no longer served from our ECB servers, and rather stored and served from an S3 bucket called `manage-frontend-static`. Rules have been set in Fastly to point to this new bucket. The reason for this change was due to a number of [chunkload errors](https://sentry.io/organizations/the-guardian/issues/3294889504/?environment=theguardian.com&project=1208603&query=is%3Aunresolved), i.e.: the client requesting a javascript file (e.g.: `277.1b33cd48146f612223fb.js`) and the server would return a 404 error. These 404 errors were happening with each new deployment. During deploy, webpack would generate new javascript files/bundles, each with a unique ID. These would then replace the old javascript bundles on the server, the client would then request the old javascript file/bundle which would result in the 404.

Force PASS (do not cache) by default on all routes, unless route is **explicitly** enabled to be cacheable:

![image](https://user-images.githubusercontent.com/13835317/104719148-f15fee80-5723-11eb-8337-f5125560a01f.png)


To enable caching explicitly for a route `newroute`: 
1. Modify VCL condition to `req.url !~ "^/(static|newroute)"`
2. Add the route above `disableCache` middleware in `server.ts` or override cache-control headers on case-by-case basis.


Relevant links
* Learnt the hard way to avoid any sensitive user responses from being cached - very important: [#43](https://github.com/guardian/manage-frontend/pull/43), [#138](https://github.com/guardian/manage-frontend/pull/138), [#140](https://github.com/guardian/manage-frontend/pull/140) we learnt the hard way to set the `Cache-Control` header, which is set to `"private, no-cache, no-store, must-revalidate, max-age=0"` ALL responses but overridden for the static assets (see [#183](https://github.com/guardian/manage-frontend/pull/183)). 
* Change Fastly to by default not cache unless route is explicitly added to allow-list #568 https://github.com/guardian/manage-frontend/pull/568
* [Controlling caching](https://docs.fastly.com/en/guides/controlling-caching)
* [x-cache headers](https://docs.fastly.com/en/guides/understanding-cache-hit-and-miss-headers-with-shielded-services#the-x-cache-header)

## Fastly and manage-frontend integration 

Like many of the frontend platforms at the Guardian we use Fastly CDN.

We don't have complicated VCL and so everything has been done via Fastly UI, that said version controlling the generated VCL alongside our code wouldn't be a bad idea (we of course have version control via the Fastly UI). Notable things are...
* Healthcheck configured (`/_healthcheck` must be 200, checked every 60 seconds)
* Force TLS and enable HSTS
* Sets geolocation `set-cookie` headers for all PROD and CODE traffic (VCL snippet)
* **Force PASS (no caching) by default on all endpoints** (except static currently)
* GZIP enabled on any cached resources (see [#183](https://github.com/guardian/manage-frontend/pull/183)) which should only be `/static/` content (primarily the client-side bundle `user.js`)
* Logging into `gu-reader-revenue-logs` S3 bucket

We have a project in Fastly for CODE too, which can be used to test configurations before PROD. Not also that https://manage.code.dev-theguardian.com/ is accessible from anywhere, unlike say https://support.code.dev-theguardian.com/ which is only available from the office IP.

## How to make changes in Fastly?

1. Might be best to make changes to VCL indirectly via UI instead of directly writing VCL code.
1. First try all changes via CODE service manage.code.dev-theguardian.com
1. Go to `Configure` tab https://manage.fastly.com/configure
1. `Switch service` to `manage.code.dev-theguardian.com`
1. `Edit Configuration` and `Clone`
1. A `Draft` version should be created, for example
    ![Draft version](https://user-images.githubusercontent.com/13835317/104740957-79ec8800-5740-11eb-8961-25abbd065fb9.png)
1. Add informative comment describing the change 
   ![Comment](https://user-images.githubusercontent.com/13835317/104741084-a43e4580-5740-11eb-83ca-581f85c402d9.png)
1. Make changes
1. Double check `Diff versions`
1. Perhaps link the diff to a PR if possible
1. After peer review, `Activate`.
1. Repeat for PROD.
