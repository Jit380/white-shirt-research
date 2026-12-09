# EKO · Checkout Improve submission

**IS117-005 · December 3, 2026.** A college student browsing on a phone wants a simple shirt that expresses something personal. The original site explained the lotus and purple thread and let the shopper choose a size, but refreshing erased the bag. The Build goal was to review a fictional purchase and find the exact receipt again, without giving EKO any personal details.

[Open EKO](https://jit380.github.io/is117-brand-studio/) · [Try product-first](https://jit380.github.io/is117-brand-studio/?view=product) · [Approved Plan](./plan) · [Research behind the size guidance](./project)

## One shirt, two entrances

| | First impression | Trade-off to test with a shopper |
| --- | --- | --- |
| A · Story first, Jit’s choice | The shirt, knotted fabric and quilt introduce quiet strength. “The shirt” jumps directly to the selector. | The story gives the shopper a reason to buy. Can someone who is ready to order find the selector without help? |
| B · Product first | The shirt, $20 price and controls lead. “The meaning” leads back into the lotus story. | A ready shopper can begin sooner. Can they still explain what the shirt means? |

These are design intentions. The two versions share one product form and one checkout implementation. The walkthrough below records one classmate’s preference. Conversion was not measured. The fit disclosure appears beside the selector and during review because EKO has no measured sample.

## From bag to saved receipt

The bag groups shirts by size. Each line shows its quantity and extended price and supports adding, subtracting or removing. A review step gives the shopper a chance to edit the order before confirming. All arithmetic uses integer cents. Two medium shirts at 2,000 cents each, with zero demo shipping and tax, total 4,000 cents.

![Mobile bag with two medium shirts, editable quantity and a $40 total](/checkout/bag.jpg)

![Review screen showing two medium shirts and the final amount before confirmation](/checkout/review.jpg)

![Saved demo receipt with the lotus, order reference and quiet-strength message](/checkout/confirmation.jpg)

The images show the December 3 engineering walkthrough at a 375 CSS-pixel viewport, before the short-reference and review-copy changes.

## How saving works

The bag lives in memory. Confirming creates a reference with the browser’s random UUID generator and captures the selected sizes, quantities, unit prices and total. JavaScript reads and validates the current receipt array under `eko.demo.orders.v1`, appends this snapshot and writes it back to localStorage. A confirmation guard disables repeated submits during the write. Where available, a browser lock serializes changes across tabs. Only a successful write empties the bag and displays the reference.

History reads the same key in both layouts. A failed write leaves the bag intact and displays a retry message. Damaged history stays in place until the shopper explicitly clears it. Clearing requires confirmation. Receipts are local to the same origin and browser profile. Clearing site data deletes them. There is no account, payment, delivery, analytics tag or cross-device recovery.

## Engineering checks

| Check | Observed result |
| --- | --- |
| Formatting, HTML/CSS/JavaScript lint, Node server tests | Passed locally. Seven server tests passed. |
| Chromium browser suite | 27 passed, including seven new checkout cases. |
| Bag and review | Missing size produced an error. Zero quantity kept review disabled. Two M shirts changed from $40 to $20 and back. Adding two XL shirts produced $80. Removing both lines returned the total to $0. Canceling review left storage empty. |
| Persistence and recovery | A repeated confirmation produced one receipt. Reload and the other version returned the same reference and order details. Clear-history confirmation removed it. Simulated blocked writes and malformed stored data displayed errors and kept the bag. |
| Access and layout | Tests exercised 320, 375, 768 and 1280 CSS pixels, keyboard focus and Escape, reduced motion and horizontal overflow. Automated axe checks covered the existing pages and the 375px history dialog in both versions. |
| Mobile Lighthouse lab check, story-first | Local Chromium, Lighthouse 13.7.0. Initial performance 75 and accessibility 100. After smaller WebP versions of the original editorial images, performance 100 and accessibility 100. Largest contentful paint changed from 27.8 s to 1.6 s in these individual simulated runs. Real phone results may vary. |

## Published receipt check

On December 3, a Chromium browser at 375 × 812 opened the production Pages URL, chose M and quantity 2, reviewed $40.00 and confirmed. After a refresh, A displayed exactly one receipt. B displayed the same receipt in the same browser profile.

| Published view | Reference retrieved | Size | Quantity | Total |
| --- | --- | --- | ---: | ---: |
| A after refresh | `EKO-4bd32bb8-7497-4ba9-bf3d-36de9c92f38a` | M | 2 | $40.00 |
| B after switching | `EKO-4bd32bb8-7497-4ba9-bf3d-36de9c92f38a` | M | 2 | $40.00 |

Mobile Lighthouse runs against the published URLs scored 94 performance and 100 accessibility for A, and 91 performance and 100 accessibility for B. Each score describes a single lab run.

A second published walk used the keyboard for quantity, native radio selection, Add, Review, Confirm, history and Escape. The Review button showed a solid focus outline. [Tablet publication and live verification](https://github.com/Jit380/is117-brand-studio/actions/runs/47141826628) · [Pages artifact fix and release review](https://github.com/Jit380/is117-brand-studio/pull/8) · [Production evidence commit](https://github.com/Jit380/is117-brand-studio/commit/2a5afd6f8dfa8fe532b0be1536b0d1d69256e907)

## Feedback and decisions

**Learner decision.** Jit selected story-first because the meaning gives the shopper a reason to buy. An earlier learner visual review asked for a smaller lotus, adjacent text and a continuous purple thread. The resulting [lotus and thread revision](https://github.com/Jit380/is117-brand-studio/commit/90645787c66ec4b17888f3abc88b77e4075c5e2e) remains part of the site.

**AI contribution.** AI recommended product-first as an alternate entry, implemented the approved paths, and exercised the checkout in a browser. A draft receipt banner cropped the lotus out on a phone. Inspecting the screenshot led to a new crop from the original image. The performance check led to smaller image downloads. At 768 × 812 the product-first size controls initially started below the screen. Extending the compact photo layout to the tablet breakpoint brought size M into the initial viewport at all four tested widths.

### Mayumi Zurita’s walkthrough · December 7, 2026

Mayumi tested the published story-first and product-first versions in desktop browser phone emulation. At 375 × 812 she confirmed two medium shirts for $40.00 in each version, found the same receipts after refresh and switching layouts, and preferred B because its controls were visible on entry. At 320 × 640 and 375 × 812 she checked navigation, the missing-size error and keyboard size selection. Her earlier Plan review also documented the expected save-and-reload behavior and clarified the need for a clean starting history. [Checkout feedback][feedback9] · [Mobile and sizing feedback][feedback10] · [Plan feedback][plan12]

| Peer feedback | Design decision | Implementation | Commit / PR | Verification |
| --- | --- | --- | --- | --- |
| A’s opening lacked an obvious purchase path. [#9][feedback9] | Accept a direct purchase shortcut while retaining the story. | Added “Shop the shirt · $20” below A’s headline. | [Storefront commit][storefront-commit] | First viewport at 320, 375, 768 and 1280px. Activating it lands at the product form. |
| The header scrolled out of reach at 320px. [#10][feedback10] | Accept a compact sticky header and keep all three destinations available. | The meaning, The shirt and Bag remain accessible at widths up to 800px, with 44px targets. | [Storefront commit][storefront-commit] | Bag reached in one activation after scrolling at 320, 375 and 768px. |
| The shirt link landed on the photo. [#10][feedback10] | Accept a direct link to the controls. | The shirt links to the named product form. | [Storefront commit][storefront-commit] | Keyboard activation focused the form and brought sizes into view at all four widths. |
| The fit note gave no next step, and review omitted the limitation. [#10][feedback10] | Accept demo-only guidance and repeat the measurement limitation at review. | Choose your usual regular-tee size for the demo. Measurements are unavailable, as stated by the selector and in review. | [Storefront commit][storefront-commit] | Selector description and review text checked during the M × 2, $40 journey. |
| The full order reference was difficult to compare on a phone. [#9][feedback9] | Accept a short display label with the complete UUID available for exact matching. | Confirmation and history show a short reference that expands to the full identifier. | [Storefront commit][storefront-commit] | Full ID, size, quantity and $40 total matched after reload and switching versions. A pre-existing receipt also passed the regression test. |

**December 9 engineering verification.** Rechecked the published storefront in Chromium at 320, 375, 768 and 1280px. In fresh browser profiles, each M × 2 order totaled $40, and both layouts exposed exactly one matching saved receipt after reload. At 375px, Cookie Preferences changed Essential Only to Accept All and kept the selection after reload. The four changed production files matched the release byte for byte. Formatting, lint, 7 Node server tests and 31 Chromium browser tests passed. Checks included keyboard navigation, automated axe scans, cookie preference changes and persistence, and the checkout and history behavior above. [Storefront deployment][storefront-run] · [Reply on #9][reply9] · [Reply on #10][reply10] · [Navigation evidence](https://github.com/Jit380/is117-brand-studio/issues/3#issuecomment-7567123248) · [Checkout closeout](https://github.com/Jit380/is117-brand-studio/issues/5#issuecomment-7567123509)

**Independent retest pending.** Mayumi’s December 7 testing predates these changes. [Final peer verification #11][peer11] asks for observations on the new purchase path, navigation, sizing, references, branding and cookie controls.

## Independent retest script

> On your phone, open EKO and tell me what the shirt means to you. Find the shirt and try adding it without a size. Then add two medium shirts. Change the quantity to one and back to two. Review the total and confirm the demo order. Expand the short reference and copy the full identifier, then refresh and find your receipt. Open the other version in the same browser and find it again. What reference, size, quantity and total did you see in each version? Where did you hesitate? Please include your device, browser and which version you tried first.

Record the reviewer’s actual words, the decision and reason, any fixing commit and the result of their retest. Also try a physical phone, 200% zoom and VoiceOver or NVDA. [Final storefront retest][peer11] · [Plan review](https://github.com/Jit380/white-shirt-research/issues/4) · [Sizing walkthrough](https://github.com/Jit380/is117-brand-studio/issues/3)

## Demo Day speaking notes

“EKO is for a college student shopping on a phone who wants a plain white shirt to carry personal meaning. I chose story-first because the message of quiet strength gives that shopper a reason to buy. Someone who already knows what they want can jump to the shirt, or start with the product-first version.

“I’ll select M and add two. The review shows $40. When I confirm, JavaScript saves the reference and order details in this browser. Watch what happens when I refresh and open the other version. Both show the same receipt.

“AI helped implement and test the flow. One quality check was comparing the exact reference after reload. Checking only for a confirmation message would have missed a failed save. Earlier visual feedback shaped the smaller lotus and continuous thread. Mayumi verified the original $40 checkout and receipt persistence in both versions. Her retest of the follow-up changes is pending.”

The last paragraph is a draft for Jit to personalize after personally rehearsing. Add a firsthand learning observation and any subsequent peer result before presenting.

[Storefront source on the publishing branch](https://github.com/Jit380/is117-brand-studio/tree/feature/brand-001-first-branded-storefront) · [Research source](https://github.com/Jit380/white-shirt-research) · [Checkout issue](https://github.com/Jit380/is117-brand-studio/issues/5) · [Improve evidence issue](https://github.com/Jit380/white-shirt-research/issues/7)

[Checkout implementation](https://github.com/Jit380/is117-brand-studio/commit/f1a58417dc3bbc532272e42e73ea21244a27a9c1) · [Checkout PR #6](https://github.com/Jit380/is117-brand-studio/pull/6) · [Tablet correction and regression PR #7](https://github.com/Jit380/is117-brand-studio/pull/7) · [Storefront publication and live checks](https://github.com/Jit380/is117-brand-studio/actions/runs/47139766105)

[Improve submission PR #8 and engineering review](https://github.com/Jit380/white-shirt-research/pull/8)


[feedback9]: https://github.com/Jit380/is117-brand-studio/issues/9
[feedback10]: https://github.com/Jit380/is117-brand-studio/issues/10
[plan12]: https://github.com/Jit380/white-shirt-research/issues/12
[storefront-commit]: https://github.com/Jit380/is117-brand-studio/commit/7a993f1d7ad817c6d6086eeba3a30d30cd3f1d3c
[storefront-run]: https://github.com/Jit380/is117-brand-studio/actions/runs/48414571248
[reply9]: https://github.com/Jit380/is117-brand-studio/issues/9#issuecomment-7567148862
[reply10]: https://github.com/Jit380/is117-brand-studio/issues/10#issuecomment-7567148526
[peer11]: https://github.com/Jit380/is117-brand-studio/issues/11
