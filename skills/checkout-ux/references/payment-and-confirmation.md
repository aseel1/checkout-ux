# Payment and confirmation

## P1. One press, one order

Set the busy state before the first wait, including validation that waits. Show progress in the button and ignore more presses. Release it after a definite failure. Send the same unique key with each repeat of one attempt so that the server can recognise it.

- **Common fault:** the button is disabled only once the request has started, or stays disabled after an error.
- **Limit:** a disabled button proves nothing about the server. If the server side is not visible, say that repeat protection is unconfirmed.
- **Check:** double-click on a slow connection and count the requests.

## P2. Declined or unknown

Treat these separately:

| Result | Tell the buyer | Next step |
| --- | --- | --- |
| Declined by the provider | The payment did not go through, with the safe reason if given | Try again or use another method |
| Extra bank check needed | The bank needs to confirm | Continue that check |
| No reply, lost connection or unreadable reply | The payment is still being checked | Look up the status. No new charge until it is known |
| Confirmed | The order is placed | Confirmation |

- **Common fault:** one catch block shows “Payment failed, try again” for a timeout, and the buyer pays twice.
- **Limit:** use the provider's real states. If there is no status lookup, report it as missing and point to the shop's existing support contact.
- **Check:** simulate a decline, a timeout and a broken reply. Only the decline offers an immediate new payment.

## P3. Keep what was typed

After a failure, keep contact details, address, delivery choice and basket. Card number and security code follow the provider's rules and may need to be entered again. Say so.

- **Common fault:** the form is reset on any error.
- **Limit:** never save card data in browser storage or logs.
- **Check:** fail once on purpose. Everything except card data is still there, and focus goes to the problem.

## P4. Confirm only what is proven

Show “Order placed” when the service returns a confirmed order that matches this basket. A finished request, a cleared form or a timer proves nothing. Accepted, paid and sent are three different claims.

- **Common fault:** a timer shows success, or a success message appears for any reply that is not an error.
- **Limit:** a demo with no backend must say that no order was sent.
- **Check:** return a reply with no order in it. The page must not claim success.

## P5. Real order number

Show the reference the shop gives the customer. Do not use a payment id, the time or a random number. If none is returned, confirm the order without a number and report the gap.

- **Common fault:** a counter in the page that starts from the same number for everyone.
- **Check:** reload the confirmation. The number stays the same.

## P6. Success is final

Replace the pay form with the receipt: items, amount paid, delivery and what happens next. Clear the cart only after confirmation. Offer an account here, after the order, if the shop has accounts.

- **Common fault:** the pay button still works under the success message, so each press adds an order.
- **Check:** press pay again, reload and use the back button. No new order request is sent.
