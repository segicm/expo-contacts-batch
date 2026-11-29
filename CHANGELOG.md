# Changelog

## 0.2.1

- Docs: benchmark chart, comparison with other libraries, npm install instructions. No code changes.

## 0.2.0

First public release.

- `addContacts`, `updateContacts`, `removeContacts`: many contacts per native transaction (iOS `CNSaveRequest`, Android `applyBatch`), with per-record retry when a batch fails.
- `snapshot()`: every contact with its phone numbers, in the same id space.
- Android ids are raw contact ids; iOS contacts are fetched non-unified, so contacts the user linked or merged with yours are never updated or deleted.
