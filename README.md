# deb-repos

APT repositories for software that publishes `.deb` files:

**External projects**, made by others and only mirrored here (unofficial):

| Repository   | Packages                                                     | Architectures          | .deb files served from |
|--------------|--------------------------------------------------------------|------------------------|------------------------|
| `zoom`       | the [Zoom](https://zoom.us) desktop client (`zoom`)          | amd64                  | `cdn.zoom.us`          |
| `solidcraft` | [SolidCraft](https://github.com/tangency-labs/solidcraft), parametric 3D CAD (`solidcraft`) | amd64, arm64 | its GitHub releases |
| `mailcraft`  | [MailCraft](https://github.com/UCSLabs/mailcraft), mail, calendar and contacts for Microsoft 365, Outlook.com and IMAP (`mailcraft`) | amd64, arm64 | its GitHub releases |
| `rustdesk`   | the [RustDesk](https://github.com/rustdesk/rustdesk) remote desktop client (`rustdesk`) | amd64, arm64, armhf, riscv64 | its GitHub releases |
| `rustdesk-server` | the self-hosted [RustDesk server](https://github.com/rustdesk/rustdesk-server) (`rustdesk-server-hbbs`: ID server, `rustdesk-server-hbbr`: relay, `rustdesk-server-utils`: tools) | amd64, arm64, armhf, i386 | its GitHub releases |

**My own projects** ([linuxrrze](https://github.com/linuxrrze)):

| Repository   | Packages                                                     | Architectures          | .deb files served from |
|--------------|--------------------------------------------------------------|------------------------|------------------------|
| `pkcs-manager` | [PKCS#11 Manager](https://github.com/linuxrrze/pkcs-manager), a graphical manager for certificates and keys on PKCS#11 tokens and HSMs (`pkcs11-manager`) | amd64, arm64 | its GitHub releases |
| `zfs-space`  | [zspace](https://github.com/linuxrrze/zfs-space), a ZFS space explorer and manager (`zspace`: CLI and terminal UI, `zspace-gui`: with desktop GUI) | amd64, arm64 | its GitHub releases |
| `fast-rdp-server` | [fast-rdp-server](https://github.com/linuxrrze/fast-rdp-server), a multi-user RDP terminal server (`fastrdp-server`, `fastrdp-webgate` and their parts) for Debian 13 and Ubuntu 26.04 | amd64 | its GitHub releases |
| `slim-scan`  | [Slim Scan](https://github.com/linuxrrze/slim-scan), scans all pages from a document feeder into one PDF (`slim-scan`: command, `slim-scan-gui`: desktop app) | all | its GitHub releases |
| `audio-transcribe` | [audio-transcribe](https://github.com/linuxrrze/audio-transcribe) (`transcribe`) | amd64 | its GitHub releases |
| `erechnungs-tools` | [erechnung](https://github.com/linuxrrze/erechnungs-tools), views, validates and repairs e-invoices: XRechnung, ZUGFeRD/Factur-X, Peppol BIS (`erechnung`) | amd64, arm64 | its GitHub releases |
| `pixelplastik` | [Pixelplastik](https://github.com/linuxrrze/pixelplastik), makes textured 3D models from photos (`pixelplastik`) | amd64, arm64 | its GitHub releases |
| `sucheule`   | [sucheule](https://github.com/linuxrrze/sucheule), one search for files, Nextcloud, mail and Matrix chats (`sucheule`), also as a central server for organisations (`sucheule-server`) | amd64, arm64 | its GitHub releases |

GitHub Actions builds the signed indexes and publishes them on GitHub Pages, one directory per repository.
The `.deb` files are **not** copied: apt downloads them directly from where the vendor publishes them.
All repositories are signed with the same key.

# Installation

Requires apt 1.6 or newer (Ubuntu 18.04 / Debian 10 or later). First get the key:

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/deb-repos.asc https://linuxrrze.github.io/deb-repos/deb-repos.asc
```

Check the key before trusting it: `gpg --show-keys /etc/apt/keyrings/deb-repos.asc`.

Then add the repositories you want. For each, set the shell variable `REPO` to its name:

- external: `zoom`, `solidcraft`, `mailcraft`, `rustdesk` or `rustdesk-server`
- my own: `pkcs-manager`, `zfs-space`, `fast-rdp-server`, `slim-scan`, `audio-transcribe`,
  `erechnungs-tools`, `pixelplastik` or `sucheule`

```sh
REPO=zoom
```

The following commands can then be copied as they are:

```sh
sudo tee "/etc/apt/sources.list.d/${REPO}.sources" <<EOF
Types: deb
URIs: mirror+https://linuxrrze.github.io/deb-repos/${REPO}/mirrors.txt
Suites: stable
Components: main
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/deb-repos.asc
EOF
```

`fast-rdp-server` has one suite per distribution release: there, use `Suites: trixie` (Debian 13) or
`Suites: resolute` (Ubuntu 26.04) instead of `stable`.

Then install:

```sh
sudo apt update

# External projects
sudo apt install zoom                                # zoom
sudo apt install solidcraft                          # solidcraft
sudo apt install mailcraft                           # mailcraft
sudo apt install rustdesk                            # rustdesk
sudo apt install rustdesk-server-hbbs rustdesk-server-hbbr   # rustdesk-server

# My own projects
sudo apt install pkcs11-manager                      # pkcs-manager (Debian 13, Ubuntu 24.04 or newer)
sudo apt install zspace                              # zfs-space, or zspace-gui for the desktop GUI
sudo apt install fastrdp-server                      # fast-rdp-server
sudo apt install slim-scan-gui                       # slim-scan, or slim-scan for just the command
sudo apt install transcribe                          # audio-transcribe
sudo apt install erechnung                           # erechnungs-tools
sudo apt install pixelplastik                        # pixelplastik (Debian 13, Ubuntu 24.04 or newer)
sudo apt install sucheule                            # sucheule, or sucheule-server for the central server
```

A package that was installed by hand from a downloaded `.deb` has the same name, so `apt upgrade` (or
unattended-upgrades) now keeps it up to date. The Origins for unattended-upgrades are:

- external: `zoom-ubuntu-repo`, `solidcraft-mirror`, `mailcraft-mirror`, `rustdesk-mirror` and
  `rustdesk-server-mirror`
- my own: `pkcs-manager-mirror`, `zfs-space-mirror`, `fast-rdp-server-mirror`, `slim-scan-mirror`,
  `audio-transcribe-mirror`, `erechnungs-tools-mirror`, `pixelplastik-mirror` and
  `sucheule-mirror`

## Older versions

Every repository keeps older versions, so you can downgrade:

```sh
apt list -a solidcraft                   # show all available versions
sudo apt install solidcraft=0.25.0-1     # install a specific version
sudo apt-mark hold solidcraft            # keep it from being upgraded (undo with apt-mark unhold)
```

External projects:

- `zoom`: the 10 newest Zoom versions when the repository started, plus every release since.
- `solidcraft`: the last 10 versions.
- `mailcraft`: the last 5 versions.
- `rustdesk`: the last 5 versions.
- `rustdesk-server`: the last 5 versions, starting with 1.1.15.

My own projects:

- `pkcs-manager`: the last 5 versions.
- `zfs-space`: the last 5 versions.
- `fast-rdp-server`: the last 5 versions of each package.
- `slim-scan`: the last 5 versions.
- `audio-transcribe`: the last 5 versions.
- `erechnungs-tools`: the last 5 versions.
- `pixelplastik`: the last 5 versions.
- `sucheule`: the last 5 versions.

## Removal

With `REPO` set as above:

```sh
sudo apt remove <packages>
sudo rm "/etc/apt/sources.list.d/${REPO}.sources"
sudo rm /etc/apt/keyrings/deb-repos.asc      # once no repository uses it anymore
sudo apt update
```

# How it works

```
github.com/linuxrrze/deb-repos      GitHub Actions, every 3 hours        GitHub Pages: linuxrrze.github.io/deb-repos/
  zoom/  stanzas, versions.txt  ──▶  zoom/scripts/add-new-versions.sh ──▶   deb-repos.asc
  solidcraft/state/debs.json         github-apt-mirror.py (solidcraft)      zoom/        mirrors.txt, dists/stable/...
  mailcraft/state/debs.json          github-apt-mirror.py (mailcraft)       solidcraft/  mirrors.txt, dists/stable/...
  rustdesk/state/debs.json           github-apt-mirror.py (rustdesk)        mailcraft/   mirrors.txt, dists/stable/...
  rustdesk-server/state/debs.json    github-apt-mirror.py (rustdesk-server) rustdesk/    mirrors.txt, dists/stable/...
  pkcs-manager/state/debs.json       github-apt-mirror.py (pkcs-manager)    rustdesk-server/ mirrors.txt, dists/stable/...
  zfs-space/state/debs.json          github-apt-mirror.py (zfs-space)       pkcs-manager/ mirrors.txt, dists/stable/...
  fast-rdp-server/state-*/debs.json  github-apt-mirror.py (fast-rdp-server) zfs-space/   mirrors.txt, dists/stable/...
  slim-scan/state/debs.json          github-apt-mirror.py (slim-scan)       fast-rdp-server/ mirrors.txt, dists/{trixie,resolute}/...
  audio-transcribe/state/debs.json   github-apt-mirror.py (audio-transcribe) slim-scan/   mirrors.txt, dists/stable/...
  erechnungs-tools/state/debs.json   github-apt-mirror.py (erechnungs-tools) audio-transcribe/ mirrors.txt, dists/stable/...
  pixelplastik/state/debs.json       github-apt-mirror.py (pixelplastik)    erechnungs-tools/ mirrors.txt, dists/stable/...
  sucheule/state/debs.json           github-apt-mirror.py (sucheule)        pixelplastik/ mirrors.txt, dists/stable/...
                               ◀──   commit new index entries               sucheule/    mirrors.txt, dists/stable/...
```

- Each `mirrors.txt` is a list for apt's `mirror+` method: index files are fetched from GitHub Pages
  (`type:index`), `.deb` files from `https://cdn.zoom.us/` or `https://github.com/` (`type:deb`). Each
  `Filename:` in an index is the path of the `.deb` there, e.g.
  `tangency-labs/solidcraft/releases/download/v0.25.1/solidcraft-0.25.1-linux-x86_64.deb`.
- The indexes are signed and list the SHA-256 of every package, so apt rejects a `.deb` that differs from the
  one that was checked when it was added.
- Before a version is added, its `.deb` is downloaded once and checked: Zoom packages against Zoom's own
  signature (see [zoom/README.md](zoom/README.md)), packages from GitHub releases against the SHA-256 the
  release publishes (GitHub's asset digest, or `SHA256SUMS.txt`). The `.deb` itself isn't stored, only its index
  entry, which is committed to this repository.
- `.github/workflows/update.yml` runs every 3 hours (and on pushes). It adds new versions to the
  repositories one after the other, commits their index entries, then signs and deploys all indexes.
  If one repository or release fails, everything else is still published and the run is marked as failed;
  the next run retries. Nothing is deployed if one of the repositories has no index at all.
- After 50 days without changes, the workflow pushes an empty keepalive commit, because GitHub disables
  scheduled workflows after 60 days without repository activity.

## GitHub releases: `github-apt-mirror.py`

All repositories except `zoom` are built by `github-apt-mirror.py`. For the given org (or some of its repos), it

1. looks at the **latest stable release** (or the newest `--releases N`) of every non-archived repo, pushed to
   within the last year, that has `.deb` assets (prereleases and drafts are ignored),
2. downloads the new `.deb` files and checks each against its published SHA-256 (a `.deb` that is attached a
   second time under another name, e.g. `solidcraft-linux-x86_64.deb`, is only indexed once,
   and so is a package version that several releases attach),
3. keeps the newest `--keep` versions per package and architecture,
4. writes `Packages`/`Release` indexes, signs them with your GPG key and swaps them into place.

The release file names (`app-1.0-linux-<arch>.deb`, or Debian style `app_1.0_<arch>.deb`) map `x86_64` →
`amd64`, `aarch64` → `arm64` and `riscv64` → `riscv64`.

`solidcraft` is indexed with
`--org tangency-labs --repos solidcraft --releases 10`, because SolidCraft publishes several releases a day and
only looking at the latest one every 3 hours could miss some. `mailcraft` uses
`--org UCSLabs --repos mailcraft --releases 5 --keep 5`.

`rustdesk` uses `--org rustdesk --repos rustdesk --releases 5 --keep 5` and an `--assets` filter: the builds with the
older Sciter interface have the same package name and version as the normal ones, so only the one for armhf is indexed,
which has no other. `rustdesk-server` uses `--org rustdesk --repos rustdesk-server --releases 2 --keep 5`, as releases
before 1.1.15 have no published checksums.

`pkcs-manager` uses `--org linuxrrze --repos pkcs-manager --releases 5 --keep 5 --assets '\.deb13_'`: its releases
have one build for Debian 13 and one for Ubuntu 26.04. Only the Debian one is indexed, as it runs on both; the
Ubuntu one has the higher version number (`~ubuntu26.04`), but needs a newer libc6 than Debian 13 has.
`pixelplastik` is indexed the same way, and `sucheule` leaves out builds for Ubuntu, if there are any.
`zfs-space` uses `--org linuxrrze --repos zfs-space --releases 5 --keep 5 --arch amd64 arm64`; with `--arch`, an
empty index is published as long as there is no release.

`fast-rdp-server` is indexed twice into the same `--out`, with `--suite trixie` for the `.deb13` builds and
`--suite resolute` for the `.ubuntu26.04` ones, as they need different library versions. Each suite has its own
`--state`. `--assets` leaves out the debug symbols and `fastrdp-archive-keyring`, which would add the project's own
APT repository. `slim-scan` only has `Architecture: all` packages; they are published for each `--arch`.

To add another project that publishes `.deb` files with its GitHub releases, add a step like the `solidcraft`
one to the workflow, its `<name>/state/debs.json` to the `git add` line and the path triggers, and the name to
the completeness check. In this README and in the workflow's header, list it under the external projects or under
my own ones.

Dependencies: `python3` (stdlib only), `dpkg` (for `dpkg-deb`), `gpg`. Nothing from PyPI.

```
--out DIR            repository root that the web server serves (required)
--org ORG            GitHub organization or user (required)
--repos A B ...      only these repos (default: discover every repo with .deb releases)
--releases N         look at the newest N stable releases of each repo (default 1, the latest);
                     must not be larger than --keep
--max-age-days N     discovery skips repos not pushed to in N days (default 365)
--arch amd64 ...     only these architectures (amd64, arm64, riscv64); packages for
                     other architectures are removed from the pool
--assets REGEX       only .deb assets whose file name matches (default: all)
--keep N             versions kept per package/arch (default 2)
--gpg-key FPR        signing key; without one the repo is unsigned
--name NAME          keyring file name <NAME>-archive-keyring.{asc,gpg} (default: --org)
--origin NAME        Origin/Label of the Release file (default: <NAME>-mirror)
--suite NAME         default "stable"
--no-fetch           only rebuild the indexes from what's already indexed
--allow-unverified   accept assets that have no published checksum
--remote-debs URL    don't store the .debs, send clients to the GitHub releases for them
                     (writes mirrors.txt); URL is where --out is served
--state DIR          package metadata; with --remote-debs the record of all indexed
                     versions (default: OUT/.state)
```

The script exits with status 1 if a repo or asset couldn't be fetched; everything else is still published.
Set `GITHUB_TOKEN` to raise the GitHub API limit from 60 to 5000 requests per hour (the workflow does).

## Zoom

Zoom has no GitHub releases and only reveals its latest version, so the `zoom` repository is built by its own
scripts, see [zoom/README.md](zoom/README.md).

# Setting up your own copy (fork)

1. Fork the repository and enable GitHub Pages: Settings → Pages → Source: **GitHub Actions**.
2. Create a signing key without passphrase, in a temporary GnuPG home outside your checkout:
   ```sh
   export GNUPGHOME=$(mktemp -d)
   gpg --batch --passphrase '' --quick-gen-key "deb-repos APT repositories <you@example.org>" ed25519 sign 5y
   gpg --armor --export-secret-keys > "$GNUPGHOME/private.asc"
   ```
3. Store the content of `$GNUPGHOME/private.asc` as Actions secret `REPO_GPG_PRIVATE_KEY`
   (Settings → Secrets and variables → Actions). Keep an offline backup, then `rm -rf "$GNUPGHOME"`.
4. Run the "Update repositories" workflow (Actions tab). The first run indexes the newest releases, which
   downloads each `.deb` once. It publishes to `https://<user>.github.io/<repository>/`.
5. Replace `linuxrrze.github.io/deb-repos` in this README with your own URL, and add your key's fingerprint
   to the installation instructions.

Before the key expires, extend it (`gpg --quick-set-expire`), update the secret and let users download the key
again.

# Self-hosted repositories

## GitHub releases (Debian/Ubuntu, nginx, systemd)

To store the `.deb` files on your own server, run `github-apt-mirror.py` without `--remote-debs`. The systemd
units in `deploy/` are templates, one instance per repository; the instance name is the directory below
`/srv/apt`:

```sh
sudo apt install python3 dpkg gnupg nginx
sudo useradd --system --home /var/lib/aptmirror --create-home aptmirror
sudo install -m755 github-apt-mirror.py /usr/local/bin/

# Signing key (no passphrase, because the timer signs unattended)
sudo -u aptmirror env GNUPGHOME=/var/lib/aptmirror/gnupg \
  gpg --batch --passphrase '' --quick-gen-key "APT mirror <apt@example.org>" ed25519 sign never
FPR=$(sudo -u aptmirror env GNUPGHOME=/var/lib/aptmirror/gnupg \
  gpg --list-keys --with-colons | awk -F: '/^fpr/{print $10; exit}')

# One settings file per repository
sudo install -d -o aptmirror -g aptmirror /srv/apt/solidcraft /srv/apt/mailcraft
sudo tee /etc/default/github-apt-mirror-mailcraft <<EOF
SIGNING_KEY=$FPR
MIRROR_ARGS=--org UCSLabs --repos mailcraft --name mailcraft --arch amd64 --keep 2
#GITHUB_TOKEN=github_pat_...
EOF
sudo tee /etc/default/github-apt-mirror-solidcraft <<EOF
SIGNING_KEY=$FPR
MIRROR_ARGS=--org tangency-labs --repos solidcraft --name solidcraft --arch amd64 arm64 --releases 3 --keep 3
#GITHUB_TOKEN=github_pat_...
EOF
sudo chmod 600 /etc/default/github-apt-mirror-*

sudo cp deploy/github-apt-mirror@.{service,timer} /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start github-apt-mirror@solidcraft.service   # first sync, can take a while
journalctl -u github-apt-mirror@solidcraft -e
sudo systemctl enable --now github-apt-mirror@solidcraft.timer github-apt-mirror@mailcraft.timer  # hourly

sudo cp deploy/nginx-apt.conf /etc/nginx/sites-available/apt   # edit server_name / TLS
sudo ln -s ../sites-available/apt /etc/nginx/sites-enabled/ && sudo systemctl reload nginx
```

Without a `GITHUB_TOKEN`, GitHub allows 60 API requests per hour. A run with `--repos` uses one request per
repo, without it one for the repo list plus one per recently active repo, so an hourly run fits easily. If you
sync many repositories or more often, create a fine-grained token with no permissions and add it as shown above.

Disk space: every kept version of every package and architecture is stored. Use fewer architectures and/or
`--keep 1` to use less.

Clients:

```sh
sudo curl -fsSLo /usr/share/keyrings/solidcraft-archive-keyring.gpg \
  https://apt.example.org/solidcraft/solidcraft-archive-keyring.gpg

sudo tee /etc/apt/sources.list.d/solidcraft.sources <<EOF
Types: deb
URIs: https://apt.example.org/solidcraft
Suites: stable
Components: main
Architectures: $(dpkg --print-architecture)
Signed-By: /usr/share/keyrings/solidcraft-archive-keyring.gpg
EOF
```

(and the same with `mailcraft` instead of `solidcraft`).

## Zoom

See [zoom/README.md](zoom/README.md#self-hosted-repository).

# Caveats

- The repositories of the external projects are unofficial. You're trusting the vendors' downloads (checksums only
  show the file arrived intact; Zoom's packages are additionally signed by Zoom).
- For all repositories, you trust the signing key of this repository.
- The SolidCraft and MailCraft packages' `Depends` fields target recent distros (e.g. `libc6 >= 2.35`, i.e.
  Ubuntu 22.04 / Debian 12 or newer). On older systems apt will refuse to install them.
- A newer version that is still marked as a prerelease on GitHub (e.g. SolidCraft's nightlies) isn't picked up.
- If a release or asset is deleted upstream, its version stays in the index until it's pruned, but can't be
  installed anymore.
