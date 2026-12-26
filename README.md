<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:0D1B2A,50:1B3A5C,100:7B2D8E&text=Qin%20Tian&fontColor=ffffff&fontSize=52&fontAlignY=36&desc=Software%20Engineering%20Undergraduate&descAlignY=58&animation=fadeIn" width="100%" alt="Qin Tian animated profile banner" />
</div>

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-hansu650-111827?style=flat-square&logo=github)](https://github.com/hansu650)
[![Email](https://img.shields.io/badge/Email-2788086371%40qq.com-2563EB?style=flat-square&logo=gmail&logoColor=white)](mailto:2788086371@qq.com)
![Rank](https://img.shields.io/badge/Major%20Rank-%231-16A34A?style=flat-square)
![Average](https://img.shields.io/badge/Average-91.54%2F100-0F766E?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-AI%20Agent%20%7C%20Python-7C3AED?style=flat-square)

</div>

<div align="center">

**[OpenAI Agents SDK for Python](https://github.com/openai/openai-agents-python) · Open-source contributor**  
[Named in New Contributors for v0.21.0](https://github.com/openai/openai-agents-python/releases/tag/v0.21.0) · [Voice input fix #4372](https://github.com/openai/openai-agents-python/pull/4372)

</div>

## About

I’m **Qin Tian**, a Software Engineering undergraduate at **Hubei University**. I build Python backends and AI agents. I’m especially interested in what happens when inputs are malformed, a stream stops early, or concurrent tasks finish out of order.

- Major rank: **1st** · Academic average: **91.54 / 100**
- Lanqiao Cup Python: **Provincial First Prize · National First Prize**
- Focus: **AI Agent / Python SDK / backend engineering / applied AI**
- **Three first-author manuscripts** currently under anonymous review
- **23 technical pull requests merged across 14 external projects**, plus one co-authored PR
- Open to **AI engineering, Python backend, and software engineering internships**

## Open Source Contributions

### OpenAI Agents SDK for Python · Reliable errors for voice applications

The SDK lets developers build agents that call tools and hand work to other agents. My contribution focused on its voice pipeline.

Passing zero or a negative number of channels to `AudioInput.to_audio_file()` reached Python’s WAV writer and raised `wave.Error`. In [#4372](https://github.com/openai/openai-agents-python/pull/4372), I added validation before WAV creation so applications can catch the SDK’s `UserError` consistently. I added regression cases for both inputs and preserved the existing checks for incomplete audio frames.

**All 134 voice tests passed locally.** OpenAI shipped the fix and listed [@hansu650 under New Contributors in v0.21.0](https://github.com/openai/openai-agents-python/releases/tag/v0.21.0).

### Alibaba Cloud DashScope · A failed job that looked like progress

A fine-tuning or deployment job could fail even when the HTTP response was `200 OK`. The Python SDK treated the failure as a progress update. I traced the problem to how both clients parsed server-sent events (SSE) and fixed it in [#270](https://github.com/dashscope/dashscope-sdk-python/pull/270). The regression tests caught 14 failures on the original code. [All eight upstream test jobs passed](https://github.com/dashscope/dashscope-sdk-python/actions/runs/48991476742) after the fix.

DashScope shipped the fix in [v2.1.7](https://github.com/dashscope/dashscope-sdk-python/releases/tag/v2.1.7) and [listed me among the release contributors](https://github.com/dashscope/dashscope-sdk-python/discussions/276).

> “Thanks, @hansu650, for tracking down this **long-standing SSE bug** and adding regression tests for both the sync and async job streams.”
>
> — [lzsweb, DashScope maintainer, on merging #270](https://github.com/dashscope/dashscope-sdk-python/pull/270#issuecomment-7686136907)

### Alibaba Cloud DashScope · A connection leak before the first event

Closing an unread app stream left the HTTP response open. Python skips a generator’s `finally` block if iteration never starts. In [#279](https://github.com/dashscope/dashscope-sdk-python/pull/279), I fixed both the synchronous and asynchronous clients and verified that a second request could complete with a pool limited to one connection.

[All eight test jobs passed](https://github.com/dashscope/dashscope-sdk-python/actions/runs/51259789407/attempts/2). DashScope shipped the fix in [v2.1.8](https://github.com/dashscope/dashscope-sdk-python/releases/tag/v2.1.8) and listed me among the contributors. [Maintainer luk384090-cloud](https://github.com/dashscope/dashscope-sdk-python/pull/279#issuecomment-7982855152) thanked me for tracking down the leak and highlighted the risk of exhausting the connection pool.

### Release credits

Seven projects named me in nine stable releases. The links below go to the projects’ own release notes.

| Project | Release notes |
| --- | --- |
| OpenAI Agents SDK | [v0.21.0 · New Contributors](https://github.com/openai/openai-agents-python/releases/tag/v0.21.0) |
| Alibaba Cloud DashScope | [v2.1.5](https://github.com/dashscope/dashscope-sdk-python/releases/tag/v2.1.5) · [v2.1.7](https://github.com/dashscope/dashscope-sdk-python/releases/tag/v2.1.7) · [v2.1.8](https://github.com/dashscope/dashscope-sdk-python/releases/tag/v2.1.8) |
| Pydantic Settings | [v2.16.0 · New Contributors](https://github.com/pydantic/pydantic-settings/releases/tag/v2.16.0) |
| AnyIO | [4.15.0](https://github.com/agronholm/anyio/releases/tag/4.15.0) |
| PyGithub | [v2.11.0](https://github.com/PyGithub/PyGithub/releases/tag/v2.11.0) |
| isort | [9.0.2](https://github.com/PyCQA/isort/releases/tag/9.0.2) |
| PR-Agent | [v0.43.0](https://github.com/The-PR-Agent/pr-agent/releases/tag/v0.43.0) |

Pydash also lists me in its [project contributors file](https://github.com/dgilland/pydash/blob/f1843bd5239f8396da75b97e227f5fae9fbe703a/AUTHORS.rst#L70).

### Merged upstream

| Project | Contribution |
| --- | --- |
| [OpenAI Agents SDK #4372](https://github.com/openai/openai-agents-python/pull/4372) | Added boundary validation and regression tests for non-positive audio channel counts. |
| [Alibaba Cloud DashScope #279](https://github.com/dashscope/dashscope-sdk-python/pull/279) | Released HTTP responses when callers close a stream before reading the first event. Added regression tests for unread and partially read streams in both clients. |
| [Alibaba Cloud DashScope #270](https://github.com/dashscope/dashscope-sdk-python/pull/270) | Fixed SSE parsing in both clients so `error` ends the stream and `error_count` does not. Added regression coverage for event boundaries and fixed the Windows CI pip upgrade. |
| [Alibaba Cloud DashScope #260](https://github.com/dashscope/dashscope-sdk-python/pull/260) | Rejected non-finite Retry-After delays in synchronous, asynchronous, and streaming-handshake retries; preserved valid-header fallback and backoff behavior, with 20 new regression cases. |
| [Nacos Python SDK #342](https://github.com/nacos-group/nacos-sdk-python/pull/342) | Prevented startup cache loading from overwriting live service updates. Added a regression test that pauses the disk read, delivers updates and verifies that only missing services are restored. |
| [Nacos Python SDK #341](https://github.com/nacos-group/nacos-sdk-python/pull/341) | Bounded naming-cache filenames with full SHA-256 digests, preserved newest-content migration from legacy snapshots, and isolated disk-write failures from live subscriber notifications; verified 67 unit tests on Windows and three Linux Python versions, with upstream CI passing before merge. |
| [PyGithub #3571](https://github.com/PyGithub/PyGithub/pull/3571) | Fixed installation repository listing with GitHub App user authentication, preserving installation-token behavior; added offline replay coverage for pagination and Enterprise-style URLs. |
| [fsspec #2219](https://github.com/fsspec/filesystem_spec/pull/2219) | Fixed exclusive-end and EOF bounds in the memory-mapped read cache, preventing nonexistent cached blocks and empty/inverted backend ranges; added 42 regression/control cases. |
| [fsspec #2194](https://github.com/fsspec/filesystem_spec/pull/2194) | Added independent cursors and access modes over shared memory-file buffers, enforcing read-only access while retaining live updates and transaction isolation; covered concurrent I/O, pickling, and exported-buffer compatibility through review. |
| [fsspec #2547](https://github.com/fsspec/filesystem_spec/pull/2547) | Preserved encoding, error handling, and newline options in cached batch reads, and closed earlier readers when a later open failed; added regressions for cold/warm caches, text options, and partial-open cleanup. |
| [AnyIO #1279](https://github.com/agronholm/anyio/pull/1279) | Fixed a worker-result delivery race during asyncio event-loop shutdown and added a deterministic end-to-end regression test. |
| [pydantic-settings #994](https://github.com/pydantic/pydantic-settings/pull/994) | Fixed empty JSON array parsing in CLI list arguments, with regression tests and documentation; refined through maintainer review to preserve mapping-union behavior. |
| [isort #2682](https://github.com/PyCQA/isort/pull/2682) | Fixed a formatting error with `float_to_top` when a parenthesized import's closing line carries `# isort: split`; preserved valid, stable output and added regression coverage. |
| [isort #2690](https://github.com/PyCQA/isort/pull/2690) | Fixed Windows skip-path matching while retaining drive identity and native POSIX paths, incorporating the maintainer's literal-backslash fix and review refinements. |
| [isort #2683](https://github.com/PyCQA/isort/pull/2683) | Preserved CRLF blank lines during float-to-top preprocessing and fixed false-positive `--check` failures, with regression coverage. |
| [Pydash #351](https://github.com/dgilland/pydash/pull/351) | Fixed single-array intersection deduplication while honoring custom comparison rules and preserving the first representative; added 29 regression/control cases. |
| [Pydash #507](https://github.com/dgilland/pydash/pull/507) | Kept saved chain method calls independent so later calls cannot overwrite the arguments of earlier lazy chains; added regression tests for positional/keyword calls, downstream chains, and rebinding. |
| [Pydash #508](https://github.com/dgilland/pydash/pull/508) | Made `to_list` return mapping values consistently for `UserDict`, `MappingProxyType`, and `ChainMap`; updated direct/chained types, documentation, and runtime/type regressions. |
| [Hutool #4321](https://github.com/chinabugotech/hutool/pull/4321) | Fixed CSV comment handling with CRLF line endings, preserving original line numbers and header/range behavior; added 17 passing regression cases. |
| [PR-Agent #2636](https://github.com/The-PR-Agent/pr-agent/pull/2636) | Closed a long-standing GitLab documentation gap by clarifying pipeline/webhook behavior and dependency-bot filtering workflows. |
| [charset-normalizer #794](https://github.com/jawah/charset_normalizer/pull/794) | Restored source and wheel builds with setuptools 84.x; verified packaging, tests, lint, and coverage. |
| [H2 Database #4344](https://github.com/h2database/h2database/pull/4344) | Fixed `SCRIPT` tool option placement and added command-line regression coverage. |
| [Matplotlib #31664](https://github.com/matplotlib/matplotlib/pull/31664) | Clarified `markevery` float-spacing semantics in the public API documentation. |

### Co-authored contribution merged upstream

| Project | Contribution |
| --- | --- |
| [PyGithub #3646](https://github.com/PyGithub/PyGithub/pull/3646) | Restored request-body matching in VCR API replays. The maintainer integrated and extended my patch; the final [squash commit](https://github.com/PyGithub/PyGithub/commit/85c649b71657d8d9ec3a80d5855dc6fa59ad5dc5) retains my co-author credit. |

### Selected work in review

| Project | Current status | Contribution |
| --- | --- | --- |
| [browser-use #5457](https://github.com/browser-use/browser-use/pull/5457) | **Open · CLA signed** | Reported missing browser elements as action errors and added real-browser regression tests. |
| [SQLAlchemy #13503](https://github.com/sqlalchemy/sqlalchemy/pull/13503) | **Open · Awaiting review** | Added per-statement `asyncpg_timeout` support with unit, integration, documentation, and changelog coverage. |

> As of **2026-12-26**, maintainers have merged 23 of my technical PRs. I also co-authored one additional merged PR.

## Selected Engineering & Research Work

### [Study Focus System](https://github.com/hansu650/study-focus-system)

AI-assisted learning and focus platform built with **FastAPI, MySQL, SQLAlchemy, Electron, JavaScript, and OpenAI API**. I coordinated the team and worked across requirements, API design, database modeling, frontend/backend integration, focus-guard behavior, and deployment.

### Research Manuscripts

First-author work spanning **RGB-D semantic segmentation** and **visual time-series anomaly detection**. I built reproducible PyTorch/Lightning and frozen-ViT evaluation pipelines, controlled ablations, robustness analyses, and claim-to-result evidence tracking.

All three manuscripts are under anonymous review. Titles, venue assignments, metrics, and repositories remain private until disclosure is permitted.

## Technical Focus

| Area | Stack and practice |
| --- | --- |
| **Python / AI Agent** | Python, OpenAI Agents SDK, LiteLLM, browser-use, tool-call workflows, pytest |
| **Applied AI** | PyTorch, PyTorch Lightning, OpenCLIP ViT-B/16, DFormerV2, RGB-D segmentation, visual time-series anomaly detection |
| **Backend / Data** | FastAPI, SQLAlchemy, MySQL, REST APIs, JWT, schema design, regression testing |
| **Engineering** | Git, GitHub Actions, issue triage, minimal patches, CI review, Windows/Linux workflows |

## Current Direction

- Deepen AI Agent and Python SDK engineering through reviewable open-source work.
- Maintain reproducible research artifacts during anonymous review, then publish code and evidence when disclosure is permitted.
- Build stronger backend foundations around testing, observability, databases, and API design.

## Contact

- Email: [2788086371@qq.com](mailto:2788086371@qq.com)
- GitHub: [github.com/hansu650](https://github.com/hansu650)

<div align="center">
  <sub>Building practical AI systems, one verifiable change at a time.</sub>
</div>
