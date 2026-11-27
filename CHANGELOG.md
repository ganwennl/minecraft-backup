# 更新日志 / Changelog

## 2.0.1 — 2026-11-27

- Java 游戏进程检测改用 Windows 原生 API 直接读取命令行，不再后台周期性启动 PowerShell / WMI 子进程；支持解析现代 Forge / NeoForge 的 `@argfile` 启动参数文件，并忽略无关的 Gradle / IDE Java 进程与系统服务进程。
- 优化高分屏（如 1080p 150% 缩放）下的窗口默认高度与最小尺寸，避免底部操作按钮超出工作区；支持再次运行程序时直接唤醒隐藏在托盘中的已有实例。
- 修复恢复含只读属性条目的压缩包时生成只读存档文件的问题；无 `levelname.txt` 的 `.mcworld` 默认沿用文件名命名，并收紧非本工具普通压缩包的世界目录识别条件（要求存在 `level.dat` 或 `levelname.txt`）。
- 自动备份在写入 ZIP 时直接附带校验元数据，无需二次打开修补文件尾部；基岩版回退目录扫描跳过材质包与缓存目录，加快扫描速度。
- 改进快捷方式脚本与打包脚本：移动便携目录后重跑快捷方式脚本可直接更新路径，打包完成后自动清理临时目录。

- Switched Java game process detection to native Win32 command-line queries instead of spawning PowerShell/WMI processes, added `@argfile` parsing for modern Forge/NeoForge launches, and ignored unrelated Java workers and system services.
- Compacted default and minimum window height so bottom controls fit comfortably on 1080p displays at 150% DPI, and restored hidden tray instances reliably when launching a second instance.
- Extracted restored world files as writable (`0644`), used the archive filename as fallback when `.mcworld` lacks `levelname.txt`, and required `level.dat` or `levelname.txt` when importing ordinary ZIPs.
- Wrote automatic backup metadata directly via the ZIP central directory comment and skipped Bedrock pack/cache trees during fallback scans.
- Allowed `install-shortcuts.ps1` to update existing `Minecraft地图备份.exe` shortcuts after moving the portable folder, and cleaned up temporary staging directories in `package-release.ps1`.

## 2.0.0 — 2026-10-14

- 首个公开发布版本，采用 Windows Win32 原生界面，自动扫描基岩版（GDK、Microsoft Store 旧版、Preview / Beta）与 Java 版默认存档目录。
- 支持手动一键打包全部世界为 ZIP，以及从工具备份包、普通世界 ZIP 和 `.mcworld` 恢复世界（同名目录自动加后缀另存）。
- 支持游戏退出后或按小时间隔自动检查备份，每个世界保留最新一份压缩包，内容未变不重复写入，校验通过后原子替换。
- 支持系统托盘常驻、单实例互斥与当前用户登录自启。

- Initial public release featuring a native Win32 UI and automatic world discovery for Bedrock Edition (GDK, Microsoft Store UWP, Preview / Beta) and default Java Edition saves.
- Added manual multi-world ZIP backups and non-destructive restoration from tool archives, standard world ZIPs, and `.mcworld` files.
- Added automatic backups triggered after game exit or on an hourly schedule, keeping one verified archive per world and skipping unchanged worlds.
- Added system tray operation, single-instance protection, and per-user sign-in startup.
