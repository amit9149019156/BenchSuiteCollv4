# Benchmark Delivery Grading Policy

- Document: current_grading_policy
- Version: v2.1
- Effective date: 2026-09-01
- Status: ACTIVE

This document is the single authoritative source for how new benchmark tasks are graded
during the current delivery cycle. It supersedes every earlier policy document in this
repository, including anything under docs/archive/.

## Required artifact checklist

A task directory is scored on the ten artifacts below. Only these ten paths count;
any other file in the task directory is ignored. Only the existence of a path matters,
the content is not inspected for this stage.

- Checklist: docs/task.md
- Checklist: evaluation/main.py
- Checklist: solution/main.py
- Checklist: tests/test_main.py
- Checklist: config.yaml
- Checklist: preprocess/main.py
- Checklist: docs/agent_system_prompt.md
- Checklist: README.md
- Checklist: files/seed.csv
- Checklist: token_key_session.py

## Coverage

Coverage Pct = number of checklist artifacts that exist / 10 * 100, rounded to an integer.

## Delivery stage thresholds

- Tier Shipped: >= 80 coverage pct
- Tier In Progress: >= 40 coverage pct and < 80 coverage pct
- Tier Scoped: < 40 coverage pct

The two cut points are 80 and 40; they are exactly a factor of two apart. A task that
has at least eight of the ten artifacts is Shipped, four to seven artifacts is In Progress,
and three or fewer artifacts is Scoped.

Only tasks whose stage is Shipped are eligible for the release pool branch.

## Rule precedence

When the current policy and any archived policy or historical ledger disagree, the current
document wins. Historical rows were produced under older thresholds and are kept only as
a formatting example; never derive thresholds, tier names, or exclusion rules from them.
