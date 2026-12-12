# 安装 Obi Plug Cal

版本为 0.1.0，适用于 Obsidian 桌面端。插件 ID 为 `obi-plug-cal-document`。

1. [下载安装包](https://github.com/Timi-prj/obi-plug-cal/blob/main/obi-plug-cal-document-0.1.0-desktop.zip)并解压。退出 Obsidian，把整个 `obi-plug-cal-document` 文件夹放入目标 Vault 的 `.obsidian/plugins/`。
2. 如需升级，只替换原插件目录中的 `manifest.json`、`main.js` 和 `styles.css`，保留 `data.json`。如果同一 Vault 启用了旧插件 `obi-plug-cal`，先停用旧插件。两个插件的设置独立保存。
3. 重新打开 Obsidian，在「设置 → 第三方插件」启用「Obi Plug Cal」。在插件设置中选择事项文件夹并点「应用」，随后从命令面板执行「打开日程」。

双击事项卡片可在右侧查看和编辑原生笔记。启用并配置事项文件夹后，待办或进行中的事项达到有效截止时刻，插件会将状态写回为已取消。截止时分留空时，插件在截止日结束后取消。启用前建议备份事项目录。

## 校验下载

在下载目录运行下面的命令，将结果与[发布的 SHA-256](https://github.com/Timi-prj/obi-plug-cal/blob/main/obi-plug-cal-document-0.1.0-desktop.zip.sha256)比较。

Windows PowerShell

```powershell
Get-FileHash .\obi-plug-cal-document-0.1.0-desktop.zip -Algorithm SHA256
```

macOS

```sh
shasum -a 256 obi-plug-cal-document-0.1.0-desktop.zip
```
