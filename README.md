<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Seungwoo Lee — AI-native engineer. From research to real-world systems. Co-founder at SECA, Seoul." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/seungwoo-dale-lee/">LinkedIn</a> &nbsp;&nbsp;
  <a href="mailto:lifrary2050@gmail.com">Email</a> &nbsp;&nbsp;
  <a href="https://github.com/lifrary/agent-tree">agent-tree</a> &nbsp;&nbsp;
  <a href="#open-source-contributions">Open source contributions</a>
</p>

## Hi, I'm Seungwoo (Dale) Lee

I'm an AI engineer and **co-founder of SECA**, a Seoul-based startup spun out of LG Electronics. At SECA, I build AI products for people working with complex hardware data. I design the data pipelines, integrate models, and evaluate how well they work in practice.

When a coding agent stops halfway through a task, I want to know what changed, where the tokens went, and where to pick up the work. That's why I built [agent-tree](https://github.com/lifrary/agent-tree).

Before SECA, I worked at **LG Electronics AI LAB** and **NAVER** and did research at **Seoul National University**. I'm also interested in quantitative research and systematic experimentation.

## Selected work

### [agent-tree](https://github.com/lifrary/agent-tree)

[![npm](https://img.shields.io/npm/v/@seungwoolee/agent-tree.svg?color=cb3837&label=npm)](https://www.npmjs.com/package/@seungwoolee/agent-tree)
[![GitHub stars](https://img.shields.io/github/stars/lifrary/agent-tree?style=flat&logo=github&label=stars)](https://github.com/lifrary/agent-tree/stargazers)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://github.com/lifrary/agent-tree/blob/main/LICENSE)

**Search Claude Code and Codex sessions, compare steps, and resume from the point you choose.**

agent-tree turns local session logs into a numbered tree. Each prompt expands into the files the agent read, the edits it made, and the commands it ran. Pick a step to generate a prompt that continues the work in a fresh session or tries a different approach.

<p align="center">
  <a href="https://github.com/lifrary/agent-tree">
    <img src="https://raw.githubusercontent.com/lifrary/agent-tree/main/docs/demo.svg" width="760" alt="agent-tree printing a Claude Code session as a numbered tree with two starred resume points" />
  </a>
</p>

```bash
npm install -g @seungwoolee/agent-tree
agent-tree --search redis     # Find past sessions that mention Redis
agent-tree --list --usage     # See token usage by step in the latest session
agent-tree --diff 7 12        # Compare two steps in that session
```

You can also [use it inside Claude Code](https://github.com/lifrary/agent-tree#use-it-inside-claude-code) through the MCP plugin. [Release notes](https://github.com/lifrary/agent-tree/releases/latest) | [Issues and ideas](https://github.com/lifrary/agent-tree/issues)

## Open source contributions

I've contributed **41 changes to 14 projects** with over **240,000 GitHub stars** combined. Most of my fixes start with a problem I hit myself: a process that won't exit, a session that loses its history, or a command that reports success when a write failed.

| Project | Changes | Selected fixes |
| :--- | ---: | :--- |
| [**oh-my-openagent**](https://github.com/code-yeongyu/oh-my-openagent)<br>![oh-my-openagent stars](https://img.shields.io/github/stars/code-yeongyu/oh-my-openagent?style=flat&logo=github&color=e3b341) | 1 | Closed stdin on idle timeout so abandoned MCP servers can exit. [#6548](https://github.com/code-yeongyu/oh-my-openagent/pull/6548) |
| [**oh-my-claudecode**](https://github.com/Yeachan-Heo/oh-my-claudecode)<br>![oh-my-claudecode stars](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-claudecode?style=flat&logo=github&color=e3b341) | 9 | Unified eight process checks so a permission error no longer makes a running process look dead. Removed a five-second delay on CLI exit. [#1843](https://github.com/Yeachan-Heo/oh-my-claudecode/pull/1843) [#2774](https://github.com/Yeachan-Heo/oh-my-claudecode/pull/2774) |
| [**oh-my-codex**](https://github.com/Yeachan-Heo/oh-my-codex)<br>![oh-my-codex stars](https://img.shields.io/github/stars/Yeachan-Heo/oh-my-codex?style=flat&logo=github&color=e3b341) | 6 | Stopped orphaned Codex processes after tmux exits, kept the dispatch loop alive through partial writes, and surfaced failed state saves. [#1605](https://github.com/Yeachan-Heo/oh-my-codex/pull/1605) [#1918](https://github.com/Yeachan-Heo/oh-my-codex/pull/1918) [#1295](https://github.com/Yeachan-Heo/oh-my-codex/pull/1295) |
| [**cmux**](https://github.com/manaflow-ai/cmux)<br>![cmux stars](https://img.shields.io/github/stars/manaflow-ai/cmux?style=flat&logo=github&color=e3b341) | 1 | Replaced force unwraps in file writes with nonoptional UTF-8 conversions. [#1834](https://github.com/manaflow-ai/cmux/pull/1834) |
| [**openworker**](https://github.com/andrewyng/openworker)<br>![openworker stars](https://img.shields.io/github/stars/andrewyng/openworker?style=flat&logo=github&color=e3b341) | 1 | Made conversation log rewrites atomic so a crash during compaction can't erase the history. [#70](https://github.com/andrewyng/openworker/pull/70) |
| [**opencodex**](https://github.com/lidge-jun/opencodex)<br>![opencodex stars](https://img.shields.io/github/stars/lidge-jun/opencodex?style=flat&logo=github&color=e3b341) | 2 | Capped disk usage for stored responses and fixed tests that assumed a particular process ID was free. [#3032](https://github.com/lidge-jun/opencodex/pull/3032) [#3042](https://github.com/lidge-jun/opencodex/pull/3042) |
| [**PyMuPDF**](https://github.com/pymupdf/PyMuPDF)<br>![PyMuPDF stars](https://img.shields.io/github/stars/pymupdf/PyMuPDF?style=flat&logo=github&color=e3b341) | 1 | Fixed a segfault in the C++ bindings. When a `get_cdrawings()` callback raises an exception, extraction can continue. [#5139](https://github.com/pymupdf/PyMuPDF/pull/5139) |
| [**ouroboros**](https://github.com/Q00/ouroboros)<br>![ouroboros stars](https://img.shields.io/github/stars/Q00/ouroboros?style=flat&logo=github&color=e3b341) | 3 | Stopped repeated welcome prompts for returning users and fixed a crash when optional MCP parameters were null. [#1152](https://github.com/Q00/ouroboros/pull/1152) [#325](https://github.com/Q00/ouroboros/pull/325) |
| [**gajae-code**](https://github.com/Yeachan-Heo/gajae-code)<br>![gajae-code stars](https://img.shields.io/github/stars/Yeachan-Heo/gajae-code?style=flat&logo=github&color=e3b341) | 11 | Made automatic context compaction retry with another account when one hits its limit. Kept reminders from restarting paused goals and rejected SDK prompts out of terminal history. [#6691](https://github.com/Yeachan-Heo/gajae-code/pull/6691) [#7591](https://github.com/Yeachan-Heo/gajae-code/pull/7591) [#8415](https://github.com/Yeachan-Heo/gajae-code/pull/8415) |
| [**oh-my-agent**](https://github.com/first-fluke/oh-my-agent)<br>![oh-my-agent stars](https://img.shields.io/github/stars/first-fluke/oh-my-agent?style=flat&logo=github&color=e3b341) | 1 | Fixed a shell quoting error that prevented the SQL injection check from running. [#265](https://github.com/first-fluke/oh-my-agent/pull/265) |
| [**prism-insight**](https://github.com/dragon1086/prism-insight)<br>![prism-insight stars](https://img.shields.io/github/stars/dragon1086/prism-insight?style=flat&logo=github&color=e3b341) | 1 | Resolved a Python module name collision that crashed the US stock analysis pipeline. [#227](https://github.com/dragon1086/prism-insight/pull/227) |
| [**openlogs**](https://github.com/charlietlamb/openlogs)<br>![openlogs stars](https://img.shields.io/github/stars/charlietlamb/openlogs?style=flat&logo=github&color=e3b341) | 1 | Added a test gate before npm publishing so a failing suite blocks the release. [#3](https://github.com/charlietlamb/openlogs/pull/3) |
| [**memkraft**](https://github.com/seojoonkim/memkraft)<br>![memkraft stars](https://img.shields.io/github/stars/seojoonkim/memkraft?style=flat&logo=github&color=e3b341) | 2 | Fixed `recall` reporting stored memories as missing and made `track()` return the path it creates. [#3](https://github.com/seojoonkim/memkraft/pull/3) [#2](https://github.com/seojoonkim/memkraft/pull/2) |
| [**agf**](https://github.com/subinium/agf)<br>![agf stars](https://img.shields.io/github/stars/subinium/agf?style=flat&logo=github&color=e3b341) | 1 | Made the delete command use the same directory settings as the rest of the CLI. [#1](https://github.com/subinium/agf/pull/1) |

<details>
<summary>How I counted these contributions</summary>

As of December 2026, maintainers of the projects above have merged 35 of my pull requests directly. They integrated six more changes through other PRs or by hand:

- **oh-my-openagent:** [#6548](https://github.com/code-yeongyu/oh-my-openagent/pull/6548) was included in [#7525](https://github.com/code-yeongyu/oh-my-openagent/pull/7525).
- **oh-my-codex:** [#1295](https://github.com/Yeachan-Heo/oh-my-codex/pull/1295) landed in [#1303](https://github.com/Yeachan-Heo/oh-my-codex/pull/1303).
- **opencodex:** [#3032](https://github.com/lidge-jun/opencodex/pull/3032) and [#3042](https://github.com/lidge-jun/opencodex/pull/3042) landed in [#3097](https://github.com/lidge-jun/opencodex/pull/3097) and [#3137](https://github.com/lidge-jun/opencodex/pull/3137), respectively.
- **gajae-code:** I counted [#6196](https://github.com/Yeachan-Heo/gajae-code/pull/6196) once, even though it landed in two commits: [`dbe46ae`](https://github.com/Yeachan-Heo/gajae-code/commit/dbe46ae3642de6d806cdb411e9f3b48891835f8d) and [`8aa5049`](https://github.com/Yeachan-Heo/gajae-code/commit/8aa50493b767830d8490b7dd3f3e9c9750bd6495).
- **agf:** The maintainer merged [#1](https://github.com/subinium/agf/pull/1) manually for v0.2.1.

</details>
