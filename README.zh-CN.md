# dev-conventions

**中文** | [English](README.md)

面向小型开发团队的开发规范。每个模板规定开发者和 AI agent 在仓库里、在机器上
怎样工作，让两者遵守同一套规则。模板是一个目录：复制到新仓库后，替换其中的
占位符 `{{...}}`。

| 目录 | 适用于 |
| --- | --- |
| [`template-web-app/`](template-web-app/README.zh-CN.md) | Web 应用：Python (FastAPI) 后端、Vue 3 与 TypeScript 前端、i18n、测试、CI、发版 |
| [`template-ros-device/`](template-ros-device/README.zh-CN.md) | 机器人或设备上的软件：Python 3.8 的 FastAPI 服务、ROS 2 工作空间、C++、shell 脚本和 systemd 单元 |

工作流程假定每个变更由 issue 驱动，并有 Developer、Reviewer 和 Tester 三个角色
（见每个模板中 `CONTRIBUTING.md` 的 §1 和 §4）。团队的做法不同时，请调整这套流程。
