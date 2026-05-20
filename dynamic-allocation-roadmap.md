# Dynamic Allocation Roadmap

## Problem Statement

Lily needs a controlled way to route inventory from Product Master into downstream channels over time.

The system needs to answer:

1. Which SKUs, variants, and batches should be exposed on which channels?
2. When should inventory be listed, delisted, auctioned, held, or marked for disposal review?
3. How do we support cross-selling the same SKU and batch across channels without overselling?
4. How do we respect seller strategy, buyer restrictions, channel enablement, shelf life, pricing controls, and brand protection?
5. How can users create ad hoc automations with prompts such as "set this rule" without letting the model directly mutate inventory?

The goal is not uncontrolled liquidation. The goal is controlled recovery: maximize recoverable value while preserving inventory correctness, auditability, buyer controls, brand protection, and seller-approved workflows.

## Proposed Solution

Build Dynamic Allocation in stages.

The system should be a state-safe, rules-based allocation router first. Later versions can add simulation, feedback, ML scoring, and optimization.

The core architecture is:

```text
User prompt
  -> Model rule draft
  -> Backend validation
  -> User approval
  -> Rule engine execution
  -> Product Master / Channel state updates
  -> Audit log
```

The model should not directly execute inventory changes. It should translate user intent into structured rule drafts. The backend should validate scope, inventory, channels, restrictions, approvals, and state transitions before anything changes.

## Stage 1: MVP

### Goal

Prove the system works with deterministic rules, explicit approvals, and Product Master-safe execution.

### What It Includes

1. Product Master remains the source of truth.
2. Support batch-level allocation and channel exposure.
3. Prevent oversell across all channels.
4. Allow cross-selling with shared inventory, as long as hard reservations do not exceed available quantity.
5. Let users create rules manually or through model prompt-to-rule drafting.
6. Validate every rule before execution.
7. Require approval for risky or inventory-changing actions.
8. Write an audit log for every rule draft, approval, execution, skip, and failure.

### MVP Decision Type

This stage is a deterministic rules router with a state machine underneath.

```text
State machine = inventory and listing correctness
Rules router = explicit business logic
Model = natural-language-to-rule draft
Backend = validation and execution control
```

### Example 1: Shelf-Life Rule

User prompt:

```text
When Brand A makeup SKUs have 90 days or less shelf life remaining, delist them from marketplace and catalogs, then move remaining sellable quantity to Auction Template 1.
```

Structured rule draft:

```json
{
  "scope": {
    "brand": "Brand A",
    "category": "Makeup"
  },
  "trigger": {
    "type": "shelf_life_days_remaining",
    "operator": "<=",
    "value": 90
  },
  "actions": [
    {
      "type": "delist",
      "channels": ["marketplace", "catalogs"]
    },
    {
      "type": "create_auction_draft",
      "template_id": "auction_template_1"
    }
  ],
  "approval_required": true,
  "execution_mode": "draft"
}
```

### Example 2: No-Offer Rule

User prompt:

```text
If any skincare SKU has no offers after 30 days on marketplace, pause marketplace exposure and create an auction draft.
```

MVP behavior:

1. Model drafts the rule.
2. Backend resolves matching SKUs and batches.
3. Backend validates channel status and inventory.
4. User reviews affected inventory.
5. Rule executes only after approval.

### MVP Guardrails

1. Model cannot execute actions directly.
2. Product Master is the quantity source of truth.
3. Hard reservations cannot exceed available quantity.
4. Channel exposure can be shared, but sales and reservations must be globally enforced.
5. Every execution needs reason codes and audit records.
6. Ambiguous prompts require clarification.

## Stage 2: V1

### Goal

Make rules reusable, safer to operate, and easier to evaluate before execution.

### What It Adds

1. Saved rule library.
2. Rule templates by seller, brand, category, channel, or lifecycle stage.
3. Simulation mode.
4. Conflict detection between rules.
5. Better approval workflows.
6. Channel performance feedback.
7. Rule execution summaries.
8. More granular buyer eligibility and restriction checks.

### Example 1: Simulation

User prompt:

```text
Show me what would happen if we moved all sunscreen SKUs with less than 120 days shelf life to auction.
```

System response:

```text
Affected SKUs: 42
Affected batches: 57
Total available units: 18,400
Channels to delist from: Marketplace, Catalogs
Auction drafts to create: 12
Buyer restriction exceptions: 3 SKUs
Approval required: Yes
Estimated operational risk: Medium
```

Nothing changes until the user approves.

### Example 2: Saved Template

Template:

```text
Near-expiry auction fallback
```

Configurable fields:

```json
{
  "shelf_life_threshold_days": 90,
  "source_channels": ["marketplace", "catalogs"],
  "auction_template_id": "auction_template_1",
  "unsold_timer_days": 60,
  "final_action": "mark_for_disposal_review",
  "approval_required": true
}
```

### Example 3: Feedback Summary

After execution:

```text
Auction Template 1 results:
- 12 auction drafts created
- 9 auctions sold
- 2 auctions still active
- 1 auction unsold after 60 days
- 1 SKU marked for disposal review
```

### V1 Guardrails

1. Simulation must use the same validator as execution.
2. Rules need conflict detection before approval.
3. Users should see affected SKUs, quantities, channels, and skipped items.
4. Feedback should be tied to the rule version that caused the action.

## Stage 3: V2+

### Goal

Add ML-assisted recommendations and optimization without giving up deterministic execution.

### What It Adds

1. Demand scoring by channel.
2. Sell-through prediction.
3. Price acceptance probability.
4. Auction success probability.
5. Controlled recovery risk scoring.
6. Recommended allocation mixes.
7. Suggested threshold changes.
8. Learning loops from outcomes.
9. Strategy presets such as speed, value, balanced, and controlled recovery.

### Example 1: ML Recommendation

System recommendation:

```text
For Brand A skincare batch B-1029:

Marketplace sell-through probability: 22%
Catalog sell-through probability: 48%
Auction success probability: 71%
Controlled recovery risk: Medium

Recommended action:
Reduce marketplace exposure, keep catalog exposure for approved buyers, and create auction drafts for 40% of available quantity.
```

The recommendation still goes through rules and state validation before approval or execution.

### Example 2: Strategy-Based Allocation

Seller chooses:

```text
Strategy = Controlled Recovery
```

Recommendation:

```json
{
  "marketplace_exposure": "low",
  "catalog_exposure": "approved_buyers_only",
  "auction_quantity": 5000,
  "employee_store_quantity": 800,
  "disposal_review_quantity": 0,
  "reason": "High brand-risk score, low marketplace demand, strong auction probability among approved buyers."
}
```

### Example 3: Learning Loop

Original rule:

```text
Move SKUs to auction at 90 days shelf life.
```

Observed outcome:

```text
SKUs moved at 90 days recovered 34% value.
Similar SKUs moved at 120 days recovered 47% value.
```

Recommendation:

```text
Change the shelf-life trigger from 90 days to 120 days for this category.
```

### V2+ Guardrails

1. ML recommends; the rule engine executes.
2. Recommendations need explainable factors.
3. Auto-execution should be limited to low-risk, pre-approved rules.
4. High-risk actions need human approval.
5. All learned threshold changes should create a new rule version.

## Roadmap ASCII Diagrams

### Roadmap by Stage

```text
+------------------------------+------------------------------+------------------------------+
| Stage 1: MVP                 | Stage 2: V1                  | Stage 3: V2+                 |
|                              |                              |                              |
| State-safe rules router      | Reusable rules + simulation  | ML-assisted optimization     |
| Prompt-to-rule drafts        | Rule templates               | Demand / recovery scoring    |
| Backend validation           | Impact preview               | Strategy recommendations     |
| User approval                | Conflict checks              | Learning loop                |
| Audit log                    | Performance feedback         | Threshold tuning             |
+------------------------------+------------------------------+------------------------------+
| Shared foundation: Product Master, Channels, Seller Config, Buyer Rules, Audit Trail |
+-------------------------------------------------------------------------------------+
```

### Prompt Execution Flow

```text
User prompt
    |
    v
Model creates structured rule draft
    |
    v
Backend validates scope, quantities, channels, restrictions, conflicts
    |
    v
User reviews affected SKUs, batches, actions, skips, and risks
    |
    v
Rule engine executes state-safe actions
    |
    v
Product Master, channel listings, and audit log are updated
```

### Control Boundary

```text
+------------------+     +---------------------+     +----------------------+
| Model            | --> | Backend Validator   | --> | Rule Engine          |
| drafts intent    |     | proves it is valid  |     | executes transitions |
+------------------+     +---------------------+     +----------------------+
         |                         |                            |
         v                         v                            v
  No direct writes        Product Master checks       List / delist / reserve
  No inventory mutation   Buyer/channel checks        Auction / disposal review
  Clarifies ambiguity     Approval requirements       Audit every action
```

## Implementation Boundary

Do not start with ML optimization.

Start with:

1. Valid state transitions.
2. Reliable quantity math.
3. Rule parsing.
4. Backend validation.
5. Approval flow.
6. Audit logs.

Then add simulation and feedback.

Then add ML scoring and optimization.

## One-Line Summary

Dynamic Allocation should start as a Product Master-safe rules router with model-assisted rule drafting, then evolve into a simulation-backed and eventually ML-assisted controlled recovery optimization system.

## Detailed Stage 1 Diagrams

### Stage 1 System Components

```text
                         +-----------------------------+
                         | User / Operator             |
                         | "Set this rule..."          |
                         +--------------+--------------+
                                        |
                                        v
                         +-----------------------------+
                         | Model Prompt Interpreter    |
                         | - extracts scope            |
                         | - extracts trigger          |
                         | - extracts action sequence  |
                         | - asks for missing fields   |
                         +--------------+--------------+
                                        |
                                        v
                         +-----------------------------+
                         | Rule Draft                  |
                         | status = draft              |
                         | execution_mode = approval   |
                         +--------------+--------------+
                                        |
                                        v
+------------------+     +-----------------------------+     +------------------+
| Product Master   | --> | Backend Validator           | <-- | Channel Config   |
| quantities       |     | - scope resolution          |     | enabled channels |
| batch state      |     | - quantity checks           |     | templates        |
| reservations     |     | - restriction checks        |     | listing state    |
+------------------+     | - approval requirements     |     +------------------+
                         +--------------+--------------+
                                        |
                                        v
                         +-----------------------------+
                         | User Review + Approval      |
                         +--------------+--------------+
                                        |
                                        v
                         +-----------------------------+
                         | Rule Engine                 |
                         | state-safe execution        |
                         +--------------+--------------+
                                        |
                 +----------------------+----------------------+
                 |                      |                      |
                 v                      v                      v
        +----------------+      +----------------+      +----------------+
        | Product Master |      | Channel State  |      | Audit Log      |
        | updated safely |      | list/delist    |      | reason codes   |
        +----------------+      +----------------+      +----------------+
```

### Stage 1 State-Safe Execution

```text
AVAILABLE
    |
    | expose on enabled channel
    v
EXPOSED
    |
    | offer / bid / order creates hard hold
    v
HARD_RESERVED
    |
    | order confirmed
    v
SOLD

Alternative transitions:

EXPOSED
    | rule trigger: delist
    v
DELISTED

EXPOSED
    | rule trigger: move to auction template
    v
AUCTION_DRAFT
    |
    | auction published
    v
AUCTION_ACTIVE
    |
    | unsold timer expires
    v
DISPOSAL_REVIEW
```

### Stage 1 Validation Checklist

```text
Rule Draft
    |
    +--> Is the scope resolvable?
    |       seller / brand / category / SKU / batch
    |
    +--> Are target channels enabled?
    |       marketplace / catalogs / auctions / stores
    |
    +--> Is Product Master quantity valid?
    |       at_hand - reserved - sold - unavailable >= required hard reservation
    |
    +--> Are buyer and seller restrictions respected?
    |       approved buyers, region, channel permissions, brand rules
    |
    +--> Does the action require approval?
    |       delist, auction, disposal review, reserve quantity
    |
    +--> Are there conflicts with existing rules?
    |       duplicate, contradictory, overlapping scope
    |
    v
Approved executable rule or clarification request
```
