# Ergonet

Publish websites to your Ergonet hosting from your assistant.

Connect your assistant to your Ergonet account. It can tell you which account is connected, list your hosting services and websites, and publish a website it has built to one of your Ergonet hosting plans. You sign in on Ergonet and approve the access: the assistant never sees your password, and each upload permission is limited to one website and expires after a few minutes.

## What it contains

- One remote MCP server, `ergonet`, at `https://mcp.ergonet.it` (Streamable HTTP).
- One skill, `publish-site`, with the steps to publish a website safely.

## Network endpoints and credentials

- `https://mcp.ergonet.it`: the MCP server.
- `https://go.ergonet.it`: sign-in and consent page (OAuth 2.1 authorization code with PKCE).
- `https://api.ergonet.it`: token endpoint and file upload API.

No API key or secret is stored in this plugin. ChatGPT runs the OAuth flow (client ID metadata document); you sign in with your Ergonet account
and approve the `hosting` scope.

## Install

Once published in the ChatGPT app directory, search for **Ergonet** and connect it.

## Support

- Website: https://www.ergonet.it
- Support: https://www.ergonet.it/contatti
- Privacy policy: https://contratti.ergonet.it/informativa_privacy.pdf
- Terms of service: https://contratti.ergonet.it/condizioni-servizio.pdf

## License

MIT, see [LICENSE](LICENSE). The license covers this plugin package, not the Ergonet services it connects to.
