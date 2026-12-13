---
layout: page
title: Privacy Policy
permalink: /privacy/
---

_Effective date: December 11, 2026 (updated for version 0.4.3)_

This policy explains what the ProbTape Android app ("ProbTape", "we") collects, why, where it is
stored, how long we keep it and how you can delete it. ProbTape has no user accounts with names,
emails or passwords, no ads and no analytics.

## Summary

- Browsing markets requires **no personal data**. The app only downloads public market data.
- When you **follow a market**, **send a test notification** or turn on **quiet hours** or the
  **daily summary**, the app creates an anonymous identifier so the server can send you alerts.
- We never sell your data and never use it for advertising.
- You can delete your watchlist, alerts and device record at any time in **Settings → Delete my
  data**.

## What we collect and why

Nothing below is collected until you follow a market, send a test notification or turn on quiet
hours or the daily summary.

| Data | Why we need it |
|---|---|
| **Anonymous Firebase user ID** (a random identifier created by Firebase Anonymous Authentication) | Identifies your device to our server, so your watchlist and alert rules are yours. It is not linked to your name, email or phone number. |
| **Firebase Cloud Messaging (FCM) token** | Lets our server deliver push notifications to your device. |
| **App language** (for example `pt-BR`) | Writes notifications and the daily summary in your language. |
| **Time zone** (for example `Europe/Berlin`) | Applies the daily notification limit (at most 20 per day), quiet hours and the daily summary to your local time. |
| **Notification preferences** (quiet hours start and end, daily summary hour, date of the last summary) | Holds alerts during your quiet hours and sends at most one daily summary of your watchlist. |
| **Text and time of your last daily summary** | Shows that summary at the top of your notification history in the app. |
| **Watchlist** (the markets you follow and when you added them) | Shows your watchlist and decides which markets to check for you. |
| **Alert rules** (market, threshold, time window, probability level, on/off) | Decides when to notify you. |
| **Sent alerts log** (which rule fired, market, time and notification text) | Prevents duplicate notifications (at most one per rule every 30 minutes) and shows your recent alerts in the app's **Alerts** tab. |
| **First-seen and last-seen dates** | Removes devices that stopped using the app (see Retention). |

**Search.** When you search, the words you type are sent to our server to find matching markets.
They are not stored, not written to logs and not linked to your device (search requests carry no
sign-in token).

We do **not** collect your name, email, phone number, contacts, location, photos, files, payment
information, advertising ID or browsing history. The app does not include analytics, crash reporting
or advertising SDKs.

**Network requests.** Like any internet service, our hosting provider receives your IP address when
the app talks to our server. Our server does not store IP addresses in its database or its logs;
request logs contain only the request method, path and response status. Google's Firebase services
(anonymous sign-in and push delivery) also receive your IP address when the app talks to them and
handle it under Google's own terms.

**On your device.** The app caches market data and your preferences (theme, onboarding completed)
on your phone so it works offline; the home-screen widget reads this cache. This data is excluded
from Android backups. When you use **Share**, the app draws the picture on your phone and hands it to
the app you choose; nothing is uploaded to our server.

## Where data is stored and who processes it

- **Fly.io** runs our API server.
- **Our Postgres database provider (Neon or Supabase)** stores the data listed above.
- **Google Firebase** (Firebase Authentication and Firebase Cloud Messaging) creates the anonymous
  ID and delivers notifications. Google processes this data under the
  [Firebase privacy terms](https://firebase.google.com/support/privacy).

These providers process data only to run ProbTape. All traffic between the app and our server is
encrypted (HTTPS).

Market data comes from the public Polymarket API. The app does not send any of your data to
Polymarket; our server only downloads public market prices from it.

## Retention

- Your device record, watchlist and alert rules are kept until you delete them, or automatically
  deleted after **180 days** without using the app.
- The sent alerts log, and the text of your last daily summary, are deleted after **30 days**.
- After you delete your data, we keep only your anonymous Firebase user ID with the time of deletion
  for **2 days**, so a request that was still on its way from your phone cannot create a new record.
  It is linked to nothing else and is then removed automatically.
- If our database provider holds encrypted backups, deleted data remains in them until they expire
  under the provider's retention rules.

## Sharing

We do not sell, rent or share your data with anyone, and we do not use it for advertising. Data is
only processed by the service providers listed above to run the app, or disclosed if required by law.

## How to delete your data

Open **Settings → Delete my data** in the app. When our server confirms, your device record, FCM
token, time zone, watchlist, alert rules and sent alerts log are deleted from our database. If the
app gets no confirmation (for example, the connection drops), it says the deletion was not
confirmed; the server may or may not have finished, and trying again is always safe.

After the server step, the app also tries to delete your anonymous Firebase account and push token
and clears its local cache. If one of these phone-side steps fails (for example without a
connection), the app tells you; clearing the app's storage in Android settings, or uninstalling the
app, removes what is left on the phone. Data
that Google's Firebase services keep about the anonymous account or the app installation is
handled under Google's own retention rules. Only a short-lived deletion marker is kept on our
server (see Retention), and any backups held by our database provider expire under its
retention rules.

If you no longer have the app installed, see [Delete your data]({{ '/delete-data/' | relative_url }}).

## Children

ProbTape is not directed to children under 18.

## Changes

If this policy changes, we will update this page and its effective date.

## Contact

Questions about privacy: [{{ site.support_email }}](mailto:{{ site.support_email }}).
