The productDetail object is used throughout MMA to get information about the currently viewed product when updating payment details, adding holiday stops, altering delivery addresses, etc.

[An example productDetail object](https://github.com/guardian/manage-frontend/blob/main/app/client/fixtures/productDetail.ts#L11)

For each route, if a productDetail object is not already in the application state, [the MembersDataApiAsyncLoader will fetch it](https://github.com/guardian/manage-frontend/blob/react-router/app/client/components/delivery/records/DeliveryRecordsContainer.tsx#L87).

[productDetail objects are first set in Context which then wraps react-router's Outlet in a Provider](https://github.com/guardian/manage-frontend/blob/react-router/app/client/components/delivery/records/deliveryRecords.tsx#L644)

Some nested routes may then set the productDetail in state when navigating between routes by using react-router's useNavigation [like so](https://github.com/guardian/manage-frontend/blob/react-router/app/client/components/delivery/records/deliveryRecords.tsx#L644). The productDetail can be [retrieved using react-router's useLocation hook](https://github.com/guardian/manage-frontend/blob/react-router/app/client/components/delivery/records/DeliveryRecordsContainer.tsx#L57)
