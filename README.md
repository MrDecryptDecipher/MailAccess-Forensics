# MailAccess Forensics — Integration Source Snapshot

This repository contains a source snapshot extracted from the installed MailAccess backend package.

## Layout

- `backend/` — selected backend Python source files, retaining their package-relative paths.
- `SOURCE_SHA256.txt` — SHA-256 checksums for the included Python files.

## Scope and limitations

This is the integration-source bundle supplied for this repository, not a complete distributable release. It contains 316 Python source files from selected backend areas. Runtime data, local databases, caches, logs, environment files, credentials, and generated investigation reports are intentionally excluded.

Some imports may resolve to package files that were not part of this selected-source bundle. A full installation, dependency lockfile, packaging metadata, and end-to-end runtime validation are not included in this snapshot.

## Configuration and secrets

Do not commit `.env` files, API tokens, session cookies, private keys, investigation data, or local databases. Configure provider credentials through the application's supported environment/settings mechanism.

The embedded Google People API key fallback was removed from `backend/modules/google_account_intel.py`; the module now relies on the existing configuration fields.

## Integrity

`SOURCE_SHA256.txt` records SHA-256 hashes of the Python files included in this snapshot. Recompute the hashes after changing source files.
