# Geek Hactool GUI

基于 [capibawa/hactool-gui](https://github.com/capibawa/hactool-gui) 的中文定制分支。使用 Rust + GPUI，hactool 编译进程序，Windows 发布物为单文件 EXE。

## 当前功能

- 拖放、浏览或粘贴 XCI / NSP / NCA 等文件路径。
- 自动识别常见文件类型，也可在 Options 中手动指定。
- Inspect 查看 NCA 元数据、Title ID、内容类型、分区信息及完整日志。
- Extract 提取容器内容；对 NCA 可分别输出 ExeFS 与 RomFS。
- 设置并记住自己的 `prod.keys` 路径；支持相邻 Ticket 的 title key 辅助读取。
- 日志、错误信息、部分提取结果和停止操作沿用上游实现。

## 下载

在本仓库 GitHub Actions 的 **build** 工作流中下载 Windows x64 Artifact：  
[Actions 构建记录](https://github.com/GeekGeniusSheldon/hactool-gui/actions/workflows/build.yml)

压缩包内包含 `hactool-gui.exe`。首次运行时 Windows SmartScreen 可能提示未知发布者。

## ReTri 文件准备

ReTri 的游戏文件目录要求包含 `exefs` 和 `romfs` 两个子目录。推荐流程：

1. 先对自己的 XCI 执行 Inspect，确认识别到 XCI。
2. 对 XCI 执行 Extract，得到容器内的 NCA 文件。
3. 逐个 Inspect NCA，找到 **Content Type: Program** 的 NCA（不要把 Meta、Control 或 Data NCA 当成主程序）。
4. 对 Program NCA 执行 Extract。
5. 确认输出目录中实际生成了 `exefs` 和 `romfs`，再在 ReTri 中选择这个输出目录。

更完整说明见 [ReTri 提取指南](docs/retri-extraction-zh-CN.md)。

## 密钥与兼容性说明

- 本程序不附带、不生成任何 Switch 密钥。请使用你从自己设备合法导出的密钥文件。
- 能读取 NCA 头部不等于已经解密 NCA 内容；请检查 Inspect / Extract 的完整日志和输出目录。
- 此分支目前沿用上游仓库捆绑的 SciresM hactool 子模块。GUI 本身不会让旧版 hactool 自动获得新主密钥修订版或新加密格式的支持。遇到 `Failed to match key`、解密失败或空 ExeFS/RomFS 时，不要把结果当作成功提取。
- 不要公开分享 `prod.keys`、title key 或包含密钥的日志。

## 构建

需要 Rust stable、MSVC C/C++ Build Tools 和 Git：

```powershell
git clone --recursive https://github.com/GeekGeniusSheldon/hactool-gui.git
cd hactool-gui
cargo build --profile dist --locked
```

CI 会分别构建 Windows x64、macOS ARM64 和 Linux x64。

## 上游与许可

本项目基于 [capibawa/hactool-gui](https://github.com/capibawa/hactool-gui)，其核心 GUI 和 hactool 集成保持上游架构。遵循原项目 MIT / Apache-2.0 双许可证；捆绑的 hactool 及依赖组件遵循各自许可证，详见 `THIRD_PARTY_LICENSES`。
