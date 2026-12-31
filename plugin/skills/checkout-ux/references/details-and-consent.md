# Buyer details and consent

## D1. Order without an account

Make the guest path the main one and sign-in the second. Offer an account after the order.

- **Common fault:** a page-level redirect forces sign-in although the order service accepts guests.
- **Limit:** some shops truly need an account, an age check or business approval. Look for the dependency in the code before removing a gate. If the server side is not visible, ask.
- **Check:** complete a test order as a new buyer.

## D2. Only needed fields

For each required field, find what uses it: delivery, payment, receipt or law. If nothing does, make it optional or remove it.

- **Common fault:** date of birth or a second phone number is required and never sent anywhere.
- **Limit:** the order service may reject a request without the field. Check the payload before removing it.
- **Check:** name the use of each required field. Report those with none.

## D3. Terms and marketing are separate

Required acceptance is one unticked box with a working link that keeps the form as it was. Marketing from the shop and marketing from partners are two more choices, both optional and unticked. Follow each one into the request.

- **Common fault:** one ticked box covers news and partner promotions, or the page has two boxes and the request sends one flag.
- **Limit:** if the service has one flag for both, keep it off and tell the owner. Do not reword a broad permission to look narrow. Do not write terms for the shop. A missing terms page is a problem to report before launch.
- **Check:** order with neither, one and both boxes ticked, and compare the request.

## D4. Offers with proof

Compare each promise near the total, such as free delivery, free returns, a discount or “only 2 left”, with the data or the calculation.

- **Common fault:** a banner promises free shipping on all orders and the checkout charges for it.
- **Limit:** keep true offers together with their conditions. Moving a false one to the footer does not fix it.
- **Check:** test free delivery just below, exactly at and just above the threshold.

## D5. Messages match the rules

Take hints and error text from the same rule that checks the field. Say what to change, next to the field.

- **Common fault:** the example phone number on the page is rejected by the page.
- **Limit:** a payment provider's own checks can only be passed on, not predicted.
- **Check:** enter the page's own example, then a wrong value, then a corrected one. The error clears and the order can continue.
