# Contributing to TokensCost.com

Thanks for your interest in contributing. TokensCost is a pricing intelligence platform — accuracy and freshness of data are the core value, so the most impactful contributions are around model coverage, pricing correctness, and data infrastructure.

---

## Ways to Contribute

### 1. Report a Missing Model
If a model isn't listed on TokensCost, open an issue with:
- Provider name
- Model name / API identifier
- Link to official pricing page
- Input and output price per 1M tokens (if known)

Use the issue label: `missing-model`

### 2. Report a Pricing Error
Pricing changes frequently. If you spot a discrepancy between what's shown and what a provider charges:
- Open an issue with the label `pricing-correction`
- Include the model name, the incorrect price shown, the correct price, and a source link (provider pricing page or API docs)

### 3. Submit a Pull Request
For code contributions:

1. Fork the repo and create a branch from `main`
2. Keep PRs focused — one fix or feature per PR
3. If adding a new model or data source, include the source URL in your PR description
4. Run any available tests before submitting
5. Open a draft PR early if you want feedback before finishing

### 4. Improve Documentation
Spotted something unclear in the README, API docs, or inline comments? PRs for docs are welcome and fast to review.

---

## Data Standards

When submitting pricing data, please follow these conventions:

- Prices are in **USD per 1,000,000 tokens** (1M token pricing)
- Distinguish between **input** and **output** pricing where applicable
- Note if pricing is **per request**, **per image**, or otherwise non-token-based
- Always link to the **official provider pricing page** as the source
- If a model has multiple tiers or context-dependent pricing, note all tiers

---

## Issue Labels

| Label | Use for |
|---|---|
| `missing-model` | Model not yet tracked on the platform |
| `pricing-correction` | Incorrect or outdated price data |
| `bug` | Something broken in the UI or API |
| `enhancement` | Feature request or improvement |
| `docs` | Documentation fix or addition |
| `question` | General question about the platform |

---

## Code of Conduct

Keep it professional. This is a small project — be direct, be constructive, and respect others' time. Issues or PRs that are low-effort, spammy, or off-topic will be closed without comment.

---

## Questions?

Reach out at [hello@tokenscost.com](mailto:hello@tokenscost.com) or open a GitHub Discussion.