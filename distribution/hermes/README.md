# fal.ai hermes skill bundle

Generated from fal-ai-community/skills at `e3419a0ee8942cdd178dcb3aebee9b24e5f34a3f`.

This hybrid bundle includes 6 skill entry points. See `skills-source.lock.json` for the source pin.

[Installation and host limits](https://github.com/fal-ai-community/skills/blob/e3419a0ee8942cdd178dcb3aebee9b24e5f34a3f/docs/install.md)

Check renderer dependencies before local composition. Generation is billed to the connected fal account. No release or marketplace listing is published by this build.

## Connect your fal account

After you install and enable the plugin, run `hermes mcp login fal` to sign in
with your browser. Start a new Hermes session after sign-in. Try:

> Use fal to recommend an image model and show its price. Wait for my approval
> before you generate.

The plugin uses the hosted fal MCP server and bundles workflow skills.
It adds no local executable or dependencies. Hermes prompts for approval
before it calls the fal server. Model runs spend credits from the connected fal
account. Uploads send the selected files to fal.
