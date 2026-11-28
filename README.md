# Ergonet

Publish websites and manage your Ergonet services from your assistant.

Connect your assistant to your Ergonet account. It can publish a website it has built to one of your hosting plans, work on the files of your sites, create and manage mailboxes and aliases, open and follow support tickets, and tell you what expires and renew it. You sign in on Ergonet and approve the access: the assistant never sees your password. It cannot transfer a service, change your account or sign-in settings, get a domain transfer code or use a new card: renewals are paid only with your prepaid credit, a saved payment method or a bank transfer, and it asks you before writing, paying or deleting anything.

## What it contains

- One remote MCP server, `ergonet`, at `https://mcp.ergonet.it` (Streamable HTTP).
- Two skills: `publish-site`, with the steps to publish a website safely, and `manage-services`, for site files, mailboxes, support tickets and renewals.

## Network endpoints and credentials

- `https://mcp.ergonet.it`: the MCP server.
- `https://go.ergonet.it`: sign-in and consent page (OAuth 2.1 authorization code with PKCE).
- `https://api.ergonet.it`: token endpoint and the Ergonet API (files, mail, support, renewals).

No API key or secret is stored in this plugin. ChatGPT runs the OAuth flow (client ID metadata document); you sign in with your Ergonet account
and approve the `complete_access` scope.

## Install

Once published in the ChatGPT app directory, search for **Ergonet** and connect it.

## Support

- Website: https://www.ergonet.it
- Support: https://www.ergonet.it/contatti
- Privacy policy: https://contratti.ergonet.it/informativa_privacy.pdf
- Terms of service: https://contratti.ergonet.it/condizioni-servizio.pdf

## License

MIT, see [LICENSE](LICENSE). The license covers this plugin package, not the Ergonet services it connects to.
