# Minecraft World Backup Guide

[中文](usage.md) · [Changelog](../CHANGELOG.md) · [Download for Windows](https://github.com/ganwennl/minecraft-backup/releases/latest)

When I reinstalled our home PC and joked to my daughter that her Minecraft worlds were gone, she was nearly in tears—until I told her Dad had a backup ready to restore. All 11 Bedrock worlds she had built since age four came right back.

Losing game saves as a kid stuck with me, so when she started playing I wrote this lightweight backup utility and paired its output folder with my NAS and cloud sync. I cleaned it up and open-sourced it in case it helps other players and parents protect their worlds too. The app itself is strictly local and offline: it only writes to the folder you choose.

It supports **Minecraft Bedrock Edition and Java Edition on Windows** through a native Win32 window. Everything runs from a single portable `.exe` without Go, Java, or browser runtimes. (The UI labels are in Chinese; English translations are noted below.)

## Download and Setup

1. Download the latest portable archive (such as `MinecraftWorldBackup-2.0.1-windows-amd64.zip`) or standalone `.exe` from [Releases](https://github.com/ganwennl/minecraft-backup/releases) and extract it to a permanent folder like `D:\Apps\MinecraftWorldBackup`.
2. Run `Minecraft地图备份.exe`. No installer or administrator elevation is needed.
3. Optional: run `install-shortcuts.ps1` to create Desktop and Start Menu shortcuts (re-running it after moving the folder updates existing shortcuts).

Because the binary is not code-signed, Windows SmartScreen may show an unknown publisher prompt on first launch. You can verify the binary against `SHA256SUMS.txt` on the release page:

```powershell
Get-FileHash -LiteralPath .\MinecraftWorldBackup-2.0.1-windows-amd64.exe -Algorithm SHA256
```

## Manual Backup

1. Save and exit Minecraft completely, then open the tool.
2. Check the detected world list; click **重新扫描** (Rescan) if you just created a world.
3. Click **选择文件夹…** (Choose folder) to pick a backup directory, then click **开始备份** (Start backup). All detected worlds are packed into a timestamped archive such as `Minecraft-Worlds-20261014-153000.zip`.
4. Click **打开备份文件夹** (Open backup folder) to view your backups.

The default destination is `%USERPROFILE%\Documents\MinecraftWorldBackups`. Never place the backup folder inside a Minecraft world directory.

## Automatic Backups

- Check **自动备份** (Automatic backup) and choose **每次游戏退出后** (After game exit) or **定时备份** (Scheduled interval, `1–8760` hours such as `12` or `24`). Changes save automatically.
- If Minecraft is running when a check is due, the tool waits until the game closes and files settle.
- Automatic backups are stored in the `自动备份` subfolder, keeping **one latest verified ZIP per world**. Unchanged worlds are skipped without rewriting disk files, and existing archives are replaced atomically only after integrity verification succeeds. Make occasional manual backups as well if you want multiple historical snapshots.
- While automatic backup is enabled, closing or minimizing the window hides it to the system tray (right-click the tray icon to reopen or exit).
- Check **开机启动** (Start at sign-in) to launch silently in the tray when you sign in to Windows. Uncheck it before moving the `.exe` to a new folder, then re-enable it there.

## Restoring Worlds

1. Exit Minecraft completely (making a manual backup of your current saves first is recommended).
2. Under **恢复文件** (Restore file), choose a backup `.zip` created by this tool, a standard world `.zip`, or a Bedrock `.mcworld` file, then click **开始恢复** (Start restore).
3. Launch Minecraft to see the restored worlds.

Restoring is non-destructive: if a world folder with the same name already exists, the restored copy is saved alongside it with a `_restored_timestamp` suffix. The tool does not convert between Bedrock and Java formats or install mods.

## Detected Save Locations

| Edition | Scanned Paths |
| --- | --- |
| Bedrock (GDK) | `%APPDATA%\Minecraft Bedrock\...\minecraftWorlds` |
| Bedrock (Microsoft Store UWP) | `%LOCALAPPDATA%\Packages\Microsoft.MinecraftUWP_*\LocalState\games\com.mojang\minecraftWorlds` |
| Bedrock Preview / Beta | Matching `Minecraft Bedrock Preview` and `Microsoft.MinecraftWindowsBeta_*` folders |
| Java Edition (Default) | `%APPDATA%\.minecraft\saves` |

Isolated third-party Java launcher instances, custom modpack directories, and dedicated servers are not scanned automatically.

## Building from Source

Requires Windows, Go 1.26+, and GNU `windres.exe` (for example from MinGW-w64 or MSYS2) on `PATH`:

```powershell
.\build.ps1
go test ./...
go vet ./...
.\scripts\package-release.ps1 -OutputDirectory .\dist\release
```

See [development.md](development.md) for UI integration tests and icon generation details.

## Feedback and License

Feel free to open an [Issue](https://github.com/ganwennl/minecraft-backup/issues) with your game edition and error message (redact personal paths/usernames before posting). Released under the [MIT License](../LICENSE); see [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md). Independent project, not affiliated with Mojang or Microsoft.
