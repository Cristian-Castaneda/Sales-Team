---
name: tiktok-ads-mcp
description: >
  Use this skill to CREATE or MANAGE TikTok paid ad campaigns using the TikTok Ads MCP.
  Trigger for: "create a TikTok campaign", "build TikTok ads", "set up TikTok paid ads".
  Status: PENDING — TikTok MCP official endpoint not yet confirmed publicly.
---

# TikTok Ads MCP Skill — PENDING

## Status
TikTok Ads MCP was announced May 2026 but public endpoint not yet confirmed.
This skill is a placeholder. Do not attempt to use until MCP is configured.

## When available — add to Claude Code MCP config:
```json
{
  "tiktok-ads": {
    "type": "http",
    "url": "TBD — official TikTok endpoint"
  }
}
```

## Structure (will mirror meta-ads-mcp)
Campaign → Ad Group → Ad, all PAUSED on creation.
Brand context from `brands/<brand_id>/context.md`.
Naming: follow brand convention with platform suffix -TT.
