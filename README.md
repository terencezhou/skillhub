# 🧰 私人 SkillHub

A股产业分析相关 Claude Code Skill 仓库。

## 收录 Skill

| Skill | 触发词 | 说明 |
|-------|--------|------|
| `company-brief` | `A股公司简报：XXXX` | 单公司深度分析（含差距分析/情绪题材校准） |
| `industry-brief` | `A股产业简报：XXX` | 产业链全景分析（8-20 家公司分赛道对标） |

## 安装方式

```bash
# 复制到 Claude Code skills 目录
cp -r company-brief ~/.claude/skills/
cp -r industry-brief ~/.claude/skills/
```

## 目录结构

```
skillhub/
├── README.md
├── company-brief/
│   └── SKILL.md          # 公司简报 Skill（~18KB）
└── industry-brief/
    └── SKILL.md          # 产业简报 Skill（~12KB）
```
