# Upstream fixes

## Question

How many submitted fixes have a recorded merge outcome?

## Data

A frozen snapshot of VibeRaven's upstream submission ledger.

## Method

A submission counts when the ledger records it as sent and has a send timestamp. A merge counts when the ledger records a merge outcome.

## Results

**14 fixes sent, 0 merged**. [Aggregate data](../../data/upstream-fixes-summary.csv).

## Limits

The count reflects recorded outcomes at the snapshot. Maintainer activity after the snapshot may change it.

## What it means for builders and agents

Track submitted changes and merge confirmations separately. A recorded merge is the evidence for upstream acceptance.
