# Checkout UX: Cart & Payment Review

Helps your AI coding assistant get one part of an online store right: the cart and checkout.

It follows the amount from the cart to the pay button to the order that is sent, and looks for the faults that cost
shops money or trust:

- The total on the button is not the total in the order.
- Delivery is shown but never charged, or charged twice.
- A missing delivery price is shown as free.
- A payment that timed out is reported as failed, so the buyer pays again.
- “Order placed” appears before any order exists.
- A box for marketing is already ticked, or is mixed with the terms.

## Install

In Claude Code:

```
/plugin marketplace add aseel1/checkout-ux
/plugin install checkout-ux@checkout-ux
```

For other assistants that support agent skills:

```
npx skills add aseel1/checkout-ux
```

## How it works

One skill with 18 checks in three short chapters: totals and delivery, payment and confirmation, buyer details and
consent. Each check gives the common fault, where the rule stops, and how to test it. It loads only for cart and
checkout work and stays out of everything else.

Example requests:

- “Review our checkout.”
- “Add express delivery to the cart total.”
- “Handle a payment timeout.”

A review changes nothing. A fix changes only what you asked for. It never makes up a price, rate, tax rule or policy.
When your shop contradicts itself, it shows you both places and asks.

There is no general design or accessibility advice here. For that, use UXPolish, which already covers checkout too, so
you do not need both.

## Where the checks come from

They are taken from UXPolish. Some, such as early costs and guest checkout, are backed by published research. Others,
such as handling an unknown payment result, are practical guidance without an outcome study.

## Privacy

Plain text only. It runs no programs, makes no network calls and collects nothing.

## License

MIT. See the LICENSE file.
