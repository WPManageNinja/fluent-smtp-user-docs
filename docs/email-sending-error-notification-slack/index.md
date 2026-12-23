---
title: Email Sending Error Notification Slack
description: Connect the FluentSMTP Slack bot, or your own Slack webhook URL, so failed sends land in a channel you already watch.
---

# Email Sending Error Notification Slack

Failed sends can go to a Slack channel. There are two ways to connect:

- **The FluentSMTP Slack bot.** You only approve it in Slack.
- **Your own webhook URL.** You create a small Slack app. Use this when your workspace does not allow the bot, or when the bot does not connect.

## Connect with the FluentSMTP bot

1. Open **Alerts**.
2. On **Slack**, click **Set Up**.
3. Enter **Your Email Address**, accept the terms, click **Continue to Slack**.
4. Slack opens. Pick the workspace and the channel, then **Allow**.
5. You return to FluentSMTP. The row shows the workspace and channel as **Connected**.

Click **Send Test Message** to check it. Disconnect from the same screen if you want it to stop.

## Connect with your own webhook URL

You need FluentSMTP 2.6.0 or newer.

1. In Slack, [create an app](https://api.slack.com/apps) in your workspace.
2. In the settings of the app, open **Incoming Webhooks** and turn on **Activate Incoming Webhooks**.
3. Click **Add New Webhook to Workspace**, pick the channel, and approve.
4. Copy the webhook URL. It starts with `https://hooks.slack.com/services/`.
5. In FluentSMTP, open **Alerts** and click **Set Up** on **Slack**.
6. Click **Use my own Slack webhook URL instead**.
7. Paste the URL and click **Connect**. Then click **Send Test Message**.

![Slack Settings with the field for your own webhook URL](/images/slack-webhook.png)

Alerts then go straight from your site to Slack. Keep the URL private. Anyone who has it can post to your channel. Slack has its own guide: [Sending messages using incoming webhooks](https://docs.slack.dev/messaging/sending-messages-using-incoming-webhooks/).

## What you get

The message in Slack includes a link back to the failed log on this site. Those links use the hash route `#/logs?…`. Do not rename that path in the plugin.

Privacy: FluentSMTP does not store your Slack message history. The bot needs permission to post in the channel you picked.
