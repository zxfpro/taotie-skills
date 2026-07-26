# taotie-skills

opencode agent skills for taotie toolchain.

## 安装

```bash
npx @anthropic-ai/opencode skill install zxfpro/taotie-skills
```

## 可用 Skills

| Skill | 说明 |
|-------|------|
| `taotie-cli` | taotie-cli 命令行工具使用指南：项目/任务/服务器/模板/执行层操作 |
| `taoties-experience` | 饕餮工具链实战经验总纲：核心约定、主要流程、注意事项 |

## 目录结构

```
skills/
├── taotie-cli/
│   └── SKILL.md
└── taoties-experience/
    └── SKILL.md
```

每个 skill 是 `skills/` 下的一个子目录，包含一个 `SKILL.md` 文件。`npx skill install` 会自动扫描 `skills/` 目录并安装所有 skill。

## 使用

安装后，opencode agent 会根据任务自动加载相关 skill。也可以在对话中手动触发：

```
加载 taotie-cli skill，帮我查看当前项目列表
```

## 本地开发

```bash
git clone https://github.com/zxfpro/taotie-skills.git
cd taotie-skills

# 编辑 skill
vim skills/taoties-experience/SKILL.md

# 本地测试安装
npx @anthropic-ai/opencode skill install --path .
```
