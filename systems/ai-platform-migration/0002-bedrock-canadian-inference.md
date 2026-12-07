# 0002: Move model access to Bedrock with Canadian cross-region inference

## Domain
GenAI model access, data residency

## Context

The Azure platform called Claude through Anthropic's direct API and had hit its rate limit. The client expected to double its user base within 3 to 6 months, so the problem would get worse.

At the same time, enterprise customers with sensitive content needed their data processed in Canada. Without that, the client was struggling to close those deals.

The fix had to raise throughput and keep inference inside Canada, without forcing a rewrite of prompts or agent logic built around Claude.

## Decision

Move model access to Amazon Bedrock (Claude Sonnet 4.5/4.6) using Canadian cross-region inference and private VPC-to-VPC connectivity.

## Reasoning

Residency ruled out any option that could process data outside Canada. Between the two the Canadian options, cross-region won because it gives more capacity, and the client expected to double its users soon. We accepted the SCP upkeep tradeoff. 

What this made simpler:
- Removing the rate-limit ceiling
- Telling enterprise customers their data is processed in Canada
- Keeping the same Claude models, so prompts and agent logic carried over

What this made harder or more expensive:
- Service Control Policy (SCP) upkeep

## Options considered

### Option 1
**Stay on the direct Anthropic API and request higher limits.**

#### Pros

**Fewer code changes during migration:** No integration changes.

#### Cons

**Unknown guarantees:** Limit increases were not guaranteed to keep pace with growth.

### Option 2
**Bedrock in a single Canadian region.**

#### Pros

**Strict geographic certainty:** Inference execution, data at rest, and VPC endpoint termination remain inside a single Canadian region, simplifying data sovereignty and residency sign-off.

**Predictable network latency:** Avoids cross-region network round-trip variance and remote destination hops.

**Simpler governance and IAM/SCP rules:** Fewer regions and profile types to reason about in IAM policies, Service Control Policies (SCPs), and change-management reviews.

**Straightforward blast radius:** Dependencies stay localized to one region's control/data plane behavior.

#### Cons

**Smaller regional capacity pools:** Single-region capacity and default quotas can be tighter than multi-region pools during traffic spikes.

**Single-region availability exposure:** Local capacity constraints or regional service disruptions in that single Canadian region can directly impact availability without automatic cross-region spillover.

**Potential model availability lag:** Some newer models or variants may launch in cross-region profiles or other regions before or instead of direct single-region availability in a given Canadian region.

### Option 3
**Bedrock with Canadian cross-region inference over private VPC connectivity.** Requests route across Canadian regions only, and traffic stays off the public internet.

#### Pros

**Higher throughput and burst resilience:** Draws on compute capacity across multiple regions in the profile's destination pool, helping absorb traffic bursts and scale limits.


#### Cons

**Additional governance and SCP maintenance overhead:** Keeping CRIS strictly inside Canada (ca.* profiles) requires authoring, deploying, and maintaining custom Service Control Policies (SCPs) to block us.* and global.* profiles to prevent requests routing outside Canada.

**CRIS model coverage:** Canada-only (ca.) CRIS (routing between ca-central-1 and ca-west-1) supports only select models, so teams needing broader model support often have to evaluate us. or global. profiles.

**Model-specific retention exceptions and opt-in logging:** While general inference is ephemeral, certain models retain data temporarily in the destination region for abuse detection, and features like invocation logging or stateful APIs persist data if enabled.


## Consequences
- **Revisit if:** A needed model is not available in Canadian regions, or residency requirements change.

## Hindsight

Optional. How the decision held up, and what I'd do differently.
