# dev-conventions

**English** | [中文](README.zh-CN.md)

Development conventions for a small team of developers. Each template defines
how developers and AI agents work in a repository and on a machine, so that both
follow the same rules. A template is a directory: copy it into a new repository
and replace its placeholders `{{...}}`.

| Directory | For |
| --- | --- |
| [`template-web-app/`](template-web-app/README.md) | A web application: Python (FastAPI) backend, Vue 3 and TypeScript frontend, i18n, tests, CI, releases |
| [`template-ros-device/`](template-ros-device/README.md) | Software on a robot or device: a FastAPI service on Python 3.8, a ROS 2 workspace, C++, shell scripts and systemd units |

The workflow assumes issue-driven work, with a Developer, a Reviewer and a
Tester for each change (§1 and §4 of `CONTRIBUTING.md` in each template). Change
the workflow if your team works differently.
