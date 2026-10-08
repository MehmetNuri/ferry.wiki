# Transfers and sync

Every upload, download, copy, move and sync goes through one transfer queue. This page explains the queue, how interrupted transfers continue, folder sync, backup jobs and mounting a bucket as a folder.

## The transfer queue

![The transfer queue with a running download and two finished uploads](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/transfers.png)

Click the **Transfers** button in the header bar to open the queue. Each row shows the file, its state, the progress, the speed and the time left.

### Order and priority

Queued transfers start in list order. To change the order:

- Drag a row to a new place.
- Click **Move to Front** on a row.
- Use the row's **More** menu: **Move to Front**, **Move Up**, **Move Down**, **Move to End**.

### Pause, resume and cancel

| Action | Where |
| --- | --- |
| Pause or resume one transfer | **Pause** / **Resume** on the row |
| Pause the whole queue | The pause button at the top. Running transfers finish, no new ones start |
| Pause or resume everything | **Queue Menu** › **Pause All** / **Resume All** |
| Cancel | **Cancel** on the row, or **Queue Menu** › **Cancel Queued** / **Cancel All** |
| Retry | **Retry** on a failed or cancelled row, or **Queue Menu** › **Retry Failed** |
| Clean up the list | **Queue Menu** › **Clear Finished** / **Clear All Inactive**, or **Remove from List** on a row |

Removing an unfinished download from the list also deletes its partial `.part` file.

The row's **More** menu also has **Copy Error**, **Show in Bucket**, **Open** and **Open Containing Folder** where they apply. Use **All**, **Active**, **Failed** and **Done** to filter the list, and **Find a transfer** to search it.

### Speed limit and concurrency

Click **Queue Settings** (the speedometer button) in the queue:

- **Simultaneous transfers**: how many files move at the same time, from 1 to 16. The default is 4.
- **Speed limit**: **Unlimited**, 256 KB/s, 512 KB/s, 1 MB/s, 2 MB/s, 5 MB/s, 10 MB/s, 20 MB/s or 50 MB/s. The limit applies to all transfers together.

The same popover shows a live speed graph. **Simultaneous Transfers** can also be set in **Preferences**.

## When something goes wrong

### Automatic retries

If a transfer fails with a connection problem (a timeout, a reset connection, a DNS error, or the service answering 502, 503, 504 or "slow down"), Ferry tries again by itself up to 3 times, after 5, 15 and 45 seconds. The row shows "Connection problem; trying again in {n} s" meanwhile. Other errors, such as access denied, fail at once; see [[Troubleshooting]].

### Continuing an interrupted transfer

On S3 connections, large transfers do not start over:

- **Uploads** larger than 16 MB are sent as a multipart upload. Ferry remembers which parts arrived. When the same file is uploaded to the same place again, with the same size and modification date, only the missing parts are sent. Unfinished multipart uploads that Ferry left behind for more than a week are cancelled on the server the next time you connect.
- **Downloads** are written to a `name.part` file next to the target and renamed when complete. If the object has not changed on the server (same ETag), the next attempt continues from where the `.part` file ends.

### After a restart

Unfinished, paused and failed transfers are saved when Ferry quits. At the next start they are put back in the queue, with the queue paused, and a message says "{n} unfinished transfers from the last session". Click **Resume** to continue. Sync jobs that mirror (delete) are restored paused and are never resumed automatically.

### Checking the result

After an upload Ferry compares the file with the object the service stored, where the service makes this possible. If they differ, the transfer fails with "The uploaded object differs from the file; it was damaged on the way. Upload it again."

## Parallel parts

On S3 connections large files move in several parts at once:

| Direction | Used from | Part size | Parts at the same time |
| --- | --- | --- | --- |
| Upload | 16 MB | 8 MB, larger for very big files (at most 10,000 parts) | 3, when there are at least 4 parts |
| Download | 32 MB | 8 MB | 4 |

## File dates

Uploaded files keep their modification date:

- On S3, Ferry stores the date in an `mtime` metadata entry, in the same format as rclone, so dates survive a round trip through either tool.
- On SFTP, FTP (with the `MFMT` command) and WebDAV (Nextcloud and ownCloud style `X-OC-Mtime`), Ferry sets the date on the server.

Downloaded files get the date from the `mtime` metadata if present, otherwise the object's last-modified time.

## Conflicts when uploading

If files you upload already exist at the destination, Ferry asks what to do:

| Choice | Result |
| --- | --- |
| **Replace** | Overwrites the existing objects |
| **Replace Older** | Uploads only files newer than their object. Offered when some, but not all, files are newer |
| **Keep Both** | Uploads under a new name, such as `report (copy).pdf` |
| **Skip** | Leaves the existing objects and does not upload those files |

For a single file the dialog shows the size and date of both versions.

## Sync a folder

![Sync a Local Folder, with the sync mode chosen before the folder](https://raw.githubusercontent.com/wiki/MehmetNuri/ferry/images/sync.png)

Sync compares a local folder with a bucket location and transfers only what changed.

1. Open the bucket folder to sync with.
2. Open the **Location Menu** and choose **Sync a Local Folder…**.
3. Choose a mode:

| Mode | What happens |
| --- | --- |
| Upload new and changed files | New and changed files are uploaded; nothing is deleted from the bucket |
| Upload and mirror | New and changed files are uploaded, then objects that are no longer in the folder are deleted from the bucket. Nothing is deleted if the source folder is empty |
| Download new and changed objects | New and changed objects are downloaded into the folder; nothing is deleted locally |
| Download and mirror | New and changed objects are downloaded, then local files that have no object anymore are deleted from the folder. Nothing is deleted when the location has no objects |

4. Click **Choose Folder…** and pick the local folder.
5. Ferry shows **Review Changes**: how many files will be transferred, their total size, what will be deleted, and the list of files. Deletions are listed first. Click **Sync** to start, or **Cancel**.

A file counts as unchanged when the size is equal and the destination is not older than the source. If nothing needs to change, Ferry says "Already in sync". When the review includes deletions, **Cancel** is the default button.

Files named in **Preferences** › **Leave Out When Uploading Folders** (by default `.DS_Store`, `Thumbs.db` and `desktop.ini`) are skipped when uploading or syncing folders, and an upload mirror does not delete them from the bucket.

## Backup jobs

![The Backups page with a new backup job](https://raw.githubusercontent.com/wiki/MehmetNuri/ferry/images/backups.png)

A backup job uploads a local folder to a bucket on a schedule, or whenever files change. Open **Backups** in the sidebar.

### Create a job

1. Connect to the storage service the backup should go to.
2. In **New Backup Job**, fill in:
   - **Backup name**
   - **Destination bucket**
   - **Destination folder (optional)**, `backups/` by default
   - **Sync type**: **Add and update only**, or **Mirror: delete extras from the bucket**. Mirror deletes objects that are no longer in the folder; nothing is deleted if the folder is empty.
   - **Schedule**: **Manual only**, **Every 15 minutes**, **Every hour**, **Every 6 hours** or **Every day**
   - **Back up changes automatically**: changed files are uploaded a few seconds after they are saved
3. Click **Choose Folder and Create…** and pick the folder to back up.

Each job in **Backup Jobs** shows when it last ran and the result. Use **Run Now** to start it at once, the switch (**Back up changes automatically**) to turn watching on or off, and **Delete** to remove the job.

### When jobs run

- Scheduled backups run only while Ferry is running, including in the background. Turn on **Run in Background** and **Start at Login** in **Preferences** so they keep working after you close the window or log in again.
- On a metered connection, or while Power Saver is on, scheduled and automatic backups wait. The page says why.
- If a backup fails, Ferry shows a notification "Backup “{name}” Failed".
- Watching covers at most 5000 folders per job.

## Mount a bucket as a folder

Mounting shows a bucket or a folder of it as a normal folder in GNOME Files.

1. Open the **Location Menu** and choose **Mount as Folder…**, or choose **Mount as Folder…** in a bucket's menu in the sidebar.
2. Leave **Allow changes** on to be able to write. Saved files are uploaded when closed; deleting and renaming change the bucket. Turn it off for a read-only mount.
3. Click **Mount**.

The mount point is created in the `Ferry` folder of your home directory and is bookmarked in GNOME Files while mounted. Active mounts appear under **Mounted** in the sidebar; click the eject button (**Unmount**) to remove one.

Requirements and limits:

- The system needs FUSE support (`/dev/fuse`). Install the `fuse3` package; the Fedora and Debian packages recommend it and the Arch package lists it as optional.
- **Mounting is not possible inside the Flatpak sandbox.** Use a native package if you need it. See [[Installation]].
- At most 8 mounts can be active at the same time.
- The mount folder must be empty.

## Notifications and the computer

- When transfers finish while the Ferry window is not focused, a notification says how many finished or failed. Failed transfers get **Retry** and **Show Transfers** buttons. Turn this off with **Notifications** in **Preferences**.
- While transfers run, Ferry asks the system not to suspend ("Transfers are running").
- Progress is shown on the dock icon where the dock supports it.
- With **Run in Background** on, closing the window keeps transfers and scheduled backups running.

## See also

- [[Encryption]]
- [[Connecting to services]]
- [[Troubleshooting]]
- [[FAQ]]
