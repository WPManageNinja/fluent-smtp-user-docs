---
title: Configure SMTP2GO in FluentSMTP to Send Emails
description: Create an SMTP2GO API key and connect it in FluentSMTP.
---

# Configure SMTP2GO in FluentSMTP to Send Emails

## In SMTP2GO

1. Sign in at SMTP2GO.
2. Verify the sending domain.
3. Go to **Sending → API Keys** ([open it](https://app.smtp2go.com/sending/apikeys/)) and create a key. If you limit the key to some endpoints, allow `/email/send`.

## In FluentSMTP

**Settings → FluentSMTP**, pick **SMTP2GO**.

- **From Email** on the verified domain.
- **API Key**.
- **API Region**: keep **Global**, or pick the region nearest your server (EU, US or AU). Every region accepts the same key, so this only changes which SMTP2GO server the plugin calls.

Leave **Store in Database** selected. You can tick **Disable Encryption**, or switch to **Store in wp-config.php**. Both are optional. See [Where secrets are stored](/fluent-smtp-settings/#where-secrets-are-stored).

**Save Connection Settings**, send a test.
