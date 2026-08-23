# ObGitSync — Privacy Policy

_Last updated: 23 August 2026_

ObGitSync is an iOS app that synchronises a folder of notes on your device with a Git repository
that you own. It is developed by Xing Wang.

## The short version

**ObGitSync does not collect any data.** There is no account, no analytics, no advertising, no
crash-reporting service and no server operated by the developer. Nothing you do in the app is
sent anywhere except to the Git host you configure yourself.

## What stays on your device

- **Your notes and vault files** — stored in the folder you choose on your iPhone or iPad. ObGitSync
  reads and writes them locally.
- **Repository metadata** (`.git`) — stored inside ObGitSync's own container.
- **Your access token** — stored in the iOS Keychain with `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`,
  which means it never syncs to iCloud and never leaves the device.
- **Settings** (repository URL, vault name, language, appearance, auto-sync preferences) — stored in
  the app's local preferences.

## What leaves your device, and where it goes

ObGitSync makes network connections to exactly one place: **the Git host in the repository URL you
enter** — normally github.com. Those connections carry only what Git itself needs:

- the repository contents you are pulling or pushing,
- your access token, sent to that host over HTTPS to authenticate you.

All traffic uses HTTPS (TLS) via Apple's own networking stack. The developer has no servers, receives
no copy of your notes, and cannot see your token.

What GitHub (or whichever host you use) does with the data you send it is governed by **their**
privacy policy, not this one.

## Tracking

ObGitSync does not track you. It contains no third-party SDKs, no advertising identifiers and no
analytics of any kind. It does not use the App Tracking Transparency framework because there is
nothing to ask about.

## Children

ObGitSync is a developer/productivity tool and is not directed at children. It collects no data from
anyone, of any age.

## Your control

- Removing a vault deletes its local clone and its token from the Keychain.
- Deleting the app removes everything ObGitSync stored on the device.
- Nothing needs to be requested from the developer, because the developer holds nothing.

## Open source components

ObGitSync links [libgit2](https://libgit2.org), distributed under GPLv2 with a linking exception.

## Changes

Any change to this policy will be published at this URL with an updated date above.

## Contact

wangxing7714436@gmail.com
