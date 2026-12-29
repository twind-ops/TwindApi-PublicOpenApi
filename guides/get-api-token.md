# API Authentication Guide

This guide explains how to authenticate and use the Twind Access Control API.

## Prerequisites

Before you can use the API, ensure you have the following:

1. **A Twind account** - If you don't have one, contact [Twind Support](mailto:api-support@twind.io) to create your account.
2. **Access Control API product enabled** - This product must be activated for your account. Contact [Twind Support](mailto:api-support@twind.io) to request activation.

> **Note:** After the Access Control API product is enabled, you may need to log out and log back in for the changes to take effect.

## Environments

Twind exposes two environments. API keys are environment-specific: a key created in one environment does not work in the other.

| Environment | Application | API base URL |
| --- | --- | --- |
| Production | [https://app.twind.io](https://app.twind.io) | `https://app.twind.io/api` |
| Preproduction | [https://app.twind-pre.com](https://app.twind-pre.com) | `https://app.twind-pre.com/api` |

> **Tip:** Use Preproduction to build and test your integration, then switch the base URL (and API key) to Production when you go live.

## Managing Your API Keys

> **Required role:** Managing API keys requires the **Public API Manager** role. If you don't see the API section, ask a company administrator to grant you this role from **Settings → Company → Users → All** (`/settings/company/users/all`).

Once your account is set up and the Access Control API product is enabled, navigate to the API configuration page for your environment:

- **Production:** [https://app.twind.io/configuration/apis](https://app.twind.io/configuration/apis)
- **Preproduction:** [https://app.twind-pre.com/configuration/apis](https://app.twind-pre.com/configuration/apis)

![TWIND API section](assets/get-api-token_api-section.png)

From this page, you can:

- **Create new API keys** - Generate new keys for your integrations
- **View existing API keys** - See all your current active keys
- **Delete API keys** - Revoke keys that are no longer needed

> **Security Tip:** Store your API keys securely. Never share them publicly or commit them to version control.

## One Key for a Holding and Its Subsidiaries

A holding can use one API key for the whole group instead of one key per subsidiary.

> **Requirements:** the **Holding** product on the holding company, and the **Holding Manager** role in addition to **Public API Manager**.

In the API configuration page of the holding, the key form has the option **Give this key access to all subsidiaries**:

- A new key of a holding has the option selected by default. Clear it to keep the key in the holding only.
- An existing key keeps the access it has. Edit the key and select the option to extend it to the subsidiaries.

A key with this option shows the **All subsidiaries** label in the key list. It works as follows:

- You call the same endpoints, with the ID of the company you want to operate in: `/v1/companies/{companyId}/...`.
- In each subsidiary the key can use the API products that subsidiary has. A subsidiary with no API product answers `403`.
- The key follows the group: it gains access when a subsidiary joins the holding or activates an API product, and loses it when the subsidiary leaves.
- All the requests of the key share one rate limit, whichever company they target.
- Each subsidiary sees the key in its own API configuration page, with the **Managed by the holding** label. Only the holding can change or delete it.

### Example: cURL — GET the companies where the key operates

```bash
curl -X GET "https://app.twind.io/api/v1/users/me/companies" \
  -H "X-Api-Key: $TWIND_API_KEY"
```

```json
[
  {
    "companyId": "11111111-1111-4111-8111-111111111111",
    "companyName": "Acme Group",
    "isHoldingParent": true,
    "parentId": null
  },
  {
    "companyId": "22222222-2222-4222-8222-222222222222",
    "companyName": "Acme Logistics",
    "isHoldingSubsidiary": true,
    "parentId": "11111111-1111-4111-8111-111111111111"
  }
]
```

The response lists the holding and each subsidiary where the key operates (other fields omitted here). Use each `companyId` as the `{companyId}` of your requests. See [Get current user's companies](#tag/user/GET/v1/users/me/companies) for the full response.

## Using Your API Key

To authenticate your requests, include the API key in the `X-Api-Key` HTTP header:

```
X-Api-Key: YOUR_API_KEY
```

### Example: Basic Request with cURL

The cURL examples in these guides read the key from the `TWIND_API_KEY` environment variable, so export it once in your shell:

```bash
export TWIND_API_KEY="<paste your API key>"
```

```bash
curl -X GET "https://app.twind.io/api/v1/endpoint" \
  -H "X-Api-Key: $TWIND_API_KEY"
```

## Verifying Your API Key

To verify that your API key is correctly configured, you can make a request to the `/v1/users/me` endpoint. This endpoint returns information about the authenticated user.

### Example: Verify Authentication

```bash
curl -X GET "https://app.twind.io/api/v1/users/me" \
  -H "X-Api-Key: $TWIND_API_KEY"
```

A successful response indicates that your API key is valid and properly configured. You can now use this key to access all available endpoints in the Access Control API.

## Next Steps

- Explore the [API Reference](../index.html?section=api) for all available endpoints
- Check out other guides for common integration patterns

---

*Need help? Contact [api-support@twind.io](mailto:api-support@twind.io) for assistance.*
