# Development Test Plan

This test plan is **generic** to all e-commerce plug-ins.

When you're developing an e-commerce plug-in, the plug-in is considered working if this test plan passed.

### Admin

  1. Activate `Indodana PayLater`:
     - [ ] Should be able to activate

  2. Save configuration:
     1. [ ] The validation should be working as expected. See `IndodanaCommon` for more details about the expected validation for each field

     2. [ ] Should save the configuration if the validation passed

     3. [ ] Should display latest saved configuration if you want to see the configuration

### Customer

  1. Perform checkout:

     - [ ] Should display `Indodana PayLater` as one of the payment method with official logo

     - [ ] Should have at least 1 payment option displayed under `Indodana PayLater`

     - [ ] Payment options' amount should display amount that are "make sense" based on your total amount of the order

  2. Confirm checkout:

     - [ ] Should be redirected to Indodana payment page. The status of the order should be updated with value of `Default Order Pending Status` that you set on Indodana configuration 

       > Please make sure that the payload that is sent to Indodana is valid. You can check it on `info.log`

     - [ ] On Indodana payment page, should display correct transaction detail (`Total`, detail of each item, `Discount`, `Tax Fee`, `Shipping Fee`). You can login using the phone number and PIN listed [here](https://indodana.gitbook.io/indodana-paylater/go-live-preparation/testing-credentials)

     - [ ] After login, should display the same payment option that you chose before

     - [ ] If you cancel the payment on Indodana payment page, should be redirected to `cancellationRedirectUrl`. The status of the order should be updated with value of `Default Order Failed Status` that you set on Indodana configuration

     - [ ] If you finish the payment on Indodana payment page, should be redirected to `backToStoreUrl`

  3. After checkout:
     - [ ] If your payment is approved by Indodana (whether you do this manually or done automatically by Indodana system), the status of the order should be updated with value of `Default Order Success Status` that you set on Indodana configuration 