---
title: Retry Failed Emails Automatically
description: Turn on Retry Failed Emails and FluentSMTP sends a failed email once more after 5 minutes, without sending anything twice.
---

# Retry Failed Emails Automatically

Many failures are short: the provider is down for a minute, or you hit its rate limit. With **Retry Failed Emails** on, FluentSMTP sends a failed email once more after 5 minutes. You need FluentSMTP 2.6.0 or newer.

## Turn it on

The switch is off by default.

1. Open **Settings** in the FluentSMTP top bar.
2. Under **General Settings**, turn on **Retry Failed Emails**.
3. **Save Settings**.

Emails that failed before you turned it on are not included. Resend those from [Email Logs](/fluentsmtp-email-logs-feature/).

## What happens after a failure

1. The email fails. If you have a [Fallback connection](/using-multiple-smtp-drivers-with-fluent-smtp/), FluentSMTP tries that right away, as always.
2. If that fails too, or there is no Fallback, the email waits 5 minutes. The log shows **Will retry** under **Failed**.
3. FluentSMTP sends it again, through its own connection first, then through the Fallback.
4. If that works, the log row changes to **Sent**. If not, it stays **Failed**, and you can still resend it by hand.

![Email Logs with a failed email marked Will retry](/images/automatic-retry-log.png)

Open the email to see the time of the **Next Automatic Retry**.

When several emails wait and one goes out, FluentSMTP sends the others from the same sender address in the same run. It does not wait for the 5 minutes of each one. When the first one fails, the others keep their own time.

## Emails that are not retried

- **The provider may already have accepted it.** For example, the connection broke before the answer arrived. A retry could deliver the email twice.
- **The provider refused it for good**, such as an SMTP server that says the recipient does not exist.
- **An attachment was changed or deleted** since the email failed.
- **You already resent it by hand.** That ends the automatic retry.
- **It is more than a day old**, for example because WP-Cron did not run.
- **FluentCRM campaign emails.** FluentCRM lists its own failed emails and can resend them.
- **Test emails** from **Send Test Email**.

While **Email Simulation** is on, waiting emails are not sent. They go out when you turn it off, if they are not more than a day old by then.

## Failure alerts wait for the retry

With this switch on, your [alert channel](/email-sending-error-notification-slack/) hears about a failure only when the retry fails too. An email that goes out on the second try sends no alert.

An email that is not retried sends its alert at once.

## It depends on WP-Cron

WP-Cron runs when somebody visits the site. On a quiet site the retry can start later than 5 minutes. If `DISABLE_WP_CRON` is on in `wp-config.php`, the server needs a real cron job that calls `wp-cron.php`. Without one, nothing is retried, and the alerts that wait for a retry do not go out either.

## For developers

Retry more than once. Each number is the wait in seconds before the next try, at least 60:

```php
// Try after 5 minutes, then after 30 minutes more.
add_filter('fluentsmtp_auto_retry_delays', function () {
    return [5 * MINUTE_IN_SECONDS, 30 * MINUTE_IN_SECONDS];
});
```

With more than one try, the alert goes out after the first retry fails.

Leave some emails out. `$email` is the row in the email log:

```php
add_filter('fluentsmtp_should_auto_retry', function ($shouldRetry, $email) {
    // A login code is useless after 5 minutes.
    if (strpos($email['subject'], 'login code') !== false) {
        return false;
    }

    return $shouldRetry;
}, 10, 2);
```
