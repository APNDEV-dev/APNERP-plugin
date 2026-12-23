# APN Apparel ERP

A Claude plugin that provides secure, read-only access to APN Apparel ERP invoice line items and sales orders through an OAuth-protected MCP (Model Context Protocol) server.

## Overview

APN Apparel ERP connects Claude to the APN ERP system, allowing authorized users to retrieve invoice and sales order records, analyze customer activity, compare transactions, and generate business summaries.

The plugin contains connection settings for the remote MCP server. It does not contain executable scripts or independently store ERP records.

Authentication is provided by Auth0.

## Features

- Retrieve invoice line items by customer.
- Retrieve sales orders by customer.
- Analyze invoice totals and sales order activity.
- Compare customer transactions.
- Generate business summaries using retrieved ERP records.
- Secure OAuth authentication.
- Read-only access to ERP data.

## Requirements

- A compatible Claude client with remote MCP support.
- Network access to https://mcp.apnlink.com/mcp.
- An authorized APN ERP account.
- Successful Auth0 authentication.
- The required `erp:read` permission.

## Installation

Run these commands inside a Claude Code session:

```
/plugin marketplace add APNDEV-dev/APNERP-plugin
/plugin install apn-erp@apn-erp-marketplace
```

Alternatively, run these commands from your terminal:

```
claude plugin marketplace add APNDEV-dev/APNERP-plugin
claude plugin install apn-erp@apn-erp-marketplace
```

## Authentication

APN Apparel ERP uses Auth0 OAuth authentication to protect access to ERP records.

1. Install and enable the plugin.
2. Open the MCP connection settings using `/mcp` in Claude Code.
3. Select the APN ERP connection.
4. Follow the OAuth authentication prompts.
5. Sign in using your authorized account.
6. Complete the authorization process.

OAuth client configuration must be provided through a supported, secure configuration method when required by the Claude client.

Do not enter passwords, access tokens, or OAuth client secrets into Claude conversations.

## Verify the connection

1. Run `/plugin` and confirm that `apn-erp` is enabled.
2. Run `/mcp` and confirm that the APN ERP server is connected.
3. Complete authentication if prompted.
4. Ask Claude: "Show the first 20 invoice lines."

## Available tools

| Tool | Description |
| --- | --- |
| `list-apn-invoices` | Retrieves APN invoice line items by customer. |
| `list-apn-sales-orders` | Retrieves APN sales orders by customer. |

Both tools are read-only and cannot create, modify, or delete ERP records.

### Tool parameters

| Parameter | Description |
| --- | --- |
| `customer` | Optional customer name filter. |
| `offset` | Starting position for paginated results. |
| `limit` | Maximum number of records returned per request, up to 200. |

## Usage

### Finance

- "Show the first 20 invoice lines."
- "Retrieve invoice line items for a specific customer."
- "Summarize invoice amounts by customer."
- "Compare invoice totals for two customers."

### Sales and account management

- "Show the first 20 sales orders."
- "Retrieve sales orders for a specific customer."
- "Summarize a customer's sales order history."
- "Identify open sales orders from the retrieved records."

### Management and reporting

- "Summarize the retrieved invoice records."
- "Compare sales order amounts by customer."
- "Analyze quantities and amounts in the retrieved sales orders."

## Configuration

The plugin connects to the APN ERP MCP server using Streamable HTTP over HTTPS.

The connection settings are defined in `.mcp.json`:

```json
{
  "mcpServers": {
    "my-server": {
      "type": "http",
      "url": "https://mcp.apnlink.com/mcp"
    }
  }
}
```

Authentication is handled through OAuth. Access tokens, passwords, and OAuth client secrets must not be included in the plugin package or public repository.

## Security and privacy

### Data destinations

The plugin communicates with the following services:

| Service | Destination | Purpose |
| --- | --- | --- |
| APN ERP MCP server | https://mcp.apnlink.com/mcp | Retrieve authorized ERP records. |
| Auth0 | https://dev-4mhzpspciokoh73h.us.auth0.com/ | User authentication and OAuth token issuance. |

The APN ERP MCP server is the plugin's designated ERP service.

### Data transmitted

When an ERP tool is invoked, the request may include:

- Customer search terms.
- Pagination offsets.
- Requested record limits.
- MCP protocol messages.
- OAuth authorization headers.

Auth0 processes authentication and authorization information required to establish authorized access.

The plugin's configured ERP tools do not require local files, source code, shell commands, or unrelated conversation history as inputs.

### Data returned

The APN ERP MCP server returns authorized invoice line items and sales order records to Claude in response to tool requests.

These records may contain customer names, invoice numbers, order numbers, product information, quantities, prices, and financial amounts.

Retrieved records may become part of the user's Claude conversation and are subject to the applicable Claude data handling policies.

### Access controls

- Users must authenticate before accessing ERP records.
- The MCP server validates OAuth access tokens.
- The server requires the `erp:read` scope.
- Only authorized OAuth applications are accepted.
- Both ERP tools are read-only.
- The plugin does not grant additional ERP permissions.
- The plugin does not independently store retrieved ERP records.

Users should only retrieve information they are authorized to access and must follow their organization's data handling policies.

### Credential protection

Never commit passwords, API keys, access tokens, refresh tokens, or OAuth client secrets to this repository.

## Troubleshooting

| Problem | Recommended action |
| --- | --- |
| Plugin not found | Verify the marketplace and plugin names. |
| MCP server disconnected | Verify network connectivity and reconnect through the MCP settings. |
| Authentication failed | Sign in again through the OAuth authentication process. |
| 401 Unauthorized | Reconnect and verify that your account is authorized. |
| 403 Forbidden | Contact your administrator to verify ERP read permissions. |
| TLS or certificate errors | Verify that the APN ERP server's HTTPS certificate is valid. |
| Tools not available | Confirm that the plugin is enabled and reload the plugin. |

## Updating

To update the plugin in Claude Code:

```
claude plugin update apn-erp@apn-erp-marketplace
```

## For maintainers

### Repository layout

```
apn-erp/
├── .claude-plugin/
│   ├── plugin.json
│   ├── marketplace.json
│   └── icon.png
├── .mcp.json
├── README.md
└── .gitignore
```

### Release process

1. Update the required plugin files.
2. Verify that the MCP endpoint and authentication settings are correct.
3. Confirm that no credentials are included in the repository.
4. Test OAuth authentication and both read-only tools.
5. Increase the plugin version in `.claude-plugin/plugin.json`.
6. Push the updated version to the main branch.
7. Submit the latest version for directory review.

## Support

For plugin-related issues, visit:

https://github.com/APNDEV-dev/APNERP-plugin/issues

For authentication or ERP access issues, contact your APN ERP administrator.

## License

Refer to the repository's applicable license terms.
