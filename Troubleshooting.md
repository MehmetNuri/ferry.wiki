# Troubleshooting

Ferry turns the most common errors into plain sentences. This page lists those messages, what causes them and how to fix them. The original error code is usually shown in brackets after the message, for example `(AccessDenied)`.

Before anything else, open the connection editor and use **Test Connection**. It shows "Connection works" or "Connection failed" with the reason, and offers the trust dialogs described below when a server is unknown.

## S3 errors

| Message | Cause and fix |
| --- | --- |
| Access denied: these credentials may not do this here | The access key works, but its policy does not allow this action on this bucket or object. Ask the account owner to grant the permission, or use other credentials |
| The service does not know this access key; check the connection settings | The access key ID is wrong, deleted, or belongs to another provider or region. Copy it again |
| The secret key does not match the access key; check the connection settings | The secret access key is wrong. Copy it again, without spaces |
| The computer’s clock is too far off; turn on automatic date and time in Settings | S3 signatures include the time, and the service rejects requests from a clock that is too far off. Turn on automatic date and time in GNOME Settings |
| The bucket does not exist, or it is in another region | Check the bucket name and the **Region** of the connection |
| The object no longer exists | It was deleted or renamed elsewhere. Refresh the folder |
| The file is larger than the service allows | The provider's object size limit was reached |
| The service asks to slow down; it is tried again shortly | The provider is rate limiting. Transfers retry by themselves |
| The session token has expired; enter new credentials | Temporary credentials ran out. Edit the connection and enter new credentials |
| This bucket name is already taken; bucket names are shared by everyone | Choose another name |
| You already have a bucket with this name | The bucket exists in your account already |
| The bucket is not empty; delete its objects first | Empty the bucket before deleting it |
| The bucket name is not valid: use 3–63 lowercase letters, digits, dots and hyphens | Change the name |
| The storage quota of the account is used up | Free space or raise the quota with the provider |
| The service could not be reached; check the network connection and the endpoint address | No connection to the endpoint. Check the network, the **Endpoint** and the desktop proxy settings, which Ferry follows |
| The service did not answer in time | The endpoint is slow or blocked. Try again later |
| This provider does not support this feature | The provider does not implement this S3 operation. See below |

### "This provider does not support this feature"

![The Compatibility page shows which operations a provider supports](https://raw.githubusercontent.com/wiki/MehmetNuri/ferry/images/compatibility.png)

S3-compatible services implement different parts of the S3 API. When a service answers that an operation is not implemented, Ferry shows this message instead of a raw error. Some providers, such as Supabase Storage, answer with a success code and an unreadable reply for features they lack; Ferry reports these the same way.

To see which features your provider supports, connect, open a bucket and go to **Compatibility** in the sidebar. **Run Test** calls every S3 operation Ferry uses and marks each as **Supported**, **Unsupported**, **Access denied** or **Error**. **Include write tests** also uploads, copies and deletes temporary objects. **Copy Report** copies the result, which is useful in a bug report.

### No buckets are listed

Some credentials may use a bucket but not list all buckets (the `s3:ListAllMyBuckets` permission). The sidebar then shows "These credentials cannot list buckets. Link a bucket you have access to by entering its name."

Either:

- click **Add Bucket** › **Link Existing Bucket…** and enter the bucket name, or
- edit the connection and enter the names in **Buckets (optional, comma separated)**.

**Test Connection** then checks the first of those buckets and reports "Connection successful: bucket “{name}” is reachable".

### Self-signed certificates and private certificate authorities

If an `https://` endpoint uses a certificate the system does not know, **Test Connection** fails and a **Trust Certificate…** button appears.

1. Click **Trust Certificate…**. Ferry fetches the server certificate and shows its SHA-256 fingerprint.
2. Compare the fingerprint with the one your server administrator gives you.
3. Only if they match, click **Trust**.

The certificate is added to **Trusted Certificate** in the **Advanced** section of the connection, and the test runs again. You can also choose a certificate file there yourself, or remove it.

### Plain http:// endpoints

Saving a connection with an `http://` endpoint asks "Unencrypted Connection?". Files, session tokens and share links can be read or changed on the way. Use `https://` unless the server is in a network you trust. SSE-C does not work over `http://` at all; see [[Encryption]].

### Upload integrity

"The uploaded object differs from the file; it was damaged on the way. Upload it again." means the checksum the service reported does not match the local file. Upload the file again.

## Supabase Storage

- The S3 endpoint is derived from the **Project ref** if you leave **Endpoint** empty.
- Create an access key under Dashboard → Storage → Settings → S3 Connection. For per-user (RLS) access, use the project ref as the access key, the anon key as the secret, and the user JWT as the session token, as the connection editor explains.
- Features Supabase does not offer show "This provider does not support this feature".

## File servers

### SFTP: unknown server

The first connection to a server shows **Unknown Server** with the server's key fingerprint. Compare it with the fingerprint your administrator gives you, or with the output of `ssh-keyscan`, and click **Trust and Connect** only if they match. The same applies to a jump host.

### SFTP: server key changed

"The key of {host} has changed since it was saved in ~/.ssh/known_hosts. This can mean that someone is intercepting the connection. If the server was reinstalled, remove its old line from known_hosts."

Do not connect until you know why the key changed. If the server was reinstalled, remove the old entry, for example with `ssh-keygen -R host`, and connect again.

### SFTP: sign-in rejected

"The server did not accept the sign-in of “{user}”. Check the user name, the password or the key."

Ferry tries, in this order: the keys in the SSH agent, the **Private Key** chosen in the connection, `~/.ssh/id_ed25519`, `~/.ssh/id_ecdsa`, `~/.ssh/id_rsa`, and finally the password. Check that the right key is loaded in the agent (`ssh-add -l`) or chosen in the connection.

### FTP: encryption problems

The **Encryption** setting of an FTP connection has three choices: **TLS (recommended)**, **TLS on its own port (implicit, 990)** and **None (password sent readably)**.

| Message | Fix |
| --- | --- |
| The server does not offer TLS. Choose plain FTP only on a network you trust. | The server has no TLS. Use **None** only on a trusted network |
| This server encrypts the sign-in but not the files themselves (it refuses PROT P). Choose another encryption setting. | The server accepts implicit TLS but refuses to encrypt file transfers. Try **TLS (recommended)** instead |
| The server's certificate is not trusted | The FTP server uses a certificate the system does not know |
| The server did not accept the user name or password | Check the credentials. For anonymous FTP, leave both empty |
| The server refused the connection; check the address and port | Wrong address or port, or a firewall |

### WebDAV, Nextcloud, ownCloud and Azure

| Message | Meaning |
| --- | --- |
| The server did not accept the user name or password | Wrong credentials |
| The server does not allow this | The account has no permission for this action |
| The file is locked on the server | Another app holds a lock on the file |
| The storage on the server is full | The quota is used up |
| The account name or key is not right, or the computer's clock is wrong | Azure: check the account key, and turn on automatic date and time |
| The account key is not valid; copy it again from the Azure portal | Azure: the key could not be read. Copy it again |
| File servers do not offer this | The action is only available on object storage |

## Google Drive

Google Drive uses the Google account from GNOME Settings, so there is nothing to sign in to in Ferry.

| Message | Fix |
| --- | --- |
| No account yet: add one in Settings › Online Accounts | Click **Online Accounts Settings…**, add your Google account, then open the connection editor again |
| Choose a Google account from Settings › Online Accounts | Choose the account in the connection editor |
| This Google account does not give access to files. Turn on Files for it in Settings › Online Accounts. | Turn on **Files** for the account in GNOME Online Accounts |
| Google did not accept the sign-in. Check the account in Settings › Online Accounts. | The account needs to be signed in again in Settings |
| The online account was removed from Settings | Add the account again and choose it in the connection |
| GNOME Online Accounts is not available. Add the account in Settings › Online Accounts. | GNOME Online Accounts is not running or not installed |
| This kind of Google file cannot be downloaded | This Google file type has no format Ferry can download |

## The keyring

Ferry keeps secret keys, session tokens and SSE-C keys in the system keyring.

- If no keyring can be opened when you save a connection, Ferry shows **Keyring Unavailable**. **Save in File** stores the secret in a file only you can read, which is less safe. It moves to the keyring as soon as one works. Afterwards Ferry warns "No usable keyring was found; the access key is stored unencrypted".
- "The saved access key could not be read from the keyring" means the keyring is locked or its entry is missing. Make sure the keyring is unlocked, or enter the key again in the connection editor.

## Flatpak

- **Mounting is not possible inside the Flatpak sandbox.** Mount as Folder needs FUSE outside the sandbox. Install a native package if you need it; see [[Installation]].
- The Flatpak has access to the SSH agent and your Downloads folder, but not to the rest of your home folder, including `~/.ssh`. For SFTP, sign in through the SSH agent.

## Getting logs

Ferry runs as a single instance and can keep running in the background, so quit it first: **Main Menu** › **Quit**, or **Quit** in its background notification. Then start it from a terminal with debug output:

```sh
FERRY_DEBUG=1 ferry
```

For the Flatpak:

```sh
flatpak run --env=FERRY_DEBUG=1 io.github.mehmetnuri.Ferry
```

Debug lines start with `[ferry]`. Some errors, such as mount errors, are printed to the terminal even without `FERRY_DEBUG`.

**About Ferry** in the **Main Menu** has a troubleshooting section with debugging information: the Ferry, GTK and libadwaita versions, the session type, the desktop, whether Ferry runs as a Flatpak, the language, the providers of your connections (without names or keys) and the transfer settings. You can copy it or save it as `ferry-debug.txt`.

## Reporting a bug

Open an issue at <https://github.com/MehmetNuri/ferry/issues> and include:

- what you did, what you expected and what happened,
- the exact error message (in the transfer list, **Copy Error** copies it),
- the debugging information from **About Ferry**,
- for S3-compatible providers, the **Copy Report** output of the **Compatibility** test,
- debug output from `FERRY_DEBUG=1`, if relevant.

Remove access keys, passwords, bucket names and file names you do not want to share before posting.

## See also

- [[Connecting to services]]
- [[Encryption]]
- [[Transfers and sync]]
- [[Installation]]
- [[FAQ]]
