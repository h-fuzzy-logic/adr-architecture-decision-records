# AI Platform Migration: Azure to AWS

## System Overview
Migrated a multi-tenant AI agent platform from Azure to AWS to remove a model API rate-limit ceiling, meet Canadian data residency, and cut database costs.

## Tech Stack
- Amazon DynamoDB (one table per tenant, on-demand capacity) and DynamoDB Streams
- Amazon OpenSearch Serverless for vector search
- Amazon ECS on AWS Fargate
- Amazon Bedrock (Claude) with Canadian cross-region inference and private VPC connectivity
- Terraform, AWS Secrets Manager, Amazon CloudWatch

## Links
- [Case study: AI platform migrated to AWS in 10 weeks](https://newmathdata.com/case-studies/migrates-ai-platform-in-10-weeks/)

# Decisions

- [0001: One DynamoDB table per tenant](0001-one-dynamodb-table-per-tenant.md)
- [0002: Bedrock Inference Profiles for data sovereignty](0002-bedrock-canadian-inference.md)
- [0003: DynamoDB streams for analytics](0003-dynamodb-streams-for-analytics.md)