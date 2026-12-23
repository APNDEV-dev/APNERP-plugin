# APN Apparel ERP

APN Apparel ERP provides authorized users with read-only access to apparel business information.

## Features

- Retrieve invoice line items.
- Retrieve sales order records.
- Review customer transaction history.
- Compare invoice and sales order information.
- Generate business summaries.

## Authentication

Access requires an authorized account.

Authentication is provided by Auth0.

## Data and Privacy

Customer search terms and pagination parameters are sent to the APN Apparel ERP service at https://mcp.apnlink.com/mcp.

Authentication is provided through https://dev-4mhzpspciokoh73h.us.auth0.com/.

Requested business records are returned to Claude for analysis.

The integration provides read-only access and cannot create, modify, or delete ERP records.

The plugin does not independently store retrieved business records.

Users must follow their organization's data handling policies.

## Support

Contact your APN Apparel ERP administrator for assistance.

## License

MIT
