# 开发与构建说明

在项目根目录执行以下命令。构建需要 Windows、Go 1.26+、PowerShell 以及 PATH 中的 GNU `windres.exe`（MinGW-w64 / MSYS2）。常规构建直接使用已提交的 `.ico` 图标，不需要安装 Node.js。

```powershell
.\build.ps1
.\scripts\test.ps1
.\scripts\test.ps1 -UI
.\scripts\package-release.ps1 -OutputDirectory .\dist\release
```

- `build.ps1` 调用 `scripts/build.ps1` 编译嵌入版本信息与图标资源的原生 GUI 程序，默认输出 `dist/Minecraft地图备份.exe`（可通过 `-OutputPath` 指定路径）。
- Go 单元测试与静态检查可直接运行 `go test ./...` 与 `go vet ./...`。
- `tests/ui/` 下的窗口与自动备份测试需要在交互式 Windows 桌面运行，并先退出正在运行的 Minecraft 与备份工具；测试数据仅写入被忽略的 `build/` 目录。如需在运行游戏时单独验证自动备份状态机，可编译测试宿主运行：

```powershell
go test -c -o build/MinecraftNativeIntegration.test.exe ./cmd/minecraft-backup
.\tests\ui\automation_ui_test.ps1 -TestHost
```

- 图标矢量源位于 `assets/*.svg`，修改图标后运行 `node scripts/build-icons.cjs`（需安装 `sharp`）重新生成多分辨率 `.ico`。
- `scripts/package-release.ps1` 会执行测试、编译版本化 EXE 与便携 ZIP、回读校验压缩包哈希并生成 `SHA256SUMS.txt`，完成后自动清理临时目录。
