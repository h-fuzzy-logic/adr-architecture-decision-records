# 0003: Use DynamoDB Streams to feed usage analytics

## Domain
Data pipelines, observability

## Context

The platform processed 4B+ tokens a month across its tenants. The business needed usage analytics (token consumption, activity by tenant) without slowing down the live agent conversations.

Tenant data lived in one DynamoDB table per tenant (see [0001](0001-one-dynamodb-table-per-tenant.md)), so there was no single table to query for cross-tenant reporting.

Billing, product, and operations used the analytics data and it needed to be near real-time. Up to a 15-minute delay was acceptable.

## Options considered

### Option 1
**Query or scan the tenant tables directly.**

- Pros: no new infrastructure.
- Cons: analytics reads compete with live traffic and add cost. Reporting across tenants means querying every table.

### Option 2
**DynamoDB Streams with an event-driven ETL pipeline.** Each change to a tenant table emits a stream record, which is processed into a separate analytics store.

- Pros: analytics is decoupled from the transactional path. No application changes. Near real-time.
- Cons: one stream per tenant table to wire up and monitor. Stream records are kept for 24 hours, so a broken consumer needs alerting before data is lost. Requires extra infrastructure (Lambda w/ handler code, IAM role/policy, log group, SQS dead letter queue).

## Decision

Enable DynamoDB Streams on tenant tables and process change records through an event-driven ETL pipeline into a separate DynamoDB table for only analytical data. Analytics did not have a slice-and-dice requirement, so storing pre-computed totals for known queries is sufficient. 

## Reasoning

DynamoDB Streams provides a clean separation of transactional and analytics data. The extra infrastructure is worth the overhead to ensure a responsive application for customers. 

What this made simpler:
- Keeping analytics load off the live conversation path
- Reporting across tenants from one place
- Adding new metrics without touching application code

What this made harder or more expensive:
- Wiring a stream consumer for every new tenant table at onboarding
- Monitoring consumer lag and failures within the 24-hour retention window

## Consequences
- **Revisit if:** tenant count makes per-table stream wiring unmanageable, or analytics needs to be batch

## Hindsight

Optional. How the decision held up, and what I'd do differently.