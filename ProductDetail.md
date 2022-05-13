The productDetail object is used throughout MMA to get information about the currently viewed product when updating payment details, adding holiday stops, altering delivery addresses, etc.

[An example productDetail object](https://github.com/guardian/manage-frontend/blob/main/app/client/fixtures/productDetail.ts#L11)
 
[productDetail objects are set in routerState]() and are [retrieved using react-router's useLocation hook](https://github.com/guardian/manage-frontend/blob/react-router/app/client/components/delivery/records/DeliveryRecordsContainer.tsx#L57)
