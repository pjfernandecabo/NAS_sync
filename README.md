# 📂 Windows + WSL + macOS NAS Synchronization with Syncthing + rsync


This repository documents how to configure **rsync** + **Syncthing** to automatically synchronize files between:

- **Mac mini acting as NAS**
- **MacBook Pro** as another client
- **Windows 11 laptop (with WSL Ubuntu)**


The goal:  
- Keep WSL Ubuntu project files (`/home/pedro/Projects`) automatically synced to the NAS (Mac mini).  
- Ensure changes from Windows, WSL, or macOS are reflected in real-time.  
- Provide a reliable, user-friendly setup for long-term backups.


&nbsp;
&nbsp;
&nbsp;

## Part 1: Automatic Backup with `rsync` in NAS Mac mini

Auto night-time backup from internal Mac mini (NAS) internal hard disk (`/Volumes/Hard HDD`) to external SSD (`/Volumes/KINGSTON_24`).

### Files

#### 1. Script: `daily_backup.sh` in `iMac - Kingston 480/Users/pedro/daily_backup.sh` (first draft)

```bash
#!/bin/bash

LOG_DIR="$HOME/logs"
LOG_FILE="$LOG_DIR/backup_log.log"

mkdir -p "$LOG_DIR"

echo "--------------------------------------------" >> "$LOG_FILE"
echo "--- Starting backup: $(date) ---" >> "$LOG_FILE"

# Destiny volume
DISCO="KINGSTON_24"
DESTINO="/Volumes/$DISCO/Backups_NAS"
STATUS_FILE="$DESTINO/last_status.txt"

# Is the disk mounting?
if [ ! -d "/Volumes/$DISCO" ]; then
    echo "Disco $DISCO is not mounted. Mounting..." >> "$LOG_FILE"
    diskutil mount "$DISCO" >> "$LOG_FILE" 2>&1
    sleep 5
fi

# Verifying again
if [ ! -d "/Volumes/$DISCO" ]; then
    echo "ERROR: disk unmounted $DISCO. canceled Backup." >> "$LOG_FILE"
    exit 1
fi

\mkdir -p "$DESTINO"

DIRECTORIOS=(
    "/Volumes/Macintosh HD/Users/pedro/NAS_windows"
    "/Volumes/Macintosh HD/Users/pedro/NAS_macbookpro"
    "/Volumes/Macintosh HD/Users/pedro/NAS_macmini"
)

# rsync path
RSYNC_BIN="/usr/local/bin/rsync"

BACKUP_OK=true


# copy dirs
for dir in "${DIRECTORIOS[@]}"; do
    if [ -d "$dir" ]; then
        echo "Copying $dir..." >> "$LOG_FILE"
        $RSYNC_BIN -av --delete "$dir" "$DESTINO/" >> "$LOG_FILE" 2>&1
        if [ $? -ne 0 ]; then
            BACKUP_OK=false
        fi
    else
        echo "WARNING: dir $dir does not exist, it is omitted." >> "$LOG_FILE"
    fi
done

if [ "$BACKUP_OK" = true ]; then
    echo "✅ Backup finished with no errors in $(date)" >> "$LOG_FILE"
    echo "Last backup: $(date)" > "$STATUS_FILE"
    echo "Status: ✅ Correct" >> "$STATUS_FILE"
    osascript -e 'display notification "Succesfull Backup" with title "NAS Backup ✅"'
    afplay /System/Library/Sounds/Glass.aiff
else
    echo "❌ Backup with errors in $(date)" >> "$LOG_FILE"
    echo "Last backup: $(date)" > "$STATUS_FILE"
    echo "Status: ❌ errors" >> "$STATUS_FILE"
    osascript -e 'display notification "Backup with errors, review log" with title "NAS Backup ❌"'
fi

echo "--- Finish Backup: $(date) ---" >> "$LOG_FILE"
echo "" >> "$LOG_FILE"
```

#### 2. Launchd job: `com.daily_cluster_2.backup.plist`

Path: `~/Library/LaunchAgents/com.daily_cluster_2.backup.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN"
   "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.daily_cluster_2.backup</string>

    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>/Users/pedro/daily_backup.sh</string>
    </array>

    <!-- Backup every day at HH:MM AM -->
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>11</integer>
        <key>Minute</key>
        <integer>01</integer>
    </dict>

    <!-- If Mac mini turns off, backup will start when turned on -->
    <key>RunAtLoad</key>
    <true/>

    <!-- Logs -->
    <key>StandardOutPath</key>
    <string>/Users/pedro/logs/backup_output.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/pedro/logs/backup_error.log</string>
</dict>
</plist>
```

#### 3. Control commands

```bash
# load job
launchctl load ~/Library/LaunchAgents/com.daily_cluster_2.backup.plist

# stop job
launchctl unload ~/Library/LaunchAgents/com.daily_cluster_2.backup.plist

# reviwe logs in
cat ~/logs/backup_log.log
```

👉 every day at schedule time, an **incremental** is performed (only changes).

&nbsp;
&nbsp;
&nbsp;

## 🔹 Part 2: Real time sync with Syncthing

### Goal:

- Keep **WSL Ubuntu** project files (`/home/pedro/Projects`) automatically synced to the NAS (Mac mini).  
- Ensure changes from Windows, WSL, or macOS are reflected in real-time.  
- Provide a reliable, user-friendly setup for long-term backups.

---

### Install

In all computers:

```bash
brew install syncthing     # Mac
winget install Syncthing.Syncthing   # Windows (con Chocolate)
```
or in Windows

```powershell
choco install syncthing
```

Start Syncthing:

```bash
brew services start syncthing # Mac
syncthing # windows
```
Automatically opens in `http://localhost:8384`

---
### Initial Setup

Open Syncthing’s Web GUI:

- Windows: http://localhost:8384

- Mac mini: http://localhost:8384

Connect devices:

- Copy the device ID from each machine and add it to the others.

- Accept connections on both sides.



#### 1. MacBook Pro → Mac mini

- Define shared dir in MacBook Pro:  
  `/Users/pedro`  
- Accep in Mac mini, and save in:  
  `/Volumes/Hard HDD/Users/pedro/NAS_macbookpro`  

#### 2. Windows → Mac mini

- In Windows from `C:\Users\pjfer`
- In Mac mini in `/Volumes/Hard HDD/Users/pedro/NAS_windows`

#### 3. WSL Ubuntu → Mac mini

- Ubuntu `/home/pedro`

- Mac mini in `/Volumes/Hard HDD/Users/pedro/NAS_ubuntu`

#### 4. Folder types:

Windows WSL projects → Send.

NAS backup folder → Receive Only (to avoid accidental overwrites from NAS).

&nbsp;
&nbsp;
&nbsp;

---


## ⚠️ Troubleshooting

- Files not syncing?

    - Confirm Syncthing is running on Windows (services.msc → Syncthing).

    - Check that the folder path in Windows matches /home/... exactly.

    - Verify connectivity: devices should show “Up to Date” in Web GUI.

- Slow transfers / high CPU usage?

    -   Consider excluding heavy cache or node_modules directories in Syncthing’s advanced folder settings.

- IP address changes (Windows):

    - Prefer using device IDs instead of IPs (Syncthing handles discovery).

    - Optionally assign a static IP in your router’s DHCP settings for stability.


## 📌 Best Practices

- Keep the NAS in Receive Only mode for safety.

- Exclude unnecessary folders from sync to save bandwidth.

- Enable versioning on the NAS if you want to preserve old file versions.

- Monitor logs (Actions → Logs) in the Web GUI for errors.

- Optional: enable notifications by email or Telegram for sync errors.


## 🔹 User manual summary

1. **Mac mini (NAS)**:  
   - `launchd` started automatially and backup to external SSD.  
   - Logs: `~/logs/backup_log.log`.

2. **MacBook Pro**:  
   - Save data in every dir.  
   - Syncthing sends them to Mac mini.

3. **Windows 11** (not implemented yet):  
    - `C:\Users\pjfer` Windows  
   - Syncthing sends them to Mac mini.

3. **WSL Ubuntu**:  
     - `/home/pedro` Ubuntu ( `NAS_ubuntu`)  
     - Syncthing sends them to Mac mini.

👉 En resumen:  

- **Rsync** = Mac mini internal backup.  
- **Syncthing** = sincronización en tiempo real entre dispositivos.

&nbsp;
&nbsp;
&nbsp;


## 🌟 Next Steps

- Add selective versioning on the NAS.

- Explore Syncthing relay or VPN if remote access (outside local LAN) is required.

- Automate health checks (e.g., notifications when a folder is out of sync).



## 📚 References

- [Syncthing Documentation](https://docs.syncthing.net/)
- [Syncthing Windows Setup](https://docs.syncthing.net/users/windows.html)
- [WSL Filesystem Integration](https://learn.microsoft.com/en-us/windows/wsl/filesystems)

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;



# ✅ 2. GitHub

When repo is not created before, pls follow next instructions.
- From MacBook or Mac mini:

```bash
# 1. Go to main dir
cd ~/Projects

# 2. make dir
mkdir NAS_sync && cd NAS_sync

# 3. Copy readme.md
cp /path/to/readme.md .

# 4. Init repo git
git init
git add readme.md
git commit -m "first commit: NAS doc with rsync + Syncthing"

# 5. Create repo in GitHub
# (with GitHub CLI installed)
gh repo create NAS_sync --public --source=. --remote=origin --push

# 6.If not GitHub CLI installed:
# - In GitHub, create a new repo "NAS_sync"
# - them:
git remote add origin https://github.com/<your_user>/NAS_sync.git
git push -u origin main
