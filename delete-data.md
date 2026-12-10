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

This immediately and permanently deletes from our server:

- your anonymous device record (Firebase user ID, FCM push token, time zone, first/last seen dates),
- your watchlist,
- your alert rules,
- the log of alerts sent to you.

It also deletes your anonymous Firebase account and clears the app's local cache on your phone.
Public market data (prices and charts) is not personal data and is not affected.

## Without the app

- **Do nothing:** data of devices that have not used the app for **180 days** is deleted
  automatically.
- **Ask us:** email [{{ site.support_email }}](mailto:{{ site.support_email }}?subject=ProbTape%20data%20deletion)
  with the subject "ProbTape data deletion". Include the **Device ID** shown in
  **Settings → About** if you still have it. We delete the data within 30 days and reply to confirm.

If you only ever browsed markets and never followed one, our server has no data about you.

Backups kept by our database provider expire on their own schedule (normally within a few days).
