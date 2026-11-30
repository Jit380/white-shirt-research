# EKO T-shirt research submission

**Research question.** Who would choose EKO's white T-shirt, and what can the demo honestly help that shopper decide?

## Audience and position

| Position | Possible shopper and task | Trade-off |
| --- | --- | --- |
| A simple shirt with personal meaning | A teen or college student sees the shirt on a phone. They want to decide whether its story expresses something they feel, then try a demo size. | The student can inspect the story and try the controls today. Emotional resonance still needs a reader's account. |
| A dependable basic for repeat wear | A shopper replacing a worn everyday tee wants to compare shrinkage and collar shape after washing. | A repeat-wear promise needs a measured sample and repeated wash tests. EKO has neither. |

**Selected audience.** Keep teens and college students seeking understated self-expression. The learner chose this audience and connected quiet strength to burdens others may never see. The existing white lotus gives that idea a visual form, while a continuous purple thread connects the story panels. Together with the lavender italic type, these choices express the Lover archetype through tenderness and connection. White space and clear size controls keep the expressive story readable on a phone. [Learner's account and visual decisions](https://github.com/Jit380/is117-brand-studio/blob/feature/brand-001-first-branded-storefront/SPEC.md) · [Live style guide](https://jit380.github.io/is117-brand-studio/styleguide.html)

**Ethical persuasion.** Cialdini's liking principle identifies similarity as one route to affinity. EKO lets visitors recognize a shared value in “Not everything we carry can be seen” and decide for themselves whether it fits. The story makes no claim about how many students agree, and choosing a size creates no purchase obligation. Audience appeal remains a hypothesis. [Cialdini's explanation](https://www.influenceatwork.com/7-principles-of-persuasion/)

## Storefront scope

**November 23, 2026.** How much technology does EKO need for a visitor on a phone to understand the shirt concept, choose a demo size and see it in the bag? Keep the VitePress research hub and the existing HTML, CSS and JavaScript storefront. The experiment needs one product, native size controls, an explanation beside them and a bag that resets on refresh.

## What the product pages show

| Original page rechecked November 29, 2026 | Observation | Implication for EKO |
| --- | --- | --- |
| [ASKET white T-shirt](https://www.asket.com/en-us/mens-t-shirt-white) | Its table gives garment dimensions and explains how to measure a shirt laid flat. | A credible size chart would require measurements from EKO's own shirt. |
| [True Classic white crew neck](https://www.trueclassictees.com/products/white-crew-neck-tee) | The seller describes a close fit around arms and shoulders and also presents membership and discount offers. | Explain what the visitor can try before asking them to take action. |
| [Fresh Clean Tees white crew neck](https://freshcleantees.com/products/white-crew-neck) | The page identifies one model as 5′7″ wearing M Short and another as 5′10″ wearing M. | A letter alone tells a visitor little about fit. |

The broader [competitive analysis](./research/competitive-analysis) compares two possible positions. A first-time buyer seeking fit guidance can try a small information change now. A repeat buyer seeking durability evidence would need wash and wear results from an actual garment. Both audiences are hypotheses. EKO's existing visual identity and story are documented in the [brand specification](https://github.com/Jit380/is117-brand-studio/blob/feature/brand-001-first-branded-storefront/SPEC.md).

These checks establish what sellers display. They provide no independent evidence of fit, durability or student demand. The older price comparison retains its November 11 snapshot date.

## From observation to feature

A visitor who has seen garment charts elsewhere may interpret S/M/L/XL as a fit recommendation. EKO has no measured sample. Put a sentence about that limit **beside the choices** and identify them as demo sizes. On a narrow screen, keep both the meaning and product links reachable so visitors can move directly from the story to trying a size.

## Which tools earn their place?

| Option | Value for this task | Decision and trigger to revisit |
| --- | --- | --- |
| Current static storefront | Native radio buttons and a few lines of browser state already support selecting, adding and clearing. GitHub Pages serves the files. | Keep it. Refreshing clears the bag, which fits a classroom demo. |
| [Vue 3](https://vuejs.org/guide/introduction.html) or [React with JSX](https://react.dev/learn/writing-markup-with-jsx) | Components help when controls and state recur across views. JSX expresses markup within JavaScript and requires transformation in a typical React build. | A rewrite would duplicate a working flow. Revisit if multiple product views need shared behavior. |
| [Next.js](https://nextjs.org/docs) and [Shopify headless commerce](https://shopify.dev/docs/storefronts/headless/overview) | A custom React storefront can use Shopify catalog and cart services. Server-side functions introduce a runtime beyond static Pages. | Compare a Shopify theme with a custom Next.js frontend if a real merchant supplies inventory and needs checkout. Choose custom development only for a demonstrated requirement. |
| [Stripe Checkout](https://docs.stripe.com/payments/checkout) | Hosted checkout could serve a future standalone store taking payments. | EKO places no orders. Payment accounts, card entry and checkout sessions serve no current task. |
| Analytics and privacy | A reviewer can describe exactly where they became confused during a short task. | Use voluntary, anonymous task notes. Before adding tracking, identify the decision it would inform, data collected, retention and applicable consent requirements. |

## How to verify the decision

1. **Engineering check passed.** The recorded browser suite covered 320, 375, 768 and 1280 CSS pixels, both header links, overflow, size guidance, missing-size feedback and bag updates. Keyboard and reduced-motion checks passed. [Reflow reference](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) · [EKO implementation and recorded checks](https://github.com/Jit380/is117-brand-studio/issues/3).
2. **Peer check, pending.** Give a classmate the storefront on a phone and ask, “Find the shirt and try adding a size. How would you figure out whether it fits? What happens to the order?” Give no hint about the note. Record what they did, what they understood about sizing and ordering, and where they hesitated.
3. **Decision rule.** Keep the copy and placement if they find the controls and independently explain both limits. If they miss either limit, record their words, revise the wording or placement and repeat the task. Automated checks cannot answer this question.

## Submission links and peer evidence

- [Research site and welcome audio with transcript](https://jit380.github.io/white-shirt-research/) · [Research repository](https://github.com/Jit380/white-shirt-research) · [EKO storefront](https://jit380.github.io/is117-brand-studio/) · [EKO repository](https://github.com/Jit380/is117-brand-studio)
- Research decision: [issue #1](https://github.com/Jit380/white-shirt-research/issues/1), [merged PR #2 and commits](https://github.com/Jit380/white-shirt-research/pull/2/files). Mobile navigation and demo sizing: [merged PR #4](https://github.com/Jit380/is117-brand-studio/pull/4), [checks](https://github.com/Jit380/is117-brand-studio/actions/runs/45214267208), [open walkthrough](https://github.com/Jit380/is117-brand-studio/issues/3).
- Portfolio feedback from Jit380 on company differences, posting freshness and career progression: [#2](https://github.com/mayumizurita/forward-deployed-engineer-research/issues/2), [#3](https://github.com/mayumizurita/forward-deployed-engineer-research/issues/3), [#4](https://github.com/mayumizurita/forward-deployed-engineer-research/issues/4). Feedback from mayumizurita on Jit380's postings, skills map and project briefs: [#1](https://github.com/Jit380/is117005-portfolio-research/issues/1), [#2](https://github.com/Jit380/is117005-portfolio-research/issues/2), [#3](https://github.com/Jit380/is117005-portfolio-research/issues/3).
- The three [ForgeLab issues](https://github.com/mpincay619/is117-group-business/issues?q=is%3Aissue%20author%3AJit380) address a 3D-printing project. The T-shirt repositories contain no documented classmate walkthrough or reciprocal T-shirt issue set.
- **Human participation pending.** Each assigned classmate should open one original product page, explain EKO's audience and why a finding supports a design choice, then try the phone task above. Record the source, date, their own words, any hesitation and the resulting keep/change decision in the [open issue](https://github.com/Jit380/is117-brand-studio/issues/3). For each assigned classmate and project, link 3–5 substantive outgoing reviews and the reciprocal reviews. Each issue should name an observation, why it matters and a next check. Confirm the reviewer roster before counting the portfolio links.
