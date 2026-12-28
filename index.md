---
title: MBN Uploader — Privacy Policy
---

# MBN Uploader — Privacy Policy

**Last updated:** 2026-12-28

## 1. Who this policy covers

The **MBN Uploader** (Meta Developer App ID `1908091740213649`) is a private,
single-operator tool used solely by the operator to schedule and publish their
own short-form video content to their own Facebook Page ("Made By Nobody") and
their own Instagram Business account (`@madebynobodymusic`).

The application is not offered to third parties and does not collect, store, or
process data belonging to end users of Facebook or Instagram other than the
operator themselves.

## 2. What data the application handles

- **Operator's Meta access tokens** (Page Access Token, Instagram Business User
  ID). These are stored locally on the operator's machine in a protected file
  (`chmod 600`) and are never transmitted to any third party.
- **Video files** authored by the operator, their captions, scheduled publish
  times, and resulting Meta-assigned video IDs. These are stored locally and
  never shared.
- The application does not read, store, or transmit any data belonging to any
  user other than the operator.

## 3. How data is used

Access tokens are used exclusively to call the Meta Graph API endpoints
necessary to upload and schedule the operator's own content on their own Page
and Instagram Business account. No analytics, no profiling, no advertising, no
third-party sharing.

## 4. Data retention

- Access tokens: retained on the operator's local machine for as long as the
  operator uses the application. Can be revoked at any time via the operator's
  Meta Business Suite or Facebook account security settings.
- Video files and scheduling metadata: retained on the operator's local machine
  per the operator's own cleanup policy.

## 5. Third-party sharing

None. The only third party involved is Meta itself (via the Graph API), which
receives the uploaded video content and metadata for the purpose of publication
on the operator's own Page / Instagram Business account.

## 6. Security

Access tokens are stored in a Unix file with `chmod 600` permissions (readable
only by the operator). The application runs entirely on the operator's local
machine and does not expose any network services.

## 7. User rights

As the application is single-operator and does not process data of any other
user, standard data-subject rights (access, deletion, portability) apply solely
to the operator, who already has full control over all stored data on their
local machine.

## YouTube uploads

This is a private tool used by one person. It uploads that person's own videos
to their own YouTube channels. Access keys stay on that person's computer and
are not shared with anyone.

## 8. Changes to this policy

This policy may be updated to reflect changes in the application's scope or
applicable regulations. The "Last updated" date at the top will be revised
accordingly.

## 9. Contact

For any questions regarding this policy, contact:
**[poil5@interia.pl](mailto:poil5@interia.pl)**
