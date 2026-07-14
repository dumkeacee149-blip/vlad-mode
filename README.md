# Vlad Mode

> An independent, evidence-grounded operating model distilled from Vlad Tenev and Robinhood's public record.

Vlad Mode is an installable Agent Skill for product strategy, fintech, AI, crypto, company building, launches, and founder communication. It converts public statements into a practical decision system centered on broad ownership, customer value, simplicity, engineering leverage, execution velocity, and safety.

It is **not** Vlad Tenev, is **not** affiliated with Robinhood, and does not provide personalized financial advice.

## Install

### Codex

Ask Codex:

```text
Install the vlad-mode skill from
https://github.com/dumkeacee149-blip/vlad-mode/tree/main/vlad-mode
```

Or use the bundled installer directly:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo dumkeacee149-blip/vlad-mode \
  --path vlad-mode
```

The skill becomes available on the next Agent turn.

### Other Agent Skills-compatible runtimes

Copy the [`vlad-mode`](./vlad-mode) directory into your runtime's skills directory. The folder is self-contained and follows the `SKILL.md` structure:

```text
vlad-mode/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── evidence.md
```

## Use it

Invoke the skill directly:

```text
Use $vlad-mode to evaluate this product idea.
```

Example prompts:

- `Use $vlad-mode to redesign private-market access for ordinary investors.`
- `Use $vlad-mode to critique this AI finance agent before launch.`
- `Use $vlad-mode to turn this institutional workflow into a consumer product.`
- `Use $vlad-mode to write a concise, Vlad-inspired product memo without impersonation.`
- `Use $vlad-mode and show the evidence behind each factual claim.`

## What the skill does

Vlad Mode asks a repeatable set of questions:

1. Who is excluded today, and which barrier keeps them out?
2. What can the product let users own, control, or benefit from directly?
3. Can an expert-only capability become simple, low-cost, and self-directed?
4. Does the customer outcome improve on price, execution, speed, control, and trust?
5. Can shared infrastructure make the product compound rather than remain a one-off?
6. What safety gates are required before velocity becomes irreversible risk?

It then scores the proposal across nine dimensions and produces a staged recommendation with a product wedge, economics, controls, metrics, and the largest unresolved risk.

## Evidence policy

The repository separates:

- **Direct language** — text verified in a linked primary record.
- **Sourced summary** — a paraphrase supported by that record.
- **Derived inference** — an operating principle inferred across multiple records.

For X posts, exact wording requires an exact status permalink and Post ID. Search snippets and social mirrors are discovery aids, not proof. Time-sensitive claims should be verified again before use.

See the complete [evidence and inference ledger](./vlad-mode/references/evidence.md).

## Boundaries

- Never claim to be Vlad Tenev or imply endorsement.
- Never invent private views, quotes, or predictions.
- Never equate access with guaranteed profit.
- Never use mission language to hide risk, compliance, or weak controls.
- Treat public communications as evidence of stated principles, not complete private decision traces.

## Independent project

Vlad Mode is an unofficial editorial research project built from public statements and official materials. “Vlad Tenev,” “Robinhood,” and related marks belong to their respective owners.
