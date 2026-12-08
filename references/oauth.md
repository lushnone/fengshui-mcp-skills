# Signing in

There is no API key. When your agent connects to an MCP server, it opens a browser and asks you to sign in.

1. Enter the email code sent by the site.
2. Choose Allow to approve the agent.
3. Close the browser and go back to the agent. The connection is ready.

You only need to do this once per agent. After that, the agent can use the skill and see your daily free credits.

## If something goes wrong

- The agent shows 401: the sign-in expired. Disconnect and reconnect the MCP server, then sign in again.
- The browser did not open: copy the MCP server URL from `references/tool-catalog.md` into your agent's MCP settings and try again.
- A tool says credits are used up: your daily free allowance is gone. Wait for the next day, or look at the plans on the site.
- A tool says it is unavailable: that tool is not served on your current plan. Try another tool from the catalog.

For general questions about the skill, start with the README in your language.
