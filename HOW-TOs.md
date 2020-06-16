TODO

### Add a new product type
_First refer to [wiki/Product-Types](https://github.com/guardian/manage-frontend/wiki/Product-Types) for an understanding of the 'Product Types' concept in `manage-frontend`._

You should see from [manage-frontend/pull/436](https://github.com/guardian/manage-frontend/pull/436) that adding a new product type is very straight forward, and all the views/routes should appear automatically when you add the necessary metadata to [/app/shared/productTypes.tsx](https://github.com/guardian/manage-frontend/blob/master/app/shared/productTypes.tsx).

### Changing the display name of a product
_First refer to [wiki/Product-Types](https://github.com/guardian/manage-frontend/wiki/Product-Types) for an understanding of the 'Product Types' concept in `manage-frontend`._

It should be as simple as updating properties like `friendlyName`, `productTitle`, `shortFriendlyName` etc. in [/app/shared/productTypes.tsx](https://github.com/guardian/manage-frontend/blob/master/app/shared/productTypes.tsx). You may need to change `urlPart` and `legacyUrlPart` too, depending on how far reaching you need the name change to be.