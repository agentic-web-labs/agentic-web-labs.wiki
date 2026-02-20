# Feature: MCP Servers

The **MCP Servers** feature allows you to extend the capabilities of your agent by connecting it to standard [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers.

## What is an MCP Server?

An MCP Server is a lightweight application that exposes **Resources**, **Prompts**, and **Tools** to an MCP Client (this extension).
Examples include:
*   **Filesystem Server**: Allows the agent to read/write files on your computer.
*   **PostgreSQL Server**: Allows the agent to query a database.
*   **GitHub Server**: Allows the agent to create issues or read repositories.

## Managing Servers

You can manage your connected servers from the **Options Page** in the sidebar under **MCP** > **MCP Servers**.

![MCP Servers](images/mcp-servers.png)

### Adding a Server

1.  Click **New Server**.
2.  **Server Name**: Give your server a recognizable name.
3.  **Transport Type**: Select **Streamable HTTP** or **SSE**.
4.  **URL**: Enter the URL where your MCP server is running (e.g., `http://localhost:3000/mcp`).
5.  **Connection Type**: Choose **Direct** or **Via Proxy** depending on your network setup.
6.  **Authentication**: (Optional) Expand to configure **Custom Headers** (e.g., Authorization tokens) or **OAuth 2.0** flow.
7.  Click **Connect**.

### Server Status

The dashboard shows the status of each server card:
*   **Status Indicator**: Displays the number of available tools or an error icon.
*   **Connect/Disconnect**: Toggle the connection to the server.
*   **Inspect**: Opens the **MCP Inspector** to debug the server connection and tools.
*   **Edit**: Modify the server configuration.

## Using MCP Tools in Chat

Once a server is connected, its tools automatically become available to the agent in the **Side Panel**.
You don't need to manually invoke them; simply ask the agent to perform a task.

*Example*: If you are running the Filesystem server locally at `http://localhost:3000/mcp`:
1.  Connect it in the Options page.
2.  Ask the agent: "Please list the files in my Documents folder."
3.  The agent will see the `list_directory` tool provided by the server and use it.
