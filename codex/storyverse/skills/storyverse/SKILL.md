---
name: storyverse
description: Connect to Storyverse to create and manage virtual worlds, spaces, content and events. Use for Storyverse tasks with a connected Storyverse MCP server. Requires an authorized Storyverse account; this preview connects to dev.
---

# Storyverse

Use the connected Storyverse MCP tools. This public bootstrap contains connection
and discovery instructions only. Detailed task guides are retrieved from the
authenticated service when needed.

1. Call `storyverse_connection_info` to identify the signed-in user, available
   organizations and granted scopes. Ask which organization to use when the task
   is ambiguous. If disconnected, help the user complete OAuth sign-in; do not ask
   them to paste tokens or credentials into the conversation.
2. Call `storyverse_search` with the user's task. Read the leading guide and its
   required guides using `storyverse_guide`; follow relevant guide references.
   Do not assume guide files are installed locally.
3. Use procedure discovery and `storyverse_describe_procedure` to check the current
   inputs and available operations before constructing calls.
4. Read current data before changing it, follow the fetched task guide, and verify
   the result through a read afterward. Respect the user's existing organization
   permissions and granted scopes. Ask for clarification before destructive or
   ambiguous requests. Do not retry an uncertain write as a new operation.

For a connection test, make read-only calls to list accessible organizations and
available guides. Installation and copied instructions do not prove a connection;
report success only after a successful authenticated tool response.

This phase-1 plugin connects to the Storyverse development environment. Do not
present it as access to production content. Installing it grants no additional
access, and permission errors must not be bypassed.
