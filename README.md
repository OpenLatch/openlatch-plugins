# OpenLatch Plugins

The OpenLatch plugin for AI coding agents: skills that teach your agent the OpenLatch vocabulary and journeys, plus the MCP server configuration that connects it to your organization.

This repository is a **generated marketplace mirror**. The plugin is built and released by OpenLatch; nothing under `plugins/`, `.claude-plugin/` or `.agents/` is written by hand, and the release archives are built here from the merged tree. Do not open pull requests against those paths.

## Install

### Claude Code

```
/plugin marketplace add OpenLatch/openlatch-plugins
/plugin install openlatch@openlatch
```

Update with `/plugin marketplace update openlatch`.

### claude.ai

Add the MCP server alone: open **Plugins > Add > Add custom connector**, enter `https://app.openlatch.ai/mcp` and sign in. In a chat, the connector offers the OpenLatch skills beside the tools; there is nothing else to install. Your organization or your plan may not offer skills from connectors: see [where they load](https://claude.com/docs/connectors/building/skills#where-your-skills-load).

If yours does not, use the plugin: open **Plugins > Add > Add marketplace** and enter `OpenLatch/openlatch-plugins`. claude.ai warns that the plugin includes components that run code; select **Continue**. Then connect its MCP server and sign in. Each skill can appear twice in a chat, from the plugin and from the server: both copies are the same. Connect one route, not both.

For an organization that blocks personal marketplaces, each [release](https://github.com/OpenLatch/openlatch-plugins/releases) carries archives built from this repository: `openlatch-plugin.zip` for **Upload plugin**, and one `<skill>.zip` per skill for **Customize > Skills**. The latest are at `releases/latest/download/openlatch-plugin.zip` and `releases/latest/download/<skill>.zip`.

### Codex

A workspace admin imports this repository as a marketplace; the workspace then syncs it daily and offers the plugin. From the command line:

```
codex plugin marketplace add OpenLatch/openlatch-plugins
```

### Other agents

Install the skills with the instructions on [docs.openlatch.ai](https://docs.openlatch.ai/guides/agents/overview/).

## Connect

The plugin points your agent at `https://app.openlatch.ai/mcp`. You sign in with your OpenLatch account in the browser and approve the agent; no key is pasted anywhere. Setup guides for each agent are on [docs.openlatch.ai](https://docs.openlatch.ai/guides/agents/overview/).

## Support

This repository is not a support channel: issues and discussions are off. Use the [documentation](https://docs.openlatch.ai/) or contact support from your OpenLatch console. Report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## License

Apache-2.0, see [LICENSE](LICENSE).
