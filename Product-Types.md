One of the core themes in manage-frontend is that all the things that are different between our vast array of products, such as how they're displayed, what names they have and what user flows exist for each are **controlled in ONE PLACE - [/app/shared/productTypes.tsx](https://github.com/guardian/manage-frontend/blob/master/app/shared/productTypes.tsx)**

You will notice quite a number of `export`s in this file, but the two most important ones are...

### PRODUCT_TYPES
This is the main list of specific product types

### GROUPED_PRODUCT_TYPES
We have three top level categories of product...
* `membership`
* `contributions`
* `subscriptions`

...which given a [`ProductDetail`](https://github.com/guardian/manage-frontend/wiki/Product-Detail) from `members-data-api` we can convert to a `GroupedProductType` using the `mmaCategory` (see [members-data-api#429](https://github.com/guardian/members-data-api/pull/429)).