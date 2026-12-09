# Starburst Portal image: rebuild and push to IBM Cloud Container Registry (ICR)

Image: `harbor.starburstdata.net/starburstdata/starburst-portal:480-e.10`

This folder holds the image tar split into 80 MB pieces (GitHub rejects files over 100 MB).
The steps below rebuild the tar, check it, and push it to ICR with `skopeo`.

> This is a licensed Starburst image. Keep this repository and the ICR namespace **private**.

## Files

| File | Purpose |
|---|---|
| `starburst-portal-480-e.10.tar.part-000`, `-001`, … | 80 MB pieces of the image tar |
| `starburst-portal-480-e.10.tar.sha256` | Checksum of the original tar |

## Prerequisites

- `skopeo`
- An IBM Cloud API key (IBM Cloud console → Manage → Access (IAM) → API keys, or `ibmcloud iam api-key-create <name>`)
- An ICR namespace (see step 3)
- About 3 GB of free disk space (pieces + rebuilt tar)

---

## 1. Rebuild the tar

```bash
cd sep-port
cat starburst-portal-480-e.10.tar.part-* > starburst-portal-480-e.10.tar
```

## 2. Check the tar

```bash
sha256sum -c starburst-portal-480-e.10.tar.sha256
# expected: starburst-portal-480-e.10.tar: OK
```

If it doesn't print `OK`, a piece is missing or corrupt. Check that every `part-NNN` file is present and re-clone the repo if needed.

## 3. Log in to ICR (and create the namespace once)

Pick the registry host for your region: `us.icr.io`, `uk.icr.io`, `de.icr.io`, `jp.icr.io`, `au.icr.io`, …

```bash
export ICR=us.icr.io
export NS=<your-namespace>

skopeo login "$ICR" -u iamapikey
# Password: paste your IBM Cloud API key (input is hidden)
```

The username is always the literal string `iamapikey`.

If the namespace doesn't exist yet (needs the `ibmcloud` CLI with the `cr` plugin):

```bash
ibmcloud login --apikey <API_KEY> -r us-south
ibmcloud cr region-set us-south
ibmcloud cr namespace-add "$NS"
```

## 4. Push the image

```bash
skopeo copy \
  docker-archive:starburst-portal-480-e.10.tar \
  docker://$ICR/$NS/starburst-portal:480-e.10
```

## 5. Check it's in ICR

```bash
skopeo inspect docker://$ICR/$NS/starburst-portal:480-e.10
# or
ibmcloud cr images --restrict "$NS"
```

## 6. Clean up (optional)

```bash
rm starburst-portal-480-e.10.tar
skopeo logout "$ICR"
```

---

## Appendix

### How the pieces were made

From a machine with access to Harbor (`../harbor-pull.sh` logs in, pulls and saves the tar):

```bash
../harbor-pull.sh starburstdata/starburst-portal:480-e.10 -o starburst-portal-480-e.10.tar

split -b 80M -d -a 3 starburst-portal-480-e.10.tar starburst-portal-480-e.10.tar.part-
sha256sum starburst-portal-480-e.10.tar > starburst-portal-480-e.10.tar.sha256
```

### Shortcut: Harbor → ICR directly (no tar)

If a single machine can reach both registries, skip the tar and the split pieces entirely:

```bash
skopeo login harbor.starburstdata.net
skopeo login "$ICR" -u iamapikey
skopeo copy \
  docker://harbor.starburstdata.net/starburstdata/starburst-portal:480-e.10 \
  docker://$ICR/$NS/starburst-portal:480-e.10
```

Add `--all` to keep every CPU architecture of a multi-arch image.

### Load into local Docker instead

```bash
docker load -i starburst-portal-480-e.10.tar
```

### Troubleshooting

| Symptom | Fix |
|---|---|
| `unauthorized` on `skopeo login` to ICR | Username must be `iamapikey`; the password is the API key, not your IBM ID password |
| `denied: ... namespace` on push | The namespace doesn't exist in that region, or the API key has no Writer/Manager access to it |
| `sha256sum` fails | A piece is missing or corrupt; check that every `part-NNN` file is present |
| `unauthorized` on Harbor (shortcut) | For single sign-on accounts, use the CLI secret from your Harbor user profile instead of your password |
