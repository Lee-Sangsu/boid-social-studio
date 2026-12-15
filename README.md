# BOID Social Studio for Claude

This plugin connects Claude to one BOID Social Studio account and adds four skills: `plan-month`, `write-draft`, `edit-post` and `design-carousel`. Claude plans, writes and edits on your own Claude plan, and Studio keeps the results for your editors to review.

You need a Social Studio account. Ask your BOID contact for access if you don't have one.

## Install

1. In Studio, open **MCP Connections** for the account and create a token.
2. Add this repository as a marketplace and install the plugin:

   ```bash
   claude plugin marketplace add Lee-Sangsu/boid-social-studio
   ```

   ```bash
   claude plugin install boid-studio@boid
   ```

3. When Claude asks, enter your Studio address and the token. The token is kept in Claude's credential store.

A token lasts 30 days and belongs to one account. To work on another account or renew the token, change the plugin's settings.

## Connect without the plugin

To add Studio as a connector in Claude (custom connector) or with `claude mcp add`, use your Studio address followed by `/api/mcp`, for example `https://socialmanage.boostlab.network/api/mcp`. Claude opens Studio's sign-in, where you choose the account and press **Allow access**. No token to paste.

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

The plugin sends your requests only to the Studio address you enter, with your token. It stores nothing outside Claude's credential store.

## License

MIT. See [LICENSE](LICENSE).
