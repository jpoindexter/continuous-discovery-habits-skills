# Continuous Discovery Habits for Codex

43 focused skills adapted from Teresa Torres’s *Continuous Discovery Habits* (2021). Each skill is an operating procedure with a trigger, steps, a usable output, and a chapter and PDF page reference. [Official book page](https://www.producttalk.org/continuous-discovery-habits-book/)

Start with the decision in front of you. Use the tree to connect the skills as the evidence changes. The `cdh-` prefix keeps these book-specific workflows identifiable alongside broad product-management skills.

## Install

Clone the repository where you want to keep it, then link its skill directories into your Codex user skill directory.

```sh
gh repo clone jpoindexter/continuous-discovery-habits-skills
cd continuous-discovery-habits-skills
python3 install.py
```

The installer uses `${CODEX_HOME:-$HOME/.codex}/skills`. It can be rerun and reports a conflict if another skill already occupies a destination. Keep the checkout in place so the linked skill files remain available.

In the Codex composer, type `$cdh-` and choose a skill. For example:

> $cdh-select-target-opportunity Compare the three sibling opportunities on this branch and choose the next one to investigate.

[Extraction and source notes](notes/extraction.md) · [Worked example](notes/worked-example.md)

## Skill index

### Outcomes and team cadence

- [`cdh-align-product-trio`](skills/cdh-align-product-trio/SKILL.md) · Align a product trio
- [`cdh-plan-weekly-discovery`](skills/cdh-plan-weekly-discovery/SKILL.md) · Plan the weekly discovery rhythm
- [`cdh-set-product-outcome`](skills/cdh-set-product-outcome/SKILL.md) · Set a product outcome
- [`cdh-negotiate-outcome`](skills/cdh-negotiate-outcome/SKILL.md) · Negotiate the trio’s outcome
- [`cdh-stage-learning-before-targets`](skills/cdh-stage-learning-before-targets/SKILL.md) · Set a learning goal for an unfamiliar outcome
- [`cdh-choose-leading-indicator`](skills/cdh-choose-leading-indicator/SKILL.md) · Choose a nearer measure for a slow outcome
- [`cdh-balance-customer-business-value`](skills/cdh-balance-customer-business-value/SKILL.md) · Reconcile customer and business value

### Customer evidence

- [`cdh-map-current-experience`](skills/cdh-map-current-experience/SKILL.md) · Map the customer’s current experience
- [`cdh-automate-interview-recruiting`](skills/cdh-automate-interview-recruiting/SKILL.md) · Set up recurring interview recruiting
- [`cdh-plan-story-questions`](skills/cdh-plan-story-questions/SKILL.md) · Translate research questions into story prompts
- [`cdh-interview-for-stories`](skills/cdh-interview-for-stories/SKILL.md) · Interview for specific customer stories
- [`cdh-create-interview-snapshot`](skills/cdh-create-interview-snapshot/SKILL.md) · Create an interview snapshot
- [`cdh-draw-customer-stories`](skills/cdh-draw-customer-stories/SKILL.md) · Draw a customer’s individual journey
- [`cdh-observe-customer-work`](skills/cdh-observe-customer-work/SKILL.md) · Observe customer work in context

### Opportunity decisions

- [`cdh-build-opportunity-solution-tree`](skills/cdh-build-opportunity-solution-tree/SKILL.md) · Build an Opportunity Solution Tree
- [`cdh-diagnose-discovery-bottleneck`](skills/cdh-diagnose-discovery-bottleneck/SKILL.md) · Diagnose the next discovery move
- [`cdh-extract-customer-opportunities`](skills/cdh-extract-customer-opportunities/SKILL.md) · Extract customer opportunities
- [`cdh-structure-opportunity-space`](skills/cdh-structure-opportunity-space/SKILL.md) · Structure the opportunity space
- [`cdh-audit-opportunity-branches`](skills/cdh-audit-opportunity-branches/SKILL.md) · Audit an opportunity branch
- [`cdh-select-target-opportunity`](skills/cdh-select-target-opportunity/SKILL.md) · Select a target opportunity
- [`cdh-retire-or-defer-opportunity`](skills/cdh-retire-or-defer-opportunity/SKILL.md) · Retire or defer an opportunity

### Solutions and assumptions

- [`cdh-generate-solution-options`](skills/cdh-generate-solution-options/SKILL.md) · Generate solution options
- [`cdh-break-ideation-fixation`](skills/cdh-break-ideation-fixation/SKILL.md) · Break ideation fixation
- [`cdh-shortlist-solution-options`](skills/cdh-shortlist-solution-options/SKILL.md) · Shortlist solution options for testing
- [`cdh-story-map-solution`](skills/cdh-story-map-solution/SKILL.md) · Story-map a candidate solution
- [`cdh-surface-solution-assumptions`](skills/cdh-surface-solution-assumptions/SKILL.md) · Surface hidden solution assumptions
- [`cdh-run-discovery-premortem`](skills/cdh-run-discovery-premortem/SKILL.md) · Run a discovery premortem
- [`cdh-walk-opportunity-tree-links`](skills/cdh-walk-opportunity-tree-links/SKILL.md) · Walk the links in an Opportunity Solution Tree
- [`cdh-explore-potential-harm`](skills/cdh-explore-potential-harm/SKILL.md) · Explore potential harm before testing a solution
- [`cdh-prioritize-assumptions`](skills/cdh-prioritize-assumptions/SKILL.md) · Prioritize assumptions for testing

### Tests and delivery

- [`cdh-design-assumption-test`](skills/cdh-design-assumption-test/SKILL.md) · Design an assumption test
- [`cdh-precommit-test-criteria`](skills/cdh-precommit-test-criteria/SKILL.md) · Precommit early assumption-test criteria
- [`cdh-sequence-assumption-tests`](skills/cdh-sequence-assumption-tests/SKILL.md) · Sequence and escalate assumption tests
- [`cdh-interpret-early-test-results`](skills/cdh-interpret-early-test-results/SKILL.md) · Interpret early assumption-test results
- [`cdh-learn-from-failed-solution`](skills/cdh-learn-from-failed-solution/SKILL.md) · Update the customer model after a failed solution
- [`cdh-instrument-assumption-evidence`](skills/cdh-instrument-assumption-evidence/SKILL.md) · Instrument a live assumption test
- [`cdh-scope-live-learning-slice`](skills/cdh-scope-live-learning-slice/SKILL.md) · Scope a small live learning slice
- [`cdh-measure-discovery-impact`](skills/cdh-measure-discovery-impact/SKILL.md) · Measure discovery’s effect on outcomes

### Learning and stakeholder decisions

- [`cdh-manage-discovery-cycles`](skills/cdh-manage-discovery-cycles/SKILL.md) · Manage discovery cycles
- [`cdh-show-discovery-work`](skills/cdh-show-discovery-work/SKILL.md) · Show discovery work to stakeholders
- [`cdh-co-discover-stakeholder-idea`](skills/cdh-co-discover-stakeholder-idea/SKILL.md) · Evaluate a stakeholder idea together
- [`cdh-work-backward-from-feature`](skills/cdh-work-backward-from-feature/SKILL.md) · Work backward from an assigned feature
- [`cdh-iterate-discovery-habits`](skills/cdh-iterate-discovery-habits/SKILL.md) · Improve one discovery habit

## Attribution

Teresa Torres, *Continuous Discovery Habits: Discover Products that Create Customer Value and Business Value*, Product Talk, 2021. These independent adaptations use original examples and point back to the book for the author's explanations and cases. [Product Talk](https://www.producttalk.org/continuous-discovery-habits-book/)
