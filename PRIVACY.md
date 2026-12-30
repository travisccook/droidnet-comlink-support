# Privacy Policy for Droidnet Comlink

Last updated: December 30, 2026

## Overview

Droidnet Comlink ("the App") lets you control your droid from your iPhone, iPad, or Apple Watch by sending commands to a Droidnet Signal Booster on your local WiFi network. This policy explains what information the App uses, where that information goes, how long it is kept, and how you can delete it.

In short:

- The App has no accounts, advertising, analytics, or tracking. It does not include third-party SDKs that collect data. The only third-party library, TensorFlow Lite, runs on your device.
- We (the developer) do not run servers for the App. We do not receive your information unless you choose to send it to us, for example by emailing us a diagnostic report.
- Most information stays on your device. It leaves your device only in these cases, each described below:
  - Apple's speech recognition service, on devices that can't recognize speech on the device
  - iCloud Sync, if you turn it on
  - commands sent to Signal Boosters on your local network
  - Web Sync with a Signal Booster, if you set it up
  - a download request to GitHub, if you tap Update Library
  - data exchanged with your paired Apple Watch
  - files you choose to share

## Voice and Speech Recognition

The App uses the microphone only while voice control is listening. You start and stop listening with the microphone button on the Voice tab. Listening also stops when the App moves to the background.

- **Wake phrase detection.** By default, the App uses Apple's Speech framework to listen for your wake phrase (for example, "Hey R2"). If you choose the TensorFlow Lite wake word engine in Settings, the wake phrase is detected by a model that is bundled with the App and runs on your device.
- **Command recognition.** After the wake phrase, the App uses Apple's Speech framework to turn your command into text. This is true with either wake word engine.
- **On-device when supported.** The App recognizes speech as US English. If your device supports on-device speech recognition for US English, the App requires recognition to stay on your device. If it doesn't, Apple's speech recognition service processes the audio on Apple's servers. Apple handles that audio under Apple's own privacy policy, and we never receive it.
- **No audio recordings.** The App does not save recordings of your voice.
- **Recognized text is stored on your device.** It is kept in your command history, voice recognition statistics, and log files, as described below.

## Information Stored on Your Device

The App keeps the following in its own storage on your device:

- **Commands and categories.** This includes names, serial command strings, voice triggers, category assignments, colors, and order. Each item also records when it was created and changed, plus an app-specific device identifier provided by iOS, which is used to resolve sync conflicts. Commands you delete are kept in Settings > Command Management > Recently Deleted, where you can restore them or delete them permanently.
- **Settings.** This includes your wake phrase, safe word, haptic, display, and layout preferences, and which Signal Boosters you selected.
- **Command history.** Up to the 100 most recent commands. Each entry records the time, the recognized text, the command name, the serial command string, the Signal Booster name, and whether the command succeeded.
- **Signal Boosters.** Signal Boosters found on your network, with each one's name, IP address, hardware (MAC) address, version information, and battery telemetry if the Signal Booster reports it. Older entries are removed automatically.
- **Voice recognition statistics.** The 100 most recent listening sessions, including the wake phrase, recognized text, matched command names, and timing.
- **Error log.** Up to 500 recent errors. Error details can include command names, serial command strings, Signal Booster names, and IP addresses.
- **Wake word failure reports.** Up to 100 reports you submit from the Voice tab, including any notes you type.
- **Log files.** Described in the next section.

When iCloud Backup is on, iOS includes app data like this in your device backups. The same is true when you back up your device to a computer. The App asks iOS to leave its log files out of backups.

## Log Files

The App writes troubleshooting logs to files on your device. These logs record voice events, including the recognized text of what you said, and the commands you run, including command names, match results, timing, and errors.

- **Retention.** Each log file is rotated when it grows past 5 MB. The App keeps up to 5 older files for each log and deletes anything older.
- **Sharing.** Logs are never sent anywhere automatically. The most recent part of each log is included in a diagnostic report if you choose to export one (see below).
- **Deleting.** This version of the App has no button to clear the logs. Deleting the App removes them.

## Signal Boosters and Your Local Network

The App uses your WiFi network, with Local Network permission, to communicate with Droidnet Signal Boosters:

- To find Signal Boosters, the App sends a discovery broadcast on your local network and listens for replies. A reply includes the Signal Booster's name, IP address, hardware (MAC) address, version information, and, if available, battery telemetry.
- When you send a command, the App sends it directly to each selected Signal Booster. The App also sends periodic keep-alive messages. These messages contain the serial command string (or a keep-alive), a timestamp, the Signal Booster's identifier, and the app-specific device identifier described above.
- The App sends this traffic only to the Signal Boosters it finds on your local network. No password or pairing step is involved, so use a WiFi network you trust.

### WCB Stored Commands

If you open WCB Stored Commands in the command editor, the App asks your selected Signal Boosters for the commands stored on your droid's control boards. It keeps a copy of the last list on your device. The list is not synced to iCloud.

### Web Sync (Optional)

Web Sync copies your command list between the App and the web page of a Signal Booster. It does nothing until you set it up in Settings > Web Sync.

- **This iPhone to Web.** The App sends your commands and categories to each Signal Booster you choose, where they replace the list on its web page. It also sends the app-specific device identifier and the name you enter for your iPhone, which appears on that page.
- **Web to This iPhone.** The App downloads the list from one Signal Booster, and it replaces the commands on your iPhone. If iCloud Sync is on, the new list also syncs to iCloud. The App still sends the Signal Booster your device identifier and the name you entered.
- **Keep in Sync.** When this is on, the App syncs about every 30 seconds while it is open. When it is off, it syncs only when you tap Sync Now.
- **Who can see it.** The list is stored on the Signal Booster. Anyone who can open that Signal Booster's web page may be able to see it. Turning off Web Sync or deleting the App does not remove it from the Signal Booster.

Your Web Sync setup stays on your iPhone and is not synced to iCloud.

## Command Library Updates (Optional)

The command builder uses a list of droid boards that comes with the App. If you tap Update Library in Settings > Droidnet Command Library, the App downloads the latest list from GitHub. As with any download, GitHub receives your IP address, and it handles that under its own privacy policy. The App does not send your commands, settings, or identifiers. It does not check for library updates on its own.

## Apple Watch

If you use the Apple Watch app, your iPhone and Apple Watch exchange data using Apple's WatchConnectivity framework:

- **From iPhone to Watch.** Your commands (names, serial command strings, voice triggers, and categories), the names and identifiers of your selected Signal Boosters, Test Mode status, HCR volume settings, Watch layout settings, and battery telemetry. The Watch keeps a copy so it can show your commands and the battery complication.
- **From Watch to iPhone.** The commands you tap, which your iPhone then sends to your Signal Boosters, and a diagnostic snapshot. The snapshot contains recent Watch command results, connection status, and Watch app and watchOS versions, and is used in diagnostic reports.
- **No direct connections.** The Watch app does not contact Signal Boosters directly and does not use network services of its own.

## iCloud Sync (Optional)

iCloud Sync is off by default. It stays off unless you turn on Settings > iCloud Sync > Enable iCloud Sync. It requires an iCloud account signed in on your device.

### What Is Synced

When iCloud Sync is on, the App stores the following in the private CloudKit database of your iCloud account:

- **Commands.** Identifier, name, serial command string, voice triggers, category assignments, created and modified dates, the app-specific device identifier of the last device that changed it, and whether it was deleted.
- **Categories.** Identifier, name, color, order, created and modified dates, the app-specific device identifier of the last device that changed it, and whether it was deleted.

The App also copies your settings to iCloud key-value storage. Your selected Signal Boosters are not included.

When you first turn on iCloud Sync, the App uploads all commands and categories on that device, including items in Recently Deleted.

The following are **not** synced: command history, Signal Boosters, voice recognition statistics, the error log, wake word failure reports, log files, and diagnostic reports.

### Who Can Access It

Apple states that, by default, only you can access your private CloudKit database. Data in it isn't visible to us in Apple's developer tools, and it counts toward your iCloud storage. Apple stores this data under the iCloud terms and Apple's privacy policy.

### Deleting and Turning Off

- **Deleting a command or category.** When iCloud Sync is on, the App marks the item as deleted in iCloud so your other devices remove it. The item's record, including its contents, stays in your private iCloud database. "Delete Permanently" in Recently Deleted removes a command from the device you are using and, when iCloud Sync is on, deletes its record from iCloud. If that can't be done at once (for example, while offline), the App tries again on each sync. If another device that still had the command in Recently Deleted uploads it again, the App deletes that record again. If another device restores or edits the command after you deleted it, that change is kept.
- **Turning off iCloud Sync.** This stops syncing on that device. It does not delete data already stored in iCloud or on your device.
- **Removing the App's data from iCloud.** This version of the App has no button for it. First turn off iCloud Sync on every device that uses the App, so the data isn't uploaded again. Then, on your iPhone or iPad, open Settings, tap your name, tap iCloud, and tap Storage (or Manage Account Storage). If Droidnet Comlink appears in the list, tap it and delete its data. Apple controls what that option removes. If you need help, contact us.

## Diagnostic Reports (Optional)

You can create a diagnostic report to help us troubleshoot a problem. Go to Settings > Voice Recognition Diagnostics > Export Diagnostics for Support.

- A report is created only when you ask for one. The App saves it as a file in its temporary storage on your device and opens the iOS share sheet.
- Nothing is sent unless you choose where to share the file, such as Mail, AirDrop, or Files. We receive a report only if you send it to us.
- A report can contain personal information. Review it before sharing, and don't post it publicly, for example in a GitHub issue. Email it to us instead.

### What a Report Contains

- Device type (iPhone or iPad), iOS version, App version and build, region and language setting, and current audio output
- Your App settings, including selected Signal Booster hardware (MAC) addresses
- Your commands and categories, plus changes to them in the last 48 hours
- Up to 100 recent command history entries
- Up to 200 recent error log entries
- Voice recognition statistics (the 100 most recent sessions), plus speech recognition and feedback counts
- Wake word failure reports, including any notes you typed
- iCloud Sync status: whether it is on, sign-in status, last sync date, sync errors, record counts, and the App's iCloud storage path with the developer team ID removed. The report never includes your iCloud account token. A **Full Data** report includes a short one-way hash of it, so we can tell whether two reports came from the same account.
- Apple Watch status, if your Watch has sent a diagnostic snapshot: Watch app and watchOS versions, connection status, and recent Watch command results
- The most recent part (up to about 512 KB) of each log file

### Export (Full Data) and Export (Anonymized)

**Export (Full Data)** includes everything above with the actual values.

**Export (Anonymized)** replaces your text with placeholders. The same value always gets the same placeholder, such as "[COMMAND 1]", so the report is still useful for troubleshooting. This covers:

- the wake phrase and safe word in settings; if your wake phrase is one of the App's presets, the report still shows which preset
- the hardware (MAC) addresses of your selected Signal Boosters in settings
- command names, voice triggers, and serial command strings in the commands list
- category names
- recognized speech text, command names, serial command strings, and Signal Booster names in the command history
- the wake phrase, recognized speech text, and matched command names in the voice recognition statistics
- the wake phrase and the notes you typed in your wake word failure reports
- command names, serial command strings, Signal Booster names, IP addresses, and hardware (MAC) addresses in error log entries and in the log file excerpts
- command names, identifiers, and error messages in the Apple Watch history and the recent-changes list
- the name of the audio device in use, which can include your name (for example, "Alex's AirPods"); the kind of output, such as Bluetooth or speaker, is kept

Identifiers become a short one-way hash instead of a placeholder, so we can still tell whether two reports came from the same device without seeing the value: the app-specific device identifier stored with your commands and categories, and any selected Signal Booster that is no longer on your list. Your iCloud account token is left out entirely, and the App's log folder path is replaced.

An anonymized report still contains device type, iOS version, App version and build, region and language setting, the kind of audio output, the identifiers and dates of your commands and categories, and every count, timing, match type, confidence score, error code and error type. Those are the parts that make a report useful.

**Anonymization is thorough, but it is not a guarantee.** Error messages and log files are free text, so the App redacts them by replacing the values it knows about — your command, category, and Signal Booster names and your serial command strings — and masking anything else that looks like an IP or hardware address. Text it doesn't recognize, including a name shorter than three characters, can remain. Review a report before you share it, and email it to us rather than posting it publicly.

## Command Import and Export

If you export commands from the Commands tab, the App creates a file with your commands and categories and saves it where you choose. When you import a command file, the App reads only the file you select. We do not receive these files.

## Data Sharing

We do not sell your information, and we do not use analytics, advertising, or tracking. The App shares information only in these cases:

- with Apple, for speech recognition on devices that can't recognize speech on the device, and for iCloud Sync if you turn it on
- with Signal Boosters on your local network, including your command list if you use Web Sync
- with GitHub, which sees your IP address if you tap Update Library
- with your paired Apple Watch
- with anyone you choose to send a diagnostic report or command file to

## Your Choices

You can:

- Start and stop listening at any time with the microphone button on the Voice tab.
- Turn Microphone, Speech Recognition, and Local Network permissions on or off in the iOS Settings app.
- Clear your command history in Settings > Command History > Clear History.
- Delete commands, then remove them permanently in Settings > Command Management > Recently Deleted.
- Turn Web Sync on or off in Settings > Web Sync.
- Turn iCloud Sync on or off, and remove the App's iCloud data as described above.
- Export your commands from the Commands tab.
- Remove all data the App stores on a device by deleting the App from that device. This does not remove data stored in iCloud.

## Links to Other Sites

The App's Support & Documentation, Privacy Policy, Report an Issue, and Request a Feature links open GitHub, which has its own privacy policy. Issues posted on GitHub are public. The Special Thanks link in Settings opens a third-party forum.

## Children's Privacy

The App does not knowingly collect information from children under 13.

## Changes to This Policy

We may update this policy. The "Last updated" date at the top of this page shows when it last changed.

## Contact

For questions about this privacy policy or the App:

- Email: <travisccook@gmail.com>
- Please include "Droidnet Comlink" in the subject line.

## Permissions Explained

The App asks for:

- **Microphone**: to listen for your wake phrase and voice commands
- **Speech Recognition**: to turn your voice commands into text
- **Local Network**: to find and send commands to Signal Boosters on your WiFi network
