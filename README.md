# BOID Social Studio for Claude

This plugin connects Claude to one BOID Social Studio account and adds four skills: `plan-month`, `write-draft`, `edit-post` and `design-carousel`. Claude plans, writes and edits on your own Claude plan, and Studio keeps the results for your editors to review.

You need a Social Studio account. Ask your BOID contact for access if you don't have one.

## Install

1. Add this repository as a marketplace and install the plugin:

   ```bash
   claude plugin marketplace add Lee-Sangsu/boid-social-studio
   ```

   ```bash
   claude plugin install boid-studio@boid
   ```

2. The first time Claude uses Studio, it opens Studio's sign-in in your browser. Sign in, choose the account and press **Allow access**. In Claude Code, `/mcp` shows the connection and can sign in again.

The connection belongs to one account and renews itself. To work on another account, remove it under **MCP Connections** in Studio, then sign in again from `/mcp`.

Without the plugin, add `https://socialmanage.boostlab.network/api/mcp` as a custom connector in Claude, or run:

```bash
claude mcp add --transport http boid-studio https://socialmanage.boostlab.network/api/mcp
```

## Use

Ask in your own words ("plan January for this account", "write the draft for the Lisbon topic"), or run a skill by name, for example `/boid-studio:write-draft`. The server also offers its prompts as commands: `write_draft`, `edit_post`, `design_carousel` and `plan_month`.

To try the plugin from a checkout without installing it:

```bash
claude --plugin-dir .
```

## Privacy and support

- [Privacy Policy](https://socialmanage.boostlab.network/privacy)
- [Terms of Service](https://socialmanage.boostlab.network/terms)
- [Support](https://socialmanage.boostlab.network/support)

The plugin connects only to BOID Social Studio at socialmanage.boostlab.network. Claude keeps the sign-in in its own credential store, and you can end it any time under **MCP Connections** in Studio.

## License

MIT. See [LICENSE](LICENSE).
