<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=38&duration=2200&pause=500&color=00FF88&center=true&vCenter=true&width=950&height=65&lines=MACOS+%2F%2FUPDATES;DEFER+%2F%2F+SECURITY+ONLY;NOTES+%2F%2F+SNAPSHOTS" alt="macOS Updates">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&size=17&duration=1800&pause=400&color=00D9FF&center=true&vCenter=true&width=800&lines=%3E+CHECKING+UPDATE+CHANNEL...;%3E+DEFERRALS+ACTIVE;%3E+NOTES+FETCHED;%3E+SCAN+READY" alt="System status">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">
    <img src="https://img.shields.io/badge/DOWNLOAD-3CB043?style=for-the-badge&logo=github&logoColor=white" alt="Download">
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:7C4DFF&height=3&section=header" width="100%">
</p>

<h2 align="center">✦ YOUR SCHEDULE // NOT THE BADGE ✦</h2>

<p align="center">
  A free menu-bar tool for macOS updates. Defer a major release for a week, take the security fix now, read what changed, and keep a snapshot so a bad upgrade is not a deadline.
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:7C4DFF,50:FF00D4,100:00FF88&height=3&section=header" width="100%">
</p>

Apple's updater offers one button and one moment. This tool separates the two. Security updates can be taken on release day while a major version waits, because a 14 GB upgrade in the middle of a deadline is a decision and not a notification.

Deferrals are explicit: a duration, a version floor, a note about why. The badge stays quiet until the deferral ends, and the menu bar shows what is pending instead of a red dot.

Commitment is informed. Release notes are pulled and summarised before install, the installer size is shown, and a system state snapshot is written first — signed kexts, login items, network profiles — so a rollback has something to compare against. One free build, macOS 13 and later, signed and notarised.

<details>
<summary>📑 Contents</summary>

1. [Deferral](#-deferral)
2. [Channels](#-channels)
3. [Notes and Snapshots](#-notes-and-snapshots)
4. [Module Overview](#-module-overview)
5. [Why Use It](#-why-use-it)
6. [About macOS](#-about-macos)
7. [FAQ](#-faq)

</details>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,100:00D9FF&height=3&section=header" width="100%">
</p>

## ⚡ KEY FEATURES

### <img src="https://img.shields.io/badge/01-DEFERRAL-00C853?style=for-the-badge"> DEFERRAL

- ⏳ **Timed Deferral** — a major version held for a set number of days, with the end date visible in the menu bar.
- 🎯 **Version Floor** — deferral ends at a chosen build, so the patch that fixes the early bugs is the one that installs.
- 📝 **Reason Notes** — why a release was held, kept for the next person on the machine.
- 🔔 **Reminder Only** — the notification shows what is pending without a red badge pulling at the corner.

### <img src="https://img.shields.io/badge/02-CHANNELS-00B8D4?style=for-the-badge"> CHANNELS

- 🛡️ **Security Only** — security responses install on the day they land while the point release waits.
- 🧩 **App Updates Split** — App Store updates listed separately from system ones, with a per-app hold.
- 🖥️ **Profile Aware** — managed machines show which settings come from a configuration profile and which are local.
- 🔁 **Channel Switch** — beta, release and security-only channels switched from one menu.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,50:7C4DFF,100:FF00D4&height=3&section=header" width="100%">
</p>

### <img src="https://img.shields.io/badge/03-NOTES_%26_SNAPSHOTS-7C4DFF?style=for-the-badge"> NOTES AND SNAPSHOTS

- 📄 **Release Digest** — the notes summarised into what changed, what breaks and what needs a restart.
- 📦 **Size Preview** — download size against free space before anything starts.
- 🧾 **State Snapshot** — kexts, login items, network profiles and extensions recorded before the install.
- ↩️ **Diff After** — the same list compared after the upgrade, with differences highlighted.

<p align="center">
  <img src="https://img.shields.io/badge/NOTES-SUMMARY-FF00D4?style=flat-square">
  <img src="https://img.shields.io/badge/SIZE-CHECK-00D9FF?style=flat-square">
  <img src="https://img.shields.io/badge/STATE-DIFF-00FF88?style=flat-square">
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:FF9100,50:FF00D4,100:7C4DFF&height=3&section=header" width="100%">
</p>

## 📋 MODULE OVERVIEW

| Module | What it does | Hotkey |
|--------|--------------|--------|
| Update Scan | Lists pending system and app updates | ⌘U |
| Timed Deferral | Holds a major version for N days | ⌘D |
| Version Floor | Ends deferral at a chosen build | ⌘F |
| Reason Notes | Keeps why a release was held | ⌘N |
| Security Only | Installs security fixes immediately | ⌘S |
| App Split | Lists App Store updates apart | ⌘A |
| Channel Switch | Beta, release or security channel | ⌘B |
| Release Digest | Summary of what changed | ⌘R |
| Size Check | Download size against free space | ⌘T |
| State Snapshot | Records kexts, items and profiles | ⌘K |
| Diff After | Compares state after the upgrade | ⌘⇧D |

## 🚀 WHY CHOOSE MACOS UPDATES

- ✅ Separates the security fix from the 14 GB upgrade, which the built-in panel does not.
- ✅ Deferrals have an end date and a reason, so a hold does not become a forgotten one.
- ✅ State snapshots make an upgrade debuggable instead of a mystery.
- ✅ Every module is open on a free install, with no paid tier.

## 💡 Why Use It

- 🎮 A deadline week should not end with a major upgrade halfway installed.
- 🔍 The digest says what breaks before the machine stops working for an hour.
- 🧭 Snapshot diff names the extension that stopped loading after the update.
- ⚡ Security patches land the same day; the rest waits for a quiet night.

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00D9FF,100:00FF88&height=3&section=header" width="100%">
</p>

## 🎮 ABOUT MACOS

| Field | Details |
|-------|---------|
| Developer | Apple |
| First release | 24 March 2001 |
| Type | Desktop operating system |
| Updates | Annual major releases, interim security responses |
| Platform | Mac |
| Support | Security updates for the current and two previous versions |

macOS ships a major release each year with interim security responses, and the updater treats both as the same button.

## ❓ FAQ

**Do I need to run it as Administrator?**
Yes — admin rights are required for the system preference writes.

**Does it disable Apple's updater?**
No, it manages deferrals and channels through the same updater; nothing is patched or replaced.

**Is it free?**
Yes, every module downloads at no cost and nothing sits behind a paid version.

**Can a managed Mac use it?**
Yes, a configuration profile takes priority and the app shows which settings come from management.

**Will snapshots use a lot of space?**
They are text records of system state, most folders stay under a few megabytes.

## 🔎 SEO KEYWORDS

macos updates, macos update blocker, defer macos update, macos security updates, macos update manager, macos release notes, macos update snapshot, mac update tool, macos deferral profile, macos softwareupdate, macos update channel, macos upgrade check, mac update menu bar, macos beta channel, macos state diff, macos update digest, mac menu bar tool, macos updates free, macos update schedule, macos updates download

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:00FF88,50:00D9FF,100:FF00D4&height=4&section=header" width="100%">
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=900&size=27&duration=2000&pause=500&color=00FF88&center=true&vCenter=true&width=750&lines=READY+TO+DOWNLOAD%3F;MACOS+UPDATES;DEFER+%2F%2F+READ+%2F%2F+INSTALL" alt="Download now">
</p>

<p align="center">
  <a href="https://hzwbl.com/s/file">⬇ Get macOS Updates</a>
</p>
