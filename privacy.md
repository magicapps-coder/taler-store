---
title: Privacy Policy
permalink: /privacy
---

# Privacy Policy — Taler Dream

**Last updated: November 22, 2026**

---

## 1. Overview

Taler Dream ("the App", package `com.magic.apps.taler`) is a personal expense and income tracker for Android and
iOS. This Privacy Policy explains what data the App processes, what leaves your device and why.

The App is developed and maintained by an independent developer ("we").

**Short version:** your financial records — amounts, categories, accounts, notes and dates — are stored in a database
on your device and are never uploaded by the App. The App sends only usage statistics and crash reports (Firebase),
optional sign-in data if you choose to create an account, and a request for public currency exchange rates.

---

## 2. Data stored only on your device

| Data | Why | Leaves the device? |
|---|---|---|
| Transactions: amount, currency, type (expense, income, transfer), date, note, payee | The core function of the App | **No** |
| Categories and accounts you create, with their names, icons and colours | Organising your records | **No** |
| App settings: colour palette, surface style, language, main currency | Remembering your preferences | **No** |
| Cached currency exchange rates | Converting amounts into your main currency offline | **No** |

This data lives in a local SQLite database and in the system preferences store of your device. The App has no cloud
backup, and your financial records are not sent to us or to anyone else. If you uninstall the App, this data is
deleted with it, so make your own backup before uninstalling if you need one.

---

## 3. Optional account

The App works fully without an account. If you choose to sign in, authentication is handled by **Google Firebase
Authentication**, which processes:

- your e-mail address, and a password you set, or
- a one-time sign-in link sent to your e-mail address, or
- your Google account identifier and e-mail address if you sign in with Google, or
- the identifier Apple provides if you sign in with Apple.

Signing in does **not** upload your financial records — at present the account exists only to identify you. You can
use every feature of the App without one, and you can sign out at any time.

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

## 6. Advertising and purchases

The current version of the App shows **no advertising** and offers **no purchases**.

A future version may show occasional full-screen ads through Google AdMob and offer an optional purchase that removes
them. If that happens, this policy will be updated before the feature is released, and the App will ask for the
consent that the law of your region requires (including the App Tracking Transparency prompt on iOS).

---

## 7. What we never do

- We never upload your transactions, categories, accounts, notes or balances.
- We never sell or rent your data.
- We never ask for access to your contacts, call log, SMS, photos or location.
- We do not use your data to build an advertising profile of you.

---

## 8. Children

The App is not directed at children and is not designed for users under 13. We do not knowingly collect data from
children.

---

## 9. Your rights

Because your financial records never leave your device, you control them directly: you can edit or delete any record
in the App, and uninstalling the App removes all of them.

For data held by Firebase (an account you created, analytics and crash reports), you may ask us to delete it by
writing to the address below. Depending on where you live, you may also have the right to access, correct, export or
restrict the processing of that data, and to lodge a complaint with your data protection authority.

To delete an account you created in the App, write to **victor1989lysak@gmail.com** from the e-mail address of that
account; the account and the data associated with it are deleted within 30 days.

---

## 10. Changes to this policy

We may update this policy as the App changes. The date at the top shows when it was last revised. Material changes
will be announced in the App or in the store listing.

---

## 11. Contact

**E-mail:** victor1989lysak@gmail.com
