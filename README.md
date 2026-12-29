<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/Oscar-M-Quintana/vision-pipeline-kit"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="Oscar-M-Quintana/vision-pipeline-kit star, fork and clone history" src="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/Oscar-M-Quintana/vision-pipeline-kit"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="Oscar-M-Quintana/vision-pipeline-kit sponsor" src="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/Oscar-M-Quintana/vision-pipeline-kit/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->

<p align="center">
  <img src="docs/assets/cv-deployment-cover.png" alt="Cover for vision-pipeline-kit: computer vision deployment skill for agents" width="100%">
</p>

<h1 align="center">vision-pipeline-kit</h1>

<p align="center">A deployment skill that helps AI agents set up computer vision environments, build dependencies, connect video sources, and deploy services.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/Oscar-M-Quintana/vision-pipeline-kit?style=social" alt="GitHub stars">
  <img src="https://img.shields.io/github/last-commit/Oscar-M-Quintana/vision-pipeline-kit" alt="Last commit">
  <img src="https://img.shields.io/github/issues/Oscar-M-Quintana/vision-pipeline-kit" alt="Open issues">
</p>

---

## Introduction

`vision-pipeline-kit` packages practical computer vision deployment experience as a reusable agent skill, named `$cv-deploy`. The skill guides an agent through the work of getting a vision system running on a real machine: configuring the environment, compiling dependencies, connecting video streams, and packaging or deploying services.

The skill is designed to check the target platform and project constraints first, then read the relevant reference material, choose an approach, and carry out operations within the scope the user has authorized. Historical versions, applicability conditions, and troubleshooting clues are kept together so that an agent can judge whether a given experience fits the current system before generating commands or configuration.

## Table of Contents

- [What it does](#what-it-does)
- [Features](#features)
- [Quick start and installation](#quick-start-and-installation)
- [Usage](#usage)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

## What it does

The skill covers four stages of a deployment, plus supporting services and tools:

| Stage | Typical tasks | Reference guide |
| --- | --- | --- |
| 01 Environment setup | Ubuntu and Jetson, NVIDIA, CUDA, networking, offline installation | [platforms.md](.agents/skills/cv-deploy/references/platforms.md) |
| 02 Dependency builds | OpenCV, Qt, inference frameworks, C++ libraries, Python and ABI | [build.md](.agents/skills/cv-deploy/references/build.md) |
| 03 Video ingest | FFmpeg, GStreamer, RTSP, ONVIF, GB28181 | [video.md](.agents/skills/cv-deploy/references/video.md) |
| 04 Deployment | Shared library and plugin packaging, systemd, Windows services, Docker | [deployment.md](.agents/skills/cv-deploy/references/deployment.md) |
| Supporting services | MySQL, MongoDB, Redis, MinIO, Kafka, Tomcat | [services.md](.agents/skills/cv-deploy/references/services.md) |
| Supporting tools | Ansible, Jenkins, Jitsi, mobile and other tools | [tools.md](.agents/skills/cv-deploy/references/tools.md) |

The reference material covers Ubuntu, CentOS, Windows, macOS, Jetson, Raspberry Pi, and RK3399, along with some supporting tools for Android and iOS. Depth of coverage varies by platform, and the guides state the boundaries of each.

## Features

- **Agent-oriented skill.** The skill is packaged as a `SKILL.md` entry point with an accompanying `agents/openai.yaml`, so compatible agents can load and invoke it.
- **Platform-aware guidance.** The agent is directed to determine the target OS, architecture, and dependency versions before deciding whether a recorded experience applies.
- **Topic reference files.** Deployment knowledge is split into six focused reference documents that can be read offline.
- **Traceable sources.** A [source index](.agents/skills/cv-deploy/references/source-index.md) links to 119 engineering text sources, including original notes, scripts, and configuration files.
- **Scoped execution.** Requests can be limited to planning only, such as generating an offline deployment plan and configuration files without running installation or verification steps.
- **Preserved context.** Historical version combinations are kept as applicability clues rather than as silent defaults. Personal paths, addresses, and credentials from the source material are not used as default configuration.
- **Bilingual project overview.** The project description is available in Chinese and English. The skill body and topic references are currently written in Chinese.

## Quick start and installation

### Using the skill in this repository

The installed skill lives at [`.agents/skills/cv-deploy/`](.agents/skills/cv-deploy/SKILL.md). Open this repository in an agent that reads that directory, then invoke the skill by name.

### Installing the skill into another project

Before installing, check whether `.agents/skills/cv-deploy` already exists in the target project root. If it does, compare it with the source directory `cv-deployment-skills/cv-deploy` and merge changes manually so local edits are kept.

For a first-time install only, run the following from the target project root. Replace the source path with the real location of your clone and keep the double quotes so paths with spaces work.

```sh
mkdir -p .agents/skills &&
    mkdir .agents/skills/cv-deploy &&
    cp -R "/path/to/vision-pipeline-kit/cv-deployment-skills/cv-deploy/." .agents/skills/cv-deploy/
```

If the `cp` step fails, do not simply re-run the block, because the `mkdir` will stop on the directory that already exists. Confirm that `.agents/skills/cv-deploy` was created by this failed first install, move it out of `.agents/skills` to a backup path that does not yet exist, fix the cause of the copy failure, and run the full block again from the project root. If you cannot confirm where the directory came from, use the comparison-and-merge approach described above.

Other agents can use the skill by placing the whole `cv-deploy` directory in their supported skill location, or by reading `SKILL.md` directly. The reference files ship with the skill and can be read offline.

## Usage

Invoke the skill with `$cv-deploy` followed by a task description. Examples taken from the project documentation:

```text
$cv-deploy 根据现有 CMake 配置，在 Ubuntu 上编译项目需要的 OpenCV 和 FFmpeg。
```

```text
$cv-deploy 排查 Jetson 上 RTSP 能连接但不能解码的问题，保留当前 JetPack。
$cv-deploy 用项目的 MSVC 和 Qt kit 编译 Windows 依赖，并整理发布目录。
$cv-deploy 把现有 WVP 和 ZLMediaKit 配置成服务，保留当前端口和数据目录。
$cv-deploy 只生成离线部署方案和配置文件，本次不执行安装或验证。
```

The first example is a build task, the second a troubleshooting task, the third a service configuration task, and the last a planning-only request. The skill description is in Chinese, so prompts in Chinese match the documentation most closely.

When maintaining or extending the skill, keep these points in mind:

- Include the platform, version, observed symptom, and relevant logs in the request. The guides are organized around those details.
- State explicitly when a task should not execute commands, such as planning-only requests.
- Keep existing working configuration (for example, a current JetPack version or port layout) by naming it in the request.

## Project structure

```text
.agents/skills/
├── cv-deploy/                 installed copy of the skill
│   ├── SKILL.md
│   ├── agents/openai.yaml
│   └── references/            platform, build, video, deployment, services, tools, sources
└── canvas-design/             cover design skill, with bundled fonts and their licenses
cv-deployment-skills/
├── README.md                  maintenance notes
└── cv-deploy/                 skill source files and topic references
docs/
├── agents/                    agent configuration notes (domain, issue tracker, triage labels)
├── assets/                    cover image
└── design/                    cover design philosophy and sources
AGENTS.md
README.md
```

The installed copy in `.agents/skills/` and the source copy in `cv-deployment-skills/` must stay in sync. The source directory is where edits are made.

<details>
<summary>Full list of bundled canvas-design fonts</summary>

The `.agents/skills/canvas-design/canvas-fonts/` directory contains font files together with their OFL license notices, including Arsenal SC, Big Shoulders, Boldonse, Bricolage Grotesque, Crimson Pro, DM Mono, Erica One, Geist Mono, Gloock, IBM Plex Mono and Serif, Instrument Sans and Serif, Italiana, JetBrains Mono, Jura, Libre Baskerville, Lora, National Park, Nothing You Could Do, Outfit, Pixelify Sans, Poiret One, Red Hat Mono, Silkscreen, Smooch Sans, Tektur, Work Sans, and Young Serif. Each family ships its own `*-OFL.txt` file alongside the `.ttf` files.

</details>

## Development

There is no build system or package manifest in this repository. Development consists of editing Markdown and skill files, then checking that the installed copy matches the source.

Clone the repository:

```sh
git clone https://github.com/Oscar-M-Quintana/vision-pipeline-kit.git
cd vision-pipeline-kit
```

Edit skill content under `cv-deployment-skills/cv-deploy/`, then compare it with the installed copy:

```sh
diff -r cv-deployment-skills/cv-deploy .agents/skills/cv-deploy
```

Copy the changed files into `.agents/skills/cv-deploy/` so the installed version reflects the update. Keep local changes in the installed copy and merge them back deliberately rather than overwriting them.

Before submitting a change, review the diff and confirm that:

- Reference content still matches the sources listed in `references/source-index.md`.
- No personal paths, addresses, or credentials appear in default configuration.
- Platform-specific guidance states the platform and version it applies to.

The project notes that the current version has been organized and packaged as a skill but has not yet been validated across all platforms. Treat commands from the references as starting points that need verification on the target system.

## Contributing

Contributions are welcome, especially real deployment scenarios that can be turned into reusable guidance. Useful reports include the platform, software versions, the observed symptom, and relevant logs.

To contribute:

```sh
git clone https://github.com/Oscar-M-Quintana/vision-pipeline-kit.git
cd vision-pipeline-kit
git checkout -b my-change
# edit files under cv-deployment-skills/cv-deploy/ and sync .agents/skills/cv-deploy/
git add -A
git commit -m "Describe the change"
git push -u origin my-change
```

Open an issue to report a deployment case or discuss a change: https://github.com/Oscar-M-Quintana/vision-pipeline-kit/issues

## License

No top-level `LICENSE` file is included in this repository, so no license is granted by this README. The bundled `canvas-design` skill ships a `LICENSE.txt`, and each font family under `canvas-fonts/` includes its own SIL Open Font License notice. Check those files for their terms before reuse.

## Provenance and credits

This project is derived from **LMIXR/CV_
