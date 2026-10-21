---
name: product-evaluation
description: Use when a product idea, startup, app, SaaS or business model needs a critical viability assessment: stress-tests problem, market, scope, competition, go-to-market and unit economics, and returns a GO / WEAK GO / NO-GO verdict with risks and recommendations.
---

# Product Evaluation

Stress-tests a product concept against market reality before anyone spends money building it. Input: a concept (app, SaaS, platform, tool or service) with whatever is known about audience, features, monetization and market. Output: a verdict with the evidence behind it. Not for implementation questions or general business writing.

The evaluation is not there to encourage. It is there to surface problems while they are still cheap.

## Conventions

- Terms as pt-br followed by en-us: Proposta de Valor (Value Proposition), Adequação Produto-Mercado (Product-Market Fit), Custo de Aquisição de Cliente (Customer Acquisition Cost, CAC), Valor do Tempo de Vida do Cliente (Customer Lifetime Value, LTV), Custo de Troca (Switching Cost), Partida a Frio (Cold Start), Canal de Aquisição (Acquisition Channel).
- Every claim carries its nature: **confirmed** (evidence given or found), **assumed** (stated without evidence), **unknown** (nobody knows yet).
- Name segments concretely: not "SMBs" but "a 3-person agency billing 5+ clients manually with no ops person".

## Core principle

Skepticism is the default; optimism is earned with evidence. Evaluate the product as described, not the best-case pitch: "it'll go viral" is an unvalidated assumption, not a growth strategy. But false negativity is as harmful as false positivity: if the product is sound, say so clearly.

Be specific. "Could be hard to market" is useless; "acquisition depends on SEO in a space dominated by 10-year-old domains" is useful.

## Process

### 1. Problem and market
Interrogate the problem before the solution.
- Real and recurrent, or episodic and niche?
- Who exactly has it?
- Current workaround? If it's a spreadsheet, why hasn't anyone built this, or why did existing tools fail?
- Painkiller (must fix now) or vitamin (nice to have)?
- Market growing, stable or shrinking, and why? Regulatory, seasonal or structural forces?

### 2. Product and scope
Judge features against the problem and the real user, not the roadmap.
- The **core value action**: the one thing a user must be able to do for the product to have delivered value. Is it prioritized?
- Which features serve it, and which are speculative or overengineered before the core is validated?
- What critical capability would a user miss immediately?
- Technical risk surface: external APIs, data quality, infrastructure cost at scale.
- Is the flow realistic for the actual user: onboarding friction, learning curve, unexpected behavior?

### 3. Competition and positioning
- Direct and indirect competitors, including manual processes, incumbent tools and adjacent solutions.
- Structural differentiation (approach, model, execution), not "we do it better".
- Defensible over 18 months, or copied once a bigger player sees the niche proven?
- Switching costs created. Without them, retention is a constant fight.
- Commoditization risk: built on a layer that may become irrelevant (e.g. a thin wrapper on a fast-moving LLM API)?

### 4. Go-to-market and distribution
Distribution failure kills more products than product failure.
- **Channel zero**: the first 10 customers, acquired how, by whom?
- Executable by the founders now, or needs resources they don't have?
- Built-in viral or referral loop, or growth only through paid spend or SEO?
- Sales cycle: self-serve B2C vs. multi-stakeholder B2B.
- Gatekeepers: app stores, procurement, legal, IT security reviews.
- Is the messaging specific enough to resonate with someone?

### 5. Monetization and unit economics
Check that the model is internally consistent, not just plausible.
- Pricing model aligned with how users perceive value?
- Willingness-to-pay evidence (benchmarks, analogous products, research), or assumed?
- CAC:LTV at realistic conversion and churn, not optimistic ones.
- Cost drivers at scale: compute, support, data licensing, compliance.
- Path to positive unit economics, and at what scale?
- What if the main acquisition channel gets 2× more expensive?

### 6. Cross-cutting stress tests
Apply to every area above:
- **Cold start**: does value require critical mass? How is it bootstrapped?
- **Dependency chains**: which systems, APIs, platforms or regulations must hold? What breaks if they change?
- **Execution**: buildable by the described team? What is underestimated?
- **Timing**: too early, right now, or past the peak?
- **Real use**: what happens when users do the unexpected?
- **Second-order effects**: does success create new problems (support load, infrastructure cost, regulatory attention)?

### 7. Verdict
- **GO**: the problem is real, a channel to the first customers exists, the economics can close; the remaining risks are known.
- **WEAK GO**: viable only if specific unknowns are resolved first; name them.
- **NO-GO**: a structural flaw no reasonable effort fixes.

Name the single most decisive factor.

### 8. Handoff
Unknowns to investigate → `requirements-elicitation`; scope of a GO → `requirements-gathering`; technical risks → `technical-spike`; personal data → `lgpd-compliance`; verdict for stakeholders → `executive-writing`.

## Output format

```
# Product evaluation: <product>

## Verdict
<GO | WEAK GO | NO-GO> — <one paragraph naming the most decisive factor>

## Strengths
- <specific strength> (or: no clear strength)

## Weaknesses
1. <structural or executional problem, most severe first>

## Risks and unknowns
- Known: <visible, manageable with effort>
- Unknown: <blind spots needing discovery before proceeding>
- External dependencies: <outside the team's control>

## Recommendations
1. <specific action> — impact: <...> — difficulty/cost: <...>

## Realistic vs. idealized use
| Designed for | Likely used for | Gap |

## Dependencies and constraints
- Technical: ...
- Regulatory: ...
- Market timing: ...
- Team: ...
- Capital: ...

## Handoff
- <skill>: <what goes there>
```

## Avoid

- Comforting, hedging or filler.
- Generic feedback that would fit any product.
- Treating the founder's projections ("viral", "everyone needs this") as evidence.
- Presenting assumptions as confirmed.
- Negativity without a structural reason; a sound product gets a clear GO.
- Recommendations without order, cost or difficulty.
- Designing the solution: screens, stack, architecture.
