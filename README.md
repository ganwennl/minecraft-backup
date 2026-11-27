# Minecraft 地图备份

给女儿写的 Windows 原生 Minecraft 存档备份工具，支持基岩版（新版 GDK、Microsoft Store 版、Preview）与 Java 版的手动打包、自动备份和恢复。

[下载版本](https://github.com/ganwennl/minecraft-backup/releases/latest) · [中文说明](docs/usage.md) · [English Guide](docs/usage.en.md) · [更新日志](CHANGELOG.md)

## 快速使用

下载便携包解压后直接运行 `Minecraft地图备份.exe`，单文件运行，无需安装 Go、Java 或浏览器运行时。备份只写入你选定的本地目录；恢复世界遇到同名目录时会自动加时间戳另存，不会覆盖已有存档。

## 目录结构

| 目录 | 说明 |
| --- | --- |
| `cmd/minecraft-backup/` | 主程序、备份恢复逻辑、Win32 原生界面及单元测试 |
| `assets/` | SVG 矢量图标源与编译好的多尺寸 `.ico` 图标 |
| `resources/windows/` | Windows 应用程序清单与资源定义 |
| `scripts/` | 构建、图标生成与发布打包脚本 |
| `tests/ui/` | Windows 原生窗口与自动备份集成测试 |
| `packaging/windows/` | 可选的桌面与开始菜单快捷方式脚本 |
| `docs/` | 中英文使用说明与开发说明 |
| `third_party/` | 第三方许可证文件 |

`build/` 与 `dist/` 用于存放本地测试和构建输出，已在 `.gitignore` 中忽略。

## 本地构建

```powershell
.\build.ps1
.\scripts\test.ps1
```

默认输出到 `dist/Minecraft地图备份.exe`。工具链要求与打包流程见[开发说明](docs/development.md)。

## English

A native Windows utility for backing up and restoring Minecraft Bedrock and Java Edition worlds. Grab the portable Windows x64 archive from [Releases](https://github.com/ganwennl/minecraft-backup/releases/latest) and see the [English guide](docs/usage.en.md) for details.

## 许可

[MIT License](LICENSE) · [第三方声明](THIRD_PARTY_NOTICES.md)。本项目为个人独立开发，与 Mojang 或 Microsoft 无关。
