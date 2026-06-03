# 金字塔原理 · Claude Skill（pyramid-principle）

一个用于 [Claude Code](https://claude.com/claude-code) 的写作与表达教练 skill。它把芭芭拉·明托《金字塔原理》(The Pyramid Principle) 的方法落成一套**能被 AI 自动召回**的助手：当你写报告、汇报、邮件、方案、PPT、述职、总结，或单纯抱怨"逻辑乱、说不清楚、不知从哪写起"时，它会先帮你把内容搭成**结论先行、自上而下、归类分组、逻辑递进**的金字塔，再落文字。

## 它能做什么

- **搭金字塔**：下笔前先定中心思想 + 关键句要点 + 序言，再展开——让读者先拿到结论。
- **序言 SCQA**：情境(Situation) → 冲突(Complication) → 疑问(Question) → 答案(Answer)，用讲故事引出主题。
- **纵向 + 横向**：纵向疑问-回答对话吸住注意力；横向按 **MECE**（相互独立、完全穷尽）分组，演绎或归纳二选一。
- **诊断器**：扫一段草稿，揪出"缺乏思想"的空句（"存在3个问题"）、结论埋在后面、分组不 MECE、序言塞了读者未知信息。
- **难局子流程**：界定问题(R1→R2)、诊断框架/逻辑树、PPT/口头汇报。

## 设计取向

- **先结构后文采**：骨架不对，文笔再好也救不了。永远先搭金字塔，再谈措辞。
- **逼出实质**：拒绝"有几个问题/几点建议"这种空句，追问到要点有思想为止。
- **场景分流**：要进流转的正式件走完整流程；随手短邮件只借"结论先行 + 归类"两条，不硬套。

## 安装

直接 clone 到你的 Claude 个人 skills 目录（**目标文件夹名必须是 `pyramid-principle`**）：

```bash
git clone https://github.com/gusujushi/gusujushi-pyramid-principle.git ~/.claude/skills/pyramid-principle
```

之后在 Claude Code 里，写报告/汇报/搭框架的对话会自动召回本 skill；也可手动用 `/pyramid-principle` 触发。

## 更新 / 贡献

仓库即 skill 本体——`~/.claude/skills/pyramid-principle/` 本身就是一个 clone。改完 `SKILL.md` 后一条命令推送：

```bash
cd ~/.claude/skills/pyramid-principle
./sync.sh "说明你改了什么"     # = git add + commit + push
```

## 许可证

代码与文档以 [MIT License](./LICENSE) 开源。

## 声明

本项目是一个**独立的学习与实践工具**，对《金字塔原理》方法做了提炼与再组织，不含原书大段原文。

"Minto Pyramid Principle" / "Pyramid Principle" 相关名称及方法归属芭芭拉·明托（Barbara Minto）及 Minto Books International。**本项目与明托本人、Minto Books International 及任何官方机构均无隶属、合作或背书关系。** 如需系统学习，请阅读原著。
