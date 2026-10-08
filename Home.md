# Ferry

**Ferry** is a free, open-source file transfer client for GNOME. It browses cloud storage and file servers, moves files in both directions, shares links, keeps folders in sync and opens Cryptomator vaults in place. It is written in Rust with GTK 4 and libadwaita.

![Ferry showing the photos of a file server](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/photos.png)

## Supported services

| Kind | Services |
| --- | --- |
| File servers | SFTP (also through a jump host), FTP and FTPS, WebDAV, Nextcloud, ownCloud |
| Cloud drives | Google Drive (through GNOME Online Accounts) |
| Object storage | Amazon S3, Cloudflare R2, MinIO, Backblaze B2, Wasabi, DigitalOcean Spaces, Hetzner, Scaleway, OVHcloud, Akamai (Linode), Exoscale, Storj, Supabase Storage, Google Cloud Storage, Azure Blob Storage, and any other S3-compatible server such as Ceph, Garage or SeaweedFS |

## Screenshots

| | |
| --- | --- |
| ![Choose a provider](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/welcome.png) | ![Documents on a file server](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/documents.png) |
| Choose a provider to add a connection | Browse a server like a folder |
| ![Quick preview of a photo](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/preview.png) | ![An unlocked Cryptomator vault](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/vault.png) |
| Quick preview with the space key | Cryptomator vaults open in place |
| ![The transfer queue](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/transfers.png) | ![The storage analyzer](https://raw.githubusercontent.com/wiki/MehmetNuri/ferry/images/analyzer.png) |
| Transfers with speed and time left | See what takes up the space |

## Guides

- [[Installation]]: Flatpak, Fedora, Debian, Ubuntu, Pardus and Arch Linux
- [[Connecting to services]]: what to enter for each provider
- [[Encryption]]: Cryptomator vaults, SSE-S3, SSE-KMS and SSE-C
- [[Transfers and sync]]: the queue, resuming, folder sync, backups and mounting
- [[Command line]]: `ferry ls`, `get`, `put`, `cat`, `share` and `rm`
- [[Troubleshooting]]: common errors and how to fix them
- [[FAQ]]

## Download

The latest packages are on the [releases page](https://github.com/MehmetNuri/ferry/releases/latest).

## Contributing

Bug reports and ideas are welcome in the [issue tracker](https://github.com/MehmetNuri/ferry/issues). Ferry is licensed under the GPL-3.0-or-later.