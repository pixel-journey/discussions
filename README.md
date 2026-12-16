# Pixel Journey Discussions

**The hub for ideas across the Pixel Journey labs and the WAX blueprint catalog.**

This repository is the written front door. Organization Discussions, once enabled in the org settings, are where the threads themselves live. This README is the map of what belongs in which thread. It is not a milestone tracker. We have not published a curriculum DAG here yet.

---

## Start here

- What the labs are for (build, teach, research, showcase): [WHO-THESE-REPOS-ARE-FOR.md](https://github.com/pixel-journey/pixel-journey-standards/blob/main/standards/educational-blueprints/WHO-THESE-REPOS-ARE-FOR.md)
- How deep a lab should go: [PEDAGOGY-4-TIER-STANDARD.md](https://github.com/pixel-journey/pixel-journey-standards/blob/main/standards/educational-blueprints/PEDAGOGY-4-TIER-STANDARD.md)
- Which packages to import: [late-2026-stacks.md](https://github.com/pixel-journey/pixel-journey-templates/blob/main/ai-prompts/knowledge-banks/late-2026-stacks.md)
- Public contracts and when a client is not enough: [PUBLIC-PRIMITIVES.md](https://github.com/pixel-journey/wax-ecosystem-blueprint-catalog/blob/main/PUBLIC-PRIMITIVES.md)

A lot of quest repositories are already public. Some are still private. Do not describe the whole org as private preview.

---

## Categories

| Category | What belongs here |
| --- | --- |
| **Blueprint ideas** | A new `wax-*` tool, before anyone opens a second repo for a topic we already have |
| **WAX and Antelope Q&A** | AtomicAssets, Alcor, Hyperion, WharfKit, permissions |
| **Entropy** | Which of the three levels a mechanic actually needs |
| **Generative art** | Pixel rendering, seeds, and what the seed is not allowed to decide |
| **Security** | Permissions, multisig, key rotation, what not to sign |
| **Px ecosystem** | Hot or Not, wallets, PFPs, leaderboards, packages |
| **Teaching and docs** | Using a lab in a workshop or a course you already run |
| **Show and tell** | Forks and experiments, labeled as experiments |
| **Announcements** | Releases. Read-only when Discussions supports that |

---

## Entropy, said once

A transaction id plus a finalized block header is a social seed. Anyone can recompute it after inclusion. The sender can still retry before that. Use it for a pairing or a vote. Do not use it for a prize.

Two people who can both walk away need commit-reveal. A paid drop on WAX needs `orng.wax`. That contract is WAX-only. A transaction id is not an MPC nonce.

Client-side state is not custody. "No custom contract" is the default, not a proof that the flow is atomic.

---

## How to post

1. Search the org first. If a public or private repo already covers the ABI or the formula, talk about extending it.
2. Put the thread in one category.
3. If you are describing a live vulnerability, do not post the recipe here. Use the security contact in the repo that owns the code.
4. Do not claim a school reviewed the work. Teachers are welcome to use the labs. See the teaching note in the standards repo.

---

## Links

- Docs: [docs.pixeljourney.xyz](https://docs.pixeljourney.xyz)
- Standards: [pixel-journey-standards](https://github.com/pixel-journey/pixel-journey-standards)
- Templates: [pixel-journey-templates](https://github.com/pixel-journey/pixel-journey-templates)
- Org: [github.com/pixel-journey](https://github.com/pixel-journey)
