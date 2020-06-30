Beyond the [TODOs in the code](https://github.com/guardian/manage-frontend/search?q=TODO) there are some grander TODOs that ought to be addressed, so below are some notes on each (context, rationale and some ideas for implementation)...

# TODO (write proper sections for)
### Replace custom 'consent banner' with that from CMP library (see [wiki/Cookie-Consent-Banner](https://github.com/guardian/manage-frontend/wiki/Cookie-Consent-Banner))

### Sentry audit
### Migrate the `fulfilment-data-calculator` integration into `members-data-api`
### Canned `members-data-api` responses, for both local dev and to facilitate StoryBook & ChromaticQA (visual regression testing)
### Replace replica of dotcom footer (which is probably out of date) with a design systems component (and ideally the same 'skinnier' footer like that in `support-frontend`.
### Address overhaul
### payment method switching
### alarms based on metrics dashboard (e.g. no payment updates in the last hour) - see [Server-side Logging & Metrics](https://github.com/guardian/manage-frontend/wiki/Server-side-Logging-&-Metrics)
### payment method re-use for subs

### Replace all React class-based components with hooks-based functional components
Currently there's a mix of the two approaches (typically newer things are hooks-based) but there's probably some gains to made by making them consistently hooks-based functional components. One should proceed with caution though and do some diligent manual regression testing in such refactors as there are some subtle differences in how the lifecycle works.

# ... + more as I think of them.