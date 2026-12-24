---
title: Experiments
description: Every control on the console's Experiments screens, what each one does and which role can use it.
sidebar:
  order: 30
covers:
  console: ["/admin/experiments", "/admin/experiments/[id]"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `ab-testing` feature. See [pricing](https://lyeve.com/pricing/).

The **Experiments** screens run A/B tests. You create an experiment, give it variants and a
metric, start it, and read which variant converts better. Your application asks for a variant
and reports conversions over the API. [A/B testing](../features/ab-testing.md) walks the whole
task.

Both screens sit in the sidebar under **Delivery** > **Experiments**. The menu lists them to an
`admin` or a `super_admin` only, and both roles can use every control. An editor or a viewer
does not see the entry. Over the API, the same routes refuse an
[admin token](../how-to/admin-tokens.md).

## Experiments

**Delivery** > **Experiments**. An admin or a super admin can open it.

![The Experiments list searched for cart. cart-upsell-row is Paused with Resume and Stop, cart-shipping-note is Running with Pause and Stop, and cart-button-label is a Draft with Start. Each row ends with the edit, duplicate and delete buttons.](images/console-experiments-list.png)

The list shows the tenant's experiments, newest first, 25 to a page. Each row has:

- **Experiment**: the name, which opens the experiment's page, and what it is testing.
- **Status**: **Draft**, **Running**, **Paused**, **Completed** or **Stopped**.
- **Exposures needed**: the experiment's minimum exposures, such as `200 across all variants`.
- **Created**: when it was created, in UTC.

A line above the table counts the running experiments on this page, such as
**1 experiment is running and splitting traffic now.** With no experiments yet, the screen
shows **No experiments yet** and a **New experiment** button.

A row offers only the moves its status allows:

| Status | Buttons |
|---|---|
| **Draft** | **Start**, edit, duplicate, delete |
| **Running** | **Pause**, **Stop**, edit, duplicate, delete |
| **Paused** | **Resume**, **Stop**, edit, duplicate, delete |
| **Completed** or **Stopped** | delete only |

After a move, a message names the new status, such as **cart-upsell-row is paused**. A running
experiment with **Stop automatically once significant** on becomes **Completed** the first time
its results are read and found significant. Opening its page reads them.
**Stopped** and **Completed** are final.

| Control | What it does | Who can use it |
|---|---|---|
| **New experiment** | Opens the **New experiment** drawer. It sits in the header, and in the empty list. | Admin, super admin |
| **Name or description** | Searches as you type, without regard to case. A match on any page shows on the first. The search stays in the address. | Admin, super admin |
| Clear (**x**) in the search | Empties the search and lists every experiment again. | Admin, super admin |
| **Clear search** | Shown when nothing matches, under **No experiments match this search**. Lists every experiment again. | Admin, super admin |
| Experiment name | Opens the experiment's page. Its back link returns to the list with your search. | Admin, super admin |
| **Start** | Starts a draft. Your application can now get variants. | Admin, super admin |
| **Pause** | Pauses a running experiment. No new person is exposed, and conversions from people exposed earlier still count. | Admin, super admin |
| **Resume** | Runs a paused experiment again. | Admin, super admin |
| **Stop** | Asks **Stop \<name\>?** first, because a stopped experiment cannot start again. Choose **Stop** to confirm. | Admin, super admin |
| Edit (pencil) | Opens the **Edit \<name\>** drawer with the experiment's settings. | Admin, super admin. Not on a finished experiment. |
| Duplicate (two sheets) | Opens **New experiment** filled from this one, named `<name> (copy)`. **Stop automatically once significant** starts off. Variants, metrics and results are not copied. | Admin, super admin. Not on a finished experiment. |
| Delete (bin) | Asks **Delete experiment \<name\>?** first. Choose **Delete** to remove it with its variants, metrics and recorded exposures. | Admin, super admin |
| Pager | Moves between pages of 25, with a count such as **Experiments 1 to 3 of 3**. | Admin, super admin |

### The experiment drawer

**New experiment** and edit open the same drawer. Its title is **New experiment** or
**Edit \<name\>**.

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The experiment's name. Required. | Admin, super admin |
| **What it is testing** | The question the experiment answers, for whoever reads the result later. Optional. | Admin, super admin |
| **Confidence level** | How sure a result has to be before it counts, from `0.5` to `0.999`. The default `0.95` means a p-value below 0.05. A value outside the range shows **Enter a confidence level from 0.5 to 0.999, such as 0.95.** | Admin, super admin |
| **Minimum exposures** | Exposures across all variants before any result counts as significant. At least `1`, and `100` by default. | Admin, super admin |
| **Stop automatically once significant** | When on, the experiment becomes **Completed** the first time its results are read and found significant. Off by default. | Admin, super admin |
| **Create** or **Save** | Stores the experiment. A message confirms it, such as **cart-button-label saved.** A new experiment starts as **Draft**. | Admin, super admin |
| **Cancel** | Closes the drawer and stores nothing. | Admin, super admin |

To walk these tasks, see [Run an experiment](../features/ab-testing.md#run-an-experiment) and
[Change or copy an experiment](../features/ab-testing.md#change-or-copy-an-experiment).

## An experiment's page

**Delivery** > **Experiments**, then an experiment's name. An admin or a super admin can open
it. Its address ends with the experiment's id.

![The cart-shipping-note page, Running. Results reads Not conclusive yet, a warning says it has 1 exposure of the 200 it needs, and the tiles show 1 exposure, 2 variants and 1 metric. Below are the Results table, the Variants table with control and free-shipping at 50% each, and the Metrics table with Checked out.](images/console-experiments-detail.png)

The header shows the name, what it is testing and the status. **Experiments** above the name
goes back to the list. The page has three sections.

### Results

**Results** opens with one sentence on what the numbers support:

| Sentence | When |
|---|---|
| **Nobody has been exposed to this experiment yet** | No exposures so far. |
| **Not conclusive yet. The difference so far could be chance.** | The result is not significant. This is not a tie. |
| **\<variant\> is ahead, and the difference is unlikely to be chance.** | The result is significant and names a winner. |
| **The difference is significant, but no variant was named the winner.** | Significant, with no winner named. |

A warning follows while the exposures are below **Minimum exposures**, such as
**So far the experiment has 1 exposure across all variants, fewer than the 200 it needs.**
Until then no result counts as significant.

Three tiles count the **Exposures** across all variants, the **Variants** and the **Metrics**.

Once the experiment has a metric, the results table lists each variant:

- **Exposed**: the people shown the variant.
- **Converted**: those of them who sent the metric's event.
- **Rate**: converted divided by exposed, such as `100.0%`.
- **Confidence**: the p-value against the control, such as `p = 1.000`, or `p < 0.001` when it
  is very small. It shows **Not calculated** until both the variant and the control have
  exposures.

The control carries a **Control** badge. Once a result is significant, the winner carries
**Ahead**. To read the numbers, see [Read the results](../features/ab-testing.md#read-the-results).

### Variants

The table lists each variant with its **Share** of traffic and the **Config** your application
reads. With no variants yet, the section shows **No variants yet** and a **New variant** button.

When the shares do not add up to 100, a warning says so, such as
**The shares add up to 90%, not 100%. Traffic is still split, but not in the proportions written here.**
The remaining share goes to the variant created last. See
[What the shares warning means](../features/ab-testing.md#what-the-shares-warning-means).

### Metrics

The table lists each metric with the event it counts and its type. With no metrics yet, the
section shows **No metrics yet**, because an experiment without a metric has no result. The
results use the experiment's first metric.

| Control | What it does | Who can use it |
|---|---|---|
| **Experiments** | Goes back to the list, with the search you came from. | Admin, super admin |
| **New variant** | Opens the **New variant** drawer. | Admin, super admin |
| Remove on a variant (bin) | Asks **Remove variant \<name\>?** first. Choose **Remove**. The dialog says recorded exposures are kept, but on PostgreSQL and MySQL its exposures and conversions are deleted with it. | Admin, super admin |
| **New metric** | Opens the **New metric** drawer. | Admin, super admin |
| Remove on a metric (bin) | Asks **Remove metric \<name\>?** first. Choose **Remove**. **Results** stops counting its conversions and moves to the next metric. | Admin, super admin |

To walk these tasks, see [Try it](../features/ab-testing.md#try-it) and
[Remove a variant or a metric](../features/ab-testing.md#remove-a-variant-or-a-metric).

### The New variant drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The variant's name. Your application gets it back as the variant to show. Required. | Admin, super admin |
| **Share of traffic, as a percentage** | Above 0 and up to 100. It starts at what is left of 100, so a second variant completes the split. A total over 100 is refused with `traffic_percentage total would exceed 100% for this experiment`. | Admin, super admin |
| **What is different about it** | A description, shown under the name in the table. Optional. | Admin, super admin |
| **Config the application reads** | Text stored with the variant for your application to render from, such as `{"note":"none"}`. The answer that assigns a variant names it but does not carry this text. Optional. | Admin, super admin |
| **This is the control** | Marks the baseline every other variant is compared against. On by default for the first variant. A second control is refused with `experiment already has a control variant`. | Admin, super admin |
| **Create** | Adds the variant, and **Added \<name\>** confirms it. | Admin, super admin |
| **Cancel** | Closes the drawer and adds nothing. | Admin, super admin |

### The New metric drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Name** | The metric's name. Required. | Admin, super admin |
| **Event name** | The exact event name your application sends, such as `checkout`. Any other name counts nothing, and your application's call answers `400`. The console does not warn. Required. | Admin, super admin |
| **Type** | **conversion**, **count**, **revenue** or **custom**. **conversion** is selected first. | Admin, super admin |
| **What it means** | A description, shown under the name in the table. Optional. | Admin, super admin |
| **Create** | Adds the metric, and **Added \<name\>** confirms it. | Admin, super admin |
| **Cancel** | Closes the drawer and adds nothing. | Admin, super admin |

## Related

- [A/B testing](../features/ab-testing.md): the whole task, with the API your application calls.
- [Analytics](analytics.md): the console's analytics screens.
