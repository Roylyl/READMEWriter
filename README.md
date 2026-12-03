<p align="center"><img src="assets/logo.svg" width="104" height="104" alt="READMEWriter项目图标"></p>

<h1 align="center">READMEWriter</h1>

<p align="center">用Codex编写和整理项目README，写清项目用途、安装步骤和主要功能。</p>

<p align="center">
  <a href="VERSION"><img src="https://img.shields.io/badge/source-1.0.0-2563eb?style=flat-square" alt="源码版本1.0.0"></a>
  <a href="#使用条件"><img src="https://img.shields.io/badge/platform-macOS%2FLinux%2FWindows-555555?style=flat-square" alt="安装平台：macOS/Linux/Windows"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/type-Codex%20Skill-555555?style=flat-square" alt="Codex技能"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-2563eb?style=flat-square" alt="GPL-3.0-only许可证"></a>
  <a href="https://github.com/Roylyl/READMEWriter/archive/refs/heads/main.zip"><img src="https://img.shields.io/badge/download-Source%20ZIP-2563eb?style=flat-square" alt="下载main分支源码ZIP"></a>
</p>

<p align="center">
  <a href="#自定义"><img src="https://img.shields.io/badge/language-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-555555?style=flat-square" alt="默认写作语言：简体中文"></a>
  <a href="references/linting.md"><img src="https://img.shields.io/badge/linter-Python%203.9%2B-555555?style=flat-square" alt="可选校验器：Python 3.9及以上"></a>
  <a href="https://github.com/Roylyl/READMEWriter/stargazers"><img src="https://img.shields.io/github/stars/Roylyl/READMEWriter?style=flat-square&amp;label=stars&amp;color=2563eb" alt="GitHub Star数"></a>
  <a href="https://github.com/Roylyl/READMEWriter/forks"><img src="https://img.shields.io/github/forks/Roylyl/READMEWriter?style=flat-square&amp;label=forks&amp;color=555555" alt="GitHub Fork数"></a>
  <a href="https://github.com/Roylyl/READMEWriter/issues"><img src="https://img.shields.io/github/issues/Roylyl/READMEWriter?style=flat-square&amp;label=issues&amp;color=555555" alt="开放Issue数"></a>
  <a href="https://github.com/Roylyl/READMEWriter/pulls"><img src="https://img.shields.io/github/issues-pr/Roylyl/READMEWriter?style=flat-square&amp;label=pull%20requests&amp;color=555555" alt="开放Pull Request数"></a>
  <a href="https://github.com/Roylyl/READMEWriter/commits/main/"><img src="https://img.shields.io/github/last-commit/Roylyl/READMEWriter/main?style=flat-square&amp;label=last%20commit&amp;color=555555" alt="main分支最近提交时间"></a>
</p>

<p align="center">
  <a href="#快速入门">快速入门</a> ·
  <a href="#主要功能">主要功能</a> ·
  <a href="#使用示例">使用示例</a> ·
  <a href="#自定义">自定义</a> ·
  <a href="#版本与反馈">版本与反馈</a> ·
  <a href="#许可证">许可证</a>
</p>

<p align="center"><a href="https://github.com/Roylyl/READMEWriter/archive/refs/heads/main.zip">下载源码</a> · <a href="#安装">安装技能</a> · <a href="https://github.com/Roylyl/READMEWriter/issues">反馈问题</a></p>

READMEWriter根据仓库已有配置、命令和项目素材，为新项目编写README，也可以整理旧文档或统一多个仓库的写法。适用于应用、CLI、库、浏览器扩展、硬件工程和技能包等项目。

## 快速入门

### 使用条件

需要能加载本地技能的Codex环境。下方提供macOS/Linux和Windows的安装命令。使用技能无需构建；只有单独运行[离线校验器](references/linting.md)时才需要Python 3.9及以上。

### 安装

[下载源码ZIP](https://github.com/Roylyl/READMEWriter/archive/refs/heads/main.zip)并解压，或用Git克隆：

```sh
git clone https://github.com/Roylyl/READMEWriter.git
cd READMEWriter
```

手动安装时，将`SKILL.md`、`VERSION`、`LICENSE`、`OUTPUT-LICENSING.md`、`agents/`、`references/`和`scripts/`复制到下表的目标位置。

| 系统 | 默认安装位置 |
| --- | --- |
| macOS/Linux | `~/.codex/skills/readme-writer/` |
| Windows | `%USERPROFILE%\.codex\skills\readme-writer\` |

设置了`CODEX_HOME`时，使用该目录下的`skills/readme-writer/`。也可在解压或克隆后的项目根目录运行下方命令。更新会覆盖同名文件，有定制内容请先备份。

<details>
<summary>macOS/Linux</summary>

```sh
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/readme-writer"
mkdir -p "$skill_dir"
cp SKILL.md VERSION LICENSE OUTPUT-LICENSING.md "$skill_dir/"
cp -R agents references scripts "$skill_dir/"
```

</details>

<details>
<summary>Windows PowerShell</summary>

```powershell
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skillDir = Join-Path $codexRoot 'skills/readme-writer'
New-Item -ItemType Directory -Path $skillDir -Force | Out-Null
foreach ($entry in @('SKILL.md', 'VERSION', 'LICENSE', 'OUTPUT-LICENSING.md', 'agents', 'references', 'scripts')) {
    Copy-Item -LiteralPath $entry -Destination $skillDir -Recurse -Force
}
```

</details>

### 开始使用

用Codex打开目标项目，发送：

```text
使用$readme-writer优化当前项目的README。
面向第一次接触项目的读者，介绍项目用途、主要功能和快速入门，
复用已有图标与截图，补齐适用的徽标和导航。
```

## 主要功能

| 功能 | 实际用途 |
| --- | --- |
| 编写新README | 从仓库资料提炼用途与功能，整理获取、安装和首次使用步骤。 |
| 重构已有README | 把常用入口移到前面，合并重复内容，将细节链接到现有文档。 |
| 统一项目展示 | 使用真实项目图标和截图，整理版本、平台、许可、下载等徽标与导航。 |
| 按项目类型选材 | 参考15类项目的写作要点，例如为CLI提供最简命令，为固件列出工具链和板型。 |
| 检查本地文档 | 按需运行离线校验器，检查链接、图片路径、标题锚点和徽标对应的仓库。 |

## 使用示例

只整理首屏时，可以缩小修改范围：

```text
使用$readme-writer只优化README首屏。
保留现有Logo，统一徽标样式，核对版本、平台和下载入口，正文不动。
```

统一多个仓库时，可以明确共同规则：

```text
使用$readme-writer统一这些项目的README风格。
都用简体中文，快速入门靠前，保留每个项目实际的安装方式和功能差异。
```

## 自定义

临时调整时，在提示词里指定受众、语言、篇幅和要保留的内容。长期调整可修改技能目录内的对应文件：

| 文件 | 适合调整的内容 |
| --- | --- |
| [SKILL.md](SKILL.md) | 写作重点与工作方式 |
| [写作规范](references/writing-guide.md) | 结构、语言和快速入门 |
| [视觉规范](references/visual-guide.md) | 图标、徽标、导航和截图 |
| [项目分类](references/project-profiles.md) | 不同类型项目的选材建议 |

## 版本与反馈

当前源码版本见[VERSION](VERSION)。遇到安装、调用或排版问题，可通过[GitHub Issues](https://github.com/Roylyl/READMEWriter/issues)反馈，并附上系统、技能版本和复现步骤。

## 许可证

READMEWriter技能包采用[GPL-3.0-only](LICENSE)。Copyright © 2026 Roylyl。

使用READMEWriter编写或改写README，不会仅因此要求你的项目或README采用GPL。生成内容以实际纳入的内容及项目授权为准。详见[生成内容许可政策](OUTPUT-LICENSING.md)。
