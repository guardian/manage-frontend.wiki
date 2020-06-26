Beyond the [TODOs in the code](https://github.com/guardian/manage-frontend/search?q=TODO) there are some grander TODOs that ought to be addressed, so below are some notes on each (context, rationale and some ideas for implementation)...

## TODO (write proper sections for)
* Migrate the `fulfilment-data-calculator` integration into `members-data-api`
* Canned `members-data-api` responses, for both local dev and to facilitate StoryBook & ChromaticQA (visual regression testing)
* Replace custom 'consent banner' with that from CMP library (see [wiki/Cookie-Consent-Banner](https://github.com/guardian/manage-frontend/wiki/Cookie-Consent-Banner))
* Replace replica of dotcom footer (which is probably out of date) with a design systems component (and ideally the same 'skinnier' footer like that in `support-frontend`.
* Address overhaul
* payment method switching
* alarms based on metrics dashboard (e.g. no payment updates in the last hour) - see [Server-side Logging & Metrics](https://github.com/guardian/manage-frontend/wiki/Server-side-Logging-&-Metrics)
* payment method re-use for subs
* migrate all class-based components to function (with hooks) - exercise caution

... + more as I think of them.