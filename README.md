# Abandon 资料仓

新概念英语第一、二、三、四册共 276 课的精修课文数据，给本地自托管的英语精学工具 Abandon 用：每课有逐句文字、中文译文、每句和每个小段的起止时间与 FLAC 音频片段，可以直接拿来做精听、听写和跟读。第一册收录奇数课（有录音和对话正文的 72 课），第二册 96 课，第三册 60 课，第四册 48 课。

这个仓是 Abandon 的下游数据仓：Abandon 的三阶段流水线把精修好的课文导出到这里，Abandon 从这里的课导入到自己的资料库（公开镜像里已经内置这 276 课）。平时使用 Abandon 不需要单独克隆本仓。

## 配合 Abandon 使用

Abandon 是本地自托管的英语精学工具：装在自己电脑上，数据留在本机，一台电脑可以给几个人各建账号；一篇课文按听写、翻译、背诵、报告四个阶段走完。镜像是公开的，不需要 GitHub 账号，也不用克隆源码仓库；镜像里已经内置这 276 课，启动即可使用。

Mac（终端复制一行）：

```bash
curl -fsSL https://gist.githubusercontent.com/xuyaxiong/9bef71f516eaa206147517373e9d40b1/raw/start.sh | bash
```

Windows（PowerShell 复制一行）：

```powershell
irm https://gist.githubusercontent.com/xuyaxiong/9bef71f516eaa206147517373e9d40b1/raw/start.ps1 | iex
```

完整启动说明见 Gist：<https://gist.github.com/xuyaxiong/9bef71f516eaa206147517373e9d40b1>。

不跑应用也可以直接用数据：`index.json` 是书目和已收录课文清单，每课的 `manifest.json` 里有句子、译文、时间戳和片段路径。

## 目录与数据格式

- `index.json`：书目（`books`）与已收录课文清单（`lessons`）；每课记 `slug`、`book`、`lesson`、`title`、`sentence_count`、`duration_ms`。
- `nce1/`、`nce2/`、`nce3/`、`nce4/`：每册一个目录，下面是每课一个目录；目录名就是 slug，格式 `nce<册>-<课号>`（如 `nce3/nce3-01`）。
  - `manifest.json`：
    - 顶层：`slug`、`book`、`lesson`、`title`、`source`、`duration_ms`、`sentences`
    - 每句（`sentences[]`）：`idx`、`text`、`translation`、`start_ms`、`end_ms`、`clip`、`segments`
    - 每个小段（`segments[]`）：`text`、`translation`、`start_ms`、`end_ms`、`slot_start`、`slot_end`、`clip`
    - 时间单位是毫秒；`clip` 是相对课目录的 FLAC 路径；`slot_start`、`slot_end` 是这个小段在句子听写字符格里的起止槽位。
  - `transcript.txt`：整篇英文原文，一行一句。
  - `clips/`：句子与小段的 FLAC 片段（16kHz）。

原始 MP3 与 LRC 不进这个仓；每课的音频与文本来源记在 `manifest.json` 的 `source` 字段。

## 数据怎么来的

本仓的课文由 Abandon 的三阶段流水线导出：阶段 1 用录音核对课文原文，定下权威英文原文；阶段 2 按原文校准字幕译文；阶段 3 把每个词对齐到录音时间，按标点切句、切小段，生成 FLAC 片段并导出到本仓。流水线在 Abandon 源码仓里，源码暂未公开。

数据是单向的：Abandon 精修后写进本仓；Abandon 从本仓导入课文、构建镜像。加课、改课都在 Abandon 侧做，再导出覆盖本仓。

## 来源与版权

- 音频与 LRC：`tangx/New-Concept-English` 新概念英语各册美音（MP3+LRC）；
- 译文：`magang0425/NCE` 中英对照 LRC；
- 课文原文：第三册用五份公开文本源多数投票定稿（`xushengfeng/rmbw-book`、`DawnEve/IELTS`、`Lovecanon/nce`、`fracicsowang/new_concept_English`、`yangsimin/new-concept-english`）；第一、二、四册由字幕正文行按句合并，再对照公开文本源校正标点与错字。

新概念英语的教材、录音与译文版权归原作者与出版方所有。本仓只作个人学习交流使用，请勿用于商业用途；如权利人认为收录不妥，请联系删除。
