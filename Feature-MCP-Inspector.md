# Feature: MCP Inspector

The Agentic Web Learning Tool includes an **MCP Inspector** to help you debug interactions between the extension (Client) and your MCP Servers.

## Accessing the Inspector

The **MCP Inspector** is located in the **Options Page**.

1.  Open the Extension Options (Right-click icon -> Options).
2.  Navigate to the **MCP Inspector** tab.

## Features

* **Resources**: Inspect available resources and templates, and manage subscriptions.
* **Prompts**: List and execute server-provided prompts with custom arguments.
* **Tools**: Explore registered tools and execute them with JSON input validation.
* **Sampling**: Review and approve "Human-in-the-loop" sampling requests.
* **Elicitations**: Handle elicitation requests from the server.
* **Roots**: Configure and manage file system roots exposed to the server.
* **Auth**: Debug and test authentication flows (e.g., OAuth).
* **Metadata**: View and update client session metadata.
* **Ping**: Send manual ping requests to verify server connectivity.
* **History & Notifications**: A persistent, resizable pane showing the full JSON-RPC message log and server notifications.

_Note: A native Chrome Developer Tools panel is also available, offering 'Tools' and 'Inspector' views for event monitoring._
