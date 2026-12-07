---
title: Configure Cloudflare Email with FluentSMTP
description: Enable Email Sending on a Cloudflare domain, create an API token, and connect Cloudflare Email in FluentSMTP.
---

# Configure Cloudflare Email with FluentSMTP

You need a Cloudflare account where the sending domain uses Cloudflare DNS. Until the domain is onboarded for Email Sending, the API refuses mail.

## Onboard the sending domain

In the Cloudflare dashboard, go to **Compute → Email Service → Email Sending** and onboard the domain. Cloudflare adds the SPF, DKIM and DMARC records for you. Wait until the domain shows as ready.

On the Workers Free plan, Email Sending only delivers to verified destination addresses. See [Cloudflare's Email Sending docs](https://developers.cloudflare.com/email-service/get-started/send-emails/).

## Create an API token

1. Open [Create a Cloudflare API token](https://dash.cloudflare.com/?to=/:account/api-tokens&permissionGroupKeys=%5B%7B%22key%22%3A%225df633d6b41c42bcaf5b4a62b9d14b64%22%2C%22type%22%3A%22edit%22%7D%5D&name=FluentSMTP). The link opens the token form with **Email Sending Write** already added and the name `FluentSMTP`.
2. If you have several accounts, pick the one that owns the domain.
3. Keep the policy on **Entire Account**. Email Sending Write is the only permission the token needs.
4. Continue, create the token, and copy it. Cloudflare shows it only once.

If the form shows a notice that a permission was not found, start from scratch instead: add an account permission **Email Sending** set to **Write** (some screens call it **Edit**).

## Find the Account ID

Use the Account ID of the same account that owns the token, or saving fails. In the dashboard, press **Ctrl+K** (or **Cmd+K**) and search **Copy account ID**. You can also find it on a domain's **Overview** page, in the **API** section.

## In FluentSMTP

**Settings → FluentSMTP → Add Connection** (or the wizard). Pick **Cloudflare**.

![Cloudflare Email connection form with API Token and Account ID](/images/cloudflare-connection.png)

- **From Email** on the verified sending domain.
- **API Token**.
- **Cloudflare Account ID**.

The sidebar beside the form repeats these steps and has the same token link.

Leave **Store in Database** selected. You can tick **Disable Encryption**, or switch to **Store in wp-config.php**. Both are optional. See [Where secrets are stored](/fluent-smtp-settings/#where-secrets-are-stored).

**Save Connection Settings**, then send a test.

If saving fails, check three things: the token has Email Sending Write, the Account ID is for the same account as the token, and the domain is onboarded for Email Sending on that account.
