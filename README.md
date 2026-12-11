<p align="center">
  <img src="assets/CSM.png" width="96" height="96" alt="CSM logo">
</p>

# CSM Dev

**Customize CloudStream’s player, layout, and everyday controls.** CSM is a CloudStream extension for Android phones, tablets, and TV devices. It adds options inside CloudStream; it is not a standalone app or a streaming catalog.

[Install](#install) · [What CSM adds](#what-csm-adds) · [Choose a channel](#choose-a-channel) · [Troubleshooting](#troubleshooting)

> **Dev channel (`dev`)** — Early public builds for testing. Features may change between builds; use Main if you prefer the regular release channel.

## Install

1. Open CloudStream. The [official CloudStream Pre-release](https://github.com/recloudstream/cloudstream/releases/tag/pre-release) is the recommended host for CSM. Some options depend on the CloudStream build or device type.
2. Go to **Settings → Extensions → Add repository**. Paste this URL and confirm:

   ```text
   https://raw.githubusercontent.com/dcenhance/dcext/dev/repo.json
   ```

3. Open **dcext Dev** in Extensions and install **CSM Dev**.
4. Open **CSM** from CloudStream Settings. If the entry is missing, use the gear next to the installed extension. In **CSM → System**, turn on **Enable CSM**, then use the hub search to find the options you want.

[Repository manifest](repo.json) · [Extension catalog](plugins.json) · [CSM version and release notes](moditions/version.json) · [Download `.cs3`](https://raw.githubusercontent.com/dcenhance/dcext/dev/plugins/CSMProvider.cs3)

Installing through the repository is the usual setup. The `.cs3` link is the extension package, not the URL to paste into **Add repository**.

## What CSM adds

| Area | Examples |
| --- | --- |
| **Player** | Custom playback speeds, seek controls, and scene bookmarks. |
| **Appearance & navigation** | Theme and font options, home and navigation tweaks, and layouts for tablets and TV. |
| **Sources & downloads** | Provider preferences and controls for downloads, queues, and retries. |
| **Extras** | Optional Discord Rich Presence and settings sync. |

CSM settings are searchable. Start with one change at a time; TV, phone, and tablet may expose different controls. Other extensions in dcext install separately. See the [extension catalog](plugins.json) for the actual entries on this branch.

## Choose a channel

| Channel | Extension name | Choose it for |
| --- | --- | --- |
| **Dev** · this branch | CSM Dev | Try changes early and report regressions. |
| [Main](https://github.com/dcenhance/dcext/blob/main/README.md) | CSM | Recommended for everyday use. |

**CloudStream Pre-release and CSM Dev are not the same thing.** CloudStream Pre-release is the host app; Main and Dev are channels for the CSM extension. Either CSM channel can be used with the recommended host.

CSM and CSM Dev share the same plugin identity. Choose **one** CSM channel rather than installing both. Before switching, use **CSM → System → Backup & restore** if you want to keep your settings. If CloudStream won’t replace a newer build with an older one, uninstall the current CSM extension, then install from the target repository. Use that channel’s release notes to see the version it currently offers.

## Troubleshooting

- **CSM is installed, but nothing changed:** Open CSM via the extension’s gear, check **System → Enable CSM**, and verify the individual option is on. If the settings entry is missing after installing or updating, fully restart CloudStream.
- **The repository won’t open:** Check that you pasted the `repo.json` URL from the correct channel, not the `plugins.json` catalog or `.cs3` download.
- **An option is missing or behaves differently:** Record your CloudStream build and device type. If you’re on CloudStream Stable or a fork, try the [official Pre-release](https://github.com/recloudstream/cloudstream/releases/tag/pre-release) before reporting a compatibility problem.
- **A source fails to load:** Say which provider failed and whether the same action works with CSM turned off. This helps distinguish a provider problem from a CSM issue.

## Report an issue

[Open a GitHub issue](https://github.com/dcenhance/dcext/issues) with your **CSM channel and version**, **CloudStream version/build**, **Android version and device type**, plus the steps to reproduce it. Include a screenshot or a short, redacted log if it helps. Never post account tokens, cookies, or private source URLs.
