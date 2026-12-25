# Saturday Skills

Agent Skills for the **Saturday** MCP connector (`https://api.saturday.fit/mcp`),
the endurance sports-nutrition platform. Each skill frames its domain so Claude
drives the connector's tools correctly and safely.

## Skills

| Skill | Description |
|-------|-------------|
| [`saturday-fueling`](./saturday-fueling/SKILL.md) | Fueling for endurance athletes through the Saturday connector: set up a week of sessions, move or delete one, open a session's plan and bottles, add products and bottles, save how a session went, and bring in Saturday AI for the why. Frames high-carb, high-sodium endurance fueling as the normal, safe performance domain it is, so the assistant does not apply eating-disorder caution to it. |

## Claude Code plugin

This repo is also a **Claude Code plugin marketplace**. The `saturday` plugin bundles
the `saturday-fueling` skill and the Saturday connector, so one install wires up both:

```shell
/plugin marketplace add SaturdayInc/saturday-skills
/plugin install saturday@saturday-skills
```

On first use of a Saturday tool, Claude Code runs the connector's OAuth flow. The
client identifies itself with a client metadata document, so there is no client ID
or secret to configure. A Saturday account with an active subscription is required;
see the [connection requirements](https://docs.saturday.fit/guides/mcp-integration).

| Component | Provides |
|-----------|----------|
| Skill `saturday-fueling` | Frames the fueling domain so Claude drives the connector correctly and safely |
| MCP server `saturday` | The remote connector at `https://api.saturday.fit/mcp` (sessions, plans, bottles, products, feedback) |

## About Saturday

Saturday computes personalized fuel prescriptions, grams of carbohydrate,
milligrams of sodium, and milliliters of fluid per activity, for endurance
athletes and the coaches who support them. Learn more at
[saturday.fit](https://saturday.fit) · API docs at
[docs.saturday.fit](https://docs.saturday.fit).
