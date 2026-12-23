---
title: Email Sending Error Notification Webhook
description: Send FluentSMTP failure alerts as JSON to Zapier, Make, n8n, ntfy, Google Chat, Mattermost or your own service.
---

# Email Sending Error Notification Webhook

Use this when your service is not in the Alerts list. When an email fails, FluentSMTP sends a `POST` request with JSON to a URL you choose. You can change the JSON, so it works with Zapier, Make, n8n, ntfy, Google Chat, Mattermost, or your own code. You need FluentSMTP 2.6.0 or newer.

## Connect

1. Open **Alerts**.
2. On **Webhook**, click **Set Up**.
3. **Webhook URL**: paste the URL of the service. It must start with `https://`.
4. **Request body (JSON)**: leave it as it is, or change it to what the service expects. Examples are below.
5. **Connect**.
6. Click **Send Test Message** and check that it arrived.

![Webhook Settings with the URL field and the JSON body](/images/webhook-setup.png)

The form stays open after you connect. Change the body, save, and test again until the format is right. To go back to the default body, clear the box and save.

## Zapier, Make and n8n

Leave the default body. Each value arrives as its own field.

- **Zapier**: start the Zap with **Webhooks by Zapier → Catch Hook** and copy its URL.
- **Make**: start the scenario with **Webhooks → Custom webhook** and copy its URL.
- **n8n**: add a **Webhook** node, set **HTTP Method** to `POST`, and copy the **Production URL**. The workflow must be active.

Then click **Send Test Message**, so the service learns the fields.

## Google Chat

You need a Google Workspace account. Open Chat in a browser, click the arrow next to the name of the space, then **Apps & integrations → Add webhooks**. Save it and copy its link. Use this body:

```json
{"text": "{{message}}"}
```

## Mattermost

Create one under **Integrations → Incoming Webhooks** and copy its URL. The body is the same as for Google Chat:

```json
{"text": "{{message}}"}
```

## ntfy

Use `https://ntfy.sh/` as the URL, without your topic. The topic goes into the body:

```json
{
    "topic": "your-topic",
    "title": "{{title}}",
    "message": "{{message}}"
}
```

On ntfy.sh, anyone who knows the name of a topic can read it, and an alert has the recipient and the subject in it. Pick a name that nobody can guess. If you run your own ntfy server, use its address instead.

## Placeholders

FluentSMTP replaces these in the body. Keep each one inside double quotes. Quotes and line breaks in the values are escaped for you.

::: v-pre
| Placeholder | Value |
| --- | --- |
| `{{event}}` | What happened, see [Events](#events) |
| `{{title}}` | A short heading |
| `{{message}}` | The whole alert as text for people, with a link to the log |
| `{{error}}` | Only the reason of the failure |
| `{{provider}}` | The email service of the connection, for example `ses` |
| `{{sender_email}}` | The sender address of the connection |
| `{{to}}` | The recipients, separated by commas |
| `{{subject}}` | The subject of the email |
| `{{site_title}}` | The name of the site |
| `{{site_url}}` | The address of the site |
| `{{logs_url}}` | A link to the email log |
| `{{sent_at}}` | When the alert was made, in UTC, for example `2026-12-23T10:06:00+00:00` |
:::

A value that does not fit the event is empty. A connection alert has no recipient, for example.

## Events

::: v-pre
| `{{event}}` | When |
| --- | --- |
| `email_failed` | An email could not be sent |
| `email_sent_via_fallback` | The connection failed, and the Fallback delivered the email |
| `connection_failed` | The daily check found a connection that no longer works |
| `test` | You clicked **Send Test Message** |
:::

FluentSMTP sends at most one alert a minute about failed emails. Use the [email log](/fluentsmtp-email-logs-feature/) to see every failure, not the number of requests. With [Retry Failed Emails](/automatic-retry-failed-emails/) on, the alert waits until the retry fails too.

## Which URLs are allowed

The URL must be a public `https://` address with a valid certificate. FluentSMTP refuses `http://`, `localhost`, and addresses in a private network such as `192.168.x.x`, because an alert contains recipients and subjects. It does not follow redirects.

An alert is sent once. FluentSMTP does not wait for the answer and does not send it again. Only **Send Test Message** shows you what the service answered.

## If it does not work

- **Enter a public address that starts with https://**: the URL is not `https://`, or its name leads to a private address.
- **The request body is not valid JSON**: look for a missing comma or bracket, and a placeholder without quotes.
- **This placeholder does not exist**: check the name against the table.
- **The message was not accepted (HTTP 400)**: the service expects other fields. Check its documentation and change the body.
- **The message was not accepted (HTTP 301 or 302)**: the address redirects. Use the final address.
- **This channel needs the cURL extension for PHP**: ask your host to turn it on.

## For developers

`fluentsmtp_webhook_payload` changes the body right before it is sent, for what a template cannot do:

```php
add_filter('fluentsmtp_webhook_payload', function ($body, $values) {
    $payload = json_decode($body, true);
    $payload['priority'] = $values['event'] === 'email_failed' ? 5 : 3;

    return wp_json_encode($payload);
}, 10, 2);
```

`$values` holds the value of each placeholder.
