<img src="ipa/icons/bevelicgallery.png" alt="BevelicGallery logo" width="96" height="96">

# BevelicGallery

[简体中文](README.md) · [![Update the IPA source](https://github.com/barogram/BevelicGallery/actions/workflows/update-ipa-source.yml/badge.svg?branch=main)](https://github.com/barogram/BevelicGallery/actions/workflows/update-ipa-source.yml)

BevelicGallery brings iPhone and iPad apps from GitHub Releases and publisher feeds to LiveContainer and SideStore. It checks for updates every three hours and lists up to three versions per app. Downloads come directly from the publishers.

## Subscribe

Copy the [GitHub Raw feed](https://raw.githubusercontent.com/barogram/BevelicGallery/main/ipa/source.json) into your client.

```text
https://raw.githubusercontent.com/barogram/BevelicGallery/main/ipa/source.json
```

| Client | Steps |
| --- | --- |
| LiveContainer | Open **Sources** → **+**, paste the URL and confirm. |
| SideStore | Open **Browse** → **Sources** → **+**, paste the URL and confirm. |

If GitHub Raw is slow, use the [jsDelivr mirror](https://cdn.jsdelivr.net/gh/barogram/BevelicGallery@main/ipa/source.json). The mirror may show older versions until its cache refreshes.

> **Existing subscribers** · If your URL still contains `iDockHub`, switch to the new URL above. The source identifier is unchanged.


<details>
<summary>jsDelivr · Links that open the apps</summary>

GitHub README files do not make app protocol links clickable. Use these URLs in an app that supports them:

```text
livecontainer://source?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fbarogram%2FBevelicGallery%40main%2Fipa%2Fsource.json
sidestore://source?url=https%3A%2F%2Fcdn.jsdelivr.net%2Fgh%2Fbarogram%2FBevelicGallery%40main%2Fipa%2Fsource.json
```

</details>

## Apps

<!-- APPS_TABLE_START -->

| App | Latest version | Devices | Date (UTC) | Upstream |
| --- | --- | --- | --- | --- |
| uYouEnhanced | 21.49.5 | iPhone / iPad | 2026-12-16 | [Publisher source](https://raw.githubusercontent.com/arichornlover/arichornlover.github.io/main/apps.json) |
| iTorrent | 2.3.0 | iPhone / iPad | 2026-12-01 | [GitHub Releases](https://github.com/XITRIX/iTorrent/releases) |
| PiliNara | 2.2.2 | iPhone / iPad | 2026-12-24 | [GitHub Releases](https://github.com/Starfallan/PiliNara/releases) |
| GitVault | 3.7.1 | iPhone / iPad | 2026-11-28 | [GitHub Releases](https://github.com/yfgqh/gitvault/releases) |
| DSH Go | 2.3.0 | iPhone / iPad | 2026-12-22 | [GitHub Releases](https://github.com/ccch1mneyyy/dsh-Go/releases) |
| GuoApp | 2.0.6 | iPhone / iPad | 2026-12-02 | [GitHub Releases](https://github.com/Xanerix/guoapp/releases) |
| NeoFreeBird | 12.53 | iPhone / iPad | 2026-12-17 | [Publisher source](https://raw.githubusercontent.com/NeoFreeBird/app/v7/resources/AltSource.json) |
| PhotoCleaner | 1.2.0 | iPhone / iPad | 2026-12-21 | [GitHub Releases](https://github.com/bevelic/PhotoCleaner/releases) |
| PT Mate | 3.1.0 | iPhone / iPad | 2026-12-28 | [GitHub Releases](https://github.com/JustLookAtNow/pt_mate/releases) |
| CFDeck | 0.1.4 | iPhone / iPad | 2026-12-26 | [GitHub Releases](https://github.com/barogram/CFDeck/releases) |
| OmniVideo | 0.1.1 | iPhone | 2026-12-28 | [GitHub Releases](https://github.com/bevelic/OmniVideo/releases) |
| 抖多 | 3.3.0 | iPhone / iPad | 2026-12-25 | [Publisher source](https://dl.oneduo.app/source.json) |
| 果多 | 2.3 | iPhone / iPad | 2026-12-27 | [Publisher source](https://dl.oneduo.app/source.json) |
| 音多 | 2.3 | iPhone / iPad | 2026-12-18 | [Publisher source](https://dl.oneduo.app/source.json) |
| Force Duo | 2.1 | iPhone | 2026-12-13 | [Publisher source](https://dl.oneduo.app/source.json) |
| Cloudn | 1.4.2 | iPhone / iPad | 2026-11-14 | [Publisher source](https://raw.githubusercontent.com/mengangs/Cloudn/main/altstore.json) |
| HGhubX | 3.10.0 | iPhone / iPad | 2026-12-26 | [Publisher source](https://raw.githubusercontent.com/zxsos/HGhubX/main/altstore.json) |

<!-- APPS_TABLE_END -->

The same subscription lists iPhone and iPad apps. The device column applies to the latest version. For GitHub releases, the script reads device support from the IPA. Imported apps show as unverified until someone checks their device support. Apple TV uses tvOS and requires a separate package and installation method. This source does not list tvOS apps.

## Add an app

Open [`ipa/apps.json`](ipa/apps.json) and add an entry to the array. Use a public repository with a downloadable `.ipa` file attached to a GitHub Release.

```json
{
  "repo": "bevelic/PhotoCleaner",
  "assetPattern": "PhotoCleaner-v*-ios-unsigned.ipa",
  "overrides": {
    "localizedDescription": "用 AI 挑出清晰照片，清理相似照片。",
    "iconURL": "https://cdn.jsdelivr.net/gh/barogram/BevelicGallery@main/ipa/icons/photocleaner.png"
  }
}
```

This example uses the existing PhotoCleaner entry. For another app, change the repository, filename pattern, Chinese summary and icon. Use a 256 × 256 PNG from the publisher in `ipa/icons/`. The script reads the bundle ID, name, version, build and permissions from the IPA.

| Release type | Setting | What the source keeps |
| --- | --- | --- |
| Stable | Omit `channel`, or use `"stable"` | The three most recent stable releases with a matching IPA, by release date. |
| GitHub latest | `"channel": "latest"` | Only the Release from GitHub's `/releases/latest` endpoint. If it has no matching IPA, the script reports an error. |
| Rolling nightly | `"channel": "nightly"` | The current IPA on the `nightly` tag. To use a different fixed tag, set `"tag": "dev"`. |
| Nightly with a new tag for each build | `"channel": "nightly", "tag": "nightly-*"` | The three most recent matching releases, by release date. |
| Prerelease | `"channel": "prerelease"` | Up to three releases that GitHub marks as prereleases. |

Nightly builds must also be GitHub Release assets. The script does not list temporary Actions artifacts. A rolling nightly uses the version and build number from the IPA. If both stay the same, a client may not show an update. The app table gives the date of the last update to the nightly IPA.

The repository and channel usually suffice. Add these fields when you need them:

- If a Release has multiple IPAs, add `"assetPattern": "*-ios-unsigned.ipa"` to select one. Filename matching ignores case.
- To change how the app appears, set `name`, `developerName`, `localizedDescription`, `iconURL`, or `tintColor` under `overrides`.
- Summarize each app in one short Chinese sentence based on its upstream README. Set `overrides.localizedDescription` to that sentence. The script also uses it as the app’s `subtitle` for the single-line listing in LiveContainer.
- If the script cannot read the permissions in the signature, check the actual permissions. List their keys in `overrides.entitlements`.

### Import from the publisher's source

Use `sourceURL` to import an app. This is the entry for uYouEnhanced:

```json
{
  "repo": "arichornlover/uYouEnhanced",
  "sourceURL": "https://raw.githubusercontent.com/arichornlover/arichornlover.github.io/main/apps.json",
  "bundleIdentifier": "com.google.ios.youtube",
  "devices": ["iPhone", "iPad"],
  "overrides": {
    "iconURL": "https://cdn.jsdelivr.net/gh/barogram/BevelicGallery@main/ipa/icons/uyouenhanced-v2.png"
  }
}
```

- If the source lists one app, you can omit `bundleIdentifier`. To import several apps from one source, add an entry for each app and specify its app ID. Each app ID in the output must be unique.
- The script accepts AltStore-style `versions` arrays and older entries with `version`, `versionDate`, and `downloadURL` on the app itself. It resolves relative URLs against the source URL. Omit `channel`, `tag`, and `assetPattern` for these entries.
- The source and downloads must use HTTPS. GitHub Releases, the Internet Archive, and the publisher's source host work by default. For other download hosts, list each domain in `downloadHosts`, for example `"downloadHosts": ["cdn.example.org"]`. The same rules apply to redirects.
- After you check device support, you can set `"devices": ["iPhone", "iPad"]`. This field changes the app table. It does not change which devices can install the app.

The script checks the file header and size and skips expired downloads. If an old source omits permissions, a client that checks them may refuse to install the app. To remove an app from the source, delete its entry from the app list.

## Run the sync

GitHub Actions schedules a sync every three hours. A push to `main` that changes the app list or sync code also starts a run. To start a run yourself, select **Run workflow** in [Actions](https://github.com/barogram/BevelicGallery/actions/workflows/update-ipa-source.yml).

Run this command from the repository root. Use Python 3.9 or later. You do not need to install any dependencies. Set `GITHUB_TOKEN` in your environment if you want to authenticate to the GitHub API.

```bash
python3 ipa/update_source.py
```

The script generates the source, both app tables, and a cache of IPA metadata. The workflow commits only when a generated file changes. If a request fails temporarily and the app configuration stays the same, the script keeps its last result. If no repository syncs, the script reports an error and keeps the existing files. If an IPA does not match, check the repository and error in the log. Then edit the app list.

## Files

| Path | Purpose |
| --- | --- |
| [`ipa/apps.json`](ipa/apps.json) | App list that you edit |
| [`ipa/source.json`](ipa/source.json) | Generated source |
| [`ipa/icons/`](ipa/icons/) | The BevelicGallery logo in SVG and PNG, plus app icons from publishers |
| `ipa/.sync-state.json` | Generated cache that prevents repeat IPA downloads |
| [`ipa/update_source.py`](ipa/update_source.py) | Read the app list, combine both inputs, and update the source and tables |
| [`ipa/github_release.py`](ipa/github_release.py) | Select GitHub releases and their IPA files |
| [`ipa/ipa_metadata.py`](ipa/ipa_metadata.py) | Read the version, devices, and permissions from an IPA |
| [`ipa/publisher_source.py`](ipa/publisher_source.py) | Import a publisher's source and check downloads |
| [`scripts/`](scripts/) | Reserved for iOS, proxy configuration, and automation scripts |
| [`shortcuts/`](shortcuts/) | Reserved for iOS shortcuts |
