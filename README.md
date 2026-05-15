# Walletap Pass Designer — Claude Skill

A Claude Skill that pairs with the [Walletap MCP connector](https://mcp.walletap.io) and teaches Claude how to design polished, brand-coherent wallet passes — loyalty cards, gift cards, event tickets, memberships, offers — that render correctly on both Apple Wallet and Google Wallet.

## What this Skill does

When a user asks Claude to create or improve a wallet pass through Walletap, this Skill activates and guides Claude through:

- **The right discovery questions** before calling `create_template` — brand identity, pass purpose, redemption method, locale.
- **Color choices** that pass WCAG contrast and feel branded, not generic.
- **Field hierarchy** that respects Apple Wallet's 2-row, 3-column front layout and Google Wallet's structured field IDs.
- **Image specs** for logo, hero, icon, strip, thumbnail — at the 1×/2×/3× sizes Apple requires.
- **Archetype recipes** — concrete starting points for coffee-shop loyalty, gym memberships, hotel keycards, event tickets, gift cards, and boutique-retail loyalty.

Without this Skill, Claude can still call the Walletap tools, but the passes tend to feel generic — flat dark backgrounds, fields placed one-per-row, label colors that don't pop. With it, Claude asks better questions and produces passes that look hand-designed.

## Skills

| Name | Path | Description |
|------|------|-------------|
| `walletap-pass-designer` | [`walletap-pass-designer/SKILL.md`](walletap-pass-designer/SKILL.md) | Designs polished wallet passes through the Walletap MCP — colors, layout, field hierarchy, image specs |

## Install

This Skill is meant to be loaded into a Claude environment that supports user-installable Skills. Drop the `walletap-pass-designer/` directory into your local Skills folder, or reference this repo's URL when configuring Skills inside your Claude client.

The Skill *complements* the Walletap MCP connector — it does not require it for the design-guidance content, but the tool-calling instructions assume the Walletap connector is installed and authorized in the same Claude session.

## Pair this with the Walletap MCP connector

One-click install for Claude:
[claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Walletap&connectorUrl=https%3A%2F%2Fmcp.walletap.io](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Walletap&connectorUrl=https%3A%2F%2Fmcp.walletap.io)

Manual: in Claude → Settings → Connectors → "Add custom connector" → paste `https://mcp.walletap.io`.

## License

MIT.
