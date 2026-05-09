# aibility-license

Public revocation list for [aibility-platform](https://github.com/fndlalit/aibility-platform) per-user JWT tokens.

## What this is

The aibility-platform gateway fetches `revocation-list.json` from this repo's GitHub Pages URL on startup (and roughly hourly thereafter) to check whether the running user's token has been added to the revocation list.

The contents are non-sensitive — entries say "this token is no longer valid", which is information the user already has access to (their own token).

## URL

`https://fndlalit.github.io/aibility-license/revocation-list.json`

## Maintained from

The aibility-platform repo. After running `node scripts/revoke.cjs ...` and pushing to aibility-platform's main, copy `docs/access-revocation-list.json` to this repo's `revocation-list.json` and push here too. (Or set up an automation later.)

## Format

```json
{
  "version": 1,
  "updated_at": "ISO timestamp",
  "revoked_jti": ["jti-uuids"],
  "revoked_sub": ["emails"],
  "history": [{ "kind": "jti|sub", "value": "...", "reason": "...", "at": "ISO" }]
}
```
