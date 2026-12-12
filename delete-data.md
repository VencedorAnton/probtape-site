---
layout: page
title: Delete your data
permalink: /delete-data/
---

This page explains how to delete the data that the **ProbTape** Android app stores on our server.
ProbTape has no user accounts with names or emails; data is tied to an anonymous ID.

## In the app (fastest)

1. Open **ProbTape**.
2. Go to **Settings**.
3. Tap **Delete my data** and confirm.

When our server confirms the request, it deletes from our database:

- your anonymous device record (Firebase user ID, FCM push token, time zone, first/last seen dates),
- your watchlist,
- your alert rules,
- the log of alerts sent to you.

If the app gets no confirmation from the server (for example, the connection drops), it says the
deletion was **not confirmed**. The server may or may not have finished: try again when you are
online, which is always safe. After the server step, the app also tries to delete your anonymous Firebase account and push
token and clears its local cache on your phone. If a phone-side step fails, the app tells you; clearing
the app's storage in Android settings, or uninstalling the app, removes what is left on the phone. Data that Google's Firebase services keep
about the anonymous account or the app installation follows Google's own retention rules.
Public market data (prices and charts) is not personal data and is not affected.

## Without the app

- **Do nothing:** data of devices that have not used the app for **180 days** is deleted
  automatically.
- **Ask us:** email [{{ site.support_email }}](mailto:{{ site.support_email }}?subject=ProbTape%20data%20deletion)
  with the subject "ProbTape data deletion". Include the **Device ID** shown in
  **Settings → About** if you still have it. We delete the data within 30 days and reply to confirm.

If you only ever browsed markets and never followed one, our server has no data about you.

If our database provider holds backups, deleted data remains in them until those backups expire
under the provider's retention rules. Backups are encrypted and are not used to restore individual
accounts.
