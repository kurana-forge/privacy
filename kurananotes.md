# KuranaNotes privacy policy

Effective date: 25 December 2026

This is the privacy policy of **KuranaNotes** (Android package `com.kuranaforge.notes`), an app published by **KuranaForge** ("we"). It covers only this app. Contact for anything about privacy: **kuranaforge@gmail.com**.

## 1. In short

- KuranaNotes does **not collect, send, sell or share** your data. We never receive your notes.
- The app has **no internet permission**, so it cannot send anything over the internet by itself.
- There is no account, no sign-up, no advertising, no analytics, no tracking and no crash-reporting code.
- What you write stays on your device unless you choose to send it somewhere.

## 2. Data the app handles on your device

The app uses the following only to provide the feature you are using. All processing happens on your device.

| Data | What it is used for |
|---|---|
| Notes: titles, text, formatting, checklists, tables, links, notebooks, tags, colours, templates | Writing, organising and searching your notes |
| Photos and pictures you add or take | Showing them in your notes |
| Text read from your photos (on-device text recognition) | Letting search find words in pictures. You can turn this off in Settings. Pictures in locked notes are never read for search |
| Files you attach | Keeping them with a note and opening them |
| Voice recordings you make | Voice notes |
| Text made from a voice recording | Only when you ask for it: see section 3 |
| Drawings | Drawing notes |
| Reminders: date, time, repetition | Notifying you when you asked |
| Settings: appearance, language, reminder, lock and backup choices, including the backup folder you picked | Running the app the way you set it |

Pictures and files are kept as they are given to the app. Information stored inside them, such as the date or the place where a photo was taken, can stay in the file and be part of your backups and exports. The app does not read your location.

## 3. Permissions

| Android permission | Why the app has it |
|---|---|
| Microphone (`RECORD_AUDIO`) | To record a voice note, only after you start one. Android also requires it for turning a recording into text |
| Foreground service and microphone foreground service | So that a recording continues when you leave the app. A notification shows it is recording, with controls to stop |
| Notifications (`POST_NOTIFICATIONS`) | Reminders and the recording notification |
| Exact alarms (`SCHEDULE_EXACT_ALARM`) | To show reminders at the time you chose |
| Run at start-up (`RECEIVE_BOOT_COMPLETED`) | To set your reminders again after the device restarts |
| Keep awake (`WAKE_LOCK`) | So that Android can finish a short background task, such as a nightly backup |
| Fingerprint and biometrics (`USE_BIOMETRIC`, `USE_FINGERPRINT`) | To open locked notes with Android's own check |
| `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | A technical Android safeguard inside the app. It gives access to nothing |

The app does not ask for access to the internet, network state, location, contacts, calendar, phone, camera or your storage as a whole.

- **Camera:** "Camera" and "Scan a page" open your phone's camera app and put the picture into the note. The camera app follows its own privacy policy.
- **Files:** the app reads only what you pick in Android's file picker or share to it from another app, and writes only where you choose.
- **Fingerprint and screen lock:** Android does the check. The app never sees your fingerprint, face, PIN or pattern.
- **Voice to text:** if you choose to turn a recording into text, the app hands the recording to your device's **on-device** speech recogniser, which is part of Android or your device maker's software. The app never uses a recogniser that may send sound to a server. If your language is not yet on the device, the app asks that software to download it; your recording is not part of that request. Its own privacy policy applies to it.

You can turn the microphone and notification permissions off at any time in Android's settings. The features that need them then stop working.

## 4. How your data is stored and protected

- Data is kept in the app's private storage, which Android closes to other apps.
- It is excluded from Android cloud backup and device-to-device transfer.
- **Locked notes:** the title, the content and the attached pictures, recordings and files are encrypted (AES-256-GCM) with a key protected by the Android Keystore. A locked note's notebook, tags, colour, pin, dates and reminder times are not encrypted. Its title is hidden in lists and reminders, it is not shown in widgets or search, and screenshots are blocked while it is open. When a picture, recording or file in a locked note is opened, a temporary decrypted copy is made in the app's private cache; it is deleted the next time you open the app after the lock time has passed, or when the app next starts.
- **Temporary working files**, such as a photo just taken, can remain in the app's private storage until Android or you clear them.
- **Other notes are not encrypted by the app.** Use your device's screen lock to protect them.
- **Password-protected backups** are encrypted with a key derived from your password. The app does not store the password. So that nightly backups can run, it keeps the derived key, encrypted with the Android Keystore. We cannot recover a forgotten password.
- A technical error message may be written to Android's system log on your device. The app does not send it anywhere.

## 5. When data leaves the app

Only as a result of something you do. The other app or service then handles the data under its own privacy policy.

- **Backup and export:** files are written to the place you choose, including nightly backups if you turn them on. If another app copies that folder to the cloud, that app handles the copy. A backup without a password can be read by anyone who has the file, and it leaves out locked notes.
- **Share and print:** what you share or print goes to the app or print service you pick.
- **Opening an attached file** hands it to the app that opens it.
- **Copying text** puts it on the clipboard, where the app you paste into can read it.
- **Widgets** show notes on your home screen, where anyone holding your unlocked device can see them. Locked notes are never shown.
- **Reminder notifications** show the note's title or first line. For a locked note they show no content. What appears on your lock screen follows your Android notification settings.
- **Tapping a link** in a note, or in the app, opens your browser, email, phone or map app.

## 6. Sharing with others

We share no user data with anyone, because we receive none. The app contains no advertising or analytics components. The open-source libraries it is built with, including text recognition, run on your device and send nothing.

**Google Play** distributes the app and collects information under [Google's privacy policy](https://policies.google.com/privacy). Google may show us totals such as install numbers, your public reviews, and crash reports from devices whose owners chose to share diagnostics with Google. We do not use these to identify you.

## 7. Keeping and deleting your data

Your data stays on your device for as long as you keep it.

- **Deleted notes** stay in the trash for 30 days, then are removed the next time the app runs. "Empty trash" removes them at once.
- **Version history** keeps up to 30 earlier versions of a note. Locking a note erases its history.
- **Everything at once:** clear the app's storage in Android's settings, or uninstall the app.
- **Files you saved elsewhere** (backups, exports, shared copies) stay until you delete them there.

There are no accounts, so there is no account to delete. We hold no copy of your notes.

## 8. If you email us

We receive your email address and whatever you send. Our email provider, Google, holds the messages. We use them only to answer you and to fix the problem you report, do not pass them on, and delete them when you ask. Please do not send notes that contain private information.

## 9. Your rights

Privacy laws may give you rights to see, correct, export or delete personal data about you, and to complain to your data protection authority. Your notes are already under your control on your device: you can read, edit, export and delete them there. For messages you have sent us, write to kuranaforge@gmail.com.

## 10. Children

The app collects no data from anyone, including children.

## 11. Changes to this policy

A new version will be published at this same address with a new effective date. If a future version of the app were to collect data, this policy would be updated before that version is released.

## 12. Contact

KuranaForge: kuranaforge@gmail.com
