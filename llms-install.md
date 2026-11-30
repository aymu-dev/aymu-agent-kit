# Installing the Aymu MCP server

1. Add a remote MCP server named `aymu` with the URL `https://mcp.aymu.dev/mcp` (transport: Streamable HTTP).
   It needs no API key, environment variable or local install.
2. On first use the client opens a browser page. The user signs in to Aymu (a free account works) and approves the
   permissions. Nothing secret goes into the config file.
3. Check the connection by calling `list_categories`. It returns the section types and template categories.
4. Installs run the `aymu` CLI with `npx aymu` (Node 22 or newer) on the user's machine. See
   `skills/aymu-astro/SKILL.md` for the full search and install flow.
