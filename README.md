# EntryLib registry

The public record of [EntryLib](https://entrylib.org): every version of every research entry, as it was published.
A [claimset](https://github.com/entrylib/claimset) is research written in an open format, as claims with the evidence
each rests on. Submitted to EntryLib, a claimset becomes an entry once it passes validation and its guarantor
confirms with ORCID. EntryLib complements journals: it is the registry where claimsets become accountable entries.

## Layout

```
entrylib_2026.000001/
  v1/claimset.json      the entry's claimset, as published
  v1/validation.json    the validator, screening and classifier that passed it, and its warnings
  v1/lab.jsonl          the lab record, when the claimset has one
  v2/...                a correction: a new version; v1 is never changed
```

A folder is named from the entry's identifier (`entrylib:2026.000001` → `entrylib_2026.000001`). Every version is
one commit, `Publish entrylib:2026.000001@v1`, tagged `entrylib_2026.000001-v1`.

## How versions arrive

Only the EntryLib portal publishes here, through pull requests opened by the EntryLib GitHub App. The `check`
workflow runs [`portal check`](https://github.com/entrylib/portal) on each: one new version, nothing else changed,
nothing published ever modified, a valid published file in the right place, screening, and the lab record's hash
chain. The portal merges a pull request only when it passes; the pull requests and their checks stay public.

Please do not open pull requests to publish: submit through EntryLib instead.

## Licences

Each entry is published under the licence named in its claimset (`study.licence`; `paper.licence` in claimsets of
specification v0.46 and earlier), and its lab record under the same licence unless the claimset says otherwise. The repository's own files (this README and `.github/`) are under
the Apache License 2.0.
