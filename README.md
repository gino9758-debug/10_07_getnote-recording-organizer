# getnote-recording-organizer

录音笔记整理 - 10_07_getnote-recording-organizer（得到笔记录音按场景分类归档）

## 这个技能做什么

整理「得到笔记」中进入的录音笔记。用户说"整理录音""录音分类""把录音归档到知识库""批量整理录音笔记"，或定时任务触发检查新录音时使用。按「场景大类 + 主题细分」规则把录音分类归档到对应知识库/子文件夹，并输出结构化的整理清单。也适用于回答"某段录音应该放在哪个知识库"。

## 安装

把本仓库整个目录放进你的 agent 技能目录（agent 读取 `SKILL.md` 的目录）：

```
<你的技能目录>/
└── getnote-recording-organizer/
    ├── SKILL.md
    └── ...
```

常见位置：Claude Code 的 `~/.claude/skills/`，豆包 Agent 模式的 `.user_skills/`。放好后重开一轮对话即可被识别。

## 目录结构

```
getnote-recording-organizer/
  ├── references/
  │   └── classification-rules.md
  ├── .gitignore
  ├── LICENSE
  ├── README.md
  ├── SKILL.md
  └── repo-name.txt
```

## 说明

- `references/`：细则与模板，`SKILL.md` 会按需引用。

## 使用

不需要记命令：在对话里描述任务，agent 命中 `SKILL.md` 里的触发条件后会自动按其中流程执行。
也可以直接点名使用本技能。

## 许可

MIT
