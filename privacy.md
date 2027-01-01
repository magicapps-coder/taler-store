---
title: Privacy Policy
permalink: /privacy
---

# Privacy Policy — Taler Dream

**Last updated: January 1, 2027**

---

## 1. Overview

Taler Dream ("the App") is a personal expense and income tracker for Android and iOS. This Privacy Policy explains what data the App processes, what leaves your device and why.

The App is developed and maintained by an independent developer ("we").

**Short version:** your financial records — amounts, categories, accounts, notes and dates — are stored in a database
on your device. Without an account they are not sent to us. If you choose to sign in with Google, the App keeps a copy of
them on our server, so that you do not lose them and see them on your other devices. The App also sends usage statistics
and crash reports (Firebase), and requests for public currency exchange rates, for update notices, for the list of our other apps and for ads (Google AdMob). Your records are never used for ads.

---

## 2. Data stored on your device

| Data | Why | Sent to us if you sign in? |
|---|---|---|
| Transactions: amount, currency, type, date, note, tags, refunds and split parts | The core function of the App | **Yes** (section 3) |
| Accounts, categories, budgets, goals, debts (with the names you type), recurring payments, shopping lists and wishes | Organising your records | **Yes** (section 3) |
| App settings | Remembering your preferences | **Yes** (section 3) |
| Receipt photos and other pictures you attach | Part of a record | **No** |
| Daily reminder and notification settings | Reminding you | **No** |
| App lock code, if you set one | Opening the App. Only a salted hash is kept, never the code itself | **No** |
| Cached currency exchange rates | Converting amounts into your main currency offline | **No** |

This data lives in a local database and in the preferences store of your device. Uninstalling the App deletes it.

**Copies of your data that can leave the device — made by you or by your phone, not sent to us:**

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

**Without an account** nothing described in this section is sent.

**When you are signed in,** versions of the App released from December 27, 2026 keep a copy of the following on our
server, and update it as you use the App:

- transactions with their amounts, currencies, dates, notes, tags, refunds and split parts;
- accounts and balances, categories, budgets, goals, recurring payments, shopping lists and wishes;
- debts, with the names you type for the people concerned. Please enter only what you need;
- App settings, your name and your e-mail address;
- whether you have the paid version, and until when.

*Why.* To restore your records on a new phone, to show them on all your devices, and to remember the paid version. We do
not use this copy for advertising or analytics, and we do not sell it.

*Where.* On servers of **Cloudflare, Inc.**, which stores the data on our behalf (Cloudflare Workers and D1). The data may
be processed outside your country. It is encrypted in transit and on Cloudflare's disks. It is not end-to-end encrypted:
technically we could read it, and do so only to operate the service or to answer a request of yours.

*Which records.* Everything recorded on the phone, including what you recorded before signing in. If you sign in with
another account on the same phone, the records on that phone are copied to that account as well.

*How long.* Until you delete the account. A record you delete in the App is marked as deleted in the copy, so that your
other devices delete it too, and is erased together with the account.

*How to stop.* Sign out: nothing more is sent, and the copy stays for your next sign-in. To erase the copy, delete the
account in the App: Settings → Delete account. See [Delete your account and data](delete-account).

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
| List of our other apps, shown in Settings | Firebase Remote Config, Google LLC, or GitHub Pages, GitHub, Inc. | Firebase: standard app and device identifiers. GitHub: only what any web request carries, such as your IP address. No account, no records. |
| Icons of our other apps | Google Play, Google LLC, and the App Store, Apple Inc. | Only what any web request carries, such as your IP address. No account, no records. |
| Ads and the consent form for them | Google AdMob, Google LLC | See section 7 |
| Analytics and crash reports | Firebase, Google LLC | See section 4 |
| Authentication, if you sign in | Firebase Authentication, Google LLC | See section 3 |
| Copy of your records, if you sign in | Our server, hosted by Cloudflare, Inc. | See section 3 |

The App works offline. If there is no network, every function except signing in, updating the copy on
our server and refreshing exchange rates keeps working on cached data.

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
  them or use them for advertising. A draft you record becomes an ordinary transaction (see section 3). If you use Android's own device
  backup, the App's data, drafts included, may be part of the backup in your Google account.
- *How long.* A draft stays until you turn the feature off. Drafts you recorded or skipped are deleted about 60 days
  later.
- *How to stop.* Settings → From bank messages → Turn off. This deletes the waiting messages and all drafts. You can also
  withdraw the access in your phone's settings.

---

## 7. Advertising, purchases and what we do not do

**Advertising.** Versions of the App released from December 31, 2026 show ads through **Google AdMob** (Google LLC):
a labelled ad between the cards of some pages, and an occasional full-screen ad. We request **only non-personalised ads**:
they are not chosen from your interests or past behaviour.

To deliver, limit, measure and protect ads from fraud, Google receives your IP address (from which an approximate
location can be derived), the advertising identifier of your device where your settings allow it, device and app
information, and which ads were shown or tapped. It does **not** receive your amounts, categories, accounts, notes or any
other content of your records.

- *Your consent.* Where the law requires it (for example in the European Economic Area, the United Kingdom and
  Switzerland), the App asks before the first ad, and you can change the answer later in Settings. On an iPhone the
  system also asks whether the App may track you. Declining changes nothing about how the App works.
- *Your device.* You can delete or reset the advertising identifier in your phone's settings.
- *More.* [How Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites)
  and the [Google Privacy Policy](https://policies.google.com/privacy).

**Purchases.** The current version offers **no purchases**. If a paid version is offered later, this policy will be updated
before that.

- We do not upload your transactions, categories, accounts, notes or balances unless you sign in (section 3).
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

Your financial records are on your device, and in the copy on our server if you signed in. You control them directly: you can edit or delete any record in the App.
A deleted transaction can be restored for 30 days; "Recently deleted" is where it waits. Uninstalling the App removes
all records from the device, but not the files you exported, your phone's own backup or the copy on our server.

For the copy on our server and data held by Firebase (an account you created, analytics and crash reports), you may ask us to delete it by
writing to the address below. Depending on where you live, you may also have the right to access, correct, export or
restrict the processing of that data, and to lodge a complaint with your data protection authority.

To delete your account and the copy on our server, use Settings → Delete account in the App, or write to **victor1989lysak@gmail.com** from the
e-mail address of that account; both are then deleted within 30 days.

---

## 10. Changes to this policy

We may update this policy as the App changes. The date at the top shows when it was last revised. Material changes
will be announced in the App or in the store listing.

---

## 11. Contact

**E-mail:** victor1989lysak@gmail.com
