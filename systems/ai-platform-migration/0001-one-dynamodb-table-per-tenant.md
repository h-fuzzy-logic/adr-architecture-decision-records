# 0001: One DynamoDB table per tenant

## Domain
Data modeling, multi-tenancy

## Context

The platform was moving from CosmosDB (Azure) to DynamoDB (AWS). It serves enterprise customers, and its user agreements promised that each customer's data would be kept separate.

The data model had to satisfy that promise in a way the client could explain to its own customers, not just one that was technically sound.

## Decision

One DynamoDB table per tenant, using on-demand capacity.

## Reasoning

The user agreements promised data separation. A table per customer matches that promise directly, without relying on application logic to hold the line.

It also gave the client's CTO a simple, credible answer for customers: their data lives in its own table. That mattered as much as the technical isolation. A shared table with IAM conditions can also isolate data, but it is much harder to explain to a non-technical buyer and much easier to get wrong.

What this made simpler:
- Explaining and proving data separation to customers
- Per-tenant deletion, access control, and cost visibility

What this made harder or more expensive:
- Automating table creation at onboarding
- Rolling out schema and index changes across every table
- Reporting across tenants, which needed its own pipeline

## Consequences
- **Revisit if:** tenant count approaches the account's DynamoDB table quota, or customer agreements change to allow logical separation.

## Options considered

### Option 1
**Shared table, tenant ID as the partition key prefix.** The common DynamoDB multi-tenant pattern, with isolation enforced in application code and optionally in IAM policies scoped to each tenant's keys.

- Pros: one table to manage, simple cross-tenant analytics, no per-account table limits to watch.
- Cons: separation is logical, not physical. Proving it to a customer means explaining key design and IAM conditions. A bug in a query or policy could expose one tenant's data to another.

### Option 2
**One table per tenant.** Each customer gets its own table, created at onboarding.

- Pros: separation is visible and easy to explain. Access can be scoped per table. Deleting a customer's data means deleting their table. Usage and cost can be tracked per tenant.
- Cons: more tables to create, monitor, and change. Schema or index changes have to roll out across every table. Cross-tenant reporting needs a separate path.


## Hindsight

Optional. How the decision held up, and what I'd do differently.