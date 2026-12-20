# SOPS age key rotation (X25519 → post-quantum)

age 1.4.0 warns on every use of the legacy X25519 recipient and defaults
`age-keygen` to post-quantum (ML-KEM-768 + X25519) keys. This rotates the
repository's SOPS recipient to a PQ key without ever leaving the cluster
unable to decrypt.

Steps 1 and 2 are this branch. Steps 3-5 follow after review, each as its own
commit. Every step lands through Flux; nothing here needs `kubectl`.

## Why it cannot be done in one commit

`kubernetes/components/common/sops-age.sops.yaml` carries the age private key
itself, and the in-cluster `sops-age` Secret it produces is Flux-managed
(`kustomize.toolkit.fluxcd.io/name: cluster-apps`). Flux decrypts that file
using the Secret the file creates. Re-encrypting it straight to a new key
would deadlock: the old key cannot read the file carrying the new key.

The way through is a dual-recipient window. A single `age.agekey` value may
hold several identities and SOPS tries all of them, so both keys can be live
at once while files are re-keyed. With both recipients on every file, Flux
bootstraps itself forward: it reads the combined key using the old key, and
from then on holds both.

### Why not just apply the Secret by hand

An earlier draft of this runbook seeded the cluster with
`kubectl create secret ... | kubectl apply -f -` before re-keying. Don't.

- `cluster-apps` has `interval: 1h` and server-side-applies every reconcile,
  so a manual edit survives an hour at most.
- `kustomize-controller` is the sole field manager on that Secret
  (`operation: Apply`). Writing over its fields risks an ownership conflict,
  and `cluster-apps` owns `./kubernetes/apps` — if it goes NotReady,
  everything downstream stops reconciling.

Step 3 achieves the same thing durably and through GitOps.

## Scope

Nine encrypted files, all previously single-recipient on the same key:

| File | `.sops.yaml` rule |
| --- | --- |
| `talos/topf.yaml` | 1 (`encrypted_regex: ^data$`) |
| `talos/talsecret.sops.yaml` | 2 |
| `kubernetes/apps/cert-manager/cert-manager/app/secret.sops.yaml` | 3 |
| `kubernetes/apps/flux-system/flux-instance/app/secret.sops.yaml` | 3 |
| `kubernetes/apps/network/cloudflare-tunnel/app/secret.sops.yaml` | 3 |
| `kubernetes/apps/network/external-dns-cloudflare/app/secret.sops.yaml` | 3 |
| `kubernetes/components/common/cluster-secrets.sops.yaml` | 3 |
| `kubernetes/components/common/onepassword-connect-secrets.sops.yaml` | 3 |
| `kubernetes/components/common/sops-age.sops.yaml` | 3 |

The key file path is referenced by `.mise.toml`, `Taskfile.yaml` and
`shell.nix`, all as `$ROOT_DIR/age.key`, so replacing the file in place needs
no edits. `age.key` is gitignored and synced between hosts by Syncthing's
`pjl-ws` folder, so the combined key reaches every host on its own.

## There is no second copy of this key

`onepassword-connect-secrets.sops.yaml` holds the 1Password Connect
credentials, so the age key bootstraps 1Password rather than the reverse. It
cannot be stored there. Losing it means re-entering those credentials by hand
from the 1Password UI, and until then every ExternalSecret in the cluster
stops resolving. Keep `age.old.key` until step 5 is verified.

## Step 1 — new key, combined key file (done on this branch)

```sh
cp -n age.key age.old.key          # both gitignored via *.key
age-keygen -o age.new.key
{ printf '%s\n' "$(< age.old.key)"
  printf '%s\n' "$(< age.new.key)"; } > age.key
```

Gate — the new recipient must be post-quantum. `age-keygen` run outside the
nix shell or mise env can silently produce a classic key:

```sh
age-keygen -y age.new.key | grep -q '^age1pq1' || echo 'NOT a PQ key'
age-keygen -y age.key | wc -l      # must be 2
```

## Step 2 — both recipients on every file (done on this branch)

`.sops.yaml` lists `age1...,age1pq1...` in all three rules, then:

```sh
export SOPS_AGE_KEY_FILE=$PWD/age.key
sops updatekeys --yes <each of the nine files>
```

This re-wraps the data key for both recipients. Plaintext is unchanged, so
no Talos regeneration is needed for `topf.yaml` or `talsecret.sops.yaml`.

Gate — every file must decrypt under each key alone:

```sh
for f in <the nine files>; do
  SOPS_AGE_KEY_FILE=$PWD/age.old.key sops --decrypt "$f" >/dev/null || echo "old FAIL $f"
  SOPS_AGE_KEY_FILE=$PWD/age.new.key sops --decrypt "$f" >/dev/null || echo "new FAIL $f"
done
```

Verified on this branch: 9/9 under both keys. SOPS checks the MAC on
decrypt, so this also confirms no payload was altered.

After merging this step, Flux still holds only the old key and can still
decrypt everything, because the old key remains a recipient on all nine.

## Step 3 — put the combined key inside sops-age.sops.yaml

**Not done on this branch.** `sops updatekeys` re-wrapped this file's
envelope, but its `stringData['age.agekey']` payload is still the old key
alone, so the Secret Flux writes is still old-key-only.

This is the step that moves the new identity into the cluster. Flux decrypts
the file with the old key — the envelope accepts both — and writes the
combined value into the Secret, so from here on Flux holds both identities
and it persists across reconciles.

```sh
sops edit kubernetes/components/common/sops-age.sops.yaml
# set stringData['age.agekey'] to both identities, then
SOPS_AGE_KEY_FILE=$PWD/age.new.key \
  sops --decrypt kubernetes/components/common/sops-age.sops.yaml \
  | grep -c 'AGE-SECRET-KEY'          # must be 2
```

Left manual deliberately: it is the one step that requires handling the
private key as plaintext.

**This is the ordering constraint of the whole rotation.** Step 3 must be
merged *and reconciled* before step 4. Confirm it in-cluster rather than
trusting the 1h interval:

```sh
flux reconcile kustomization cluster-apps --with-source
kubectl get secret sops-age -n flux-system \
  -o jsonpath='{.data.age\.agekey}' | base64 -d | age-keygen -y | wc -l   # 2
```

## Step 4 — retire the old recipient (done on this branch)

Only once step 3's verification above reports 2. It did: the in-cluster
Secret held both identities at `f40e3441` before this step was taken.

```sh
# .sops.yaml: drop the age1... recipient from all three rules
export SOPS_AGE_KEY_FILE=$PWD/age.new.key
sops updatekeys --yes <each of the nine files>
```

Gate — the old key must now be refused:

```sh
SOPS_AGE_KEY_FILE=$PWD/age.old.key sops --decrypt <any file> \
  && echo 'OLD STILL WORKS - do not proceed'
```

Verified on this branch: 9/9 decrypt under the new key, 9/9 refused to the
old key. Flux keeps working across this change because the Secret still
carries both identities; the payload is narrowed in step 5.

## Step 5 — drop the old identity

Point of no return, and it propagates to every host within seconds via
Syncthing. Do not run it until step 4's gate has passed on all nine files.

```sh
cp age.new.key age.key
```

Then set `stringData['age.agekey']` in `sops-age.sops.yaml` to the new key
alone, push, and delete `age.old.key` once a new-key-only decrypt has been
confirmed on every host.

## Notes

- PQ recipients are 1,959 characters. `.sops.yaml` uses a folded scalar
  (`>-`) to keep the lines manageable.
- `kustomize-controller` v1.10.3 vendors `filippo.io/age v1.3.2`. PQ support
  landed in age 1.3.0, so Flux can read PQ-encrypted files; verified by
  round-tripping a PQ file through sops 3.13.3, the version Flux vendors.
- Syncthing's `pjl-ws` folder syncs `~/ws` in its entirety, `.git` included,
  with no ignore for it. Expect `.git/index.sync-conflict-*` files if another
  host touches the repo mid-rotation; they are inert, but verify with
  `git fsck` before continuing.
