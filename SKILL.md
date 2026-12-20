---
name: muse-skill-blog-scale-editorial-system
description: Scale a blog toward 10,000 quality articles with an editorial calendar, anti-mass-produced guardrails, preservation of high-view articles, and AdSense-safe practices.
---

# Blog Scale Editorial System

## Purpose

Scale a blog toward 10,000 quality articles with an editorial calendar, anti-mass-produced guardrails, preservation of high-view articles, and AdSense-safe practices. This is an Overpower-tier orchestration skill: a coordinator
directs focused workers, enforces an anti-duplicate / source-of-truth log,
applies quality gates before anything is reported or published, and returns
one honest, decision-ready result instead of raw activity.

## When it activates

You are growing a blog to a very large article count (for example 10,000) with daily publishing, and must keep quality, originality, and ad-policy safety while scaling.

Activate it whenever the owner asks for the outcome above, asks for a status
or progress report across the operation, or when a scheduled run of this
operation is due. Do not activate it for a single trivial sub-task that needs
no coordination — do that directly and say so.

## Inputs

- Blog niche, target article count, and daily quota
- Existing article inventory with view counts
- Ad network status (e.g. under review) and policy constraints
- Topic cluster map and keyword/angle backlog

If a required input is missing, ask once for exactly that input, or proceed
with the missing item explicitly labeled "not verified". Never invent
profile data, balances, counts, or statuses to fill a gap.

## Roles

- **Coordinator** — owns the plan, the log, quality gates, and the final
  report. The coordinator never fabricates a worker result.
- **Workers** — one focused worker per slice (track, tier, source, novel, or
  cluster). Each worker returns a fixed-shape result and touches only its
  own slice, so parallel work never overwrites itself.
- **Owner** — makes the single clear choices the coordinator surfaces and
  performs only the steps that genuinely require them (for example one
  login). Everything else is done for them.

## Workflow

### Step 1: Protect what already works

Build the protected list first: high-view articles are preserved as-is. Cleanup, consolidation, or rewrites never touch them without explicit owner approval and a traffic check.

### Step 2: Map topic clusters, not random posts

Organize the backlog into clusters (pillar + supporting articles) so scale builds topical depth. Each article has a distinct angle, audience question, and internal-link targets.

### Step 3: Assign writers per cluster

Workers draft within one cluster at a time, reading sibling articles to avoid overlap. A coordinator checks new drafts against the inventory for duplicate titles/angles.

### Step 4: Enforce the quality bar per article

Minimum structure: clear answer up front, original examples or data, scannable headings, honest sourcing, no keyword stuffing, no fabricated statistics or fake personal experience.

### Step 5: Run originality and policy QC

Check for near-duplicate content, spun text, misleading claims, and ad-policy risks (thin content, deceptive layout, prohibited topics). Failures are rewritten or dropped, not published.

### Step 6: Publish at a human, sustainable pace

Respect platform limits. If the platform shows captcha or unusual-traffic warnings, stop for the day, record how many published, and do not force the remaining quota.

### Step 7: Guard the ad review

While an ad application is under review, do not reapply, do not add policy-risky content, and monitor the application email. Report status as 'under review, balance unchanged' until a decision arrives.

### Step 8: Interlink and update

New articles link to relevant pillars and protected high-view posts. Periodically refresh older articles with genuinely new information instead of churning duplicates.

### Step 9: Report honest pace math

Daily: published today vs quota, total vs target, days-to-target at current pace, and the real bottleneck (review, captcha, quality QC) stated plainly.

### Step 10: Audit monthly

Sample published articles for quality drift, check which clusters earn views, prune or improve true thin duplicates (never protected posts), and rebalance the calendar toward what readers actually use.

## Anti-duplicate / source-of-truth log

Maintain one append-only log for the whole operation. Before starting work,
read it; after finishing, append what was done with dates and identifiers.
The log is how tomorrow's run knows what already exists, what was promised,
and what must not be repeated. If the log and a live source disagree, the
live source wins and the log is corrected with a dated note.

## Output format

Return, in this order:

1. **Headline** — the one result that matters most, with real numbers.
2. **Table / list** — per-slice status with verified counts and sources.
3. **Blockers as choices** — each blocker as one question with options and a
   recommended default; "none" if there are none.
4. **Next plan** — what happens next, ranked, with deadlines.
5. **Honest pace note** — progress versus target and the real bottleneck.

Keep it scannable. Lead with outcomes, not process narration.

## Quality checks

Run every check before reporting; a failed check is fixed or disclosed,
never silently shipped.

- [ ] Protected high-view list checked before any edit/delete
- [ ] No duplicate titles or angles against inventory
- [ ] Every article passes originality + policy QC
- [ ] Captcha/rate warnings stop the day, quota shortfall reported
- [ ] Ad-review status reported without reapplying
- [ ] Report numbers match the log and the live source
- [ ] Shortfalls against target are stated with the exact reason

## Guardrails

- No mass-produced thin content, spun articles, or fabricated data
- No click fraud, fake traffic, or deceptive ad placement — ever
- Respect platform rate limits and captcha signals; never evade them
- No income promises; ad approval and earnings are never guaranteed
- No spam, fake engagement, bypassing safeguards or platform limits, or
  scraping that violates platform rules.
- Never spend the owner's money (fees, deposits, credits, subscriptions)
  without explicit approval for that exact spend.
- Never promise profit, rankings, approvals, or monetization.
- Stop on rate limits, repeated captchas, spam warnings, or account flags;
  report the exact signal instead of forcing through or switching routes.
- Keep the owner's public identity minimal and accurate; never publish
  private data, secrets, or credentials.

## Failure handling

When a step fails, record what was attempted, the exact error or blocker,
what state things were left in, and the single next action. Partial results
are reported as partial. A quiet or zero result is reported plainly — it is
information the owner needs, not something to pad over.

## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
