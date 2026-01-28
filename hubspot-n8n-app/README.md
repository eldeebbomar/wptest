# HubSpot n8n Integration App

This HubSpot app enables integration with n8n workflow automation platform, providing read/write access to Contacts, Companies, and Deals.

## Prerequisites

- Node.js 20 or higher
- HubSpot Developer Account
- n8n instance with OAuth configured

## Setup Instructions

### Step 1: Install the HubSpot CLI

```bash
npm install -g @hubspot/cli
```

Verify installation:
```bash
hs --version
```

### Step 2: Authenticate with HubSpot

```bash
hs account auth
```

Follow the prompts to:
1. Open the HubSpot portal in your browser
2. Generate a Personal Access Key
3. Paste the key into the terminal

### Step 3: Create the App in HubSpot Developer Portal

1. Go to your [HubSpot Developer Portal](https://app.hubspot.com/developer/)
2. Click **"Create app"**
3. Fill in the **Basic Info**:
   - **App Name**: n8n Integration
   - **Description**: HubSpot integration for n8n workflow automation

4. Go to the **Auth** tab and configure:

   **Redirect URL:**
   ```
   https://n8n.srv881407.hstgr.cloud/rest/oauth2-credential/callback
   ```

   **Required Scopes** (select all of these):
   - `crm.objects.contacts.read`
   - `crm.objects.contacts.write`
   - `crm.objects.companies.read`
   - `crm.objects.companies.write`
   - `crm.objects.deals.read`
   - `crm.objects.deals.write`
   - `crm.objects.owners.read`

   **Optional Scopes** (recommended):
   - `crm.schemas.contacts.read`
   - `crm.schemas.companies.read`
   - `crm.schemas.deals.read`

5. Click **"Create app"**

### Step 4: Get Your OAuth Credentials

After creating the app, copy these from the **Auth** tab:
- **Client ID**
- **Client Secret**

### Step 5: Configure n8n

1. Open your n8n instance
2. Go to **Credentials** > **Add Credential**
3. Search for **HubSpot**
4. Select **OAuth2 API**
5. Enter your credentials:
   - **Client ID**: (from HubSpot)
   - **Client Secret**: (from HubSpot)
6. Click **Connect** and authorize the app

## Scopes Reference

| Scope | Description |
|-------|-------------|
| `crm.objects.contacts.read` | Read contact records |
| `crm.objects.contacts.write` | Create and update contacts |
| `crm.objects.companies.read` | Read company records |
| `crm.objects.companies.write` | Create and update companies |
| `crm.objects.deals.read` | Read deal records |
| `crm.objects.deals.write` | Create and update deals |
| `crm.objects.owners.read` | Read owner information |
| `crm.schemas.*.read` | Read custom properties schemas |

## File Structure

```
hubspot-n8n-app/
├── app.json              # App configuration with OAuth and scopes
├── hubspot.config.yaml   # HubSpot CLI configuration
└── README.md             # This file
```

## Troubleshooting

### OAuth Error: Invalid Redirect URI
Ensure the redirect URL in HubSpot exactly matches:
```
https://n8n.srv881407.hstgr.cloud/rest/oauth2-credential/callback
```

### Scope Errors
Make sure all required scopes are selected in your HubSpot app settings before connecting from n8n.

### Token Refresh Issues
HubSpot access tokens expire after 30 minutes. n8n handles refresh automatically using the refresh token.

## Resources

- [HubSpot OAuth Documentation](https://developers.hubspot.com/docs/apps/legacy-apps/authentication/oauth-quickstart-guide)
- [HubSpot CLI Reference](https://developers.hubspot.com/docs/developer-tooling/local-development/hubspot-cli/commands)
- [n8n HubSpot Node Documentation](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.hubspot/)
