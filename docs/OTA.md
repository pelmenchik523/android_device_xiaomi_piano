# OTA updates

The ROM ships the LineageOS 24 Updater (`packages/apps/Updater`), and the
device tree points it at a static feed:

```make
# device.mk
PIANO_OTA_VARIANT ?= vanilla
PIANO_OTA_ROM ?= lineage
PRODUCT_PROPERTY_OVERRIDES += \
    lineage.updater.uri=https://pelmenchik523.github.io/ota/$(PIANO_OTA_VARIANT)/$(PIANO_OTA_ROM)/builds
```

The feed is laid out as `<variant>/<rom>/builds`:

| Path | Feed |
| --- | --- |
| `vanilla/lineage/builds` | LineageOS without GApps |
| `gapps/lineage/builds` | LineageOS with GApps |
| `vanilla/pixelos/builds` | PixelOS |
| `vanilla/evox/builds` | Evolution X |
| `vanilla/crdroid/builds` | crDroid |
| `vanilla/mistos/builds` | MistOS |
| `vanilla/infinityx/builds` | InfinityX |
| `gapps/...`, `vanilla/...` | any other ROM folder |

`variant` is `gapps` or `vanilla`, `rom` is a folder name. `PIANO_OTA_ROM` and
`PIANO_OTA_VARIANT` are read from the environment by `device.mk`, so adding a
ROM does not require touching this repository: build with
`PIANO_OTA_ROM=<name>` and the OTA repository creates `<variant>/<name>/builds`
on the first release. `lineage_piano.mk` defaults the ROM to `lineage` and
`custom_piano.mk` (PixelOS) to `pixelos`.

The feed URL must be HTTPS and must not redirect — the Updater disables
redirects for the feed request. GitHub Pages serves the feed directly.

## Where the zips live

The zips are hosted on **SourceForge** in the `piano-ota` project:

```
https://sourceforge.net/projects/piano-ota/files/<variant>/<rom>/<zip>
https://downloads.sourceforge.net/project/piano-ota/<variant>/<rom>/<zip>   # URL stored in the feed
```

The `downloads.sourceforge.net` URL redirects to a mirror that supports
`Range`, so the Updater's streaming mode works and the zip can be bigger than
GitHub's 2 GiB release-asset limit. The feed itself stays on GitHub Pages.

## How the feed looks

LineageOS 24 expects a JSON array of builds:

```json
[
  {
    "datetime": 1766000000,
    "type": "UNOFFICIAL",
    "version": "24.0",
    "files": [
      {
        "filename": "lineage-24.0-20261220-UNOFFICIAL-piano.zip",
        "sha256": "…",
        "size": 2147483648,
        "url": "https://downloads.sourceforge.net/project/piano-ota/vanilla/lineage/lineage-24.0-20261220-UNOFFICIAL-piano.zip",
        "os_sdk_level": 37,
        "os_patch_level": "2026-12-05",
        "ota_property_files": "payload_metadata.bin:…,payload.bin:…,payload_properties.txt:…"
      }
    ]
  }
]
```

The Updater only reads `files[0]` and filters builds client-side:

| Field | Requirement |
| --- | --- |
| `datetime` | Newer than the installed build's `ro.build.date.utc` |
| `type` | Matches `ro.lineage.releasetype`, case-insensitive (`UNOFFICIAL` by default) |
| `os_sdk_level` | At least the running SDK (37 on Android 17) |
| `sha256` | Becomes the download id, so it has to be unique per build |
| `url` | HTTPS; redirects are fine here (the downloader follows them) |

`ota_property_files` is optional. When present, the Updater streams
`payload.bin` with range requests instead of downloading the whole zip.

## Repositories and services

| Where | Purpose |
| --- | --- |
| `android_device_xiaomi_piano` | Device tree, `.github/workflows/build.yml` |
| `ota` | Feed generator and the Pages site |
| SourceForge `piano-ota` | The zip files under `<variant>/<rom>/` |

`ota` has to be published with **Settings → Pages → Source: GitHub Actions**.

The build workflow takes the SourceForge project from the `SF_PROJECT`
variable (default `piano-ota`) and the OTA repository from `OTA_REPO` (default
`pelmenchik523/ota`), so forks can point them elsewhere.

## SourceForge setup

1. Create a project with the UNIX name `piano-ota` (or set `SF_PROJECT` to
   your project's UNIX name).
2. Add an SSH key to your SourceForge account (Account → SSH Settings). The
   build workflow uses that key to upload over `rsync`.
3. In the device tree repository set:
   - variable `SF_USER` — your SourceForge login;
   - secret `SF_SSH_KEY` — the matching private key (PEM/OpenSSH).

The workflow creates `/home/frs/project/<project>/<variant>/<rom>/` and uploads
the zip there with world-readable permissions.

## Build workflow

`.github/workflows/build.yml` runs `workflow_dispatch` with these inputs:

| Input | Default | Meaning |
| --- | --- | --- |
| `rom` | `lineage` | Feed folder and `PIANO_OTA_ROM` |
| `variant` | `vanilla` | `vanilla` or `gapps`, exported as `PIANO_OTA_VARIANT` |
| `lunch` | `lineage_piano-cp2a-userdebug` | Lunch target |
| `release_type` | `UNOFFICIAL` | Exported as `LINEAGE_BUILDTYPE` |
| `build_env` | empty | Extra `KEY=VALUE` lines, for example `WITH_GMS=true` |
| `upload` | `true` | Upload the zip to SourceForge and refresh the feed |
| `sync` | `true` | Run `repo sync` first |
| `clean` | `false` | Delete the source tree and start over |

It expects a self-hosted runner by default (a full tree needs ~200 GB and a few
hours). Set the `BUILD_RUNNER` variable to use a different runner label, and
`ANDROID_SRC_DIR` if the source tree should not live in `$HOME/lineage`.

After `mka bacon` the workflow:

1. reads `ro.lineage.releasetype`, `ro.lineage.build.version`,
   `ro.build.version.sdk`, `ro.build.version.security_patch` and
   `ro.build.date.utc` from the built `system/build.prop`;
2. uploads the OTA zip to SourceForge as
   `/<project>/<variant>/<rom>/<zip name>`;
3. computes the feed entry with `ota/tools/ota.py` and dispatches
   `piano-release` to the `ota` repository, which appends it to
   `<variant>/<rom>/builds`, commits and deploys Pages.

The `ota` workflow also runs every six hours: it reads the SourceForge RSS
listing of every `<variant>/<rom>` folder, downloads zips that are not in the
feed yet to compute their `sha256` and payload ranges, and adds them.

### Secrets and variables

| Name | Kind | Used for |
| --- | --- | --- |
| `SIGNING_KEYS_B64` | secret | `base64 -w0 keys.tar.gz`, unpacked into `vendor/lineage-priv/keys` |
| `SF_SSH_KEY` | secret | Private SSH key registered on SourceForge |
| `OTA_TOKEN` | secret | PAT with `contents: write` on `ota` (repository dispatch) |
| `SF_USER` | variable | SourceForge login |
| `SF_PROJECT` | variable | SourceForge UNIX name, default `piano-ota` |
| `OTA_REPO` | variable | OTA repository, default `pelmenchik523/ota` |
| `BUILD_RUNNER` | variable | Runner label, default `self-hosted` |
| `ANDROID_SRC_DIR` | variable | Source tree path, default `$HOME/lineage` |
| `CCACHE_DIR` | variable | Optional ccache directory |

## Release keys

The Updater refuses to install a zip signed with a different key than the
installed build, so keep one key set and reuse it for every build. Generate it
once in a LineageOS tree:

```bash
mkdir -p vendor/lineage-priv/keys
cd vendor/lineage-priv/keys
for key in releasekey platform shared media networkstack sdk_sandbox bluetooth nfc; do
  ../../../development/tools/make_key "$key" "/C=US/ST=California/L=Los Angeles/O=LineageOS/OU=piano/CN=$key/emailAddress=piano@example.com"
done
openssl genrsa 4096 > avb.pem
cat > keys.mk <<'EOF'
PRODUCT_DEFAULT_DEV_CERTIFICATE := vendor/lineage-priv/keys/releasekey
EOF
tar -czf ../keys.tar.gz .
base64 -w0 ../keys.tar.gz
```

Put the base64 output into `SIGNING_KEYS_B64`. The workflow sets
`PIANO_AVB_KEY_PATH=vendor/lineage-priv/keys/avb.pem` when `avb.pem` is
present, so `vbmeta` is signed with the same key as the OTA package.

Without the secret the AOSP test key is used. That is fine for local builds,
but switching keys later requires one manual flash — an OTA cannot cross a key
change.

## Verifying

```bash
curl -fsSL https://pelmenchik523.github.io/ota/vanilla/lineage/builds | jq .
```

On the device:

```bash
getprop lineage.updater.uri
getprop ro.lineage.releasetype
getprop ro.build.date.utc
getprop ro.build.version.incremental
```

The feed entry has to be newer than `ro.build.date.utc` and its `type` has to
match `ro.lineage.releasetype`.

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| “No new updates” right after a build | `datetime` is not newer than the installed build |
| Update shows but install fails | The zip was signed with a different key set |
| Feed request fails | The URL redirects, is not HTTPS, or Pages is not published |
| Feed parses as empty | `builds` is not a JSON array, or `files` is missing |
| Update is filtered out | `type` differs from `ro.lineage.releasetype`, or `os_sdk_level` is below the running SDK |
| SourceForge upload fails | `SF_USER` / `SF_SSH_KEY` are missing, or the key is not registered on SourceForge |
| Download fails from SourceForge | The file is still propagating; wait a few minutes and retry |
