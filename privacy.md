---
title: Privacy Policy
---

# Privacy Policy for "Useful bot I guess"

*Last updated: 1 December 2026*

"Useful bot I guess" (the "bot") is a private Discord bot used by the staff of
the Nuclear Blast Testing Facility (NBTF) Roblox community server to check
member activity. Besides the NBTF server it is only on the NBTF staging server
and the operator's private test server. This page explains which data the bot processes, why, and how
you can have it deleted.

## Who is responsible

The bot is run and hosted by **theunknown.0** (Discord username), who is solely
responsible for it and for the data it stores. NBTF staff only use the bot's
commands; they do not operate it.

## What the bot does

Staff use the bot for the monthly activity quota of the "Regular" role: it
counts how many messages each member of that role sent in the last 30 days,
compares the count to a threshold and shows who passed, who did not, and who is
exempt. Staff then decide whether a member keeps the role. The bot can also export
these quota results to an Excel file for staff.

The bot is usually started once a month for the quota check and is offline the
rest of the time.

## Which data is processed

When a quota check or a related command runs, the bot receives data from
Discord and may store the following:

- **Member data:** user ID, username, display name, server join date, server
  roles and whether the account is a bot.
- **Message metadata:** message ID, author ID, channel ID, time sent and the
  message **length** (number of characters).
- **Quota results:** each member's message count for the period and their
  status (passed, failed, exempt).
- **Configuration:** IDs of the quota role, exempt members and roles, ignored
  channels, and users who opted out (see below).

**Message content is not stored.** The bot reads a message's text only to
measure its length, so that very short messages can be excluded from the
count. The text is discarded immediately and never saved, logged or shared.

The bot does not collect presence or activity status, voice data, IP
addresses, email addresses or direct messages.

## Why

The data is used only to run the activity quota of the NBTF server and to let
staff review the results. It is not used for advertising, profiling outside
this purpose, or to train machine learning or AI models.

For people in the EU/EEA or the UK, the legal basis is legitimate interest
(Art. 6(1)(f) GDPR): keeping an activity-based role in a community server fair
and manageable.

## Where and how it is stored

- Data is stored in a database on the computer of the operator
  (theunknown.0), not on a cloud service.
- The database is **encrypted at rest** (SQLCipher, AES-256). The key is kept
  in the operating system's protected credential store, not next to the
  database.
- Only the operator has access to the database. Staff see results only through
  the bot's messages in Discord.
- Excel exports are created on the operator's computer, sent to the staff
  channel in Discord and deleted from the operator's computer right after
  sending.

## How long it is kept

- **All stored member data, message metadata and quota results are deleted
  automatically once they are older than 30 days.** A cleanup job runs every
  day on the operator's computer, also while the bot itself is offline.
- Configuration entries (for example the ID of a user who opted out) are kept
  as long as they are needed for the bot to work. An opt-out entry is kept so
  the bot keeps skipping that user.
- Results the bot has posted in Discord channels are stored by Discord and are
  subject to [Discord's Privacy Policy](https://discord.com/privacy).

## Sharing

Data is not sold, rented or shared with third parties. It is only processed by
Discord as the platform the bot runs on.

## Opt-out, access and deletion

You can ask at any time to:

- **opt out:** the bot deletes everything it has stored about you and stops
  tracking you. Your messages are then not counted for the quota, which may
  affect your role.
- **get a copy** of the data stored about you.
- **have your data deleted** or corrected.

**The recommended way is to send a direct message to theunknown.0 on
Discord.** This reaches the operator directly and is the fastest option.

If that is not possible for you, you can alternatively open a support ticket
in the NBTF Discord server or message any NBTF staff member; they will pass
your request on to the operator.

The bot is usually offline, so requests are handled manually by the operator,
normally within a few days and at the latest within 30 days. Once an opt-out is done, the bot skips you in all future checks.

If you are in the EU/EEA or the UK you also have the right to object to the
processing, to restrict it, and to lodge a complaint with a data protection
supervisory authority.

## Children

The bot is only used on Discord, which requires users to meet its minimum age.
The bot does not knowingly collect any data beyond what is described above.

## Changes

If this policy changes, the new version is published on this page with a new
"Last updated" date.

## Contact

Preferred: a direct message to **theunknown.0** on Discord.

Alternatively: a support ticket in the NBTF Discord server or a message to any
NBTF staff member, who will forward it.

See also the [Terms of Service](terms).
