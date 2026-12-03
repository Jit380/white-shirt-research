# EKO T-shirt Plan

**Shopper and promise.** A college student on a phone wants a plain white tee that expresses something personal. EKO promises “A simple shirt that stands for the strength you carry.” Jit chose the story-first design because understanding that meaning gives this shopper a reason to buy. Whether students actually prefer that path remains an open question.

## Two paths to the same demo order

| Design | What the shopper sees and does | What could go wrong |
| --- | --- | --- |
| A · Story first (chosen) | A white lotus, purple thread and lavender story type introduce quiet strength. “The shirt” jumps straight to size and quantity. Review the bag, confirm the simulated order, then open history. [Existing expressive study](https://jit380.github.io/is117-brand-studio/explorations/postmodern.html) | A long opening could bury the shirt. Check whether the shopper finds it unaided. |
| B · Product first | A restrained grid puts the white tee, demo price and size choices first. “The meaning” opens the same story. Use the same review, confirmation and history steps. [Existing grid study](https://jit380.github.io/is117-brand-studio/explorations/modernist.html) | Faster access to sizes could leave the shirt feeling interchangeable. Ask the shopper what makes it meaningful. |

Both plans use the same garment, story, options, demo price and storage rules. The linked studies show the visual starting points. The [current EKO demo](https://jit380.github.io/is117-brand-studio/) supports a temporary bag. Saved checkout and order history are proposed Build work.

**Two honest persuasion choices.** (1) **Liking:** the line about unseen burdens gives students a shared value they can recognize for themselves. (2) **Unity:** the continuous thread joins the story panels and invites the reader to see quiet strength as a shared human experience. Neither choice needs a popularity claim, paid membership or personal disclosure. Both follow the existing [Lover identity and brand specification](https://github.com/Jit380/is117-brand-studio/blob/feature/brand-001-first-branded-storefront/SPEC.md).

**Research and tools.** ASKET publishes flat garment measurements and Fresh Clean Tees shows models in named sizes. EKO has no measured sample, so both designs explain that limit beside the selector. Reuse semantic HTML, CSS and JavaScript on GitHub Pages for the storefront and VitePress for this record. React could share controls across views, but the two static layouts can use the same small checkout script. [Dated competitor comparison and original pages](./project) · [Research repository](https://github.com/Jit380/white-shirt-research) · [Storefront repository](https://github.com/Jit380/is117-brand-studio)

## Four shopper stories and planned checks

| As the shopper, I want to… | How another person can check each version |
| --- | --- |
| 1. Understand the shirt's meaning so I can decide whether it fits my style. | Starting on the landing page, find the meaning and the shirt without hints. Explain the promise in your own words and identify which detail communicated it. |
| 2. Choose a demo size so I know what I am adding. | Try adding without a size. Expect an accessible prompt and an unchanged bag. Select M and quantity 2. The review should show exactly two medium shirts and explain the sizing limit. |
| 3. Review the total before confirming so I can catch mistakes. | Using a fictional $20 unit price and zero demo tax and shipping, change quantity from 2 to 1 and back. Expect $40 → $20 → $40. Cancel before confirmation and check that no order was saved. |
| 4. Recover my demo receipt so I can verify what I ordered. | Confirm two M shirts. Copy the generated reference and $40 total. Reload, open **Demo order history**, and find exactly one row matching the copied reference, M, 2 and $40. Open the other version in the same browser and find that same row. |

**How JavaScript will remember it.** On confirmation, generate one reference and build an order containing size, quantity, unit price and total in integer cents. Append it to a JSON array under the same EKO-specific localStorage key in A and B. Show confirmation only after the write succeeds. On reload, read and parse that key to render history. A repeated tap must reuse the confirmation, and a blocked write must show an error. Store only fictional order data and provide a clear-history control. No names, email, addresses, card data or payments. [Course save-and-reload example](https://kaw393939.github.io/is117-demo-days/examples/submissions/run-examples.html)

## React, access and measurement

The [React documentary](https://www.youtube.com/watch?v=8pDqJVdNa44) explores how developers kept changing interfaces consistent. In EKO, a reusable **OrderSummary** component could display size, quantity and total in both layouts. Quantity is **state**: changing 2 to 1 should update both the line item and total from the same value. Rendering a summary does not itself save an order. Only confirmation writes the receipt.

- **Keyboard:** Complete stories 2–4 with Tab, Shift+Tab, arrow keys and Enter. Check visible focus, announced errors and a reachable history link after confirmation.
- **Phone:** At 320 and 375 CSS pixels and on a classmate's phone, complete the same task with no clipped controls or horizontal scrolling.
- **Measurement:** Use a stopwatch to time landing-page entry to a correct bag review. Alternate which version classmates try first. Record time, requests for help and whether they can explain the promise. Reconsider A if it repeatedly delays checkout without improving understanding. These are planned observations.

## Plan revision after instructor clarification

**Front-end simulation.** Publish A and B under the same EKO GitHub Pages site. JavaScript calculates the fictional total and saves the receipt in this browser. Checkout requires no backend, payment processor, account or form submission. Repeat story 4 on the published URL with optional analytics declined.

**Accessibility check.** Alongside the phone and keyboard checks, use VoiceOver or NVDA to identify the size selector, hear the missing-size message and read the final total. At 200% zoom, confirm all actions remain reachable and labels stay readable.

**Google Analytics 4 usage plan.** Count successful simulated checkouts with one event, `demo_checkout_complete`, labeled A or B. Fire it only after the local save succeeds. Reloading history must add zero events. Counts show use among consenting visitors; the timed peer task helps explain differences. In a future build, create a GA4 web stream and verify one deliberate action produces one event in DebugView. Find aggregate counts by event name in GA4’s Events report. [DebugView instructions](https://support.google.com/analytics/answer/7201382)

**Privacy check before enabling analytics.** Explain the purpose and provider in a short notice and offer an optional analytics choice. Load the Google tag only after opt-in. Test that declining sends no Google Analytics requests, withdrawing stops future collection, and the main task works either way. Use fixed labels and clean URLs. Exclude names, email, form text and order references. Check cookie-consent obligations for the audience before release. [Google’s personal data guidance](https://support.google.com/analytics/answer/6366371) · [EU cookie guidance](https://europa.eu/youreurope/business/growing/digitalising/online-privacy/index_en.htm)

**Document review.** This revision responds to instructor guidance. Jit and the partner should each read one story and its pass condition. Record the partner’s explanation, then link the resulting edit or explain why the wording stays. Ask the partner to retry in [review issue #4](https://github.com/Jit380/white-shirt-research/issues/4). Partner feedback on this revision is pending.

## Decisions and classmate review

| Decision reviewed with AI | Evidence and disposition |
| --- | --- |
| Which layout leads? | AI proposed product-first for fast size access. Jit chose story-first because meaning gives this shopper a reason to buy. Keep a direct jump to the shirt and test both paths. |
| What can sizing copy promise? | Retain the disclosure already backed by the [fit research decision](https://github.com/Jit380/white-shirt-research/issues/1) and [storefront fix](https://github.com/Jit380/is117-brand-studio/pull/4). A fit guarantee would require garment measurements. |
| What checkout belongs in this milestone? | The course example requires a reload check. Plan local demo storage and a fixed fictional price. Implementation, timing and participant results belong to Build. |

**Peer review pending.** [Classmate request #4](https://github.com/Jit380/white-shirt-research/issues/4) asks a reviewer to explain story 4 and how they would test it. Record their actual words, the decision and reason, then link the revision and ask them to retry before closing. The [earlier sizing walkthrough](https://github.com/Jit380/is117-brand-studio/issues/3) is a separate request.

[Built versions, checkout screenshots and Improve evidence](./improve)
