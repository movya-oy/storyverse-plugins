# Storyverse plugins

Connect an AI assistant to **Storyverse (Dev)** using your Storyverse account.
This preview connects to https://api.dev.storyverse.fi/mcp, not the production environment.

This repository contains connection manifests and a small bootstrap skill only.
Detailed Storyverse guides are fetched through authenticated MCP after sign-in;
they are not bundled here. There are no executable scripts, credentials, private
skill references or Storyverse application sources in this package.

## Claude app

In the app's plugin interface, open **Customize → Plugins → Add → Add marketplace
→ Add from a repository** and enter `movya-oy/storyverse-plugins`. Find **Storyverse (Dev)**
under Discover and install it. If its Connectors tab shows the server as
disconnected, choose Connect and sign in. Workspace settings can affect plugin
availability. Use the Claude Code instructions below for the terminal client.

## ChatGPT desktop app

In the desktop plugin interface, open **Plugins → Add → Add a marketplace**.
Enter `movya-oy/storyverse-plugins` as Source and leave Git ref and Sparse paths empty.
Find **Storyverse (Dev)** and choose Add. Where the app separates ChatGPT and
Codex views, use the Codex plugin interface. If the plugin was installed through
Codex CLI already, check the installed list before adding it again.

Repo marketplace availability varies by client and workspace. These are desktop
plugin instructions, not a promise that ordinary ChatGPT web chat accepts a
personal Git marketplace. Workspace administrators can use OpenAI's documented
GitHub marketplace import where available. Otherwise, use the manual OAuth MCP
connection below in a client that supports it.

## Claude Code

With Git and a Claude Code version supporting plugins installed:

```sh
claude plugin marketplace add movya-oy/storyverse-plugins
claude plugin install storyverse@storyverse --scope user
```

Start Claude Code, enter `/mcp`, select the plugin's Storyverse server and choose
Authenticate. Complete Storyverse sign-in in your browser and review access.

## Codex CLI

With Git and a Codex CLI version supporting plugins installed:

```sh
codex plugin marketplace add movya-oy/storyverse-plugins
codex plugin add storyverse@storyverse
```

If installation did not complete sign-in:

```sh
codex mcp login storyverse-dev --oauth-client-registration cimd --scopes mcp:read,mcp:write,offline_access
```

The requested scopes cover reads and content changes. Deletion requires separate
`mcp:delete` consent when needed. Your Storyverse organization permissions still
apply. No token needs to be copied into a conversation or configuration file.

## Other applications (manual MCP)

For an application supporting remote OAuth MCP, add a Streamable HTTP server named
`storyverse-dev` with URL `https://api.dev.storyverse.fi/mcp`, then complete Storyverse sign-in.
This connects the service without installing the plugin's local bootstrap skill.

Avoid duplicate connections: if you already configured this same Storyverse dev
server manually, keep one connection enabled in the client. Do not remove unrelated
servers or change your existing permissions.

## Test the connection

Start a new chat with the plugin or server enabled and send:

> List the organizations and Storyverse guides available to me. Do not change anything.

A successful authenticated tool response confirms the connection. An empty list
may be a valid result. Installation, copied instructions or an assistant's claim
without a tool response do not confirm a connection.

## Updates

Refresh the `storyverse` marketplace in your client's plugin interface and update
the installed plugin to receive new connection/bootstrap versions. CLI marketplace
refresh commands are `claude plugin marketplace update storyverse` and
`codex plugin marketplace upgrade storyverse`; then use the client's plugin update
or reinstall flow. Detailed hosted guides are updated by the Storyverse service
and fetched on demand independently of this package.

## Documentation

- [Claude plugins](https://code.claude.com/docs/en/plugins/install)
- [Claude app](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)
- [ChatGPT plugins](https://learn.chatgpt.com/docs/plugins?surface=app)
- [OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins)
- [MCP clients](https://modelcontextprotocol.io/docs/learn/client-concepts)
