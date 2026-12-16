# agent-plugin-public

[English](README.md) · **简体中文**

给 AI 编程助手用的协作规则和 4 个通用 skill，打包成一个插件。内容包括：agent 怎么向你汇报、什么事要先问你，以及怎么排查问题、验证结果和提交代码。规则用中文写成。

## 安装

Claude Code：

```text
/plugin marketplace add Adonis0123/agent-plugin-public
/plugin install adonis-public@adonis-public
```

这样装上的是 skill。插件带不了每次会话都生效的规则；想用规则，就从 [AGENTS.md](AGENTS.md) 里挑需要的，复制到你自己的规则文件。

## 里面有什么

| 内容 | 作用 | 来源 |
| --- | --- | --- |
| [AGENTS.md](AGENTS.md) | 沟通、安全、决策和上下文压缩的规则 | 本仓库 |
| [commit](skills/commit/SKILL.md) | 选对要提交的改动，写 emoji + Conventional Commits 提交信息 | [adonis-skills](https://github.com/Adonis0123/adonis-skills) |
| [shuorenhua](skills/shuorenhua/SKILL.md) | 编辑中英文文稿，去掉 AI 腔和套话 | [MrGeDiao/shuorenhua](https://github.com/MrGeDiao/shuorenhua) |
| [systematic-debugging](skills/systematic-debugging/SKILL.md) | 先找到根因，再提修复方案 | [obra/superpowers](https://github.com/obra/superpowers) |
| [verification-before-completion](skills/verification-before-completion/SKILL.md) | 说「完成」之前必须先有验证证据 | [obra/superpowers](https://github.com/obra/superpowers) |

## 参与改进

本仓库由 [agent-env](https://github.com/Adonis0123/agent-env) 生成，直接改这里会被覆盖。有建议请开 issue，不要提 PR；skill 的改动请提给来源项目。

## 许可

原创内容使用 [MIT](LICENSE)。每个 skill 沿用自己的许可和版权，见各自目录里的 `UPSTREAM-LICENSE`；旁边的 `UPSTREAM.md` 写明来源和是否改过。
