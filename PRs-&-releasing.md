As mentioned in [wiki/Navigating-this-codebase](https://github.com/guardian/manage-frontend/wiki/Navigating-this-codebase) efforts have been made to ensure PR descriptions are detailed, with rationale and screenshots (where appropriate). This makes things much easier to understand when tracing back over the history of the code one might be working on.

So far we've not imposed a PR template but would be happy if a carefully considered one were introduced.

### Releasing
The `build-tc` script at the root of `manage-frontend` after installing `yarn` and ensuring the correct version of node (`nvm use`) it mainly just wraps a number of `yarn` scripts (defined in `app/package.json`)...
* `yarn install`
* `yarn test`
* `yarn bundle`
* `yarn riffraff`

[The TeamCity project](https://teamcity.gutools.co.uk/buildConfiguration/memsub_AccountFrontend_Build) is configured to run the above script and `snyk monitor` (for accurate results)
![image](https://user-images.githubusercontent.com/19289579/86164805-4599dd00-bb0a-11ea-988a-a87960050b15.png)
It's configured to build branches, [PR preview builds](https://blog.jetbrains.com/teamcity/2019/08/building-github-pull-requests-with-teamcity/) (only if the PR author is in the Guardian org) and of course `master` once merged.

This makes it visible in [RiffRaff](https://github.com/guardian/riff-raff) with the name `support:manage-frontend` as per `riff-raff.yaml`. [Scheduled Deployments](https://riffraff.gutools.co.uk/deployment/schedule) (`0 30 7 ? * TUE *`) and [Continuous Deployment](https://riffraff.gutools.co.uk/deployment/continuous) (on `master`) are configured for `manage-frontend`. Since manage runs on EC2 instances (see [wiki/AWS-infrastructure](https://github.com/guardian/manage-frontend/wiki/AWS-infrastructure)) the `riff-raff.yaml` defines a `cloudformation` deployment step followed by a `autoscaling` deployment... fairly standard.

PROD deployments are tracked with [PROUT](https://github.com/guardian/prout) using the `/_prout` endpoint defined in `app/server/routes/core.ts` and configured via `.prout.json`.

**Once out it's worth keeping an eye on** both [server-side Sentry](https://github.com/guardian/manage-frontend/wiki/Server-side-Sentry) and [client-side Sentry](https://github.com/guardian/manage-frontend/wiki/Client-side-Sentry) (you can subscribe to the alerts in the Sentry UI), as well as in [Google Analytics](https://github.com/guardian/manage-frontend/wiki/Ophan-&-GA-Tracking) and [CloudWatch Dashboard/Logs](https://github.com/guardian/manage-frontend/wiki/Server-side-Logging-&-Metrics).