---
title: noknok App Privacy Policy
permalink: /app-privacy/
---

# noknok App — Privacy Policy

**Last updated: 30 December 2026**

This Privacy Policy explains how the **noknok** mobile application ("the app", "we",
"us", "our") handles information. The app is provided by noknok (Christopher Houben,
Switzerland). If you have any questions, contact us at **christopher@noknok.app**.

## Short version

noknok does **not** receive or store any personal data from the app, unless you send us a
problem report by mail. There are no user
accounts, no advertising, and we do not track you. Your Wi-Fi network name and password are
sent **directly to your own noknok device**, so that it can connect to your Wi-Fi. The setup
code of your device is saved only by the app on your phone. We never receive any of these.

One part of the app comes from Google: the scanner for the setup code. It reads the code on
your phone, but it sends technical usage data to Google (see "Code scanner" below). You can
type the code instead.

## What the app does

The noknok app helps you set up and configure noknok modular hardware. To do this it:

- **Downloads public product information** (product catalogues and configuration files)
  from GitHub, where we publish it. As with any download, GitHub sees your IP address. The
  app adds no information about you.
- **Sends your Wi-Fi network name (SSID) and password to your own noknok device** over
  your local network, so the device can join your Wi-Fi. This information goes only to
  your device — not to noknok or any third party — and is not stored by us.
- **Sends the time and time zone offset of your phone to your noknok device**, so that its
  clock is right.
- **Looks for security updates.** If you allow notifications, the app looks for security updates
  for your noknok devices about once a day, also when it is closed. To do this it downloads a
  public list from GitHub, which sees your IP address. The app adds no information about you or
  your devices.

## Information we collect

**noknok collects none**, unless you send us a problem report by mail. The app itself sends no
personal data to us, does not require an account,
and contains no advertising. The only part that sends usage data to another company is
Google's code scanner, described next.

## Code scanner (Google)

Some noknok devices have a setup code on their label. You can type it, or scan it with
Google's code scanner, which is part of Google Play services on your phone.

- Google's scanner opens the camera, not our app. Our app has no camera permission and gets
  only the text of the code.
- The camera image is processed on your phone. Google states that it stores neither the image
  nor the result.
- Google does receive technical data about the use of the scanner: information about your
  phone and the app, device or other identifiers, performance, zoom and position of the code
  in the picture, events and error codes. Google uses it for diagnostics and usage analytics
  and sends it encrypted. noknok does not receive it. Details:
  [Google's ML Kit data disclosure](https://developers.google.com/ml-kit/android-data-disclosure)
  and [Google's Privacy Policy](https://policies.google.com/privacy).
- Google Play may download the scanner when the app is installed.

If you type the code, the scanner is not opened.

## What the app saves on your phone

The app saves these in its own storage on your phone, and does not send them to noknok:

- the setup code of each device you set up with one, so that you do not have to enter it again
- a secret key for each paired device and a random ID for this app, so that your device
  accepts changes only from phones it knows
- the IDs of your noknok devices and the product installed on them
- the name and software version of your noknok devices, to know whether an update is for them
- the last settings of your noknok devices, so that the app can put them back if a power cut deletes
  them
- a copy of the public product list, and which permission questions you have answered
- a smaller copy of the last picture you chose for a problem report, until you choose another one
  or the app's temporary files are cleared

From app version 1.30.1 on, this data is left out of your Google backup. It is copied only when you
move your data directly from an old phone to a new one. With an older app version it may be in your
Google backup, if Android's backup is switched on. Uninstalling the app or clearing its data in Android's settings removes it from the
phone.

## Wi-Fi credentials

When you set up a device or change its Wi-Fi, you may enter your Wi-Fi network name and password. The app
transmits these **only** to that noknok device, directly or on your local network, and does
not save the password on your phone. noknok does not receive, log, or store your Wi-Fi credentials.

## Permissions

The app uses your device's **internet / local network access** solely to (a) download
public product files and (b) communicate with your noknok device during setup. It does
not access your contacts or microphone. It sees a photo only if you choose one for a problem
report, and it has no camera permission (see "Code
scanner" above).

**Location permission (optional).** To tell you which Wi-Fi network your phone is on,
the app asks for Android's location permission, because Android only reveals the Wi-Fi
network names to apps that hold it. The app never reads your position (GPS or otherwise).
It uses the permission only to read Wi-Fi network names: the one your phone is on, to show a
hint if your noknok device was given a different one, and those nearby, to find the setup
network of your noknok device. These names are not stored and not sent to noknok or anyone
else. You can decline: setup still works, you just get more general hints.

**Bluetooth (optional, only for noknok devices that support it).** For these devices the
app can set up your Wi-Fi over Bluetooth instead of the device's own Wi-Fi hotspot. For
this it asks for Android's "Nearby devices" permission (on Android 11 and older, the
location permission instead, because Android requires it for Bluetooth scanning). The app
uses Bluetooth only to find noknok devices near you and to send them your Wi-Fi details
through an encrypted connection protected by a setup code. It never uses Bluetooth to work
out your position. It saves only what is listed above for the devices you set up. Nothing is
sent to noknok or anyone else. You can decline: setup then works over the device's own
Wi-Fi hotspot, as before.

## Data sharing

We do not sell, rent, or share any personal data. We receive only what you send us yourself in
a problem report. Google
receives the scanner data described under "Code scanner".

**Device report.** If something goes wrong, the app can show a technical report. You see the
whole text, and it leaves your phone only if you send or share it yourself. If you tap "Send to noknok", your own mail app opens with the
report (app and phone model, device name and home network address, module serial numbers, power
and error details), your description and the picture you chose; we receive it only when you send
that mail, and we use it only to help you.

## Children

The noknok app is not directed at children and we do not knowingly collect data from
anyone.

## Security

The app stores no personal data on our servers. If you send us a problem report, it is in our
mailbox. Communication with your noknok device happens on your own local network.

## Changes to this policy

As we add features (for example, optional user accounts or cloud-connected features), we
will update this policy and change the "Last updated" date above. Material changes will be
reflected here before the affected features are released.

## Contact

Questions about this Privacy Policy? Email **christopher@noknok.app**.

---

This page was written with the help of AI and is reviewed by a person. More:
[Safety, license and use of AI](/safety-and-license/).
