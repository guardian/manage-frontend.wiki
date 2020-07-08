Like many of the frontend platforms at the G we use Fastly CDN.

We don't have complicated VCL and so everything has been done via Fastly UI, that said version controlling the generated VCL alongside our code wouldn't be a bad idea (we of course have version control via the Fastly UI). Notable things are...
* Healthcheck configured (`/_healthcheck` must be 200, checked every 60 seconds)
* Force TLS and enable HSTS
* Sets geolocation `set-cookie` headers for all PROD and CODE traffic (VCL snippet)
* **Force PASS (no caching) on all `/api/*` endpoints** (as a fallback for [#43](https://github.com/guardian/manage-frontend/pull/43), [#138](https://github.com/guardian/manage-frontend/pull/138), [#140](https://github.com/guardian/manage-frontend/pull/140) - learnt the hard way) to avoid any sensitive user responses from being cached - very important)

  ![image](https://user-images.githubusercontent.com/19289579/86614810-75822e00-bfab-11ea-9a21-f25c735f79f1.png)

* GZIP enabled on any cached resources (see [#183](https://github.com/guardian/manage-frontend/pull/183)) which should only be `/static/` content (primarily the client-side bundle `user.js`)
* Logging into `gu-reader-revenue-logs` S3 bucket

We have a project in Fastly for CODE too, which can be used to test configurations before PROD. Not also that https://manage.code.dev-theguardian.com/ is accessible from anywhere, unlike say https://support.code.dev-theguardian.com/ which is only available from the office IP.

### Caching
As MMA displays sensitive information, only static assets are cached (both in Fastly and in application itself via the `Cache-Control` header).

As hinted at above, in [#43](https://github.com/guardian/manage-frontend/pull/43), [#138](https://github.com/guardian/manage-frontend/pull/138), [#140](https://github.com/guardian/manage-frontend/pull/140) we learnt the hard way to set the `Cache-Control` header, which is set to `"private, no-cache, no-store, must-revalidate, max-age=0"` ALL responses but overridden for the static assets (see [#183](https://github.com/guardian/manage-frontend/pull/183)).