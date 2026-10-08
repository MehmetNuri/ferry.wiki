# Command line

The `ferry` command can list, download, upload, print, share and remove files without opening a window. It uses the connections you saved in Ferry, with the same keys from the keyring, so there is nothing to set up for the terminal.

```sh
ferry connections                              # the saved connections
ferry ls -l "Work:photos/2026"                 # list a folder
ferry put -r ~/Pictures/trip Work:photos/      # upload a folder
ferry get -r Work:photos/trip ~/Downloads      # download a folder
ferry cat Work:notes/todo.txt                  # print an object
ferry share --expires 600 Work:photos/a.jpg    # a link valid for ten minutes
ferry rm -r Work:photos/old                    # remove a folder
```

Run `ferry` without a command to open the window.

![ferry connections and ferry ls -l in a terminal](https://raw.githubusercontent.com/wiki/MehmetNuri/ferry/images/command-line.png)

## Overview

| Command | What it does |
| --- | --- |
| `ferry connections` | Prints the names of the saved connections |
| `ferry ls [-l] CONNECTION[:BUCKET[/PREFIX]]` | Lists buckets, or the contents of a folder |
| `ferry get [-r] CONNECTION:BUCKET/KEY [LOCAL]` | Downloads a file, or a folder with `-r` |
| `ferry put [-r] LOCAL… CONNECTION:BUCKET/[PREFIX]` | Uploads files, or folders with `-r` |
| `ferry rm [-r] CONNECTION:BUCKET/KEY` | Removes a file, or a folder with `-r` |
| `ferry cat CONNECTION:BUCKET/KEY` | Writes a file to standard output |
| `ferry share [--expires SECONDS] CONNECTION:BUCKET/KEY` | Prints a share link |
| `ferry help` | Prints the usage summary |

## Naming a location

A location has the form:

```
CONNECTION:BUCKET/KEY
```

- `CONNECTION` is the name of a saved connection, as shown by `ferry connections`. An exact match is tried first, then a match that ignores upper and lower case.
- `BUCKET` is the bucket, or the container on Azure Blob Storage.
- `KEY` is the path of the file or folder inside the bucket.

Names with spaces need quotes:

```sh
ferry ls "My Work:photos/2026"
```

File servers (SFTP, FTP, WebDAV, Nextcloud, ownCloud) have no buckets, so the part after the colon is simply the path:

```sh
ferry ls "Home Server:Documents"
ferry get -r "Home Server:Photos" ~/Pictures
```

On Google Drive the first part is the drive (`My Drive` or a shared drive), and on Azure Blob Storage it is the container. A name that does not exist is reported together with the ones that do. `ferry ls CONNECTION` lists them.

If the name is not a saved connection, `ferry` stops with:

```
ferry: “Name” is not a saved connection; see “ferry connections”
```

## ferry connections

```sh
ferry connections
```

Prints one connection name per line, sorted by name.

## ferry ls

```
ferry ls [-l] CONNECTION[:BUCKET[/PREFIX]]
```

- With only a connection, it lists its buckets, each followed by `/`.
- With a bucket, and optionally a folder, it lists the entries of that one folder. Folders end in `/`. Subfolders are not listed recursively.

| Option | Meaning |
| --- | --- |
| `-l` | Long format: size and last modified date (`YYYY-MM-DD HH:MM`, local time) before each file name |

```sh
ferry ls Work                     # buckets
ferry ls Work:photos              # top of the bucket
ferry ls -l Work:photos/2026      # one folder, with sizes and dates
```

## ferry get

```
ferry get [-r] CONNECTION:BUCKET/KEY [LOCAL]
```

Downloads to `LOCAL`, or to the current folder when `LOCAL` is left out.

- Without `-r`, `KEY` must name a file. If `LOCAL` is an existing folder, the file is saved there under its own name; otherwise `LOCAL` is used as the new file name.
- With `-r`, every file below `KEY` is downloaded into `LOCAL`, keeping the folder structure below `KEY`. Each file's path is printed when it is done. Keys containing `..` or empty path parts are skipped, so nothing is written outside `LOCAL`.

| Option | Meaning |
| --- | --- |
| `-r` | Download a folder and everything in it |

```sh
ferry get Work:reports/2026/q1.pdf                  # into the current folder
ferry get Work:reports/2026/q1.pdf ~/q1-copy.pdf    # under a new name
ferry get -r Work:photos/trip ~/Downloads/trip      # a whole folder
```

## ferry put

```
ferry put [-r] LOCAL… CONNECTION:BUCKET/[PREFIX]
```

The last argument is the destination; all arguments before it are local files or folders. The destination must include a bucket. The key of each uploaded file is printed when it is done.

- A file is uploaded under `PREFIX` with its own name.
- A folder needs `-r`. It is uploaded with its own name as the top folder, so `put -r ~/Pictures/trip Work:photos/` creates `photos/trip/…`. Symbolic links inside the folder are skipped.
- When you upload a single file and the destination does not end in `/`, the destination is used as the new key. This renames the file on upload.

| Option | Meaning |
| --- | --- |
| `-r` | Upload folders and everything in them |

```sh
ferry put notes.txt Work:docs/                      # docs/notes.txt
ferry put notes.txt Work:docs/todo.txt              # docs/todo.txt
ferry put a.jpg b.jpg c.jpg Work:photos/2026/       # several files
ferry put -r ~/Pictures/trip Work:photos/           # photos/trip/…
```

## ferry rm

```
ferry rm [-r] CONNECTION:BUCKET/KEY
```

Removes a file, or with `-r` a folder and everything below it. The number of removed objects is printed to standard error, for example `3 removed`. There is no confirmation question.

- Buckets are never removed from the command line. The location must name a file or folder inside a bucket.
- Without `-r`, naming a folder stops with `Use -r to remove a folder`.

| Option | Meaning |
| --- | --- |
| `-r` | Remove a folder and everything in it |

```sh
ferry rm Work:photos/old/a.jpg
ferry rm -r Work:photos/old
```

## ferry cat

```
ferry cat CONNECTION:BUCKET/KEY
```

Writes the content of a file to standard output, so it can be piped into other commands:

```sh
ferry cat Work:notes/todo.txt
ferry cat Work:logs/app.log | grep ERROR
ferry cat Work:backups/db.sql.gz | gunzip > db.sql
```

Files larger than 16 MB are first downloaded to a temporary file, which is removed afterwards.

## ferry share

```
ferry share [--expires SECONDS] CONNECTION:BUCKET/KEY
```

Prints a presigned link that lets anyone with the link download the file until it expires.

| Option | Meaning |
| --- | --- |
| `--expires SECONDS` | How long the link works. The default is 3600 (one hour). Values are kept between 1 and 604800 (seven days). |

```sh
ferry share Work:photos/a.jpg                    # valid for one hour
ferry share --expires 86400 Work:photos/a.jpg    # valid for one day
```

Share links work only with S3-compatible storage. For file servers, Azure Blob Storage and Google Drive the command stops with `File servers do not offer this`. It also stops for connections that encrypt uploads with your own key (SSE-C): `Links cannot be made while files are encrypted with your own key`.

## Behaviour notes

- **Exit status:** `0` on success, `1` on any error. Errors are printed to standard error as `ferry: <message>`.
- **Usage errors:** a missing location, or a missing or invalid `--expires` value, prints the usage summary as the error and exits with `1`.
- **Options:** every argument that starts with `-` is treated as an option. Options other than the ones listed for a command are ignored. Local file names that start with `-` cannot be used; write them as `./-name`.
- **Progress:** when standard error is a terminal, `get` and `put` show the file name and a percentage while each file transfers. Nothing is shown when the output is redirected, so scripts get clean output.
- **MFA:** if a connection assumes a role that needs an MFA code, `ferry` asks for it on standard error (`MFA code for “Name”:`) and reads it from standard input.
- **Keyring:** secret keys are read from the keyring, so the keyring must be unlocked. If it cannot be read, the command fails with `The saved access key could not be read from the keyring`.
- **Cryptomator vaults** are not unlocked from the command line.

## Using the command line with the Flatpak

The Flatpak's command is also `ferry`. Pass the command after the application ID:

```sh
flatpak run io.github.mehmetnuri.Ferry connections
flatpak run io.github.mehmetnuri.Ferry ls -l Work:photos
```

The sandbox can only reach your Downloads folder. To upload from or download to other folders, give access for that one run, for example:

```sh
flatpak run --filesystem=home io.github.mehmetnuri.Ferry put -r ~/Pictures/trip Work:photos/
```

An alias saves typing:

```sh
alias ferry='flatpak run io.github.mehmetnuri.Ferry'
```

## Related options of the application

These are handled by the application rather than the command line tool:

| Command | What it does |
| --- | --- |
| `ferry s3://BUCKET/PATH` | Opens the window at that `s3://` location |
| `ferry --hidden` | Starts without a window, as used when Ferry starts at login, so scheduled and watched backups run |

See also [[Transfers and sync]] and [[Troubleshooting]].
