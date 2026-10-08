# FAQ

## How is Ferry different from Cyberduck?

Both are file transfer clients for servers and cloud storage, and both open Cryptomator vaults. They are built for different desktops.

| | Ferry | Cyberduck |
| --- | --- | --- |
| Platforms | Linux, built for GNOME | macOS and Windows |
| Toolkit | GTK 4 and libadwaita, following the GNOME Human Interface Guidelines | Native macOS and Windows interfaces |
| Where secrets are kept | The GNOME keyring | The Keychain on macOS, the Credential Manager on Windows |

On GNOME, Ferry uses the Google account from Settings › Online Accounts for Google Drive, so there is no separate sign-in. It also adds a search provider to the GNOME Shell overview, uses the background portal instead of a tray icon, and opens `s3://` links. It has a command line tool that uses the saved connections (see [[Command line]]), a compatibility test for S3 providers, and folder sync with a review of the changes before anything happens.

Cyberduck supports more services today, among them OneDrive and Dropbox. If you have Cyberduck bookmarks, Ferry can import them: open the main menu and choose **Import From Other Apps…**.

## Does Ferry run on Windows or macOS?

No. Ferry is a GNOME application for Linux. It also runs on other Linux desktops that have GTK 4 and libadwaita, but there are no Windows or macOS versions. See [[Installation]].

## Is Ferry free?

Yes. Ferry is free software under the GNU General Public License, version 3 or later (GPL-3.0-or-later). The source code is on [GitHub](https://github.com/MehmetNuri/ferry). There are no paid editions.

## Where are my passwords and keys stored?

In the GNOME keyring, through the Secret Service. This covers secret access keys, passwords, session tokens and the SSE-C encryption keys of S3 connections. The connection list on disk (`profiles.json`) holds only the settings, such as names, addresses, user names and access key IDs, and is readable only by your user.

In the Flatpak, secrets go into an encrypted keyring file inside the app's data folder, which the Secret portal unlocks.

If the keyring cannot be opened when you save a connection, Ferry does not fall back silently. It shows **Keyring Unavailable** and asks whether to save the secret in a file only you can read. Only if you choose **Save in File** is the secret written to `profiles.json`. As soon as a keyring works again, Ferry moves the secret there and removes it from the file.

Keyring entries are labelled `Ferry: <connection name> (<field>)`. Deleting a connection in Ferry removes them. The section "Where Ferry keeps its data" on the [[Installation]] page lists all locations.

## Does Ferry send telemetry?

No. Ferry has no analytics, crash reporting or update checks. It connects only to the servers and services of the connections you add, and to Google's Drive API when you use a Google Drive connection.

## Which providers are tested?

![The Compatibility page](https://raw.githubusercontent.com/wiki/MehmetNuri/ferry/images/compatibility.png)

Ferry comes with ready-made settings for Amazon S3, Cloudflare R2, Supabase Storage, MinIO, Backblaze B2, Wasabi, DigitalOcean Spaces, Hetzner, Scaleway, OVHcloud, Akamai (Linode), Exoscale, Storj and Google Cloud Storage. Other S3-compatible servers, such as Ceph, Garage or SeaweedFS, are added with their endpoint address.

S3-compatible services differ in what they support. To see what yours offers, open the **Compatibility** page, choose **Run Test**, and read the result. It calls every S3 operation Ferry uses. With **Include write tests** on, it creates temporary objects in the open bucket and removes them afterwards. **Copy Report** copies the result, which is useful in a bug report.

The release packages are install-tested on clean Debian 13, Fedora 43 and Arch Linux systems, and as a Flatpak, before each release.

## Are OneDrive and Dropbox supported?

Not yet. They are planned, together with further cloud services. Until then, Ferry supports SFTP, FTP over TLS, WebDAV (including Nextcloud and ownCloud), Google Drive, Azure Blob Storage and S3-compatible storage. See [[Connecting to services]].

## Can I use Ferry from scripts?

Yes. `ferry ls`, `get`, `put`, `rm`, `cat` and `share` work with the saved connections without opening a window. See [[Command line]].

## Which languages is Ferry available in?

English and Turkish.

## How do I report a bug or ask for a feature?

Open an issue at <https://github.com/MehmetNuri/ferry/issues>. Please include:

- the Ferry version (main menu, **About Ferry**)
- how you installed it (Flatpak, `.rpm`, `.deb` or Arch package) and your distribution
- the provider or server type
- what you did, what you expected and what happened instead, with the exact error message

For S3 providers, the **Copy Report** output of the compatibility test helps a lot. Remove bucket names or other details you do not want to share before posting.

Running Ferry from a terminal with `FERRY_DEBUG=1` prints extra diagnostic lines:

```sh
FERRY_DEBUG=1 ferry
flatpak run --env=FERRY_DEBUG=1 io.github.mehmetnuri.Ferry   # Flatpak
```

Never post access keys, passwords or share links in an issue.

See also [[Troubleshooting]].
