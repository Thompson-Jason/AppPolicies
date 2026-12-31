---
layout: default
title: Privacy Policy
---

<style>
body {
  background-color: #24273a;
  color: #cad3f5;
  font-family: 'Inter', 'Segoe UI', Arial, sans-serif;
}
a {
  color: #8aadf4;
  text-decoration: underline;
}
a:hover {
  color: #f5bde6;
}
h1, h2, h3 {
  color: #f4dbd6;
}
.card {
  background: #363a4f;
  border-radius: 12px;
  padding: 1.5em;
  margin-bottom: 1.5em;
  box-shadow: 0 2px 8px #18192633;
}
</style>

# Privacy Policy

**Effective Date:** December 31, 2026

**SumIt** respects your privacy. This Privacy Policy explains how your information is handled when you use the app. It covers version 1.2, including beta versions, and points out where earlier versions differ.

## 1. Information Collection and Use

SumIt stores the information you create in the app, such as counter and group names, count history, notes, goals, timestamps, display names, and app preferences. This information is used only to provide SumIt's counting, charting, syncing, and sharing features.

If you use the Apple Watch app, your iPhone sends it counter summaries and receives the counts you add there. When an update changes how SumIt stores data, the app may keep a copy of your earlier data on your device for recovery. If you export your entries to a file, that file can include other participants' names, entries, and notes. You choose where it goes, and SumIt cannot recall it later.

SumIt does not use advertising SDKs and does not sell your information.

## 2. Optional Analytics and Crash Reporting

SumIt can use [PostHog](https://posthog.com), a third-party analytics service, to understand how the app is used and to diagnose problems. Starting with version 1.1.1, sharing this information is optional and off until you choose. The first time you open the app, you can turn on either or both of two choices, or continue without sharing anything. SumIt works the same either way.

**Usage analytics.** If you turn this on, SumIt sends PostHog information about the screens and features you use, including:

- Events such as creating, archiving, deleting, joining, or leaving a counter; adding to or subtracting from a count; saving a custom entry; reaching a milestone; sending or responding to an invite; turning a reminder on or off; and viewing a recap or a "What's New" screen.
- Details about those events: whether the action succeeded, failed, or was cancelled; how long it took; participant counts; and whether a counter has a goal, start date, or end date. Starting with version 1.2, these details never include counts, totals, entry amounts, unit labels, or milestone values.
- Screen views, when the app is opened or closed, when you open a notification, and device and app details such as device model, operating system version, and app version.

**Crash and error reports.** If you turn this on, SumIt sends PostHog crash reports and error logs with technical details, such as error messages and where in the app the error happened, so problems can be fixed. Starting with version 1.2, these reports also include performance information and a technical history of recent app activity, such as which screens were open and which actions succeeded or failed, even if usage analytics is off. In version 1.1.1, that history was included only if usage analytics was also on.

In version 1.2, neither choice sends the names of your counters or groups, notes, units, counts or totals, participant display names, or invite handles. SumIt does not record your screen, and session replay is turned off. This information is not used for advertising or to track you across other companies' apps or websites.

Information sent to PostHog is tied to a random identifier for your app installation, not to your name, email address, or Apple ID. PostHog may also receive your device's IP address when information is sent. PostHog processes this information in the United States. You can read PostHog's privacy policy at [posthog.com/privacy](https://posthog.com/privacy).

**Changing your choices.** You can change either choice at any time in **Settings → Privacy** in the app. When you turn a choice off, SumIt stops sending that information and deletes reports waiting to be sent from your device. Information already sent to PostHog is not deleted.

If you decline usage analytics, SumIt keeps using the feature settings it last received, or its built-in defaults, without contacting PostHog.

**Earlier versions.** In version 1.1.1, usage analytics, if you turned it on, also included counter totals, custom entry amounts, the unit label you gave a counter (for example, "miles"), milestone values, and whether a counter had a note. Versions of SumIt before 1.1.1 sent usage analytics and crash reports without asking first.

## 3. iCloud, Sharing, and Notifications

Your SumIt data is stored on your device and may be synchronized through Apple's CloudKit service so that it is available across your devices. If you choose to share a counter or group, the information in that shared item—including its name, count history, notes, goals, and participant display names—will be available to the people you invite. You control whether to share an item and can stop sharing it through the app or Apple's sharing controls.

Some sharing and invite features may use your Apple account identifier, the display name or handle you choose, and CloudKit records to identify invite recipients and deliver shared items. SumIt may also register for push notifications so that iCloud can keep shared data up to date. SumIt requests permission before showing user-visible notifications.

Apple handles iCloud, CloudKit, Sign in with Apple, and notification services under its own privacy practices. You can learn more in [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

## 4. Optional Instant Alerts (Beta)

Some versions of SumIt, starting with beta versions of 1.2, include **Instant Alerts** in Settings. This feature is off until you turn it on. It uses SumIt's own server, hosted on Amazon Web Services in the United States, to alert you sooner when someone adds to a counter you share.

**What the server receives.** If you turn this on, SumIt sends:

- Your device's push notification token, and a key that identifies your installation of the app.
- Random identifiers for your shared counters and for new entries you add to them.
- Coded identifiers for the people in each share, including you, and whether you can add to the counter and receive its alerts. These come from Apple's sharing system and are scrambled before they are sent.

Amazon Web Services also receives your device's IP address when it connects. Apple delivers the alerts. The server does not receive counter or group names, notes, amounts, totals, display names, or your Apple Account email address. This information is used only to deliver alerts and protect the service from misuse. It is not used for advertising or analytics.

**How long it is kept.** Your notification registration expires after seven days unless the app renews it. Records of new entries expire after two days, and installation keys after 90 days. Expired records are deleted automatically, usually within a few days.

**Turning it off.** When you turn Instant Alerts off, SumIt removes your device from these alerts the next time it can connect. Any remaining records expire as described above. Other SumIt notifications keep working.

## 5. Third-Party Services

Other than Apple services needed for iCloud synchronization, sharing, Sign in with Apple, and notifications, PostHog for the optional analytics and crash reporting described above, and Amazon Web Services for optional instant alerts, SumIt does not use third-party services that collect user data.

## 6. Changes to This Privacy Policy

If this Privacy Policy is updated in the future, the changes will be made available within the app's settings or app store listing.

