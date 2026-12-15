# Vectrix

Connect your Vectrix account to find an order, trace a shipment back to its intake message or check who can take an assignment. The plugin gives Claude a transport workflow skill and one remote connection for Production and optional UAT.

## Connect

Install Vectrix, choose **Connect**, and sign in to Production through WorkOS. To use both environments, select **Include UAT** and approve UAT separately using the same verified email. If your workspace manages connectors, an administrator may need to enable Vectrix. No local server or API key is required.

## Try it

- “Which Vectrix projects can I access in each environment?”
- “In Production, list my five newest shipments and group them by status.”
- “In UAT, show the stops for this shipment and propose an assignment. Wait for my approval.”

Name your project if more than one matches. Check the environment, affected records and any downstream effects before approving a write. Changes can include deleting shipments, replacing orders during extraction and sending shipments to a configured transport management system.

## Data and access

Vectrix checks your project and tool permissions on every request. Superadmin rights apply only in the environment where they were granted. Tool results may include names, addresses, contact details and message content. Use a Claude workspace approved for your organization’s data. The plugin includes no credentials or local executables.

Disconnect through **Assistant → Connect an assistant → Your connected clients** in Vectrix. Disconnect in Production to end the combined connection, or in UAT to end UAT access only.

[Setup and support](https://vectrix.app/mcp-support.html) · [Email support](mailto:support@vectrix.ai) · [Privacy](https://vectrix.ai/legal/privacy-policy) · [Terms](https://vectrix.ai/legal/terms-conditions)
