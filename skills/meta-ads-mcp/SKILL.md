---
name: meta-ads-mcp
description: >
  Use this skill to CREATE, BUILD, or MANAGE Meta paid ad campaigns, ad sets, and ads
  using the connected Meta Ads MCP. Trigger for: "create a campaign", "build an ad set",
  "create an ad for", "set up Meta ads", "launch a campaign on Meta", "build Meta paid ads".
  Always creates everything PAUSED. Never activates without explicit approval.
---

# Meta Ads MCP Skill

Create full Meta paid ad structures (campaign → ad set → ad) using MCP tools.
Everything created PAUSED. Operator reviews in Ads Manager and activates manually.

## Before starting
1. Read `brands/<brand_id>/context.md` — get ad account ID, naming convention, UTMs, ICP
2. Confirm brand with operator if not stated

## Workflow

### Step 1 — Campaign
- Confirm objective with operator: TRAFFIC / CONVERSIONS / AWARENESS / LEADS
- Name: follow brand naming convention from context.md
- Status: PAUSED

### Step 2 — Ad Set
- Budget: always ask operator — never assume
- Audience: build from brand ICP in context.md
- Placement: ask operator or use Advantage+
- Status: PAUSED

### Step 3 — Ad
- Copy: operator provides OR trigger copywriting skill first
- Creative: operator provides image/video path OR trigger image-builder first
- UTMs: apply defaults from brand context.md
- Status: PAUSED

## Output
Report back:
- Campaign ID + name
- Ad Set ID + targeting summary
- Ad ID + creative preview
- Direct link to Ads Manager for review
- Next action: "Reply ACTIVATE <campaign_id> to enable"
