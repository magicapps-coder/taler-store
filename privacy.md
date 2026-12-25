---
title: Privacy Policy
permalink: /privacy
---

# Privacy Policy — Taler Dream

**Last updated: December 25, 2026**

---

## 1. Overview

Taler Dream ("the App", package `com.magic.apps.taler.dream` on Android,
`com.magic.apps.taler.dream.digicode` on iOS) is a personal expense and income tracker for Android and
iOS. This Privacy Policy explains what data the App processes, what leaves your device and why.

The App is developed and maintained by an independent developer ("we").

**Short version:** your financial records — amounts, categories, accounts, notes and dates — are stored in a database
on your device, and the current version of the App does not send them to us. The App sends only usage statistics and
crash reports (Firebase), sign-in data if you choose to sign in with Google, and requests for public currency exchange
rates and for update notices.

---

## 2. Data stored on your device

| Data | Why | Sent to us? |
|---|---|---|
| Transactions: amount, currency, type, date, note, tags, refunds and split parts | The core function of the App | **No** |
| Accounts, categories, budgets, goals, debts (with the names you type), recurring payments, shopping lists | Organising your records | **No** |
| App settings and reminders | Remembering your preferences | **No** |
| App lock code, if you set one | Opening the App. Only a salted hash is kept, never the code itself | **No** |
| Cached currency exchange rates | Converting amounts into your main currency offline | **No** |

This data lives in a local database and in the preferences store of your device. Uninstalling the App deletes it.

**Copies of your data that can leave the device — made by you or by your phone, never sent to us:**

- **Backup file and CSV export.** When you ask for it, the App makes a file with your records and hands it to the place
  you choose, for example a folder, a cloud drive or a messenger. The file is not encrypted: anyone who has it can read
  it. What happens to it there is governed by the terms of that service.
- **Pictures and texts you share**, such as a monthly recap.
- **Your phone's own backup.** If Google or iCloud backup is turned on in your phone's settings, the App's data may be
  part of the backup in your own Google or Apple account.

**App lock.** Fingerprint and face recognition are done by your phone. The App receives only "yes" or "no" and never
sees your fingerprint, your face or your phone's passcode.

**Home-screen widgets and notifications** can show amounts on your screen. You choose whether to use them.

---

## 3. Optional account

The App works fully without an account. If you choose to sign in with **Google**, authentication is handled by
**Google Firebase Authentication**, which processes your Google account identifier, e-mail address, name and profile
picture address.

In the current version signing in does **not** upload your financial records. You can sign out at any time, and you can
delete the account in the App: Settings → Delete account. See [Delete your account and data](delete-account).

---

## 4. Analytics and crash reports

The App uses **Firebase Analytics** and **Firebase Crashlytics** (Google LLC) to understand how the App is used and
to find defects. These services collect:

- device model, operating system version, language, country-level region;
- app version, screens opened, generic events such as "entry saved";
- a non-permanent advertising or installation identifier assigned by Google;
- for a crash: the stack trace, the state of the App and the device at that moment.

These reports contain **no** amounts, category names, notes, payees or any other content of your records.

Google processes this data as described in the [Google Privacy Policy](https://policies.google.com/privacy) and the
[Firebase data processing terms](https://firebase.google.com/support/privacy).

---

## 5. Network requests the App makes

| Request | Recipient | Data sent |
|---|---|---|
| Currency exchange rates | `cdn.jsdelivr.net` / `currency-api.pages.dev` (public, free exchange-rate dataset) | The code of the base currency only. No account, no amounts. |
| Remote configuration (update notices) | Firebase Remote Config, Google LLC | Standard app and device identifiers |
| Analytics and crash reports | Firebase, Google LLC | See section 4 |
| Authentication, if you sign in | Firebase Authentication, Google LLC | See section 3 |

The App works offline. If there is no network, every function except signing in and refreshing exchange rates keeps
working on cached data.

---

## 6. Microphone, motion and messages (all optional)

**Voice entry.** If you tap the microphone, the App asks for access to it. Speech is recognised by your phone itself,
without a server. The recording is not stored or sent.

**Motion.** On some devices the background moves slightly as you tilt the phone. Motion data is used only for this and is
not stored or sent.

**Messages from your bank (Android).** This applies only to versions of the App that offer the feature "From bank
messages"; other versions do not ask for this access. The App can prepare drafts of your transactions from messages
your bank sends you. This is off until you turn it on. Before asking for access, the App shows what it will read, and it
continues only if you agree. Notifications and SMS are turned on separately.

- *What is read.* Notifications: only those of the apps you choose. SMS: only incoming messages from senders with a name
  or a short number. Messages from ordinary phone numbers and messages received before you turned this on are not read.
  This happens also when the App is closed or not in use.
- *What is kept.* A message with no amount of money, or one the App recognises as containing a one-time code, is
  discarded. The text of any other message is held on your phone until you next open the App, and deleted once it has
  been processed. What remains is a draft: the amount, the currency, the date and the name of the shop and of the sender.
- *Where it goes.* The messages and the drafts stay on your phone. We do not receive them, and we do not share or sell
  them or use them for advertising. A draft you record becomes an ordinary transaction. If you use Android's own device
  backup, the App's data, drafts included, may be part of the backup in your Google account.
- *How long.* A draft stays until you turn the feature off. Drafts you recorded or skipped are deleted about 60 days
  later.
- *How to stop.* Settings → From bank messages → Turn off. This deletes the waiting messages and all drafts. You can also
  withdraw the access in your phone's settings.

---

## 7. Advertising, purchases and what we do not do

The current version of the App shows **no advertising** and offers **no purchases**. A future version may show occasional
full-screen ads through Google AdMob and offer an optional subscription that removes them. If that happens, this policy
will be updated before the feature is released, and the App will ask for the consent that the law of your region requires
(including the App Tracking Transparency prompt on iOS).

- The current version does not upload your transactions, categories, accounts, notes or balances. If a future version
  offers to keep a copy of them on our server, this policy will be updated before that version is released.
- We do not sell or rent your data.
- We do not ask for access to your contacts, call log, photos or location. We do not ask for access to SMS except for
  the optional feature described in section 6.
- We do not use your data to build an advertising profile of you.

---

## 8. Children

The App is not directed at children and is not designed for users under 13. We do not knowingly collect data from
children.

---

## 9. Your rights

Your financial records are on your device, so you control them directly: you can edit or delete any record in the App.
A deleted transaction can be restored for 30 days; "Recently deleted" is where it waits. Uninstalling the App removes
all records from the device, but not the files you exported or your phone's own backup.

For data held by Firebase (an account you created, analytics and crash reports), you may ask us to delete it by
writing to the address below. Depending on where you live, you may also have the right to access, correct, export or
restrict the processing of that data, and to lodge a complaint with your data protection authority.

To delete your account, use Settings → Delete account in the App, or write to **victor1989lysak@gmail.com** from the
e-mail address of that account; it is then deleted within 30 days.

---

## 10. Changes to this policy

We may update this policy as the App changes. The date at the top shows when it was last revised. Material changes
will be announced in the App or in the store listing.

---

## 11. Contact

**E-mail:** victor1989lysak@gmail.com
