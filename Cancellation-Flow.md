## Entering the flow
Following [members-data-api/pull/459](https://github.com/guardian/members-data-api/pull/459) we now get a new top level object with key `selfServiceCancellation` on our `ProductDetail` type, for example...

  ![image](https://user-images.githubusercontent.com/19289579/85270295-fcde8600-b470-11ea-976c-4d762ef2e35e.png)

... which we use to drive...

- `CancellationCTA` component (part of `manageProduct.tsx`) which, depending on what we get from the API, shows either... 

![image](https://user-images.githubusercontent.com/19289579/85272233-ceae7580-b473-11ea-82f0-86d18321bd9e.png)

...OR... 

![image](https://user-images.githubusercontent.com/19289579/85272697-6f9d3080-b474-11ea-8d90-849ad6b437b1.png)

 ...OR nothing if the sub is already cancelled. 

## Step 1 : `cancellationFlow.tsx`<br/>`/cancel/`_`{urlPart of product}`_ 
The above CTAs both link to cancellation flow regardless and then depending on `selfServiceCancellation` and whether cancellation is configured for the given `ProductType` in `productTypes.tsx`, it will EITHER show...

- a `ContactUsToCancel` component which displays contact details (filtered by the properties in the new `selfServiceCancellation` from the API) - see [manage-frontend/pull/444](https://github.com/guardian/manage-frontend/pull/444). User cannot progress from this point, they can only return to account overview.

- OR step '1 of 3' of the self-service cancellation flow, containing...
  - the component specified in `cancellation.startPageBody` of the given `ProductType` (e.g. `membershipCancellationFlowStart.tsx` for `PRODUCT_TYPES.membership`)
  - the available 'reasons' (as a radio group) with the options specified via `cancellation.reasons` of the given `ProductType` (e.g. `membershipCancellationReasons.tsx` for `PRODUCT_TYPES.membership`) 
  - and optionally (based `cancellation.startPageOfferEffectiveDateOptions` and whether a `chargedThroughDate` is available) a choice of effective dates for the cancellation ('today' or 'end of billing period'[`chargedThroughDate`]). This choice is conveyed to the subsequent steps via `CancellationPolicyContext` and currently if the customer chooses 'today' they will be put into 'escalated' state, which means they won't be able to actually complete the cancellation online, but instead a high priority case will be created in Salesforce (see more about that below).

## Step 1 : `genericSaveAttempt.tsx`<br/>`/cancel/{`_`urlPart of product`_`}/{`_`chosen reason code`_`}`


IMPORTANTLY once the user proceeds 