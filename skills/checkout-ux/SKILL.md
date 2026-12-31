---
name: checkout-ux
description: "Use when building, changing or reviewing the cart or checkout of an online store: cart quantities and totals, delivery choice and price, tax lines, coupons, guest checkout, consent boxes, the pay button, payment errors and order confirmation. Skip product pages, account or settings forms, dashboards, invoices and any screen where nobody is buying something."
---

# Checkout UX

One job: the buyer sees the amount they will really pay, pays it once, and is told the truth about what happened. General styling, accessibility and form advice is out of scope. Follow the project's own rules for those.

If the screen turns out not to be a cart or checkout, stop using this skill and do the task normally.

A question or review request never edits files. A build or fix request edits only what was asked.

## Follow the money first

Before changing anything, take one example basket and find these in the code:

1. Where the unit price, discount, tax and delivery price come from.
2. Every place a total is worked out or shown: cart, summary, sticky bar, pay button, request body, confirmation, email.
3. What the server or payment provider actually charges, if that is visible.

Write down the amount at each place in the smallest currency unit. Two places that disagree, or two separate sums for one total, is usually the most serious problem on the screen.

## Checks

Read a reference file only when the task touches that part.

**Totals and delivery** (references folder, totals-and-delivery)

- T1. One calculated total feeds the summary, the pay button and the submitted order.
- T2. A mandatory charge appears as soon as it is known, never first at the last step.
- T3. The chosen delivery price is counted exactly once, on screen and in the order.
- T4. An unknown delivery price says “Price not listed”. It is never shown as zero or free.
- T5. Existing tax treatment stays as it is, even when labels contradict it.
- T6. Changing quantity, coupon or delivery updates everything together, and a late reply never overwrites a newer choice.
- T7. A rejected quantity returns to the last confirmed one and says why.

**Payment and confirmation** (references folder, payment-and-confirmation)

- P1. One press sends one order, and the server side can recognise a repeat.
- P2. A declined card and an unknown result are different states with different next steps.
- P3. A failure keeps what the buyer typed, except card data.
- P4. “Order placed” appears only after the service confirms this order.
- P5. The order number is the real one, or there is none.
- P6. Reloading or going back after success cannot place a second order.

**Buyer details and consent** (references folder, details-and-consent)

- D1. A first-time buyer can order without an account.
- D2. Each required field has a use in fulfilling the order.
- D3. Required terms can be opened before paying. Optional marketing starts unticked. One box that covers both the shop and its partners is a fault: split it if the order can carry two choices, otherwise report it to the owner.
- D4. Offers and promises on the page are backed by the shop's own data.
- D5. Hints and error messages match what the validation really accepts.

## Never invent

Do not make up a price, delivery rate, tax rule, discount, stock level, delivery date, policy, review or order number. When the project is silent or contradicts itself, keep the current behaviour, name both places and ask the owner. Do not change what is charged to make two labels agree.

Never place a real order or call a live payment service to test.

## Answer

Match the size of the task. For a small change, a few sentences. For a review, list problems with the most serious first: the check, file and line, what the buyer experiences, the fix. A blocked purchase, wrong amount, double charge or false confirmation always comes first.

If anything touched the amount, state it for the example basket before and after. Say what was not tested.
