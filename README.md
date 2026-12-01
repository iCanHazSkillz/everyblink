# Everyblink

**A second of every day.** Everyblink turns one short moment from each day into a movie of your
year, a trip, or anything else.

<img src="icon.png" width="96" alt="Everyblink icon">

## What it does

- **Projects:** a *Timeline* (one moment a day, on a calendar) or *Freestyle* (any moments, any order).
- **Moments from your photos and videos:** pick the second you want from a video, or use a
  photo. Suggestions from your library help fill empty days, and *Auto-Fill* can do several at once.
- **Captions, moods and a journal** for each day.
- **Movies:** all moments, core memories only, or one per day; sped up or portrait.
  Add the date, your caption, and the town or city where it was taken. Set it to music from
  Everyblink's own tracks or your own, then save or share it.
- **Daily reminders** that stay quiet on days you've already captured.
- **Backups** to your own server (WebDAV: Nextcloud, ownCloud, a NAS, or the small Docker server
  in [`server/`](server/)) or to a folder (SD card, USB drive, cloud app).

## Private by design

No accounts, no ads, no tracking, and no Everyblink servers. Your moments stay on your phone
and leave it only when you share or save them, or back them up to a place you choose. Place
names are looked up on the phone, from a built-in list. The only thing Everyblink fetches by
itself is this repository's release list, to see whether an update is out (you can turn that off
in Settings › Updates).

## Install

Everyblink needs **Android 15 or newer**.

1. Download `Everyblink-<version>.apk` from the [latest release](../../releases/latest) on your phone.
2. Open it. Android asks once to allow installs from your browser or file app: allow it, then **Install**.
3. From 1.1.0 on, Everyblink tells you when a new version is out (Home banner, a notification, or
   Settings › Updates) and installs it for you after you confirm. Your moments stay. On 1.0.0,
   install the newer APK by hand once.

Release APKs are signed with this certificate (SHA-256):
`c1:3c:9b:c6:44:7a:01:97:29:74:68:9a:c8:4e:7d:fc:87:fe:32:97:a0:48:c2:42:46:fc:21:da:1a:67:15:0f`

## Credits

Place names: [GeoNames](https://www.geonames.org/), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
