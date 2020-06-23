## Entering the flow
Following [members-data-api/pull/459](https://github.com/guardian/members-data-api/pull/459) we now get a new top level object with key `selfServiceCancellation` on our `ProductDetail` type, for example...

  ![image](https://user-images.githubusercontent.com/19289579/85270295-fcde8600-b470-11ea-976c-4d762ef2e35e.png)

... which we use to drive...

- `CancellationCTA` component (part of `manageProduct.tsx`) which, depending on what we get from the API, shows either... 

![image](https://user-images.githubusercontent.com/19289579/85272233-ceae7580-b473-11ea-82f0-86d18321bd9e.png)

...OR... 

![image](https://user-images.githubusercontent.com/19289579/85272697-6f9d3080-b474-11ea-8d90-849ad6b437b1.png)

 ...OR nothing if the sub is already cancelled. 

## Step 1 : `/cancel/`_`{urlPart of product}`_
The above CTAs both link to cancellation flow regardless and then depending on `selfServiceCancellation` and whether cancellation is configured for the given `ProductType` in `productTypes.tsx`, it will EITHER show...

- a `ContactUsToCancel` component which displays contact details (filtered by the properties in the new `selfServiceCancellation` from the API - which required a refactor of `callCenterEmailAndNumbers.tsx`) - see [manage-frontend/pull/444](https://github.com/guardian/manage-frontend/pull/444)