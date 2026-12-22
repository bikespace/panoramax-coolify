# Deploying a Panoramax instance to Coolify

Step-by-step instructions for deploying a new `full-keycloak-auth` Panoramax instance on [Coolify](https://coolify.io).

If you are restoring an existing instance from a backup rather than starting fresh, follow this document first to get a working empty instance, then continue with [`backup_and_restore_instructions.md`](./backup_and_restore_instructions.md).

---

## 1. Prerequisites

- A domain with TLS termination handled upstream (Coolify/Traefik does this)
- An S3-compatible object store for pictures (e.g. OVH Cloud Object Storage, Backblaze B2)
- Optionally, an SMTP server. It is not needed to deploy, and is not configured by environment variables — the realm imports with no email settings and Keycloak sends no verification or password-reset emails until an admin sets SMTP up manually in the Keycloak console (see step 6).

---

## 2. Set up S3-compatible object storage

You need three S3-compatible buckets:

- **Production Public** (used for `FS_PERMANENT_URL`, `FS_DERIVATIVES_URL`, `S3_PERMANENT_PUBLIC_URL`, and `S3_DERIVATIVES_PUBLIC_URL`): encryption is good, but you don't need versioning or object lock set for this one. You will have to make it publicly accessible and set CORS headers (see below).
- **Production Private** (`FS_TMP_URL`): encryption is good, but you don't need versioning or object lock set for this one. This should not be public.
- **Backup** (for all the `BACKUP_S3_*` environment variables): for this one you should enable encryption, versioning, and a lifecycle rule that objects are retained for 30 days. This should not be public.

Terminology and set-up vary between providers (e.g. as of 2026-07 Backblaze automatically enables versioning), so make sure to check your provider-specific documentation as well.

### 2.1 Backup bucket details

Two prefixes are used inside the backup bucket: `restic/` (Postgres dumps, Keycloak export, secrets — via restic) and `images/` (picture files — via rclone). You do not need to create these by hand; the backup service creates them on first run.

Create an access key scoped to that bucket, and note the access key ID, secret key, endpoint URL, and region (if applicable).

Turn on **Object Versioning** and add a **Lifecycle rule** such as *"keep prior/hidden versions for 30 days"*. The backup service uses `rclone sync`, so the backup mirrors production: a picture deleted in production is removed from the backup on the next nightly run. **Versioning + the 30-day lifecycle rule is your safety net** — a deleted picture's prior version stays recoverable for 30 days. Want a longer or permanent safety net? Extend the lifecycle window, or switch the backup to additive by changing `sync` to `copy` in [`backup/backup-images.sh`](./docker/full-keycloak-auth/backup/backup-images.sh) (additive never deletes from the backup).

> **Record the restic password (see step 4) and backup S3 keys somewhere independent of the server** (password manager, and on the external drive's notes). You cannot restore an encrypted restic repo without them.

> **Alternative backends.** The backup scripts use the generic S3 API on both ends, but rclone also has native remote types for other object stores — e.g. `b2:` for Backblaze B2 (its native API, rather than B2's S3-compatible endpoint) or a `[swift]` remote for OpenStack Swift. The script structure stays the same; just swap the `:s3,...:` connection string for `:b2,account=...,key=...:` or a configured `swift:` remote. Not covered in detail here.

### 2.2 CORS and public access on the Production Public bucket

Usually to manage access and CORS headers, you have to use the S3 api. The examples below assume you are using an auth profile; more [information on setting up authentication for the S3 API can be found in the official docs](https://docs.aws.amazon.com/cli/v1/userguide/cli-configure-files.html).

#### Step A — Add CORS rules to Production Public:

```bash
# Set CORS rules. This example allows any site, but you can be more specific if needed.
aws s3api put-bucket-cors \
--profile <PRODUCTION_AUTH_PROFILE_NAME> \
--bucket <PRODUCTION_PUBLIC_BUCKET_NAME> \
--endpoint-url <PRODUCTION_PUBLIC_BUCKET_ENDPOINT> \
--cors-configuration '{
  "CORSRules": [{
    "AllowedOrigins": ["*"],
         "AllowedMethods": ["GET", "HEAD"],
       "AllowedHeaders": ["*"],
         "MaxAgeSeconds": 3000
       }]
     }'

# Check updated CORS rules to confirm 
aws s3api get-bucket-cors \
--profile <PRODUCTION_AUTH_PROFILE_NAME>
--bucket <PRODUCTION_PUBLIC_BUCKET_NAME> \
--endpoint-url <PRODUCTION_PUBLIC_BUCKET_ENDPOINT> \

# Expected successful CORS rules should look like:
{
    "CORSRules": [
        {
            "AllowedHeaders": ["*"],
            "AllowedMethods": ["GET", "HEAD"],
            "AllowedOrigins": ["*"],
            "MaxAgeSeconds": 3000
        }
    ]
}
```

#### Step B — Make Production Public assets publicly readable:

If you use the website/API's direct-S3 links (`API_DERIVATES_PICTURES_PUBLIC_URL` etc.), then the `&acl=public-read` part of `FS_PERMANENT_URL`/`FS_DERIVATIVES_URL` should ensure that the images and derivatives uploaded to S3-compatible storage are publicly viewable. This applies to new uploads as well as any generated (or re-generated) derivatives.

Alternatively, if your S3-compatible storage provider supports it, you can set a policy on the bucket:

```bash
aws s3api put-bucket-policy \
  --profile <PRODUCTION_AUTH_PROFILE_NAME> \
  --bucket <PRODUCTION_PUBLIC_BUCKET_NAME> \
  --endpoint-url <PRODUCTION_PUBLIC_BUCKET_ENDPOINT> \
  --policy '{
    "Version": "2012-10-17",
    "Statement": [{
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::<PRODUCTION_PUBLIC_BUCKET_NAME>/*"
    }]
  }'

# Check updated policy to confirm:
aws s3api get-bucket-policy \
  --profile <PRODUCTION_AUTH_PROFILE_NAME> \
  --bucket <PRODUCTION_PUBLIC_BUCKET_NAME> \
  --endpoint-url <PRODUCTION_PUBLIC_BUCKET_ENDPOINT>
```

If you run into an issue where some part of the service needs listing rights, you can allow that by setting an acl as well:

```bash
# Bucket ACL — still needed for anonymous listing behavior on some providers.
aws s3api put-bucket-acl \
  --profile <PRODUCTION_AUTH_PROFILE_NAME> \
  --bucket <PRODUCTION_PUBLIC_BUCKET_NAME> \
  --endpoint-url <PRODUCTION_PUBLIC_BUCKET_ENDPOINT> \
  --acl public-read

# Check updated access control list to confirm
aws s3api get-bucket-acl \
  --profile <PRODUCTION_AUTH_PROFILE_NAME> \
  --bucket <PRODUCTION_PUBLIC_BUCKET_NAME> \
  --endpoint-url <PRODUCTION_PUBLIC_BUCKET_ENDPOINT>

# Expected successful permissions list should include:
{
    "Grantee": {
        "Type": "Group",
        "URI": "http://acs.amazonaws.com/groups/global/AllUsers"
    },
    "Permission": "READ"
},
```

---

## 3. Create the Coolify application

Follow the [instructions for a Coolify docker compose deployment](https://coolify.io/docs/applications/build-packs/docker-compose), pointing Coolify at this repository with the following settings:

- Git source: https://github.com/bikespace/panoramax-coolify.git
- Base directory: `/docker/full-keycloak-auth`
- Docker compose location: `/docker-compose.yml` (slight change, default is `.yaml`)
- Fill out "domain for reverseproxy" (leave the others blank) and make sure to put the same domain (without the `https://` prefix) in the `DOMAIN` environment variable as well

---

## 4. Set the environment variables

Every environment variable is configured directly in the Coolify UI, in the Environment Variables menu — there is no `.env` file on disk.

See [`configuration_options.md`](./configuration_options.md) for the full list of variables, which ones are required, and what each one does.

Five of the application secrets (`OAUTH_CLIENT_SECRET`, `FLASK_SECRET_KEY`, `PG_PASSWORD`, `KC_DB_PASSWORD`, `KEYCLOAK_ADMIN_PASSWORD`) are Coolify Magic Environment Variables — Coolify auto-generates them the first time the compose file is loaded, so you don't set them by hand on a fresh install. They appear in the UI under their `SERVICE_PASSWORD_64_*` names; see [configuration_options.md → Secrets](./configuration_options.md#secrets) for the name mapping. The exception is `RESTIC_PASSWORD`, which you must generate and record yourself (see [configuration_options.md → Backup destination](./configuration_options.md#backup-destination)). If you are *restoring* rather than deploying fresh, the auto-generated secrets must instead be overwritten with your recovered values before the first deploy — see the restore runbook.

> **Recommended: pin your image versions.** The Panoramax API and website images default to the `latest` tag (`GEOVISIO_IMAGE_TAG` and `WEBSITE_IMAGE_TAG` — see [configuration_options.md](./configuration_options.md)). Both images are rebuilt on top of the published image to apply OS security updates. On `latest`, a redeploy can silently bring in a changed image you didn't intend to test, or reuse a stale cached one. For reproducible, controlled upgrades — and so you decide *when* to move to a new version — set both variables to a specific released version (e.g. `2.7.0`) rather than leaving them on `latest`, and bump them deliberately when you're ready to upgrade.

---

## 5. Deploy

Deploy from the Coolify UI. Coolify/Traefik handles TLS; nginx routes internally on port 80.

On first deploy Keycloak will import the realm automatically. The `migrations` service runs database migrations before the API starts and exits cleanly (Coolify will not restart it).

---

## 6. After deploying

- Replace Keycloak's temporary admin account with a permanent one — see [6.1](#61-replace-the-temporary-keycloak-admin) below.
- Configure SMTP manually in the Keycloak admin console (`<YOUR_INSTANCE_DOMAIN>/oauth`, Realm settings > Email). It is deliberately left out of the automated realm import, so password reset and email verification will not work until you set it up.
- Confirm the automatic backups are running — see [Confirming backups work on a new instance](./backup_and_restore_instructions.md#confirming-backups-work-on-a-new-instance).
- Harden the Keycloak `master` realm — see [6.2](#62-keycloak-realm-hardening) below.

### 6.1 Replace the temporary Keycloak admin

On first deploy, Keycloak creates a master-realm admin from `KEYCLOAK_ADMIN` (default `admin`) and the generated `KEYCLOAK_ADMIN_PASSWORD`. Keycloak 26 marks that account as **temporary**, and the admin console shows a banner saying so until it is replaced. The account works, but Keycloak intends it only for initial setup, so replace it with a permanent admin.

The simplest replacement keeps the same password and changes only the username. That way, only `KEYCLOAK_ADMIN` changes in Coolify, and the `kcadm.sh` snippets in these docs, which read the username and password from the `auth` container's environment, keep working. Pick a new username and use it in place of `<new-admin-username>` below. Find the `auth` container name per the [appendix](#appendix-running-commands-in-docker).

**1. Create the permanent admin**, with the same password and the master realm's `admin` role:

```bash
docker exec -it <auth_container_name> sh -c '
K=/opt/keycloak/bin/kcadm.sh
$K config credentials --server http://localhost:8080/oauth --realm master \
  --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"
$K create users -r master -s username=<new-admin-username> -s enabled=true
$K set-password -r master --username <new-admin-username> --new-password "$KC_BOOTSTRAP_ADMIN_PASSWORD"
$K add-roles -r master --uusername <new-admin-username> --rolename admin
'
```

Or in the admin console (master realm): Users → **Add user** → set the username → **Create**. Then on the **Credentials** tab, set the password with *Temporary* off. Then on the **Role mapping** tab, choose **Assign role** and assign the `admin` realm role.

**2. Check the new account.** In a private browser window, log in to `<YOUR_INSTANCE_DOMAIN>/oauth/admin` as the new user. The temporary-admin banner should be gone, and you should be able to open the `geovisio` realm.

**3. Delete the temporary account**, logged in as the new user:

```bash
docker exec -it <auth_container_name> sh -c '
K=/opt/keycloak/bin/kcadm.sh
$K config credentials --server http://localhost:8080/oauth --realm master \
  --user <new-admin-username> --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"
ID=$($K get users -r master -q username="$KC_BOOTSTRAP_ADMIN_USERNAME" -q exact=true --fields id --format csv --noquotes)
$K delete users/$ID -r master
'
```

Or in the admin console: Users → the old admin user → **Delete**.

**4. Set `KEYCLOAK_ADMIN` in Coolify to the new username** and redeploy. Keycloak creates a bootstrap admin only while it initialises a brand-new master realm, so the redeploy won't recreate the deleted account. It does update `$KC_BOOTSTRAP_ADMIN_USERNAME` in the containers, so the `kcadm.sh` snippets log in as the new admin, and the next nightly backup records the new username in `secrets.env`.

Optionally, while logged in, require an authenticator app for the new admin: Users → your user → *Required user actions* → **Configure OTP**. The admin console is reachable from the internet, so a second factor is a cheap extra layer on top of the brute-force protection in 6.2.

### 6.2 Keycloak realm hardening

The imported `geovisio` realm ships hardened: brute-force detection is **on** (temporary lockout after 10 failed logins), a password policy requires a minimum of 12 characters that can't equal the username, the unused direct-access-grant (password) flow is disabled on the `geovisio` client, that client's token scope is least-privilege (`fullScopeAllowed: false`), and refresh-token rotation is on (`revokeRefreshToken: true`). On a **fresh** deploy you get all of this automatically and there's nothing to do here.

Two cases still need a manual step:

**(a) Master realm (recommended for every instance).** The admin-console login lives in Keycloak's `master` realm, which is created by Keycloak itself at first boot and is *not* part of the realm import — so it does **not** inherit the settings above. It is publicly reachable at `<YOUR_INSTANCE_DOMAIN>/oauth/admin`. The admin account is already protected by the strong generated `KEYCLOAK_ADMIN_PASSWORD` (a password policy there adds little for a single admin), so the step that matters is enabling brute-force detection on `master`:

- Admin console: switch to the **master** realm → Realm settings → Security defenses → Brute force detection → enable, set *Max login failures* = `10`, keep temporary (not permanent) lockout.
- Or via `kcadm.sh` (find the `auth` container name per the [appendix](#appendix-running-commands-in-docker)):

```bash
docker exec -it <auth_container_name> sh -c '
/opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080/oauth --realm master \
  --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"
/opt/keycloak/bin/kcadm.sh update realms/master \
  -s bruteForceProtected=true -s permanentLockout=false -s failureFactor=10
'
```

This is a one-time manual step and is not persisted in the repo, so re-apply it if the `master` realm is ever recreated from scratch.

**(b) Upgrading an already-running instance.** The realm import runs with `--override false` (see the `keycloak-import` service in `docker-compose.yml`), so pulling these changes and redeploying does **not** retroactively update an existing `geovisio` realm. Apply them by hand in the admin console (realm `geovisio`):

- Realm settings → Security defenses → Brute force detection → enable, *Max login failures* = `10`, temporary lockout.
- Authentication → Policies → Password policy → add *Minimum Length* `12` and *Not Username*.
- Clients → `geovisio` → untick **Direct access grants** → Save.
- Clients → `geovisio` → Client scopes → `geovisio-dedicated` → **Scope** tab → turn **Full scope allowed** off. This scopes the client's tokens to a mapped subset of roles instead of the user's full role set. Panoramax reads identity from the `profile`/`email` scopes and does its own authorization, so this is transparent to logins, the API, and CLI uploads — but confirm all three still work after applying it.
- Realm settings → Sessions → turn **Revoke refresh token** on. This enables refresh-token rotation (each refresh token is single-use), limiting replay of a stolen refresh token. If you ever see refreshes failing under concurrent requests, raise *Refresh token max reuse* from `0` to `1`.

Or apply the last two via `kcadm.sh` (reusing the credential-login pattern above):

```bash
docker exec -it <auth_container_name> sh -c '
/opt/keycloak/bin/kcadm.sh config credentials --server http://localhost:8080/oauth --realm master \
  --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD"
CID=$(/opt/keycloak/bin/kcadm.sh get clients -r geovisio -q clientId=geovisio --fields id --format csv --noquotes | tail -1)
/opt/keycloak/bin/kcadm.sh update clients/$CID -r geovisio -s fullScopeAllowed=false
/opt/keycloak/bin/kcadm.sh update realms/geovisio -s revokeRefreshToken=true
'
```

---

## Appendix: user management

To create a new user account:

1. Log in to `<YOUR_INSTANCE_DOMAIN>/oauth/admin` using the `KEYCLOAK_ADMIN` and `KEYCLOAK_ADMIN_PASSWORD` credentials.
2. Navigate to Manage realms > geovisio > Users
3. Create a new user and set “reset password” as a required user action.
   If you have SMTP set up in Keycloak, you can add their email and they will be able to set their own password using the “forgot password” option.
4. If you do not have SMTP set up in Keycloak, after you create the user, navigate to Credentials and set a temporary password that they can use to log in and set a new password for themselves.

**Important note:** Do not use the [`panoramax_backend` cli option](https://docs.panoramax.fr/backend/install/cli/#users-management) for creating user accounts. Keycloak will take care of provisioning the account on the API side for you.

---

## Appendix: running commands in Docker

Several steps in this document and in the backup instructions require running commands in one of the docker containers being run by the service. Coolify appends unique IDs to the container names on each deployment, so you will need to find the container name or ID before you can run a command. The beginning of the container name will be the same as the service name in the docker compose file; you can also double check you have the right container by looking at the "logs" menu in Coolify.

If you want to modify the information shown by this command, see the [docker ps documentation](https://docs.docker.com/reference/cli/docker/container/ls/):

```bash
# list running containers
docker ps --format "table {{.ID}}\t{{.CreatedAt}}\t{{.Names}}"
```

For some multi-step commands, you may see instructions to use an interactive shell inside the container:

```bash
# start a shell in the container
docker exec -it <container_name> sh

# do the work you need to do

# exit the container shell
exit
```

Alternatively, you can connect to a shell inside any running container by using the "terminal" menu in the Coolify UI. In this case, just run the portion of the command that comes after `... exec <container_name>`.
