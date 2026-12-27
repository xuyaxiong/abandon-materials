# Abandon 资料仓

新概念英语第三、四册的精修课文，给个人学习工具 Abandon 用。私有仓，只供自己使用。

## 目录

- `index.json`：书目与已收录课文清单
- `nce3-01/`、`nce4-01/`……：每课一个目录，目录名就是 Abandon 里的 slug
  - `manifest.json`：课文标题、来源、每句和每个子段的文字、译文、起止时间、片段文件
  - `clips/`：句子与子段的 FLAC 片段（16kHz，切点取停顿中点，两端各留约 0.4 秒）

原始 MP3 与 LRC 不进这个仓，留在本机 `~/workspace/abandon/data/sources/<slug>/`。

## 加一课

在 Abandon 仓里精修完（用 `app.ingest` 导入并在 `/listen/<slug>` 过一遍）后导出：

```bash
cd ~/workspace/abandon
uv run python -m app.materials export --slug nce3-01 --repo ~/workspace/abandon-materials
```

## 导入一课

```bash
cd ~/workspace/abandon
uv run python -m app.materials import --lesson ~/workspace/abandon-materials/nce3-01
```

## 说明

音频与课文来源记在各课 `manifest.json` 的 `source` 字段；教材版权归原作者与出版方，本仓仅作个人学习使用。
