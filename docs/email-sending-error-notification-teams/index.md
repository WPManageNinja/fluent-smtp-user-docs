---
title: Email Sending Error Notification Microsoft Teams
description: Create a webhook with the Workflows app in Microsoft Teams and paste its URL into FluentSMTP to get failure alerts.
---

# Email Sending Error Notification Microsoft Teams

Failed sends can post to a Teams channel or chat through a webhook you create. FluentSMTP never signs in to your Microsoft account. You need FluentSMTP 2.6.0 or newer.

The webhook comes from the **Workflows** app in Teams. Microsoft says it does not need a premium license.

## Create the webhook in Teams

1. In Teams, open the **Workflows** app.
2. Search for `webhook` and pick **Send webhook alerts to a channel**, or **Send webhook alerts to a chat**.
3. Choose the team and channel, or the chat, that should receive the alerts.
4. **Save**. Teams opens the details of the workflow. Copy the webhook URL there.

Do not pick the templates that say **from specific people** or **from people in an org**. Those ask the sender to sign in to Microsoft, and FluentSMTP does not do that.

Microsoft keeps its own guide here: [Send messages in Teams using incoming webhooks](https://support.microsoft.com/en-us/workflows/send-messages-in-teams-using-incoming-webhooks).

## In FluentSMTP

1. Open **Alerts**.
2. On **Microsoft Teams**, click **Set Up**.
3. **Webhook URL**: paste the URL.
4. **Connect**.
5. Click **Send Test Message** and look in Teams.

![Microsoft Teams Settings with the Webhook URL field](/images/teams-setup.png)

An alert shows the site, the connection, the recipient, the subject and the error, with a link to the email log. FluentSMTP sends at most one failure alert a minute, so an outage does not flood the channel.

Keep the URL private. Anyone who has it can post to your channel.

## If it does not work

- **Microsoft has retired this type of webhook**: the URL is from an old Office 365 connector (`webhook.office.com`). Create a new one with the Workflows app.
- **The message was not accepted (HTTP …)**: the workflow was deleted or turned off, or it uses a template that needs a sign-in. Create a new one from the template above.
- **The test says it was sent, but Teams shows nothing**: open the workflow in the Workflows app and look at its run history.
