# Connecting to services

This page explains how to add a connection in Ferry and what to enter for each provider.

## Adding a connection

![The start page with a tile for each provider](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/welcome.png)

There are three ways to open the connection editor:

- Click the **+** button (**New Connection**) at the top of the sidebar, or press **Ctrl+N**.
- On the start page (**Welcome to Ferry**), click a provider tile. The editor opens with that provider already selected. **Other S3-Compatible Service…** opens the same editor; choose the provider there.
- To change a saved connection, open its menu (the **⋮** button, **Connection Menu**) in the sidebar and choose **Edit…**. **Duplicate…** makes a copy to start from.

In the editor:

1. Enter a **Name**. **Save** stays disabled until the connection has a name.
2. Choose the **Provider**. The fields below change to match it.
3. Fill in the **Server** and **Credentials** groups as described in the sections below.
4. Click **Test Connection** at the bottom. Ferry connects with the values in the form, without saving them, and shows **Connection works** or **Connection failed** with the details. For S3 services a successful test reports the number of buckets and the response time; for file servers it reports the number of items in the folder.
5. Click **Save**. Ferry saves the connection and connects to it.

### Where credentials are stored

- Secrets go into the system keyring (GNOME Keyring or another Secret Service), under the label `Ferry: <name> (secret)`. This covers the secret access key or password, the session token and an SSE-C key. The editor says so under **Credentials**: "Stored in the system keyring."
- Everything else (name, endpoint, region, user name, options) is stored in `~/.config/io.github.mehmetnuri.Ferry/profiles.json`, which only your user can read. In the Flatpak this is `~/.var/app/io.github.mehmetnuri.Ferry/config/io.github.mehmetnuri.Ferry/profiles.json`.
- If the keyring cannot be opened, Ferry asks first (**Keyring Unavailable**). With **Save in File**, the secret is written to `profiles.json` instead and moved to the keyring as soon as one works.
- Google Drive connections store no password at all; GNOME Online Accounts signs in.

### Plain http:// endpoints

If an endpoint starts with `http://`, or an FTP connection uses no encryption, **Save** asks **Unencrypted Connection?** first. Choose **Save Anyway** only for servers in a network you trust. Ferry does not ask for `localhost`, `*.local` names and private addresses (`10.*`, `172.16.*` to `172.31.*`, `192.168.*`, `127.*`).

## Provider overview

The **Provider** list, in order. For providers with an endpoint template, Ferry fills in the **Endpoint** as soon as you type the **Region**, until you edit the endpoint yourself.

| Provider | Endpoint the preset fills in | Region (preset / example) | Path-style |
| --- | --- | --- | --- |
| Supabase Storage | `https://<project ref>.storage.supabase.co/storage/v1/s3` (from **Project ref**) | example `eu-central-1` | on |
| Amazon S3 | none needed | example `us-east-1` | off |
| MinIO | enter your server's address | example `us-east-1` | on |
| Cloudflare R2 | enter `https://<account id>.r2.cloudflarestorage.com` | `auto` | off |
| Backblaze B2 | `https://s3.{region}.backblazeb2.com` | example `us-west-004` | on |
| Wasabi | `https://s3.{region}.wasabisys.com` | `us-east-1` | off |
| DigitalOcean Spaces | `https://{region}.digitaloceanspaces.com` | example `nyc3` | off |
| Hetzner Object Storage | `https://{region}.your-objectstorage.com` | example `fsn1` | off |
| Scaleway Object Storage | `https://s3.{region}.scw.cloud` | example `fr-par` | off |
| OVHcloud Object Storage | `https://s3.{region}.io.cloud.ovh.net` | example `gra` | off |
| Akamai (Linode) Object Storage | `https://{region}.linodeobjects.com` | example `us-east-1` | off |
| Exoscale SOS | `https://sos-{region}.exo.io` | example `ch-gva-2` | off |
| Storj | `https://gateway.storjshare.io` | `us-1` | on |
| Google Cloud Storage (HMAC) | `https://storage.googleapis.com` | `auto` | on |
| Google Drive | none (GNOME Online Accounts) | | |
| Azure Blob Storage | `https://<account>.blob.core.windows.net` if left empty | | |
| SFTP (SSH) | host or host:port | | |
| FTP | host or host:port | | |
| WebDAV | full WebDAV address | | |
| Nextcloud / ownCloud | server address | | |
| Other S3-compatible | enter your server's address | example `us-east-1` | on |

"Example" means the value is shown as a tooltip on the **Region** field ("For example …") and you type your own. A region given as `us-east-1`, `auto` or `us-1` without "example" is filled in by the preset. If **Region** is left empty, Ferry uses `us-east-1`.

## S3 services

All S3 presets share these fields:

| Field | What to enter |
| --- | --- |
| **Endpoint** | The S3 API address. Required for every S3 provider except Amazon S3. |
| **Region** | The region of the bucket or service. |
| **Path-style addressing** | "Put the bucket name in the path instead of the host name". The preset sets it; change it only if your server needs the other style. |
| **Access key ID** | The key ID. |
| **Secret access key** | The secret belonging to the key ID. |
| **Session token (optional)** | Only for temporary credentials, for example from AWS STS. |
| **Buckets (optional, comma separated)** | See [Buckets you cannot list](#buckets-you-cannot-list). |

The **Upload Defaults** group (**Storage class for uploads**, **Encryption for uploads**) applies to new objects written through the connection. Encryption options are described in [[Encryption]].

### Supabase Storage

1. In the Supabase dashboard, open **Storage › Settings › S3 Connection** and create an access key. (The editor shows this hint as "Dashboard → Storage → Settings → S3 Connection".)
2. Enter your **Project ref** (the ID in your project URL). If **Endpoint (derived from the project ref if empty)** stays empty, Ferry uses `https://<project ref>.storage.supabase.co/storage/v1/s3`.
3. Enter the **Region** of your project, for example `eu-central-1`.
4. Enter the **Access key ID** and **Secret access key** from step 1.

For per-user access under Row Level Security, the editor's hint applies: **Access key ID** = project ref, **Secret access key** = anon key, **Session token (optional)** = the user's JWT.

Share links for public buckets use Supabase's public object URL (`/storage/v1/object/public/<bucket>/<path>`), not the S3 endpoint.

### Amazon S3

- **Endpoint (optional)**: leave empty. Fill it in only for a VPC endpoint or another special address.
- **Region**: the region of your buckets, for example `eu-west-1`.
- Credentials: an access key from **IAM › Users › Security credentials**, or an AWS CLI profile. See [AWS extras](#aws-extras) for profiles, SSO, roles, MFA and Transfer Acceleration.

### MinIO

- **Endpoint**: your server's S3 API address, for example `https://minio.example.org:9000`.
- **Region**: `us-east-1` unless your server is set to another region.
- **Path-style addressing** is on, which MinIO needs unless it is set up for virtual-host buckets.
- Keys: create an access key in the MinIO Console under **Access Keys**.

### Cloudflare R2

- **Endpoint**: `https://<account id>.r2.cloudflarestorage.com`. Cloudflare shows this address with the API token.
- **Region**: `auto` (filled in).
- Keys: in the Cloudflare dashboard, open **R2 › Manage API tokens** and create a token. Use the **Access Key ID** and **Secret Access Key** it shows (shown only once).

### Backblaze B2

- **Region**: the part of your bucket's S3 endpoint after `s3.`, for example `us-west-004`. The endpoint becomes `https://s3.us-west-004.backblazeb2.com`.
- Keys: in the Backblaze web console, open **Application Keys** and add a key. **Access key ID** = keyID, **Secret access key** = applicationKey.

### Wasabi

- **Region**: `us-east-1` is filled in; change it to your bucket's region, for example `eu-central-1`. The endpoint becomes `https://s3.<region>.wasabisys.com`.
- Keys: in the Wasabi console, open **Access Keys** and create a key.

### DigitalOcean Spaces

- **Region**: the datacenter of your Space, for example `nyc3`, `ams3` or `fra1`. The endpoint becomes `https://<region>.digitaloceanspaces.com`.
- Keys: in the DigitalOcean control panel, create a Spaces access key (under **Spaces Object Storage › Access Keys**, or **API › Spaces Keys** on older accounts).

### Hetzner Object Storage

- **Region**: the location, for example `fsn1`, `nbg1` or `hel1`. The endpoint becomes `https://<region>.your-objectstorage.com`.
- Keys: in the Hetzner Cloud Console, open your project, then **Security › S3 credentials**, and generate credentials.

### Scaleway Object Storage

- **Region**: for example `fr-par`, `nl-ams` or `pl-waw`. The endpoint becomes `https://s3.<region>.scw.cloud`.
- Keys: in the Scaleway console, open **IAM › API keys** and generate a key.

### OVHcloud Object Storage

- **Region**: the region code in lower case, for example `gra`, `sbg` or `de`. The endpoint becomes `https://s3.<region>.io.cloud.ovh.net`.
- Keys: in the OVHcloud Control Panel, under **Public Cloud › Object Storage**, create an S3 user and its credentials.

### Akamai (Linode) Object Storage

- **Region**: the cluster or region ID of your bucket, for example `us-east-1` or `nl-ams-1`. The endpoint becomes `https://<region>.linodeobjects.com`.
- Keys: in Cloud Manager, open **Object Storage › Access Keys** and create a key.

### Exoscale SOS

- **Region**: the zone, for example `ch-gva-2` or `de-fra-1`. The endpoint becomes `https://sos-<zone>.exo.io`.
- Keys: in the Exoscale portal, open **IAM › Keys** and create an API key with access to Object Storage.

### Storj

- **Endpoint** `https://gateway.storjshare.io` and **Region** `us-1` are filled in.
- Keys: in the Storj console, create an access key of the S3 credentials type. Use the access key and secret key it shows.

### Google Cloud Storage (HMAC)

Google Cloud Storage speaks S3 only with HMAC keys, not with a service account JSON file.

- **Endpoint** `https://storage.googleapis.com` and **Region** `auto` are filled in, with **Path-style addressing** on.
- Keys: in the Google Cloud console, open **Cloud Storage › Settings › Interoperability** and create an HMAC key for a service account (or for your user account). **Access key ID** = access key, **Secret access key** = secret.

### Other S3-compatible

Use this for Ceph, Garage, SeaweedFS and other servers.

- **Endpoint**: the S3 address including `https://` and the port if it is not the default.
- **Region**: the region set in the server's configuration; many servers accept `us-east-1`.
- **Path-style addressing** is on by default, which most self-hosted servers need.
- If the server uses a self-signed certificate or a private CA, see [Self-signed certificates and private CAs](#self-signed-certificates-and-private-cas).

The **Compatibility** page runs a test of which S3 features a server supports.

## AWS extras

### AWS CLI profiles and IAM Identity Center (SSO)

If `~/.aws/config` or `~/.aws/credentials` contains profiles, the editor shows **Sign-In Method** with **Access Keys** and **AWS CLI Profile**. Ferry also reads the files named by `AWS_CONFIG_FILE` and `AWS_SHARED_CREDENTIALS_FILE`.

Choose **AWS CLI Profile** and pick the profile ("From ~/.aws/config, also with IAM Identity Center (SSO)"). The access key fields are hidden; Ferry uses the profile's credentials, including `credential_process` and SSO. For an SSO profile, sign in first with `aws sso login --profile <name>`; Ferry uses that sign-in and does not open the browser itself.

The **Sign-In Method** row is only offered for S3 providers, and only when profiles were found.

### Assumed roles and MFA

Under **Advanced**, turn on **Assume Role** ("Act as an IAM role with the credentials above"):

- **Role ARN**: for example `arn:aws:iam::123456789012:role/Storage`.
- **External ID (optional)**: if the role's trust policy requires one.
- **MFA device ARN (optional)**: for example `arn:aws:iam::123456789012:mfa/alice`.

The role is assumed with the access keys or the AWS CLI profile above it. With an MFA device ARN, Ferry shows **Enter MFA Code** when connecting (also during **Test Connection**) and asks for the six-digit code. The session lasts one hour; Ferry asks for a new code when it ends. If the code is refused, the message is "The MFA code is wrong or expired, or the role does not allow you".

### Session tokens

For temporary credentials (an access key ID starting with `ASIA`), enter all three: **Access key ID**, **Secret access key** and **Session token (optional)**. The token is stored in the keyring. When it expires, edit the connection and paste new values.

### Transfer Acceleration

With the **Amazon S3** provider, **Advanced** shows **Transfer Acceleration**: "Faster transfers over long distances through AWS edge locations. It has to be turned on for the bucket as well." Ferry then uses the accelerated endpoint for the connection.

### Buckets you cannot list

Some credentials may use certain buckets but not list them (`s3:ListAllMyBuckets` is denied). Enter the bucket names in **Buckets (optional, comma separated)**; commas, spaces and new lines all separate names. These buckets are shown next to any that can be listed.

**Test Connection** then checks the first bucket in the list and reports "Connection successful: bucket “<name>” is reachable".

You can also add a bucket later: in the sidebar, click **Add Bucket** (the **+** next to the buckets) and choose **Link Existing Bucket…**. Nothing is created on the server; the name is only added to the connection.

This works for all S3 providers, not only Amazon S3.

## File servers

![A file server open in Ferry](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/server.png)

For file servers the **Credentials** fields are named **User name** and **Password** (SFTP: **Password or key passphrase**). **Folder (optional)** sets the folder the connection opens in; without one it opens in your home folder (for WebDAV, at the address you entered).

### SFTP (SSH)

![The connection editor for SFTP with a jump host](https://raw.githubusercontent.com/MehmetNuri/ferry/main/data/screenshots/connection.png)

| Field | What to enter |
| --- | --- |
| **Server (host or host:port)** | `example.org` or `example.org:2222`. Port 22 is the default. An address like `sftp://example.org:2222/path` is accepted too; only host and port are used from it. |
| **User name** | Your SSH user. If empty, your local user name is used. |
| **Password or key passphrase** | The account password, or the passphrase of an encrypted key file. Can be empty when the SSH agent or an unencrypted key signs in. |
| **Private Key** | Optional. **Choose Private Key…** picks a key file. |
| **Jump host (optional)** | A server to connect through, as with `ssh -J`. |
| **Folder (optional)** | The starting folder, for example `/srv/www`. |

**Sign-in order.** Ferry tries, in this order:

1. The keys in your SSH agent (including keys on smartcards and YubiKeys).
2. The file chosen under **Private Key**, then `~/.ssh/id_ed25519`, `~/.ssh/id_ecdsa` and `~/.ssh/id_rsa`. Encrypted keys are unlocked with the password field.
3. The password, also through keyboard-interactive sign-in for servers that only offer that.

**Server keys.** Ferry checks the server's key against `~/.ssh/known_hosts`.

- If the server is not listed there, Ferry shows **Unknown Server** with the key's SHA-256 fingerprint. Compare it with the one your administrator gives you or with `ssh-keyscan`, then choose **Trust and Connect**. The fingerprint is saved with the connection (Ferry does not write to `known_hosts`), and you are not asked again.
- If the key differs from the one in `known_hosts`, Ferry refuses to connect: "The key of <host> has changed since it was saved in ~/.ssh/known_hosts. This can mean that someone is intercepting the connection. If the server was reinstalled, remove its old line from known_hosts."

**Jump host.** Enter it as `user@host:port`, for example `ops@bastion.example.org:2200`. Both `user@` and `:port` are optional; without them, Ferry uses the user name of the connection and port 22. Sign-in to the jump host uses the SSH agent or your unencrypted key files (the chosen **Private Key** and the defaults in `~/.ssh`), never the password. The jump host's key is checked the same way, and an unknown key gets its own confirmation ("Ferry has not connected to the jump host … before").

### FTP

| Field | What to enter |
| --- | --- |
| **Server (host or host:port)** | `ftp.example.org`, or with a port. The default port is 21, or 990 with implicit TLS. |
| **Encryption** | See below. |
| **User name** / **Password** | Leave both empty for anonymous FTP. |
| **Folder (optional)** | The starting folder. |

**Encryption** choices:

- **TLS (recommended)**: explicit TLS (FTPES) on the normal port. If the server does not support it, the error is "The server does not offer TLS. Choose plain FTP only on a network you trust."
- **TLS on its own port (implicit, 990)**: implicit FTPS. Ferry requires the server to encrypt file transfers too (`PROT P`); servers that refuse are reported.
- **None (password sent readably)**: plain FTP. User name, password and files cross the network unencrypted. **Save** asks **Unencrypted Connection?** first. Use it only on a network you trust.

Ferry uses passive mode. For FTP over TLS with a self-signed certificate, add the certificate file under **Trusted Certificate** (see below); the **Trust Certificate…** button only appears for `https://` addresses.

### WebDAV

- **Address (https://…)**: the full WebDAV URL of the share, for example `https://dav.example.org/remote/`. If you leave out the scheme, Ferry adds `https://`.
- **User name** / **Password**: sent with HTTP Basic authentication. Leave **User name** empty for a share without sign-in.
- **Folder (optional)**: a sub-folder below the address to open in.

### Nextcloud / ownCloud

- **Server address (https://…)**: just the address of your server, for example `https://cloud.example.org` (or `https://example.org/nextcloud` if it lives in a sub-path). Ferry adds `/remote.php/dav/files/<user name>/` itself. If the address you enter already contains `/remote.php/`, it is used unchanged.
- **User name**: your login name.
- **Password**: if your account uses two-factor authentication, create an app password in Nextcloud under **Settings › Security › Devices & sessions** and use that.
- **Folder (optional)**: a folder in your files to open in.

## Cloud storage

### Azure Blob Storage

| Field | What to enter |
| --- | --- |
| **Endpoint (optional)** | Leave empty for `https://<account>.blob.core.windows.net`. Fill it in for other clouds, Azurite or a custom domain. |
| **Storage account** | The storage account name. |
| **Account key or SAS token** | An access key, or a shared access signature. |

Both values are in the Azure portal under your storage account, **Security + networking**: **Access keys** for the key, **Shared access signature** for a SAS.

Ferry treats the value as a SAS when it starts with `sv=` or `?sv=` or contains `&sig=`; otherwise it must be a Base64 account key ("The account key is not valid; copy it again from the Azure portal" means it is not). Ferry lists the account's containers when connecting, so a SAS needs to be an account SAS for the Blob service that allows listing (resource types Service, Container and Object). A SAS for a single container is not enough.

Containers are shown as buckets. You can create and delete containers from Ferry.

### Google Drive

Google Drive uses the Google account you added to GNOME. Ferry stores no password ("Signed in by GNOME Online Accounts; Ferry keeps no password.").

1. Open **Settings › Online Accounts** and add your Google account. Keep the **Files** switch of the account on; accounts with Files turned off are not offered.
2. In Ferry, add a connection and choose **Google Drive** as **Provider**.
3. Choose the account under **Account**. If the list is empty ("No account yet: add one in Settings › Online Accounts"), click **Online Accounts Settings…** to open GNOME Settings, add the account and open the editor again.
4. Click **Test Connection**, then **Save**.

Your files appear under **My Drive**. Shared drives appear next to it when the account's sign-in allows listing them; with some GNOME Online Accounts setups only My Drive is shown. Deleted files go to the Drive trash. Google Docs, Sheets and Slides download as OpenDocument files, drawings as PNG.

If the account is removed or needs attention in Settings, connecting fails with a message that points to **Settings › Online Accounts**.

## Self-signed certificates and private CAs

Ferry trusts the certificates of your system. For a server with a self-signed certificate or a certificate from a private certificate authority, use **Advanced › Trusted Certificate**. It is available for S3, FTP, WebDAV, Nextcloud and Azure connections, not for SFTP or Google Drive. Its subtitle shows "System certificates only" or the SHA-256 fingerprint of the certificate you added.

**Trust the server's certificate after a test:**

1. Enter the endpoint with `https://` and click **Test Connection**.
2. If the test fails because of the certificate, a **Trust Certificate…** button appears next to the result.
3. Ferry fetches the certificate and shows **Trust This Certificate?** with its SHA-256 fingerprint. Compare it with the fingerprint your administrator gives you, for example from `openssl x509 -noout -fingerprint -sha256 -in cert.pem`.
4. Choose **Trust**. The certificate is added to the connection and the test runs again.

**Or add a certificate file:** click **Choose Certificate…** in the **Trusted Certificate** row and pick a PEM file (`.pem`, `.crt` or `.cer`). It can be the server's own certificate or your CA certificate; a file with several certificates is accepted. Files that contain a private key are rejected. **Remove Certificate** goes back to system certificates only.

The certificate is trusted only for this connection, in addition to the system certificates.

## Proxies

- S3 connections follow the proxy settings of the desktop (**Settings › Network › Network Proxy**). If none apply, the `https_proxy`/`http_proxy` environment variables are used.
- WebDAV, Nextcloud, Azure and Google Drive connections use the proxy environment variables.
- SFTP and FTP connect directly.
- An S3 connection with a **Trusted Certificate** connects directly, without a proxy.

## Importing connections from other apps

Open the main menu and choose **Import From Other Apps…**. Ferry looks for:

| Source | What Ferry reads |
| --- | --- |
| AWS CLI | Every profile in `~/.aws/config` and `~/.aws/credentials` (or the files in `AWS_CONFIG_FILE` and `AWS_SHARED_CREDENTIALS_FILE`). Each becomes an Amazon S3 connection named `AWS · <profile>` that uses the profile; no keys are copied. |
| rclone | `~/.config/rclone/rclone.conf`. Only remotes with `type = s3`. Reads `provider`, `endpoint`, `region`, `access_key_id`, `secret_access_key`, `session_token` and `force_path_style`. A remote with `env_auth = true` and no keys becomes an AWS CLI profile connection (`profile`, or `default`). Encrypted configurations are refused; decrypt them with `rclone config show` first. |
| s3cmd | `~/.s3cfg`. Reads `access_key`, `secret_key`, `access_token`, `host_base`, `host_bucket` (path-style when it has no `%(bucket)s`), `use_https` and `bucket_location`. |
| Cyberduck | Bookmarks (`*.duck`) in `~/.duck/bookmarks`. Only S3 bookmarks; the host, port, region, user name (access key ID) and the bucket from the bookmark's path are imported. Cyberduck keeps secrets in its own keychain, so enter the **Secret access key** afterwards with **Edit…**. |

The provider is chosen from the endpoint (for example `r2.cloudflarestorage.com` becomes Cloudflare R2); unknown endpoints become **Other S3-compatible**.

Check the connections you want and click **Import**. A connection whose name already exists is unchecked and marked "a connection with this name exists". Secrets found in the files go into the system keyring; the files themselves are not changed. **Choose File…** imports from a file in another place (up to 1 MB), for example an rclone configuration copied from another computer.

**Import Connections…** in the same menu is for connection backups made by Ferry itself with **Export Connections…**.

## Flatpak notes

The Flatpak has access to the SSH agent and to GNOME Online Accounts, but not to your home folder. Unless you grant access, it cannot read `~/.ssh` (default keys and `known_hosts`), `~/.aws` or `~/.s3cfg`, and it looks for rclone's configuration in its own folder. In practice:

- SSH keys work through the SSH agent, or by picking the key with **Choose Private Key…**.
- Every SFTP server is "unknown" at first and needs one fingerprint confirmation.
- AWS CLI profiles (for connections and for the import) need read access to `~/.aws`. rclone, s3cmd and Cyberduck files can be picked with **Choose File…** in the import dialog, or you can allow read access. For example:

```sh
flatpak override --user --filesystem=~/.aws:ro io.github.mehmetnuri.Ferry
```

See [[Installation]] for the packages. If a connection fails, [[Troubleshooting]] explains the common errors.
