# ReTri 游戏文件提取指南

ReTri 需要的是一个游戏文件目录，目录内直接包含：

- `exefs/`：主程序及 ExeFS 文件
- `romfs/`：游戏资源文件

## 从 XCI 开始

1. 在 Geek Hactool GUI 中打开 XCI，点 Inspect。
2. 确认日志识别到 XCI 容器。
3. 点 Extract，将 XCI 内部内容提取到输出目录。
4. 在输出目录中找到各个 NCA 文件。

## 找到 Program NCA

逐个对 NCA 执行 Inspect，查看输出中的 `Content Type`：

- `Program`：主程序内容，优先选择它进行 ExeFS / RomFS 提取。
- `Meta`：元数据清单，不是游戏主程序。
- `Control`：图标、控制信息等。
- `Data`：数据内容，不应误当作主程序。

同时核对 Title ID，确保它对应目标游戏。若有多个版本，先确认版本来源，避免把不同版本的文件混在一起。

## 提取并交给 ReTri

对确认的 Program NCA 点 Extract。该程序对 NCA 的提取目标是输出目录下的 `exefs/` 和 `romfs/`。

提取后检查：

1. `exefs/` 中是否有实际文件（例如 main）。
2. `romfs/` 中是否有实际文件/目录。
3. 日志中是否出现密钥匹配、解密、哈希或读取错误。
4. 输出不是空目录，且来自同一游戏版本。

最后在 ReTri 的 Game files folder 中选择同时包含 `exefs` 与 `romfs` 的那个目录，不要选择外层 XCI 容器输出目录，也不要选择单独的 NCA 文件。

## 重要排错

如果日志提示 `Failed to match key`、NCA section 无法解密，或输出只有空目录，说明提取并未完成。NCA 头部显示 `NCA3`、Title ID 或 `Content Type`，只能证明头部可读，不能证明内容已解密。

本工具不会生成、下载或绕过密钥。请检查你自己的密钥导出是否完整、是否与设备/游戏版本相符；不要把密钥内容发给他人。
