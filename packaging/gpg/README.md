# RPM repository GPG signing

Sign packages on a GitHub Pages DNF/yum stream so clients can set
`gpgcheck=1`. Without signatures, keep `gpgcheck=0` and say so in the
client `.repo` file.

## Why sign

`gpgcheck=0` is fine for a personal smoke test. Anyone else installing
your packages should get a signature they can verify against a published
public key. Same story as any other third-party RPM repo.

## Files

| Path | Role |
| --- | --- |
| `public.asc` | Public key (commit when you publish a signed stream) |
| `keyid.txt` | Short key id (commit with the public key) |
| Private key | **Not** in git |

## Actions secrets

| Secret | Contents |
| --- | --- |
| `GPG_PRIVATE_KEY` | Armored private key (required to sign in CI) |
| `GPG_PUBLIC_KEY` | Armored public key (optional; for checks or export) |
| `GPG_KEY_ID` | Short key id (optional preferred id) |

GitHub never returns secret values after you set them. Keep an offline
copy of the private key outside the repo.

```bash
# Generate once (writes packaging/gpg/public.asc + keyid.txt)
./scripts/rpm-gpg-import.sh --generate

# Store secrets (names only via list afterward)
gh secret set GPG_PRIVATE_KEY -R OWNER/REPO < private.asc
gh secret set GPG_PUBLIC_KEY -R OWNER/REPO < packaging/gpg/public.asc
gh secret set GPG_KEY_ID -R OWNER/REPO -b "$(tr -d ' \n' < packaging/gpg/keyid.txt)"
gh secret list -R OWNER/REPO
```

## Local sign

```bash
export GPG_PRIVATE_KEY_FILE=/path/to/private.asc
# or: export GPG_HOME=/path/to/gnupg
./scripts/sign-rpms.sh repo
createrepo_c repo
```

## CI order

1. Build or copy `.rpm` files into the staging tree
2. `scripts/sign-rpms.sh` (needs `rpmsign` / `rpm-sign`)
3. `createrepo_c`
4. Publish `RPM-GPG-KEY` (or `public.asc`) next to the repo on Pages

Sign **before** `createrepo_c` so metadata matches the signed packages.

## Client `.repo` (signed)

```ini
[my-pages-rpms]
name=My project RPMs (GitHub Pages)
baseurl=https://USER.github.io/REPO/repo/
enabled=1
gpgcheck=1
gpgkey=https://USER.github.io/REPO/RPM-GPG-KEY
```

Or install the key into `/etc/pki/rpm-gpg/` and point
`gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-my-project`.

## Rotate

1. Generate a new key (`./scripts/rpm-gpg-import.sh --generate` or offline)
2. Commit the new `public.asc` / `keyid.txt`
3. Replace Actions secrets (`GPG_PRIVATE_KEY`, and the public/id if you use them)
4. Re-sign every published RPM and republish Pages
5. Tell clients to import the new public key (or update `gpgkey=`)

Until Pages serves packages signed with the new key, clients with
`gpgcheck=1` will fail. Resign first, then flip clients.

## Notes

* Ubuntu runners often lack a working `rpmsign` stack. This template's
  workflow signs inside a short-lived Fedora container when the secret is
  set.
* Do not leave `RPM_CONFIGDIR` empty; that breaks `rpm` / `rpmsign`.
* Use loopback pinentry in CI (`--pinentry-mode loopback` via
  `~/.rpmmacros`).
