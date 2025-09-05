# 📂 Resumen de Configuración NAS (Mac mini + Syncthing + rsync)

Este documento resume cómo se configuró el sistema NAS casero con una Mac mini de 2014, usando **rsync** y **Syncthing**.  
La idea es que en caso de olvidarlo, este manual sirva de referencia rápida.

&nbsp;
&nbsp;
&nbsp;

## 🔹 Parte 1: Backup automático con `rsync` en la Mac mini

### Objetivo

- Copiar automáticamente cada noche los datos guardados en el HDD interno (`/Volumes/Hard HDD`) hacia el disco SSD externo (`/Volumes/KINGSTON_24`) para tener un backup de seguridad.

### Archivos configurados

#### 1. Script de copia: `copia_diaria.sh`

Ubicación: `/Users/pedro/copia_diaria.sh`

```bash
#!/bin/bash

# Directorio donde se guardarán los logs
LOG_DIR="$HOME/logs"
LOG_FILE="$LOG_DIR/backup_log.log"

# Crear el directorio de logs si no existe
mkdir -p "$LOG_DIR"

echo "--------------------------------------------" >> "$LOG_FILE"
echo "--- Inicia la copia de seguridad: $(date) ---" >> "$LOG_FILE"

# Volumen de destino
DISCO="KINGSTON_24"
DESTINO="/Volumes/$DISCO/Backups_NAS"
STATUS_FILE="$DESTINO/last_status.txt"

# Verificar si el disco está montado
if [ ! -d "/Volumes/$DISCO" ]; then
    echo "El disco $DISCO no está montado. Intentando montarlo..." >> "$LOG_FILE"
    diskutil mount "$DISCO" >> "$LOG_FILE" 2>&1
    sleep 5  # darle unos segundos para montar
fi

# Verificar nuevamente después del intento de montaje
if [ ! -d "/Volumes/$DISCO" ]; then
    echo "ERROR: No se pudo montar el disco $DISCO. Backup cancelado." >> "$LOG_FILE"
    exit 1
fi

# Crear el directorio de destino si no existe
mkdir -p "$DESTINO"

# Lista de directorios a copiar
DIRECTORIOS=(
    "/Volumes/Macintosh HD/Users/pedro/NAS_windows"
    "/Volumes/Macintosh HD/Users/pedro/NAS_macbookpro"
    "/Volumes/Macintosh HD/Users/pedro/NAS_macmini"
)

# Ruta a rsync
RSYNC_BIN="/usr/local/bin/rsync"
# Variable de control
BACKUP_OK=true


# Bucle para copiar cada directorio
for dir in "${DIRECTORIOS[@]}"; do
    if [ -d "$dir" ]; then
        echo "Copiando $dir..." >> "$LOG_FILE"
        $RSYNC_BIN -av --delete "$dir" "$DESTINO/" >> "$LOG_FILE" 2>&1
        if [ $? -ne 0 ]; then
            BACKUP_OK=false
        fi
    else
        echo "ADVERTENCIA: El directorio $dir no existe, se omite." >> "$LOG_FILE"
    fi
done

# Resumen final
if [ "$BACKUP_OK" = true ]; then
    echo "✅ Backup completado sin errores en $(date)" >> "$LOG_FILE"
    echo "Último backup: $(date)" > "$STATUS_FILE"
    echo "Estado: ✅ Correcto" >> "$STATUS_FILE"
    osascript -e 'display notification "Backup completado con éxito" with title "NAS Backup ✅"'
    afplay /System/Library/Sounds/Glass.aiff
else
    echo "❌ Backup con errores en $(date)" >> "$LOG_FILE"
    echo "Último backup: $(date)" > "$STATUS_FILE"
    echo "Estado: ❌ Con errores" >> "$STATUS_FILE"
    osascript -e 'display notification "Backup con errores, revisa el log" with title "NAS Backup ❌"'
fi

echo "--- Copia de seguridad finalizada: $(date) ---" >> "$LOG_FILE"
echo "" >> "$LOG_FILE"
```

#### 2. Launchd job: `com.daily_cluster_2.backup.plist`

Ubicación: `~/Library/LaunchAgents/com.tu_nombre.backup.plist`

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

    <!-- Programar la tarea cada día a las HH:MM AM -->
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>11</integer>
        <key>Minute</key>
        <integer>01</integer>
    </dict>

    <!-- Si el Mac está apagado a esa hora, correrá al encender -->
    <key>RunAtLoad</key>
    <true/>

    <!-- Logs de salida y error -->
    <key>StandardOutPath</key>
    <string>/Users/pedro/logs/backup_output.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/pedro/logs/backup_error.log</string>
</dict>
</plist>
```

#### 3. Comandos de control

```bash
# Cargar el job
launchctl load ~/Library/LaunchAgents/com.daily_cluster_2.backup.plist

# Descargar el job
launchctl unload ~/Library/LaunchAgents/com.daily_cluster_2.backup.plist

# Revisar logs
cat ~/logs/backup_log.log
```

👉 Con esto, todos los días a las 11:00 se ejecuta una copia **incremental** (solo se transfieren cambios).

&nbsp;
&nbsp;
&nbsp;

## 🔹 Parte 2: Sincronización en tiempo real con Syncthing

### Objetivo

- Sincronizar carpetas de otros equipos (**MacBook Pro y Windows con WSL**) hacia la Mac mini NAS.  
- Que el proceso sea automático, en tiempo real y sin intervención manual.

### Instalación básica

En cada máquina (Mac mini, MacBook Pro, Windows 11):

```bash
brew install syncthing     # en Mac
winget install Syncthing.Syncthing   # en Windows (con Chocolatey)
```

Arrancar Syncthing como servicio:

```bash
brew services start syncthing #en Mac
syncthing # en windows
```

Automáticamente se abre en `http://localhost:8384`

### Configuración

#### 1. MacBook Pro → Mac mini

- Definir carpeta compartida en MacBook Pro:  
  `/Users/pedro`  
- Aceptar en la Mac mini, guardar en:  
  `/Volumes/Hard HDD/Users/pedro/NAS_macbookpro`  

#### 2. Windows → Mac mini

- En Windows desde:

  ```windows
  C:\Users\pjfer
  ```

- Syncthing sincroniza con la Mac mini en `/Volumes/Hard HDD/Users/pedro/NAS_windows`

#### 3. Acceso desde WSL Ubuntu

- Ubuntu accede a las carpetas de Windows vía:

  ```ubuntu
  /mnt/c/Users/pedro/Documents/NAS_windows
  /mnt/c/Users/pedro/Documents/NAS_ubuntu
  ```

- Syncthing sincroniza con la Mac mini en `/Volumes/Hard HDD/Users/pedro/NAS_ubuntu`

&nbsp;
&nbsp;
&nbsp;

## 🔹 Uso diario (versión resumida para usuario)

1. **Mac mini (NAS)**:  
   - Arranca sola con el cron de `launchd` y copia datos al SSD externo.  
   - Logs: `~/logs/backup_log.log`.

2. **MacBook Pro**:  
   - Guardar datos en `~`.  
   - Syncthing los envía en tiempo real a la Mac mini.

3. **Windows 11 + WSL**:  
   - Guardar datos en:  
     - `C:\Users\pjfer` (Windows puro)  
     - `/home/pedro` en Ubuntu (que se replica automáticamente a `NAS_ubuntu`)  
   - Syncthing envía todo en tiempo real a la Mac mini.

👉 En resumen:  

- **Rsync** = backup nocturno interno en la Mac mini.  
- **Syncthing** = sincronización en tiempo real entre dispositivos.

&nbsp;
&nbsp;
&nbsp;

# ✅ 2. Subirlo a GitHub

Ahora lo subimos a un repo nuevo. Pasos desde tu terminal (MacBook o Mac mini):

```bash
# 1. Ir a la carpeta donde quieres crear el repo
cd ~/Projects

# 2. Crear carpeta del proyecto
mkdir NAS_sync && cd NAS_sync

# 3. Copiar el .md dentro
cp /ruta/al/NAS_sync_summary.md .

# 4. Iniciar repo git
git init
git add NAS_sync_summary.md
git commit -m "Primer commit: documentación de NAS con rsync + Syncthing"

# 5. Crear repo en GitHub
# (si tienes GitHub CLI instalado)
gh repo create NAS_sync --public --source=. --remote=origin --push

# 6. Si no tienes GitHub CLI, hazlo manual:
# - Entra en GitHub, crea un repo vacío "NAS_sync"
# - Luego enlaza:
git remote add origin https://github.com/<tu_usuario>/NAS_sync.git
git push -u origin main
