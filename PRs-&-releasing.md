As mentioned in [wiki/Navigating-this-codebase](https://github.com/guardian/manage-frontend/wiki/Navigating-this-codebase) efforts have been made to ensure PR descriptions are detailed, with rationale and screenshots (where appropriate). This makes things much easier to understand when tracing back over the history of the code one might be working on. See main [Guardian recommendations](https://github.com/guardian/recommendations/blob/main/pull-requests.md) on PRs.

### Releasing
Manage-frontend is built using GitHub actions. See `.github/workflows/ci.yml` and `script/ci.sh`.

This makes it visible in [RiffRaff](https://github.com/guardian/riff-raff) with the name `support::manage-frontend` as per `riff-raff.yaml`. [Scheduled Deployments](https://riffraff.gutools.co.uk/deployment/schedule) (`0 30 7 ? * TUE *`) and [Continuous Deployment](https://riffraff.gutools.co.uk/deployment/continuous) (on `main`) are configured for `manage-frontend`. Since manage runs on EC2 instances (see [wiki/AWS-infrastructure](https://github.com/guardian/manage-frontend/wiki/AWS-infrastructure)) the `riff-raff.yaml` defines a `cloudformation` deployment step followed by a `autoscaling` deployment... fairly standard.

PROD deployments are tracked with [PROUT](https://github.com/guardian/prout) using the `/_prout` endpoint defined in `app/server/routes/core.ts` and configured via `.prout.json`.

**Once out it's worth keeping an eye on** both [server-side Sentry](https://github.com/guardian/manage-frontend/wiki/Server-side-Sentry) and [client-side Sentry](https://github.com/guardian/manage-frontend/wiki/Client-side-Sentry) (you can subscribe to the alerts in the Sentry UI), as well as in [CloudWatch Dashboard/Logs](https://github.com/guardian/manage-frontend/wiki/Server-side-Logging-&-Metrics).