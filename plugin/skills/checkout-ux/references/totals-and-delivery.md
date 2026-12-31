# Totals and delivery

## T1. One total everywhere

Calculate the total once and read it in every place, including the request that creates the order. Use one currency formatter.

- **Common fault:** the cart adds the lines, the checkout page adds them again with tax, and the request sends a third figure or none.
- **Limit:** when the server returns a quote, the quote wins. Show it, do not recalculate it.
- **Check:** with a basket that has awkward cents, compare the digits in the cart, summary, button, request and confirmation. The visible lines must add up to the total.

## T2. No late charges

Show service fees, tax and other mandatory costs from the first place they are known. When a charge depends on something not entered yet, such as an address, show the rule or a labelled estimate.

- **Common fault:** “Calculated later” in the cart although the rate is fixed in the code.
- **Limit:** an optional extra may appear when it is offered, with its price beside it.
- **Check:** walk to the pay button and note the first place each line appears. None should be new at the last step.

## T3. Delivery counted once

Follow the selected method from its price to the order that is sent. Add it only where it is really missing, using the shop's own rate and rounding.

- **Common fault:** the summary shows the delivery price, but the pay button and the request leave it out. Fixing only the visible number hides the fault.
- **Limit:** if the server total already includes delivery, do not add it again.
- **Check:** switch from a paid method to a free one and back. The total returns to exactly the first amount.

## T4. Unknown is not free

Keep three cases apart: a price, a confirmed zero, and no price known. For the last one, show “Price not listed” beside the method and in the summary. Translate it to match the page.

- **Common fault:** a missing value falls back to zero and the page shows “Free”.
- **Limit:** let buyers use the methods that do have a price. Do not take payment for an amount that is not settled. Tell the owner which rate is missing.
- **Check:** remove one rate in test data. The page must not say free and must not send zero.

## T5. Leave tax alone

If one label says tax is included and the code adds it on top, that is a decision for the owner. Keep the calculation, show the real breakdown early, remove wording that the calculation contradicts, and report both places.

- **Common fault:** “fixing” the label by changing the sum, which silently changes prices.
- **Check:** compare the tax amount for the same basket before and after. Explain any difference.

## T6. Change together, latest wins

When quantity, coupon, address or delivery changes, mark the amount as updating and hold the pay button until the new total is ready. Ignore replies that belong to an earlier choice.

- **Common fault:** two quick delivery changes, and the slower first reply overwrites the second.
- **Limit:** a purely local sum can update at once with no waiting state.
- **Check:** delay the first reply in a test and change the choice twice. If the payable amount changes after the buyer pressed pay, ask them to confirm it.

## T7. Rejected quantity

Count what is already in the cart for the same option. If the limit is passed, put back the last confirmed quantity and total and keep a message beside the line that gives the limit.

- **Common fault:** the field keeps showing five while the order holds two. Blank, negative or zero values are saved as they are.
- **Limit:** backorders and per-customer limits follow the shop's policy. Unknown stock is not zero stock.
- **Check:** try blank, zero, a negative number and one more than the stock.
