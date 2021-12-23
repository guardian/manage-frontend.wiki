**Upon clicking the 'Update Payment Method' Button**

**For card**

1. `startCardUpdate()` function is called.
2. A null check is made on the recaptcha token state, if null, "Recaptcha is incomplete" error message is shown.
3. A Stripe SetupIntent object is created via our backend endpoint `/api/payment/card`, with the recaptcha token being passed as a parameter. This is the first request in the flow when processing a payment with Stripe. The setupIntent object returned contains an id and a client_secret.
4. `stripe.createPaymentMethod()` is then called and used to generate a _PaymentMethod object_(https://stripe.com/docs/api/payment_methods/object) which validates the card.
5. The PaymentMethod object is then passed along with the SetupIntents client secret to `stripe.confirmCardSetup()` to authenticate the user. This allows Zuora to take future payments from this card. All communication to Stripe's API's is now complete and the rest involves storing the new details in Zuora via our own API's.
6. `executePaymentUpdate()` is called. The PaymentMethod from the SetupIntent is passed to `/api/payment` to store the new card details for the appropriate subscription in Zuora.

**For direct debit**