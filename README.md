# nas-pi-cluster

A single-node K3s homelab on a Raspberry Pi, managed via GitOps with ArgoCD. Apps are deployed automatically from Git, secrets are encrypted in-repo with Sealed Secrets, and dependency updates flow through Renovate with Telegram notifications.

## What's running

| Component | Purpose |
|-----------|---------|
| **K3s** | Lightweight Kubernetes distribution |
| **ArgoCD** | GitOps continuous deployment |
| **Traefik** | Ingress controller (built into K3s) |
| **cert-manager** | TLS certificates via Let's Encrypt + Cloudflare DNS-01 |
| **Sealed Secrets** | Encrypted secrets safe to commit to Git |
| **Prometheus + Grafana** | Monitoring and dashboards |
| **Renovate** | Daily dependency check via GitHub Actions, one PR per app |
| **Tailscale subnet router** | VPN access to cluster services |
| **Plex** | Media server |
| **Recepten** | Custom recipe app |
| **Garmin** | My own health and running dashboard |

## Architecture

App-of-apps GitOps pattern:

```
deployments/
├── application.yaml          # Root Application, discovers all sub-apps
├── argocd/argocd/            # Each sub-app is a local Helm chart
├── cert-manager/cert-manager/
├── media/plex/
│   ├── application.yaml      # ArgoCD Application
│   ├── Chart.yaml            # Chart metadata (declares upstream plex-media-server as dependency)
│   └── ...
└── ...
```

The root Application watches `*/*/application.yaml` files and deploys each as its own ArgoCD Application. Each app is structured as a minimal local Helm chart so manifests live in `templates/` as separate files (per-resource).

Two flavors of charts are used:
- **External charts**: `Chart.yaml` declares a `dependencies:` entry (e.g. argo-cd, grafana, prometheus, cert-manager, sealed-secrets). Versions are pinned for controlled upgrades.
- **Self-contained charts**: own `templates/` directory with raw Kubernetes manifests (e.g. recepten, tailscale subnet router, *arr stack).

## Prerequisites

- Raspberry Pi (4 or newer recommended) with a 64-bit OS and an attached storage volume
- Cloudflare-managed domain (for DNS-01 TLS)
- Tailscale account (for VPN)
- GitHub account (for hosting + Actions)
- Local machine with `ansible`, `kubectl`, `kubeseal`, `helm`

## Initial setup

### 1. Provision the Pi

Edit [inventory.yml](inventory.yml) with your Pi's IP and SSH user, and [host_vars/nas-pi/vars.yml](host_vars/nas-pi/vars.yml) with your domain, mount path, and base hostname. Then run:

```bash
ansible-playbook site.yml
```

This installs K3s with btrfs subvolume for `/var/lib/rancher/k3s`, configures kubeconfig for the user, installs Tailscale, and sets up automatic updates and the weekly backup. The first run needs the Telegram credentials, see [Updates on the Pi itself](#updates-on-the-pi-itself), and the backup credentials, see [Backup](#backup).

### 2. Copy kubeconfig locally

```bash
scp <user>@<pi-ip>:~/.kube/config ~/.kube/config
```

### 3. Bootstrap ArgoCD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 4. Bootstrap Sealed Secrets controller

Install via Helm so you can decrypt repo-committed sealed secrets (you'll still need to re-encrypt secrets with **your own** cluster's key, see below):

```bash
helm install sealed-secrets oci://registry-1.docker.io/bitnamicharts/sealed-secrets -n sealed-secrets --create-namespace
```

### 5. Apply the root Application

```bash
kubectl apply -f deployments/application.yaml
```

ArgoCD discovers all sub-apps and deploys them.

### 6. Re-encrypt secrets

The SealedSecrets in this repo are encrypted with **my** cluster's private key. You can't decrypt them, so they will fail to apply on your cluster. Replace each with secrets encrypted by **your** controller:

```bash
echo -n "my-secret-value" | kubectl create secret generic my-secret \
  --from-file=key=/dev/stdin --dry-run=client -o yaml \
  | kubeseal -o yaml > my-sealed-secret.yaml
```

Apps that need this:
- `deployments/cert-manager/cert-manager-config/templates/cert-manager-sealed-secret.yaml`: Cloudflare API token
- `deployments/observability/grafana/grafana-sealed-secret.yaml`: Grafana admin password
- `deployments/tailscale/subnet-router/templates/tailscale-sealed-secret.yaml`: Tailscale auth key

## Adding a new app

```
deployments/<group>/<appname>/
├── application.yaml       # ArgoCD Application (Helm mode)
├── Chart.yaml             # Chart metadata
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── ingress.yaml
```

`application.yaml` skeleton:

```yaml
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: git@github.com:<you>/nas-pi-cluster.git
    path: deployments/<group>/<appname>
    targetRevision: HEAD
    helm:
      releaseName: myapp
  destination:
    server: "https://kubernetes.default.svc"
    namespace: myapp
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

Commit + push, and the root Application picks it up on the next refresh.

## Update flow (Renovate + Telegram)

Renovate runs in **GitHub Actions** via [.github/workflows/renovate.yml](.github/workflows/renovate.yml): every morning at 08:00 Europe/Brussels, or on demand with **Run workflow** in the Actions tab. It scans `Keeposz/nas-pi-cluster` for:
- Helm chart dependencies pinned in `Chart.yaml`
- Container images in `deployments/**/templates/*.yaml` and `deployments/**/application.yaml`; Renovate also pins them to a digest, so a tag can't silently change. Garmin and Recepten are skipped too: their own builds commit each new version here
- GitHub Actions in `.github/workflows/*.yml`
- The K3s and Tailscale versions in `host_vars/nas-pi/vars.yml` (K3s gets one PR per minor, since Kubernetes can't skip minors). Merging only changes git: run `ansible-playbook site.yml` to upgrade the Pi.

Config lives in [renovate.json](renovate.json). Each app gets one PR with all its chart and image bumps (major, minor and patch together, straight to the latest version), named after its folder in `deployments/`. GitHub Actions bumps share one PR. Nothing merges automatically and there are no PR limits. New releases wait 3 days before they get a PR, so broken or hijacked releases are usually fixed or pulled by then. Images from ghcr.io and lscr.io have no release dates, so `renovate.json` lists which ones to look up on Docker Hub. Add a new ghcr.io image to that list, or it never gets a PR. The seerr chart isn't on Docker Hub and gets no delay. Merge a PR → ArgoCD deploys.

Each run writes a job summary with what was merged and which updates are still open. Open updates also appear in the **Dependency Dashboard** issue, where ticking a checkbox creates the PR on the next run.

Telegram notifications fire on:
- 🔀 PR opened / closed / merged
- 📋 Issue opened (e.g. Dependency Dashboard creation)
- 🔥 GitHub workflow failure

### Updates on the Pi itself

`unattended-upgrades` installs Debian and Raspberry Pi packages (kernel included) every day, set up by [roles/updates](roles/updates). It never reboots: every Saturday at 10:00 a Telegram message says so when a reboot is needed. OpenMediaVault, Docker, NordVPN, Node.js and the Plex package are left out, upgrade those by hand by package name.

The first run needs the Telegram credentials, after that they stay on the Pi in `/etc/reboot-notify.env`:

```zsh
read -rs "TELEGRAM_BOT_TOKEN?bot token: " && export TELEGRAM_BOT_TOKEN
read -r "TELEGRAM_CHAT_ID?chat id: " && export TELEGRAM_CHAT_ID
ansible-playbook site.yml
```

### Required GitHub secrets

| Secret | Source |
|--------|--------|
| `TELEGRAM_BOT_TOKEN` | [@BotFather](https://t.me/botfather) → `/newbot` |
| `TELEGRAM_CHAT_ID` | [@userinfobot](https://t.me/userinfobot) → `/start` |
| `RENOVATE_TOKEN` | Fine-grained PAT, see below |

Add via **Settings → Secrets and variables → Actions**.

### Renovate GitHub PAT

Renovate needs a Fine-grained PAT to clone the repo and open and merge PRs. Create one at [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new) scoped to `nas-pi-cluster` with these repository permissions (read+write where applicable): `Contents`, `Pull requests`, `Issues`, `Workflows`, `Metadata` (read-only). Then store it as an Actions secret (`gh` prompts for the value, so it stays out of your shell history):

```bash
gh secret set RENOVATE_TOKEN --repo Keeposz/nas-pi-cluster
```

The PAT expires; when Renovate runs start failing with 401, create a new one and set it again.

## Backup

Every Sunday at 06:00 [roles/backup](roles/backup) makes a backup with restic: all app data, the sealed secrets keys, the ArgoCD repo secret, `NAS-PI/backups` (without the old Obsidian copy), `~/naspi`, the OpenMediaVault and K3s config, and the Telegram credentials. Everything is encrypted on the Pi before it goes to Backblaze B2. Films, series, downloads, posters, logs, caches and the backups the apps make themselves are left out. A new app with a `local-path` volume is included automatically.

Kept: the last 7 backups (one per day) and 12 monthly ones. [healthchecks.io](https://healthchecks.io) sends a message when a backup fails, when it does not run, or when more than 8 GB is stored (10 GB is free).

The first run needs:

1. A B2 bucket: private, object lock off, lifecycle **Keep only the last version of the file** (otherwise deleted backups keep using space).
2. A B2 application key for only that bucket, with read and write access.
3. A healthchecks.io check with a period of 1 week and a grace time of 6 hours.
4. A `RESTIC_PASSWORD` of only letters and digits. Without it nobody can read the backup.

Keep all five values in a password manager, the Pi can be gone when you need them. `RESTIC_REPOSITORY` looks like `s3:https://<bucket endpoint>/<bucket name>`. On the Pi they are in `/etc/pi-backup.env`; to change one, export all five again.

```zsh
read -r "RESTIC_REPOSITORY?full repository address, with s3:https:// in front: " && export RESTIC_REPOSITORY
read -rs "RESTIC_PASSWORD?restic password: " && export RESTIC_PASSWORD
read -r "AWS_ACCESS_KEY_ID?b2 keyID: " && export AWS_ACCESS_KEY_ID
read -rs "AWS_SECRET_ACCESS_KEY?b2 applicationKey: " && export AWS_SECRET_ACCESS_KEY
read -rs "HEALTHCHECK_URL?healthchecks ping url: " && export HEALTHCHECK_URL
ansible-playbook site.yml -K
```

On the Pi, `sudo systemctl start pi-backup` runs a backup now. `sudo pi-backup-restore-test` restores the newest backup to a temporary folder and checks that it is readable.

### Restore on a new Pi

1. Install OpenMediaVault and mount the data disk. A new disk has a new id: replace the old `dev-disk-by-uuid-...` in `host_vars/nas-pi/vars.yml` and in all of `deployments/`, and push that to `main`. Run the playbook with the same five values and the [Telegram credentials](#updates-on-the-pi-itself), then `sudo systemctl stop pi-backup.timer` on the Pi.
2. On the Pi, open a root shell with `sudo -i` and restore the last backup from before the crash:

```bash
set -a; source /etc/pi-backup.env; set +a
data=$(echo /srv/dev-disk-by-uuid-*)
restic snapshots
restic restore <snapshot> --target "$data/restore"
```

3. Do steps 2 and 3 of the [initial setup](#initial-setup), then put the keys back before the Sealed Secrets controller starts. Without them it can't read the secrets in this repo:

```bash
k3s kubectl create namespace sealed-secrets
k3s kubectl create -f "$data/restore/run/pi-backup/sealed-secrets-keys.yaml" -f "$data/restore/run/pi-backup/argocd-repo-secrets.yaml"
```

4. Do steps 4 and 5 of the initial setup and wait until all apps run, still without data.
5. Stop all pods and copy the data back, in the same root shell. The id in the folder names of the volumes is new, the rest is the same:

```bash
data=$(echo /srv/dev-disk-by-uuid-*)
k3s-killall.sh
mkdir -p "$data/NAS-PI/backups" /home/jonas/naspi
rsync -a "$data"/restore/srv/*/NAS-PI/backups/ "$data/NAS-PI/backups/"
rsync -a "$data/restore/home/jonas/naspi/" /home/jonas/naspi/
cp -p "$data/restore/etc/rancher/k3s/config.yaml" /etc/rancher/k3s/
for old in "$data"/restore/srv/*/k3s-data/storage/pvc-*; do
  volume=${old##*/}
  new=$(echo "$data"/k3s-data/storage/pvc-*_"${volume#pvc-*_}")
  [[ -d "$new" ]] || { echo "SKIPPED, no new volume for $volume"; continue; }
  rsync -a --delete "$old/" "$new/"
  dbs=$data/restore/run/pi-backup/db/$volume
  [[ ! -d "$dbs" ]] || (cd "$dbs" && find . -type f -exec cp -p {} "$new/{}" \;)
done
systemctl start k3s pi-backup.timer
```

6. Check the apps. The old OpenMediaVault config in `$data/restore/etc/openmediavault` is only for reference, set the shares again by hand. Then remove `$data/restore`.

## Repository layout

```
.
├── ansible.cfg
├── inventory.yml             # Pi connection details
├── host_vars/nas-pi/vars.yml # Per-host variables (domain, paths)
├── site.yml                  # Ansible playbook entry point
├── roles/
│   ├── k3s/                  # K3s installation
│   ├── tailscale/            # Tailscale installation
│   ├── updates/              # Automatic apt updates + reboot message
│   └── backup/               # Weekly encrypted backup to Backblaze B2
├── deployments/              # All ArgoCD-managed apps
│   └── application.yaml      # Root app-of-apps
├── renovate.json             # Renovate config
└── .github/workflows/
    ├── renovate.yml          # Daily Renovate run + job summary
    ├── telegram-notify.yml   # PR/issue events → Telegram
    └── workflow-status.yml   # Workflow failure → Telegram
```

## Useful commands

```bash
# ArgoCD app status
kubectl get applications -n argocd

# Force a hard refresh on an app (busts repo-server cache)
kubectl annotate application <app> -n argocd argocd.argoproj.io/refresh=hard --overwrite

# Watch deploy progress
kubectl get pods -A -w

# Encrypt a secret for committing
kubeseal -f my-secret.yaml -o yaml > my-secret-sealed.yaml
```

## License

Personal homelab --> feel free to fork and adapt.
