# KYA's key list

`key-list.json` is the current version of KYA's key list: the keys that may sign KYA evidence
records, and the timestamp services whose receipts count. Each version is in `key-list-<serial>.json`,
and each one names the version before it. The format is in
[`spec/key-list.md`](https://github.com/LaunchLemonadeLtd/agent-evidence/blob/main/spec/key-list.md).

Every version is signed with both of KYA's list keys. A verifier checks that before it uses a list:

```
evidence-verify <record> --keys key-list.json
```

## KYA's list keys

The SHA-256 of each key's SubjectPublicKeyInfo:

| Algorithm | Fingerprint |
|---|---|
| Ed25519 | `eed9ab42ef976fdc844b0125bc32532584552702a49d5924b65d6b8961794cf1` |
| ML-DSA-65 | `3b0089af5129b5ee84f90755ddfb452cfac673d056537b4a327d6cda3420fa85` |

## Versions

| Serial | Identity | Signed |
|---|---|---|
| 0 | `45c5b8c1ce03443ecf298b3d6055a87d987b35dcd4a0bd761bc7deb2cae65b26` | 18 Dec 2026 |

These fingerprints will also be published at https://verify.launchlemonade.app (not live yet).
If the two places disagree, trust neither until KYA says which is right.
