# Minecraft 地图备份使用说明

[English](usage.en.md) · [更新日志 / Changelog](../CHANGELOG.md) · [下载 Windows 版本](https://github.com/ganwennl/minecraft-backup/releases/latest)

重装电脑那天，我跟女儿说她的 Minecraft 世界没了，小家伙眼圈一下就红了——我赶紧告诉她爸爸有备份，马上就能恢复。她从四岁玩到快七岁，基岩版里攒下的 11 个世界全都原样找了回来。

我自己小时候丢过单机存档，也丢过游戏账号，那种失落感一直记得。所以她刚玩 Minecraft 时我就写了这个小工具，平时备份到本地目录，再配合自己的 NAS 和网盘同步留双份。整理后开源出来，希望能帮有同样需要的玩家和家长留住珍贵的存档。注：工具本身只读写你指定的本地或挂载目录，不包含任何联网或云盘功能。

程序支持 Windows 上的 **Minecraft 基岩版和 Java 版**，使用原生桌面窗口，单 EXE 即可运行，无需安装 Go、Java 或浏览器组件。

## 下载与运行

1. 前往 [Releases](https://github.com/ganwennl/minecraft-backup/releases) 下载最新的便携包（如 `MinecraftWorldBackup-2.0.1-windows-amd64.zip`），解压到固定目录（例如 `D:\Apps\MinecraftWorldBackup`），或直接下载同版本的独立 `.exe`。
2. 双击运行 `Minecraft地图备份.exe`，无需安装，也无需管理员权限。
3. 可选：在解压目录执行 `install-shortcuts.ps1` 创建桌面与开始菜单快捷方式；移动目录后重新运行该脚本即可更新快捷方式路径。

程序面向 Windows 10/11 x64，未做商业代码签名，首次运行时 Windows SmartScreen 可能提示未知发布者。可对照同页 `SHA256SUMS.txt` 校验文件哈希：

```powershell
Get-FileHash -LiteralPath .\MinecraftWorldBackup-2.0.1-windows-amd64.exe -Algorithm SHA256
```

## 手动备份

1. 保存游戏并完全退出 Minecraft，打开本工具。
2. 核对窗口中列出的世界（刚新建过世界可点“重新扫描”）。
3. 点击“选择文件夹…”指定保存目录，再点“开始备份”。手动备份会将当前扫描到的全部世界打包进同一个按时间命名的 ZIP（如 `Minecraft-Worlds-20261014-153000.zip`）。
4. 备份完成后可点击“打开备份文件夹”查看生成的压缩包。

默认保存目录为 `%USERPROFILE%\Documents\MinecraftWorldBackups`。请勿将备份目录选在存档文件夹内部；重要存档建议同时同步或复制到另一块硬盘。

## 自动备份

- 勾选“自动备份”，可选择“每次游戏退出后”或“定时备份”（支持填写 1–8760 小时，例如 `12` 或 `24`），修改后自动保存。
- 若到点时检测到 Minecraft 正在运行，工具会等待游戏退出且存档稳定后再执行备份。
- 自动备份保存在目标目录的 `自动备份` 子文件夹下，**每个世界保留最新一份 ZIP**。存档内容未变化时不会重复打包；新包写入并完成校验后才会原子替换旧包。如需保留多份历史时间点，请定期配合手动备份。
- 开启自动备份后，关闭或最小化窗口会隐藏到系统托盘，可通过托盘右键菜单重新打开或彻底退出。
- 勾选“开机启动”可在当前 Windows 用户登录后自动以托盘模式后台运行。移动 EXE 位置前请先取消勾选，移好后再重新开启。

## 恢复世界

1. 完全退出 Minecraft（建议恢复前先对现有世界做一次手动备份）。
2. 在“恢复文件”一栏选择本工具生成的备份 `.zip`、普通单世界/多世界 `.zip` 或基岩版 `.mcworld`，点击“开始恢复”。
3. 恢复完成后重新启动 Minecraft 即可看到导入的世界。

恢复遇到同名世界文件夹时会自动追加 `_restored_时间` 后缀另存，**不会覆盖原有世界**。本工具不做基岩版与 Java 版互转，也不包含模组安装，请使用与原存档匹配的游戏版本打开。

## 自动扫描路径

| 游戏版本 | 默认扫描位置 |
| --- | --- |
| 基岩版（新版 GDK） | `%APPDATA%\Minecraft Bedrock\...\minecraftWorlds` |
| 基岩版（商店 UWP 版） | `%LOCALAPPDATA%\Packages\Microsoft.MinecraftUWP_*\LocalState\games\com.mojang\minecraftWorlds` |
| 基岩版 Preview / Beta | `Minecraft Bedrock Preview` 与 `Microsoft.MinecraftWindowsBeta_*` 对应目录 |
| Java 版默认目录 | `%APPDATA%\.minecraft\saves` |

第三方启动器的独立版本隔离目录、整合包自定义路径或服务端目录不在默认扫描范围内。

## 常见问题

- **未扫描到世界**：确认已在当前 Windows 账号下运行过游戏并创建过存档；使用自定义版本隔离路径的 Java 启动器需自行备份对应 `saves` 目录。
- **提示游戏正在运行**：完全关闭 Minecraft 游戏窗口后再试（Microsoft Store 启动器本体、HMCL/PCL 启动器窗口及无关的 Gradle/IDE Java 进程会被自动排除）。
- **升级与卸载**：升级前从托盘菜单退出程序，直接替换 EXE 即可；卸载前先取消勾选“开机启动”，删除程序及快捷方式，配置文件位于 `%LOCALAPPDATA%\MinecraftWorldBackup\settings.json`。

## 从源码构建

需要 Windows、Go 1.26+ 以及 PATH 中的 GNU `windres.exe`（可通过 MinGW-w64 或 MSYS2 安装）：

```powershell
.\build.ps1
go test ./...
go vet ./...
.\scripts\package-release.ps1 -OutputDirectory .\dist\release
```

更多测试与图标构建说明见[开发说明](development.md)。

## 反馈与许可

遇到问题欢迎在 [Issues](https://github.com/ganwennl/minecraft-backup/issues) 反馈游戏版本与错误提示（提交前请隐去个人用户名等隐私路径）。代码按 [MIT 许可](../LICENSE) 开源，详见 [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md)。
