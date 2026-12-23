# AGENTS.md — notioncollegeos

Notion College OS: a Notion template/product for students, built
around Notion MCP integration. Currently thin: one initial commit,
`docs/setup-guide.md`, opencode/OMOS config. The product itself
lives in Notion, not in this repo. Recheck repo state and MCP
capability before relying on dated assertions here.

## Direction (owner-set, 2026-12-22)

- Finish it and sell it on the Notion marketplace. Every decision
  is judged against "would a student pay for this template and
  succeed with it unaided?"
- Build against a realistic student workload (synthetic course
  examples for testing), generalize second. No personal course
  codes, workspace names, or owner details in shared context.
- This is a product repo, not a code repo: template structure,
  setup guide, screenshots, marketplace listing copy, and support
  docs are the deliverables. Code only where it serves setup or
  automation a buyer actually runs.

## Data scrubbing (hard gate)

- No personal data, course content, or owner workspace artefacts
  anywhere shipped or shown: template, repo files, screenshots,
  exports, logs, fixtures, and support examples all count.
- Test and demo data is synthetic, always. Scrub-check every
  export and screenshot before it leaves the owner's workspace.
- Keep the repo free of buyer data and support correspondence;
  support happens outside git.

## What "done" means — duplication checklist

Verify in a fresh workspace / clean account, not the owner's
populated one. Pass requires all of:
- Template duplicates with no broken relations, rollups, formulas.
- Linked databases, synced blocks, automations, buttons either
  survive duplication or are documented as manual reconnect steps.
- Assets (covers, icons, embedded files) present and licensed.
- Setup guide takes a non-technical student from purchase to
  using it for a real course in one sitting.
- Marketplace assets ready: listing copy, cover/screenshots
  (scrubbed), pricing decision recorded, refund/support stated.

## Gotchas

- Notion template duplication is lossy in known ways. Verify each
  feature survives; document what buyers reconnect manually
  instead of promising it just works.
- MCP capabilities, duplication limitations, seller terms, and
  marketplace rules are time-sensitive: check current Notion docs
  and seller terms at each work session, note the check date in
  the launch checklist, and never treat them as permanent.
- Do not require buyers to run MCP tooling to use the template.

## Scope guardrails

- Do not expand into a general "life OS." College scope is the
  product. Adjacent templates are separate products/decisions.
- Pricing, listing, and publishing are A-z's decisions. Safe
  first step for launch work is preparing drafts/checklists;
  publish nothing without explicit approval naming the listing.
