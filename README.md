# Abandon 资料仓

新概念英语第一、二、三、四册的精修课文，给个人学习工具 Abandon 用。私有仓，只供自己使用。第一册收录奇数课（有录音和对话正文的 72 课），第二册 96 课，第三册 60 课，第四册 48 课。

## 目录

- `index.json`：书目与已收录课文清单
- `nce1/`、`nce2/`、`nce3/`、`nce4/`：每册一个目录，下面是每课一个目录（如 `nce3/nce3-01/`），课目录名就是 Abandon 里的 slug
  - `manifest.json`：课文标题、来源、每句和每个子段的文字、译文、起止时间、片段文件
  - `transcript.txt`：精调后的整篇课文英文原文，一行一句
  - `clips/`：句子与子段的 FLAC 片段（16kHz；句子两端各留约 0.4 秒，相邻片段重叠取中点）

原始 MP3 与 LRC 不进这个仓，留在本机 `~/workspace/abandon/data/sources/<slug>/`。

## 加一课

在 Abandon 仓里用三阶段流水线精修完（并在 `/listen/<slug>` 过一遍）后导出：

```bash
cd ~/workspace/abandon
uv run python -m app.refine --slug nce3-01 --repo ~/workspace/abandon-materials
```

## 导入一课

```bash
cd ~/workspace/abandon
uv run python -m app.materials import --lesson ~/workspace/abandon-materials/nce3/nce3-01
```

导入会校验 `transcript.txt` 与 `manifest.json` 的句子一致。

## 说明

音频与课文来源记在各课 `manifest.json` 的 `source` 字段；教材版权归原作者与出版方，本仓仅作个人学习使用。
