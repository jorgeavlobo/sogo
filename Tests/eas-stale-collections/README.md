# EAS Sync of collections that can't be opened

Manual test plan for the ActiveSync change that answers every Sync collection
SOGo can't open with an explicit status (follow-up to bug
[#5872](https://bugs.sogo.nu/view.php?id=5872)). These tests are not part of
the SOGo build.

They need a SOGo built from this branch, an IMAP server (Dovecot) and an EAS
client that can send WBXML requests with a chosen `MS-ASProtocolVersion`
header, `CollectionId`, `SyncKey` and `HeartbeatInterval`. Run every test for
protocol versions 2.5, 12.0, 12.1, 14.0 and 14.1, with `SOGoEASDebugEnabled`
set so that the decision is logged
(`EAS - processSyncCollection: ... answering with Status N`).

## Statuses

| Case | Answer for the collection |
| --- | --- |
| Mail id that is not in the current folder list (deleted folder, old id such as `mail/Templates`) | `Status 12` |
| Calendar, task list or address book that no longer exists | `Status 12` |
| Id without a known prefix (`mail/`, `vevent/`, `vtodo/`, `vcard/`) | `Status 12` |
| Mail id in the current folder list that fails to open (IMAP error) | `Status 16` |
| Mail id while the folder list itself can't be read | `Status 16` |
| Non-selectable mail folder (`\Noselect`, `\NonExistent`, namespace root) | empty folder: `SyncKey -1`, `Status 1` (or `SyncKey 0`, `Status 3` for an older key) |
| Folder without metadata (no FolderSync yet), not a namespace root | `Status 12` (unchanged) |
| Namespace root without metadata | empty folder, as above |

`16` ("Retry") is set by `SYNC_STATUS_RETRY` in
`ActiveSync/SOGoActiveSyncDispatcher+Sync.m`. To test `5` ("Server error")
instead, change that define and rebuild.

A status-only answer (12 or 16) is written in the response on every protocol
version. Without `HeartbeatInterval` it comes at once; with
`HeartbeatInterval` it comes when another collection of the request changes,
or at the end of the heartbeat at the latest.

Each answer has this shape (WBXML decoded):

```xml
<Sync xmlns="AirSync:">
  <Collections>
    <Collection>
      <SyncKey>(the SyncKey of the request)</SyncKey>
      <CollectionId>(the CollectionId of the request)</CollectionId>
      <Status>12</Status>
    </Collection>
  </Collections>
</Sync>
```

Before this change, the same requests got an HTTP 200 with an empty body on
12.1, 14.0 and 14.1, and `<Collections/>` without the collection on 2.5 and
12.0.

## Tests

1. **Stale id.** FolderSync, Sync folder `StaleTest` once, delete it over
   IMAP, remove the device's cache rows, then Sync `mail/<GUID of StaleTest>`
   with `SyncKey 0`.
   Expected on all versions: non-empty body, the collection with the same
   `SyncKey` and `CollectionId`, `Status 12`.
2. **Bare old name.** Sync `mail/Templates` (URL-encoded `mail%2FTemplates`)
   with `SyncKey 0` when no folder `Templates` exists.
   Expected on all versions: `Status 12`.
3. **Transient error.** Make an existing folder fail to open while it stays
   in the folder list. SOGo reads the list with `LIST ... RETURN (STATUS
   (X-GUID))` (or the `/comment` annotation) and opens the folder with a
   plain `STATUS "<folder>" (UIDVALIDITY)`: put a small IMAP proxy between
   SOGo and Dovecot that answers `NO` to that plain `STATUS` for one folder
   only, then Sync the folder.
   Expected on all versions: `Status 16`, never 12 and never an empty body.
   Stop the fault and Sync again: the folder syncs normally.
   Variant: make the folder list itself fail (the proxy answers `NO` to every
   `LIST` and `STATUS`): every `mail/` collection gets `Status 16`, none gets
   12.
   Note: a folder the user may not read (ACL without the `r` right) is left
   out of the folder list, so FolderSync doesn't advertise it and Sync answers
   `Status 12` for it. That is not a transient error.
4. **Non-selectable folder.** Sync `mail/Shared` (Dovecot shared namespace)
   with `SyncKey 0`, then with `SyncKey -1`.
   Expected: `SyncKey -1`, `Status 1`, `Class Email` (the answer of bug #5872's
   fix). With `SyncKey -1` the collection is not pushed on its own on 12.1 and
   later (no change), as before.
5. **Normal folders.** Initial Sync (`SyncKey 0`) and incremental Sync of
   INBOX, a calendar and an address book.
   Expected: same answers as before the change.
6. **Deleted calendar or address book.** FolderSync, delete a calendar (or an
   address book) in the web interface, then Sync `vevent/<id>` (or
   `vcard/<id>`).
   Expected on all versions: `Status 12`.
7. **HeartbeatInterval.** Sync, with `HeartbeatInterval 60`, a stale mail id
   (test 1) together with INBOX at its current `SyncKey`.
   Expected: no answer before about 60 seconds unless a message arrives in
   INBOX; then one answer with `Status 12` for the stale collection (and the
   INBOX changes if any). Repeat with the folder of test 3: `Status 16` at the
   end of the heartbeat. If the folder opens again during the heartbeat, it
   is synced normally instead. A client repeating this request makes at most
   one request per heartbeat, never a tight loop.

## Pass criteria

- No Sync of a collection SOGo can't open is answered with an empty body or
  without a status for that collection, on any of the five versions.
- Normal and non-selectable folders behave as before.
- With a real iOS device on a test server: fewer than 5 Syncs per minute for
  the stale folder, and no `200 0` lines for `Cmd=Sync` in the access log.
