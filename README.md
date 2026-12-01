# swissknife

A Swiss Army knife of everyday Agent Skills for coding assistants.

One compact kit, many small tools, kept where you can reach them. This repository is a personal collection of Agent Skills: `SKILL.md` packs for assistants such as Cursor, Codex, and Claude.

Skills are added under `skills/`, one folder at a time. Aside from a template that shows the file shape, the collection is empty.

## Layout

```
.
├── README.md
├── .gitignore
└── skills/
    ├── README.md
    └── _template/
        └── SKILL.md
```

One skill is one folder:

```
skills/<skill-name>/SKILL.md
```

Other files in that folder (notes, scripts, examples) are optional. Assistants read `name` and `description` up front, and read the body and extra files when the skill applies. That is progressive disclosure: keep the trigger short, and keep the rest on demand.

`skills/_template/` shows the expected file shape. Install a skill only after you have replaced the template text.

## Add a skill

1. Copy `skills/_template/` to `skills/<skill-name>/`. Use a short lowercase name with hyphens, and use that same string as `name` in the frontmatter.
2. Edit `SKILL.md`. The frontmatter is required:

   ```yaml
   ---
   name: skill-name
   description: What it does and when to use it, in one or two sentences.
   ---
   ```

   `description` is the always-loaded trigger. Say which task should bring the skill in. Keep it short. Put the steps in the body.
3. Put anything long in the same folder, so it stays out of the trigger.
4. Remove the template notes before you install the folder.

## Install

Copy or symlink one skill folder into the assistant's skills directory. A symlink keeps this repository as the copy you edit.

Cursor (`~/.cursor/skills`):

```bash
mkdir -p ~/.cursor/skills
ln -s /path/to/swissknife/skills/<skill-name> ~/.cursor/skills/<skill-name>
```

Codex (`~/.codex/skills`):

```bash
mkdir -p ~/.codex/skills
ln -s /path/to/swissknife/skills/<skill-name> ~/.codex/skills/<skill-name>
```

A copy pins a snapshot:

```bash
cp -R skills/<skill-name> ~/.cursor/skills/<skill-name>
```

The same `SKILL.md` format works in other assistants that support Agent Skills. Place the folder where that assistant loads skills.

## What belongs here

This is a curated kit. Add a third-party skill only when its license allows redistribution, and keep attribution (author, source, and license) next to the skill.

---

# swissknife（中文）

给编程助手用的日常 Agent Skills，取意瑞士军刀：一把小刀，多件常用工具，需要时就在手边。

这里收录个人整理的 Agent Skills，也就是 Cursor、Codex、Claude 等助手可以加载的 `SKILL.md` 技能包。

技能放在 `skills/` 下，一次一个目录。除了用来示范文件形态的模板，目前没有已收录的技能。

## 目录

```
.
├── README.md
├── .gitignore
└── skills/
    ├── README.md
    └── _template/
        └── SKILL.md
```

一个技能对应一个目录：

```
skills/<skill-name>/SKILL.md
```

同目录里的其他文件（笔记、脚本、示例）可选。助手先读 frontmatter 里的 `name` 和 `description`，正文和附属文件等到技能被用到时再读。这就是渐进式披露：触发条件写短，其余内容按需加载。

`skills/_template/` 只示范应有的文件形态。替换掉模板文字之后，再安装该技能。

## 添加技能

1. 把 `skills/_template/` 复制为 `skills/<skill-name>/`。目录名用小写和短横线，并与 frontmatter 里的 `name` 相同。
2. 修改 `SKILL.md`。frontmatter 必填：

   ```yaml
   ---
   name: skill-name
   description: 用一两句话写清它做什么、什么时候该用。
   ---
   ```

   `description` 是始终加载的触发条件。写明哪类任务该启用这个技能，保持简短。步骤放在正文里。
3. 较长的材料放在同一目录，不要写进触发条件。
4. 安装该目录之前，删掉模板里的占位说明。

## 安装

把一个技能目录复制或软链接到助手的 skills 目录。用软链接时，改动以本仓库为准。

Cursor（`~/.cursor/skills`）：

```bash
mkdir -p ~/.cursor/skills
ln -s /path/to/swissknife/skills/<skill-name> ~/.cursor/skills/<skill-name>
```

Codex（`~/.codex/skills`）：

```bash
mkdir -p ~/.codex/skills
ln -s /path/to/swissknife/skills/<skill-name> ~/.codex/skills/<skill-name>
```

想固定某一份副本时，直接复制：

```bash
cp -R skills/<skill-name> ~/.cursor/skills/<skill-name>
```

其他支持 Agent Skills 的助手使用同一份 `SKILL.md` 格式。把目录放到该助手加载技能的位置即可。

## 收录范围

这是经过挑选的一套工具。第三方技能仅在其许可证允许再分发时加入，并在技能旁边保留署名（作者、来源、许可证）。
