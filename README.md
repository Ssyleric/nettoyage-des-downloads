# Cleanup of the downloads (`cleanup_downloads.sh`)

## 🎯 Objective

Automate the **weekly cleanup** of the temporary downloads folders on the LXC container **`docker-ptr`**, with:

- Deletion of the files older than **168 hours (7 days)** in:
  - `/downloads/incoming/medias`
  - `/downloads/incoming/music`
- Deletion of the residual **empty folders**.
- Generation of a **clean log** (one single run at a time): `/var/log/cleanup_downloads.log`
- Sending of a **detailed report on Discord**:
  - Summary per folder (before / after / number of deleted files)
  - Complete log attached as an **attachment**.

This script is designed to run **once a week through cron** on `docker-ptr`.

---

## 📂 Location and name of the script

- Host: LXC container **`docker-ptr`**
- Script:
  ```bash
  /home/scripts/cleanup_downloads.sh
  ```

---

## ⚙️ Concerned folders

The script processes **exactly** these two directories:

- `/downloads/incoming/medias`
- `/downloads/incoming/music`

The two directories must be **accessible in the LXC** (typically mounted from OMV through NFS).

---

## ⏱️ Retention

- Current retention: **168 hours** (7 days)
- Parameter in the script:
  ```bash
  MIN_AGE_HOURS=168
  ```

All the files older than this duration are candidates for deletion (except the `.nfs*` files).

---

## 🧩 Prerequisites

On the `docker-ptr` container:

1. **`jq` binary** (installed automatically if missing)
2. **`curl`** (normally already present)
3. Outgoing network access to Discord (HTTPS port 443)
4. `/home/scripts` folder present (otherwise created manually):
   ```bash
   mkdir -p /home/scripts
   ```

---

## 🧾 Functional content of the script

### 1. Main variables

- **Discord Webhook** (already configured in the script):

  ```bash
  WEBHOOK_URL="https://discord.com/api/webhooks/…"
  ```
- **Folders to clean**:

  ```bash
  DIRS=(
    "/downloads/incoming/medias"
    "/downloads/incoming/music"
  )
  ```
- **Retention (168h)**:

  ```bash
  MIN_AGE_HOURS=168
  ```
- **Log file**:

  ```bash
  LOG_FILE="/var/log/cleanup_downloads.log"
  ```

### 2. Detailed behavior

For each folder of `DIRS`:

1. Measures the **size before** with `du -sh`.
2. Looks for the files **older than the retention**, excluding the `.nfs*`:
   ```bash
   find "$DIR" -type f -mmin +"$min_age_minutes" ! -name '.nfs*' -print
   ```
3. Deletes each file found and counts the number of deletions.
4. Deletes the remaining **empty directories**:
   ```bash
   find "$DIR" -mindepth 1 -type d -empty -print -delete
   ```
5. Measures the **size after** (`du -sh`).

The information is recorded in the log and summarized in the Discord message.

---

## 📝 Log management

- File: `/var/log/cleanup_downloads.log`
- At each run, the log is **reset**:
  ```bash
  : > "$LOG_FILE"
  ```
- The file attached and sent to Discord contains **only the last run**, with:
  - Date/time
  - Processed folders
  - Size before / after
  - List of the deleted files
  - Deleted empty folders
  - Possible error messages (e.g. permissions).

---

## 💬 Discord notification

The script builds a multi-line message of this type:

```text
📂 Cleanup downloads (docker-ptr)

Date : 2025-12-10 12:56:32
Rétention : 168h (7 jours)

Résumé par répertoire :
/downloads/incoming/medias :
  • avant     : 262G
  • après     : 262G
  • supprimés : 0
/downloads/incoming/music :
  • avant     : 155G
  • après     : 155G
  • supprimés : 10

Log complet en pièce jointe.
```

The content is sent with `jq -Rs` to respect the JSON format of Discord and the limit of **2000 characters** on the `content` field.
The log is attached as a text file through `curl -F "file=@…"`.

---

## 🔐 NFS specifics (`.nfs*`)

The files of type `.nfsXXXXXXXX` are **specific to NFS** and appear when:

- a file is deleted on the server side,
- but still open by a process on the client side (player, torrent client, etc.).

To avoid repeated and useless errors, the script **ignores** these files:

```bash
! -name '.nfs*'
```

They are cleaned automatically by NFS once no process uses them anymore.

---

## 🚀 Installation / Update

1. On `docker-ptr`:

   ```bash
   mkdir -p /home/scripts
   nano /home/scripts/cleanup_downloads.sh
   ```
2. Paste the complete script provided.
3. Make the script executable:

   ```bash
   chmod +x /home/scripts/cleanup_downloads.sh
   ```
4. Manual test:

   ```bash
   /home/scripts/cleanup_downloads.sh
   tail -n 80 /var/log/cleanup_downloads.log
   ```
5. Check that:

   - a message appears on Discord,
   - the log (`cleanup_downloads.log`) describes only the last run,
   - the sizes before/after and the number of deleted files are consistent.

---

## ⏲️ Cron: weekly automatic execution

To run the script **once a week** (Sunday at 04:00) on `docker-ptr`:

```bash
crontab -e
```

Add the following line:

```cron
0 4 * * 0 /home/scripts/cleanup_downloads.sh
```

> ⚠️ The path must remain **absolute** (`/home/scripts/...`) to be compatible with cron.

---

## 🔧 Future customization

- **Modify the retention**: Change:

  ```bash
  MIN_AGE_HOURS=168
  ```

  Example for 3 days:

  ```bash
  MIN_AGE_HOURS=72
  ```
- **Add / remove folders**: Modify the list:

  ```bash
  DIRS=(
    "/downloads/incoming/medias"
    "/downloads/incoming/music"
    # Add another folder here if needed
  )
  ```
- **Change the Discord webhook**:
  Modify the value of:

  ```bash
  WEBHOOK_URL="..."
  ```

---

## ✅ Summary

This `cleanup_downloads.sh` script ensures:

- an **automatic, secure and traced** cleanup of the temporary downloads folders,
- a clear log, limited to the **last run**,
- a **complete visibility** through Discord (summary + attached log),
- compatibility with NFS thanks to the exclusion of the `.nfs*`.

It is ready to be used in production in the `docker-ptr` LXC with a weekly execution through cron.
