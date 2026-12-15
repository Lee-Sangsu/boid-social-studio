---
name: plan-month
description: Plan a month of Social Studio topics (what to post about and when) from the brand, its cadence and the trends Radar found, on your own Claude plan. Use when asked to plan content, fill the calendar or propose topics for a month or a week.
---

# Plan a month's topics

Use the `boid-studio` MCP server's tools. A connection belongs to one account.

1. Call `studio_account` and tell the person which account you are connected to. If it is not the one they mean, stop. Note its pillars, audience and cadence.
2. Call `studio_list_knowledge`: its `memory` holds what the team wants every agent to know.
3. Call `studio_list_topics` for the month to see what is already planned, and `studio_list_trend_templates` for the trends Radar found.
4. Propose topics for the days still open, enough to meet the cadence. Give each a day, pillar, platform and format. Show them by day.
5. Save the ones the person approves with `studio_save_topic`. For a topic that follows a trend, call `studio_import_trend` instead, so the same trend is never added twice.

Do not call `studio_plan_month` or `studio_plan_week` unless the person asks for Studio's own model: they do not run on their plan.
