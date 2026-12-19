# 模板：机器人一侧的仓库

**中文** | [English](README.md)

适用于包含机器人 API 服务（较旧系统 Python 上的 FastAPI）、ROS 2 工作空间，
以及运行在机器人上的 shell 脚本和 systemd 单元的仓库。把这个目录复制到新仓库，
替换其中的占位符，并删掉项目用不到的部分。Web 应用的模板是
`../template-web-app/`。

## 里面有什么

| 文件 | 用途 |
| --- | --- |
| `AGENTS.md` | 面向 AI agent 和开发者的规则：怎样思考、界定范围和验证改动（§1 至 §4）、git（§5）、文档（§9）、仓库之外的操作（§10）、在机器人上工作（§11） |
| `CLAUDE.md` | 导入 `AGENTS.md` 的桩文件 |
| `CONTRIBUTING.md` | issue 分流、分支、提交、pull request、bug 文档、评审、按构建戳管理版本 |
| `docs/README.md` | 文档索引 |
| `docs/development/coding-standard.md` | 命名、注释、Python (3.8)、ROS 2、C++、shell、测试、CI、评审清单 |
| `docs/development/ci.md` | CI 任务、路径过滤、超时 |
| `docs/development/bug-doc-template.md`、`bug-doc-example.md` | bug 说明的模板（作为评论发到 issue 上），以及一份用虚构 bug 填写的示例 |
| `.github/ISSUE_TEMPLATE/` | bug 报告和功能请求模板 |

这些文件按章节编号互相引用。删除或重新编号某一章之前，先搜索对它的引用。

## 怎样填写

1. 用 `grep -rn '{{' .` 找出占位符。占位符是双花括号里的文字 `{{...}}`，
   内容可以是一个名称、带说明的名称，或一个短语。替换时连同花括号一起替换。
2. 如果 AGENTS.md 的 §8（superpowers）不适用，就删掉它。如果项目没有同级仓库
   （即另一个含有类似机器人侧代码的仓库），就删掉 AGENTS.md §2 里的
   “Reuse before you write” 一段。
3. 添加 `.github/workflows/ci.yml`、各组件的 README，以及占位符所指的文档
   （机器人安装指南、架构文档）。

## 与 template-web-app 的区别

- 运行环境是较旧的系统 Python (3.8) 和某个 ROS 2 发行版（例如 Foxy）。由此产生的
  类型注解和发行版注意事项写在 AGENTS.md §1、§6 和 coding-standard.md §2 里。
- §10 和 §11 针对实体机器人：移动它、音量上限，以及重启持有 ROS 栈的服务。
- 没有版本文件。发版时给仓库打 tag，正在运行的构建由 API 报告的构建戳标识
  （CONTRIBUTING.md §6）。
- 没有前端、i18n 和后端 API 文档，这些属于 Web 应用仓库。
- 各部分的文档是组件 README 和架构文档，AGENTS.md 里的表格链接到它们。

## 开发规范

[AGENTS.md](AGENTS.md) 规定了 agent 和开发者要遵守的规则，其中 §1 至 §4 以
[Claude Code Guidelines](https://github.com/multica-ai/andrej-karpathy-skills)
为基础（这套准则用于减少 LLM 的代码编写错误），并按模板里的编码规范做了修改。[CONTRIBUTING.md](CONTRIBUTING.md) 规定了 issue、
分支和 pull request 的流程，
[docs/development/coding-standard.md](docs/development/coding-standard.md)
是编码规范。模板规定了以下约定，它们没有需要填写的占位符：

- 项目使用 GitHub 和 `gh` 命令行，默认分支是 `main`。
- agent 在 `.claude/worktrees/` 下的 git worktree 里工作。未经 the developer 批准，
  不提交、不推送、不开 PR、不建 issue。
- 提交信息遵循 Conventional Commits。每个分支关联各自的 issue，提交页脚写
  `Fixes #<n>`。
- 注释、标识符和提交信息用英文。文档文件名用 `kebab-case`，放在 `docs/` 下。
- 在 AGENTS.md 里，*the developer* 指当前会话里和 agent 一起工作的人，所有批准
  都由他们给出。

<details>
<summary>📖 注释和测试规则的出处</summary>

[coding-standard.md §4](docs/development/coding-standard.md#4-comments-and-docstrings) 中的注释规则和 [§9](docs/development/coding-standard.md#9-tests) 中的测试规则参考了以下来源：

| 规则 | 出处 |
| --- | --- |
| 写长注释之前，先试试改个更清楚的名字或拆小函数 | Google, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)；Ellen Spertus, [Best practices for writing code comments](https://stackoverflow.blog/2021/12/23/best-practices-for-writing-code-comments/)，Stack Overflow Blog，2021 |
| 函数体内的注释要短 | [Linux kernel coding style](https://www.kernel.org/doc/html/latest/process/coding-style.html)，§8 |
| 注释用完整的句子 | [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)，§3.8.6 |
| 注释只写核对过的内容 | Kang、Milliken、Yoo，[Identifying Inaccurate Descriptions in LLM-generated Code Comments via Test Execution](https://arxiv.org/abs/2406.14836)，2024：表现最好的模型写的注释中，约五分之一含有不准确的陈述 |
| 期望值写成字面值，并且根据预期行为来定 | [Software Engineering at Google，第 12 章](https://abseil.io/resources/swe-book/html/ch12.html)，"Don't Put Logic in Tests"；Konstantinou、Degiovanni、Papadakis，[Can we find bugs using LLM-generated oracles?](https://arxiv.org/abs/2410.21136)，2024：LLM 生成的测试主要反映程序的实际行为 |
| 通过公共 API 测试；行为没变、重构后却失败的测试要重写 | [Software Engineering at Google，第 12 章](https://abseil.io/resources/swe-book/html/ch12.html)，"Test via Public APIs"、"Test State, Not Interactions"、"Strive for Unchanging Tests" |
| 优先用真实代码，其次用 fake，只在边界上 mock | [Software Engineering at Google，第 13 章](https://abseil.io/resources/swe-book/html/ch13.html)，"Prefer Realism Over Isolation" |
| 自动化测试要确定、相互隔离，不用固定时长的 sleep；flaky 测试要修好 | Martin Fowler, [Eradicating Non-Determinism in Tests](https://martinfowler.com/articles/nonDeterminism.html)，2011；[Software Engineering at Google，第 11 章](https://abseil.io/resources/swe-book/html/ch11.html)，测试规模和 flaky 测试部分 |

以上来源都没有规定注释的行数。
函数体内的注释最多 3 行，记录代码无法体现的约束时最多 8 行，
这两个上限是本项目自己定的。
表中没有列出的规则，也是本项目自己定的。

</details>

## 省略了什么

模板省略了只有某一个机器人才需要的内容：架构、安装和运维文档，行为树文档，
标定文档，以及 AGENTS.md §10 中机器人专属的硬件、网络和隧道细节。
