# Themes

这里收录终端工具的 TUI 主题，按工具存放。

| 主题 | 工具 | 外观 |
| --- | --- | --- |
| [opencode-aura](./omo/opencode-aura.json) | OmO / Senpi | 深色 |

## 在 OmO 安装 opencode-aura

在本仓库根目录执行以下命令。`cp -i` 会在覆盖同名主题前询问。

```sh
mkdir -p ~/.omo/agent/themes
cp -i themes/omo/opencode-aura.json ~/.omo/agent/themes/
```

在 `~/.omo/agent/settings.json` 中把 `theme` 设为 `"opencode-aura"`，保留其他设置，然后重新启动 `omo`。需要切回时，恢复 `theme` 原来的值。如果原先没有这个字段，删掉该字段即可。

如果修改过 OmO 的 agent 目录，可以用 `omo config agent-dir --json` 查看实际路径，再使用该路径下的 `themes/` 和 `settings.json`。

## 与 Pi 的关系

主题沿用 Pi Coding Agent 的 JSON 主题格式，使用 `name`、`vars`、`colors` 等字段。文件的 `$schema` 指向 [Senpi 版本的主题规范](https://raw.githubusercontent.com/code-yeongyu/senpi/04f0e914136c48eb8d0584bcc3a799ccda0e323a/packages/coding-agent/src/modes/interactive/theme/theme-schema.json)。

主题包含 Senpi 支持的 `mdBold` 和 `mdItalic`。Pi Coding Agent 1.9.1 的 schema 会拒绝这两个颜色字段，因此该文件原样适用于 OmO / Senpi。参见 [Pi Coding Agent 1.9.1 发布包](https://www.npmjs.com/package/@earendil-works/pi-coding-agent/v/1.9.1)。
