# Encryption

Ferry offers three kinds of encryption:

| What | Where the encryption happens | Protects |
| --- | --- | --- |
| Cryptomator vaults | On your computer, before upload | File contents and file names, on any connection |
| Server-side encryption (SSE-S3, SSE-KMS, SSE-C) | On the S3 service | File contents at rest on S3 |
| Encrypted connection backups | On your computer | The exported connection file and its access keys |

## Cryptomator vaults

![An unlocked Cryptomator vault showing cleartext names](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/vault.png)

A Cryptomator vault is a folder whose file names and contents are encrypted on your computer before they are uploaded. The storage provider only sees encrypted data. Ferry reads and writes vaults in format 8, the format of current Cryptomator apps, so the same vault opens in Ferry and in the Cryptomator apps.

Vaults work in any bucket and on any file server Ferry connects to.

### Create a vault

1. Open the folder that should contain the vault.
2. Open the **Location Menu** and choose **New Vault…**.
3. Enter a name for the vault and click **Next**. The name cannot contain `/`.
4. Enter the password twice and click **Create**.

The password must have at least 8 characters. Nobody can open the vault without it, and it cannot be recovered.

Ferry creates a folder with that name containing `masterkey.cryptomator`, `vault.cryptomator` and the encrypted root folder, then unlocks the new vault and opens it. A vault cannot be created inside another vault, and a folder that is already a vault cannot be turned into a new one.

### Unlock a vault

When you open a folder that contains both `vault.cryptomator` and `masterkey.cryptomator`, a banner shows "This folder is a Cryptomator vault".

1. Click **Unlock…** in the banner.
2. Enter the password and click **Unlock**.

If the password is wrong, the dialog shows "Wrong password" and asks again. After unlocking, the banner reads "Cryptomator vault, unlocked. Names and files are decrypted on this computer only." and the folder shows the real file names.

Inside an unlocked vault you can browse, upload, download, preview, rename, copy, move, create folders and delete, as in any other folder.

### Lock a vault

Click **Lock** in the banner. Ferry forgets the vault key and the decrypted listings, and the folder shows the encrypted content again. Vaults of a connection are also locked when that connection is edited or deleted.

### What stays private

- File names and contents are encrypted with the vault key before they leave your computer. Uploads are encrypted into a temporary file under `~/.cache/ferry/vault` that is removed afterwards.
- Decrypted folder listings are kept in memory only, never in the listing cache on disk.
- Files inside a vault are not added to **Recent** and not to the search index of all connections.
- Ferry does not save the vault password.

### What is not available inside a vault

These features need the provider to read the file, so they are turned off inside an unlocked vault, or they report "This is not available inside a Cryptomator vault":

- Share links and upload links
- Bulk changes of headers (Cache-Control, Content-Type) and of the storage class
- Object versions, deleted objects, tags, permissions and object headers
- Copy as AWS CLI command
- SHA-256 checksums computed on the server
- **Download as Archive…** of a folder inside the vault

To delete a whole vault, delete its folder. Emptying the vault root from the inside is refused with "The vault itself cannot be emptied this way; delete its folder instead".

### Compatibility with the Cryptomator apps

- Vaults created by Ferry use the default Cryptomator settings (SIV_GCM content encryption, scrypt key derivation) and open in the Cryptomator apps.
- Vaults created by the Cryptomator apps open in Ferry if they use vault format 8 and a password (masterkey file). Both SIV_GCM and the older SIV_CTRMAC content encryption are read.
- Vaults of other formats, and vaults whose key comes from somewhere other than a masterkey file (for example Cryptomator Hub), are reported as unsupported.
- If a file was changed outside the vault software, decryption fails with "The encrypted data is damaged or was changed".

## Server-side encryption on S3

Server-side encryption is set per connection. It applies to new objects written through that connection by uploads, copies and syncs.

1. Edit the connection.
2. In **Upload Defaults**, choose **Encryption for uploads**.

| Choice | What it does |
| --- | --- |
| Provider default | Ferry sends no encryption setting; the bucket's own default applies |
| SSE-S3 (AES256) | The service encrypts the object with a key it manages |
| SSE-KMS | The service encrypts the object with a key from AWS KMS. Optionally enter a key in **KMS key ID or alias (optional)** |
| SSE-C (your own key) | The service encrypts the object with a key you supply on every request |

These options apply to S3 connections. Whether a provider supports SSE-KMS or SSE-C depends on the provider; the **Compatibility** test shows which operations work.

### SSE-C: encryption with your own key

![The connection editor with SSE-C selected and the key row](https://raw.githubusercontent.com/wiki/MehmetNuri/ferry/images/sse-c.png)

With SSE-C the provider encrypts each object with a 256-bit key that Ferry sends with every request. The provider does not keep the key, so without it nobody can read these files, not even the provider.

**Set it up**

1. Edit the connection and choose **SSE-C (your own key)** in **Encryption for uploads**.
2. Ferry generates a key and fills in **Encryption key (Base64, 32 bytes)**. You can also paste an existing key. It must be 32 bytes written in Base64.
3. Click the **Copy Key** button and keep a copy of the key somewhere safe, such as a password manager.
4. Click **Save**.

The key is stored in the GNOME keyring together with the connection's other secrets.

**Rules and limits**

- **HTTPS is required.** If the endpoint uses `http://`, connecting fails with "Your own encryption key is only sent over HTTPS".
- **Objects without a key stay readable.** If a bucket holds objects that were uploaded without SSE-C, Ferry retries the read without the key, so mixed buckets keep working.
- **No share links.** Links cannot be made while files are encrypted with your own key, because a link cannot carry the key. This includes share links and upload links.
- **No streaming preview.** The quick preview plays video and audio from a link, so these previews do not work with SSE-C.

**Changing or replacing the key**

- **Generate a New Key** replaces the key in the editor. If a key is already present, Ferry asks first: "Files uploaded with the current key can only be read with it."
- Saving a connection with a different key asks "Change the Encryption Key?". Files uploaded with the previous key cannot be read without it. Keep a copy of the previous key if such files remain.

**If you lose the key, the files encrypted with it cannot be read.** Neither Ferry nor the provider can recover them.

## Encrypted connection backups

![Export Connections with a password, an age or SSH key, or a GnuPG key](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/export.png)

You can export all connections to a file and import them on another computer. Connection details are always included. The access keys (and an SSE-C key, if set) are only included when the file is protected.

### Export

1. Open the **Main Menu** and choose **Export Connections…**.
2. In **Access Keys**, choose how they are protected:

| Option | How the file is protected |
| --- | --- |
| Password | AES-256-GCM, with the key derived from the password by Argon2id. Use at least 12 characters. A forgotten password cannot be recovered |
| age or SSH Key | Encrypted with [age](https://age-encryption.org) to one or more public keys: age keys (`age1…`), SSH keys (`ssh-ed25519 …`) or YubiKeys (`age1yubikey1…`). Any one of them opens the file |
| GnuPG Key | Encrypted to a key from your GnuPG keyring. Only the secret part of this key opens the file, also when it is on a smartcard |
| Leave Out Access Keys | A plain JSON file without secrets. They have to be entered again after importing |

3. Click **Export…** and choose where to save the file.

For age, separate several keys with commas, use **Add Key From File…** to read a public key file, or **Add Connected YubiKey** to add the key of a plugged-in YubiKey. The YubiKey option needs `age-plugin-yubikey` installed and a YubiKey already set up with it. The GnuPG option needs `gpg` installed and a key that can encrypt.

### Import

Open the **Main Menu** and choose **Import Connections…**. Ferry detects the kind of file:

- **Password-protected backups** ask for the password.
- **age backups** are opened with the keys found in `~/.config/age/keys.txt`, `~/.config/sops/age/keys.txt`, `~/.ssh/id_ed25519`, `~/.ssh/id_rsa`, and a YubiKey through `age-plugin-yubikey` if installed. If none of these fit, Ferry asks you to choose the age identity file or SSH private key the backup was made for.
- **GnuPG backups** are opened with `gpg` and a matching secret key from your GnuPG keyring.

A connection file cannot be larger than 1 MB. Imported connections are added next to the existing ones.

To import from rclone, s3cmd, Cyberduck or the AWS CLI instead, use **Import From Other Apps…**. See [[Connecting to services]].

## See also

- [[Connecting to services]]
- [[Transfers and sync]]
- [[Troubleshooting]]
- [[FAQ]]
