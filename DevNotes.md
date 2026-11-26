# ONNXTTS Developer Notes / ONNXTTS 开发说明

This document contains implementation details and maintenance guidance. User-facing startup, workflow, storage, and troubleshooting instructions live in [README.md](README.md).

本文包含实现细节与维护说明。面向用户的启动、操作流程、存储和故障排查指南位于 [README.md](README.md)。

## Architecture / 架构

ONNXTTS is a local web application with a dependency-free Node.js ES module server and a native HTML/CSS/JavaScript client. Node owns HTTP, model discovery, downloads, uploads, request validation, and process orchestration; project-local Python owns Piper inference; project-local FFmpeg performs optional MP3 conversion.

ONNXTTS 是一个本地 Web 应用，服务端使用无第三方运行时依赖的 Node.js ES Modules，客户端使用原生 HTML/CSS/JavaScript。Node 负责 HTTP、模型发现、下载、上传、请求验证和进程编排；项目内 Python 负责 Piper 推理；项目内 FFmpeg 负责可选的 MP3 转换。

The normal request path is browser → Node HTTP validation and bounded FIFO queue → one worker thread per accepted job → isolated Python bridge → Piper/ONNX Runtime → WAV, followed by project-local FFmpeg when MP3 is requested.

正常请求链路为：浏览器 → Node HTTP 验证与有界 FIFO 队列 → 每个已接收任务独立的 worker thread → 隔离的 Python 桥接脚本 → Piper/ONNX Runtime → WAV；请求 MP3 时再调用项目内 FFmpeg。

| File / 文件 | Responsibility / 职责 |
| --- | --- |
| `server.mjs` | Composition root, model library, Hugging Face inspection/download, custom uploads / 组合入口、模型库、Hugging Face 检查与下载、自定义上传 |
| `server/web.js` | HTTP routes, parsers, static/media responses, error mapping, security headers / HTTP 路由、解析器、静态与媒体响应、错误映射、安全响应头 |
| `server/onnx-runtime.js` | Runtime selection, request preparation, CPU sizing, and worker dispatch / 运行时选择、任务准备、CPU 并发推断与 worker 派发 |
| `server/bounded-fifo-queue.js` | Generic bounded FIFO scheduling and overload errors / 通用有界 FIFO 调度与过载错误 |
| `server/synthesis-worker.js` | One-job Python/FFmpeg process orchestration and cleanup / 单任务 Python/FFmpeg 进程编排与清理 |
| `server/recording-library.js` | Sidecar validation, recording summaries, retrieval, and exact UUID deletion / sidecar 验证、录音摘要、读取与精确 UUID 删除 |
| `tools/synthesize_piper.py` | Sentence synthesis bridge and PCM timing metadata / 分句合成桥接与 PCM 时间元数据 |
| `tools/set_local_env.ps1` | Windows runtime installer and verifier / Windows 运行时安装与验证 |
| `set_local_env.sh` | Linux x86_64 runtime installer and verifier / Linux x86_64 运行时安装与验证 |
| `tools/download_runtime_asset.mjs` | Linux HTTPS downloader, cache reuse, and SHA-256 verification / Linux HTTPS 下载、缓存复用与 SHA-256 校验 |
| `public/*` | Page structure, themes, layout, model/recent/upload/generation interactions / 页面结构、主题、布局、模型、最近使用、上传与生成交互 |

## Project-local runtime layout / 项目内运行时布局

`.local-env` is intentionally platform-specific. Both platforms use `.local-env/packages` for explicitly loaded Python packages, but executable paths differ.

`.local-env` 有意设计为平台专用目录。两个平台都使用 `.local-env/packages` 存放显式加载的 Python 包，但可执行文件路径不同。

| Component / 组件 | Windows x64 | Linux x86_64 |
| --- | --- | --- |
| Python | `.local-env/python/python.exe` | `.local-env/python/bin/python3` |
| Piper packages / Piper 包 | `.local-env/packages` | `.local-env/packages` |
| FFmpeg | `.local-env/ffmpeg/bin/ffmpeg.exe` | `.local-env/ffmpeg/bin/ffmpeg` |
| FFprobe | `.local-env/ffmpeg/bin/ffprobe.exe` | `.local-env/ffmpeg/bin/ffprobe` |
| Installer / 安装器 | `set_local_env.cmd` → `tools/set_local_env.ps1` | `sh set_local_env.sh` |
| Marker / 标记 | `.local-env/install.json` with `windows-x86_64` | `.local-env/install.json` with `linux-x86_64` |

`server/onnx-runtime.js` chooses these paths from `process.platform`. When a required default component is missing, Windows starts the CMD installer through `ComSpec`; Linux starts the shell installer through `sh`. Unsupported operating systems fail before a child installer is launched.

`server/onnx-runtime.js` 根据 `process.platform` 选择上述路径。缺少默认组件时，Windows 通过 `ComSpec` 启动 CMD 安装器，Linux 通过 `sh` 启动 shell 安装器；不支持的操作系统会在启动子安装器前失败。

## Cross-platform conflict guard / 跨平台冲突保护

The Windows launcher and PowerShell installer detect `python/bin/python3` or a `linux-*` marker. The Linux launcher and shell installer detect `python.exe` or a `windows-*` marker. Detection is read-only.

Windows 启动器和 PowerShell 安装器会检测 `python/bin/python3` 或 `linux-*` 标记；Linux 启动器和 shell 安装器会检测 `python.exe` 或 `windows-*` 标记。检测过程只读。

A conflicting runtime is never deleted, repaired, or replaced automatically. Startup, `-status`, and `-install` stop with exit code 2 and tell the user to run the current platform's `-clear` action manually. The explicitly requested `-clear` action remains available and validates that its target is exactly the project's `.local-env` before recursive removal.

发现冲突运行时时，程序绝不会自动删除、修复或替换。启动、`-status` 和 `-install` 会以退出码 2 停止，并提示用户在当前平台手动执行 `-clear`。用户明确请求的 `-clear` 仍然可用，并会在递归删除前验证目标恰好是当前项目的 `.local-env`。

## Dependency pins and integrity / 依赖固定与完整性

Runtime artifacts use fixed versions, exact URLs, and SHA-256 values. Cached artifacts are reused only after hash verification. Python wheels are installed offline with `pip --no-index --find-links` after every manifest item has been downloaded and verified.

运行时资产使用固定版本、精确 URL 和 SHA-256。缓存资产只有在哈希验证通过后才会复用；清单中的所有 Python wheel 下载并校验完成后，才使用 `pip --no-index --find-links` 离线安装。

| Component / 组件 | Version and source / 版本与来源 |
| --- | --- |
| CPython / Windows | 3.10.20, `python-build-standalone` 20260718 Windows x86_64 |
| CPython / Linux | 3.10.20, `python-build-standalone` 20260718 Linux x86_64 GNU |
| Piper | 1.7.0 with `zh` and `ja` extras |
| Chinese/Japanese phonemizers | `g2pW`, `transformers`, `sentence-stream`, `unicode-rbnf`, `pyopenjtalk-plus`, SudachiPy and its core dictionary; every wheel is pinned |
| ONNX Runtime | 1.23.2 |
| NumPy | 2.2.6 |
| FFmpeg / Windows | 8.1.2 gyan.dev essentials, GPLv3 |
| FFmpeg / Linux | 6.1.1 eugeneware static binaries, GPLv3 |

Windows wheel pins are stored in `tools/local-runtime-requirements.txt` and `tools/local-runtime-wheels.json`. Linux pins are separate in `tools/local-runtime-requirements-linux.txt` and `tools/local-runtime-wheels-linux.json`; the Linux list omits Windows-only `pyreadline3` and uses manylinux native wheels. Both installs include Piper's Chinese (`zh`) and Japanese (`ja`) phonemizers and their pinned dependencies.

Windows wheel 固定信息位于 `tools/local-runtime-requirements.txt` 与 `tools/local-runtime-wheels.json`。Linux 使用独立的 `tools/local-runtime-requirements-linux.txt` 与 `tools/local-runtime-wheels-linux.json`；Linux 清单不包含 Windows 专用的 `pyreadline3`，并使用 manylinux 原生 wheel。

The Linux installer uses Node's built-in `fetch`, streams, and crypto through `tools/download_runtime_asset.mjs`, so curl, wget, system Python, and a package manager are not installer dependencies. Standalone Python, native wheels, FFmpeg, FFprobe, and the FFmpeg license are all placed under `.local-env`; only normal operating-system shell/file utilities and `tar` are used outside Node.js.

Linux 安装器通过 `tools/download_runtime_asset.mjs` 使用 Node 内置的 `fetch`、流与加密模块，因此不依赖 curl、wget、系统 Python 或包管理器。独立 Python、原生 wheels、FFmpeg、FFprobe 和 FFmpeg 许可证都放在 `.local-env` 下；Node.js 之外只使用操作系统常规 shell/文件工具与 `tar`。

## Python isolation / Python 隔离

Python synthesis runs with `-I -S`. Before every managed Python invocation, `PYTHONHOME`, `PYTHONPATH`, Conda variables, and Conda command modifiers are removed from the child environment, while `PYTHONNOUSERSITE=1` is set. `tools/synthesize_piper.py` inserts exactly the selected `.local-env/packages` directory into `sys.path` before importing Piper.

Python 合成使用 `-I -S`。每次调用受管 Python 前，都会从子进程环境中移除 `PYTHONHOME`、`PYTHONPATH`、Conda 变量和 Conda 命令修饰变量，并设置 `PYTHONNOUSERSITE=1`。`tools/synthesize_piper.py` 在导入 Piper 前，只把选定的 `.local-env/packages` 显式加入 `sys.path`。

The installer import-checks Piper 1.7.0, NumPy, ONNX Runtime, and the Chinese/Japanese phonemizer modules before marking Python ready. The install marker records the Piper version and enabled language extras, so an older or incomplete runtime is repaired by `-install`. FFmpeg startup and `libmp3lame` availability are also checked before the complete runtime marker is written.

安装器会在把 Python 标记为就绪前导入检查 Piper 1.7.0、NumPy、ONNX Runtime，以及中文/日文音素器模块。安装标记会记录 Piper 版本和启用的语言 extra，因此旧版或不完整环境会在执行 `-install` 时重新安装。写入完整运行时标记前，还会检查 FFmpeg 能否启动以及是否包含 `libmp3lame`。

## Synthesis flow / 合成流程

`prepareJob` validates transcript length, model identity, format, speed, silence, volume, and speaker bounds on the main thread. `Intl.Segmenter` creates a multilingual sentence list before the request enters the scheduler; a punctuation-based fallback is retained for runtimes without `Intl.Segmenter`.

`prepareJob` 在主线程验证文本长度、模型身份、格式、语速、静音、音量和说话人范围。请求进入调度器前由 `Intl.Segmenter` 生成多语言句子列表；若运行时没有 `Intl.Segmenter`，则使用基于标点的后备分句。

The Python bridge verifies the matching `.onnx.json`, loads the selected Piper voice once, and synthesizes the supplied sentences separately. It records each start and end from the actual signed 16-bit PCM frame count, inserts zero-valued PCM between sentences, and returns the timing list in its final JSON line. Partial WAV files are removed after exceptions.

Python 桥接脚本会验证匹配的 `.onnx.json`，只加载一次所选 Piper 语音，再逐句合成传入的句子。每句起止时间按实际有符号 16 位 PCM 帧数记录，句间写入零值 PCM，最后一行 JSON 返回完整时间列表；发生异常时会删除不完整 WAV。

`BoundedFifoQueue` starts up to a CPU-derived number of jobs concurrently, capped at four by default, and keeps a finite first-in, first-out waiting list. Every running job owns a fresh Node worker thread, isolated temporary inputs, Python process, and optional project-local FFmpeg process. A full queue rejects immediately with HTTP 429 and the shared overload message. MP3 responses retain the WAV-derived timings; encoder delay can cause only a small playback-level offset.

`BoundedFifoQueue` 最多并行启动按 CPU 推断的任务数，默认不超过四个，并维护容量有限的先进先出等待列表。每个运行任务都有新的 Node worker thread、隔离的临时输入、Python 进程以及可选的项目内 FFmpeg 进程。队列满时立即以 HTTP 429 和统一过载提示拒绝。MP3 响应沿用 WAV 计算出的时间戳；编码器延迟只可能带来很小的播放层偏差。

## Recording persistence / 录音持久化

`server/synthesis-worker.js` does not rewrite the final WAV or MP3 for persistence. After synthesis and optional conversion complete, it writes metadata to `data/tmp/{uuid}.metadata.json` and atomically renames that file to `data/audio/{uuid}.json`. A metadata failure removes the corresponding audio, so a successful job never exposes a newly generated audio file without its sidecar. The `finally` path removes temporary transcript, sentence, and metadata files.

`server/synthesis-worker.js` 不会为了持久化而重写最终 WAV 或 MP3。合成与可选格式转换完成后，它先写入 `data/tmp/{uuid}.metadata.json`，再原子重命名为 `data/audio/{uuid}.json`。如果元数据写入失败，对应音频也会删除，因此成功任务不会留下缺少 sidecar 的新音频；`finally` 路径会清理临时文本、分句和元数据文件。

Sidecar schema version 1 stores `id`, `createdAt`, the original `text`, normalized sentence `text`/`start`/`end` entries, the public model object, and audio format/duration/sample-rate/channel/bit-depth fields. Audio and JSON always share the worker-generated UUID basename.

Sidecar schema version 1 保存 `id`、`createdAt`、原始 `text`、规范化后的句子 `text`/`start`/`end`、公开模型对象，以及音频格式、时长、采样率、声道数和位深；音频与 JSON 始终共用 worker 生成的 UUID basename。

`createRecordingLibrary` accepts only bounded UUID-like identifiers, limits sidecars to 2 MB, revalidates text and timings, and derives all public media URLs rather than trusting paths from JSON. Listings are sidecar-driven, so corrupt metadata, orphaned JSON, and pre-sidecar audio are omitted. Selected deletion removes only the exact `.json`, `.wav`, and `.mp3` names for validated identifiers; Clear operates on every valid item returned by the library.

`createRecordingLibrary` 只接受长度受限的 UUID 风格标识符，把 sidecar 限制为 2 MB，并重新验证文本与时间戳；所有公开媒体 URL 都由服务端推导，不信任 JSON 中的路径。列表以 sidecar 为准，因此损坏元数据、孤立 JSON 和 sidecar 功能之前的音频都不会显示。选中删除只会移除已验证标识符对应的精确 `.json`、`.wav` 与 `.mp3` 名称；Clear 作用于录音库返回的全部有效项目。

## Model handling / 模型处理

Model discovery is rooted at `data/models`; custom uploads use `data/models/custom`. A voice is accepted only when `.onnx` and `.onnx.json` share a basename and the configuration parses successfully. Internal filesystem paths remain private and are removed from API model objects.

模型发现范围固定在 `data/models`；自定义上传使用 `data/models/custom`。只有同名的 `.onnx` 与 `.onnx.json` 且配置可成功解析时，语音才会被接受。内部文件系统路径保持私有，并从 API 模型对象中移除。

Hugging Face input accepts repository, tree, blob, and resolve URLs but restricts network origins to `https://huggingface.co`. Inspection does not recursively scan an entire multi-model repository. Downloads first use UUID `.part-*` files and are renamed only after validation; a supplied request token is not persisted.

Hugging Face 输入支持 repository、tree、blob 与 resolve URL，但网络来源限制为 `https://huggingface.co`。检查不会递归扫描完整的多模型仓库。下载先写入 UUID `.part-*` 文件，验证通过后才重命名；请求中提供的 token 不会持久化。

## HTTP interface / HTTP 接口

| Method / 方法 | Path / 路径 | Purpose / 用途 |
| --- | --- | --- |
| `GET` | `/api/health` | Service and runtime readiness / 服务与运行时就绪状态 |
| `GET` | `/api/models` | Public model list / 公开模型列表 |
| `POST` | `/api/models/inspect` | Inspect a Hugging Face model pair / 检查 Hugging Face 模型对 |
| `POST` | `/api/models/download` | Download one selected pair / 下载一组已选择模型 |
| `POST` | `/api/models/upload` | Upload custom ONNX and JSON / 上传自定义 ONNX 与 JSON |
| `POST` | `/api/generate` | Generate audio plus sentence `text`/`start`/`end` timings / 生成音频及句子 `text`/`start`/`end` 时间 |
| `GET` | `/api/recordings` | List validated recording summaries / 列出已验证录音摘要 |
| `GET` | `/api/recordings/{id}` | Load one script, timing list, and media reference / 读取一份脚本、时间列表与媒体引用 |
| `DELETE` | `/api/recordings` | Delete selected IDs or every valid recording / 删除选中 ID 或全部有效录音 |
| `GET` | `/media/{file}` | Inline audio response / 内联音频响应 |
| `GET` | `/api/download/{file}` | Attachment audio response / 附件音频响应 |

The transport layer applies CSP, `X-Content-Type-Options`, and related headers, bounds JSON and multipart bodies, maps expected request errors to HTTP status codes, and prevents path traversal for public and audio files. Generated preview audio advertises byte ranges, returns 206 for one satisfiable range, and returns 416 with the complete size for invalid or multipart ranges so browser seeking remains reliable.

传输层设置 CSP、`X-Content-Type-Options` 等响应头，限制 JSON 与 multipart 请求体大小，把预期请求错误映射为 HTTP 状态码，并阻止 public 与音频文件的路径越界。生成的预览音频会声明字节范围支持：单个有效范围返回 206，无效或 multipart 范围返回 416 并附完整大小，从而保证浏览器跳转可靠。

Remote model files are limited to 2 GB, custom ONNX uploads to 1 GB, configuration JSON to 5 MB, and transcripts to 50,000 characters. The default bind address is `127.0.0.1`.

远程模型文件上限为 2 GB，自定义 ONNX 上传上限为 1 GB，配置 JSON 上限为 5 MB，文本上限为 50,000 字符。默认监听地址为 `127.0.0.1`。

## Frontend state / 前端状态

Theme preference is stored in LocalStorage as `onnxtts.theme` and restored by `public/theme.js` before the main stylesheet renders. The five recent voices use `onnxtts.recentVoices`. Neither value is sent to the server.

主题偏好以 `onnxtts.theme` 保存到 LocalStorage，并由 `public/theme.js` 在主样式渲染前恢复。最近五个语音使用 `onnxtts.recentVoices`；两项数据都不会发送到服务端。

The Voice Library groups ordinary models by language code and custom uploads under `custom`. The add menu owns the Hugging Face and custom-upload dialogs. Desktop and mobile layouts keep voice lists and dialogs internally scrollable rather than allowing page-width overflow.

Voice Library 按语言代码分组普通模型，并把自定义上传放在 `custom` 下。加号菜单负责 Hugging Face 与自定义上传对话框。桌面和移动布局让语音列表与对话框内部滚动，避免页面横向溢出。

The generated sentence buttons are built from the API timing list with text-only DOM operations. Playback uses `requestAnimationFrame` while audio is running and `timeupdate`/`seeked` fallbacks to update `aria-current` and the light highlight. Clicking a button seeks to its recorded start. A portrait-only media rule visually orders the editor before Voice Library without changing desktop DOM order.

生成后的句子按钮只通过文本 DOM 操作从 API 时间列表构建。音频播放时使用 `requestAnimationFrame`，并以 `timeupdate`/`seeked` 为后备来更新 `aria-current` 和浅色高亮；点击按钮会跳到记录的起点。仅竖屏生效的媒体规则会把编辑区排在 Voice Library 前面，不改变桌面的 DOM 顺序。

The Previous recordings dialog fetches summaries only while opening. Display names are derived in the browser without changing UUIDs: Latin, Cyrillic, and Greek text uses the first two `Intl.Segmenter` words, while other scripts use the first 32 grapheme clusters. Four client-side sort modes cover time and title in both directions. A 650 ms pointer hold enables multi-select; Shift-click provides the keyboard/mouse equivalent. Loading fetches one full sidecar, restores only `text` to the editor, restores timing cues to Preview, and intentionally does not autoplay. Destructive confirmation is an in-dialog, non-blocking expansion with inert and `aria-hidden` collapsed state. Selected deletion advances after one explicit Confirm; Clear changes the same bar from Continue to Permanently clear and requires two explicit confirmations. Cancel closes either flow without sending a request; native `window.confirm` is not used.

Previous recordings 对话框只在打开时获取摘要。显示名在浏览器内推导，不改变 UUID：拉丁、西里尔和希腊文字取 `Intl.Segmenter` 的前两个单词，其他文字取前 32 个 grapheme cluster。四种客户端排序同时覆盖时间和标题的正倒序。按住指针 650 ms 会启用多选，Shift-click 提供键盘/鼠标等价操作。Load 只读取一份完整 sidecar，把 `text` 放回编辑器，把时间点放回 Preview，并且有意不自动播放。破坏性确认采用对话框内部的非阻塞展开条，折叠状态使用 inert 与 `aria-hidden`。选中删除需要一次明确 Confirm；Clear 会让同一个确认条从 Continue 切换到 Permanently clear，并要求两次明确确认。Cancel 会直接关闭流程且不发送请求，不再使用原生 `window.confirm`。

## Overrides and startup / 覆盖变量与启动

Port priority is `--port`/`-p`, then `ONNXTTS_PORT`, then `4317`. `ONNXTTS_HOST` defaults to `127.0.0.1`. The Windows launcher resolves Node from `PATH` and then scans standard `Program Files\nodejs` locations on drives C through F; the Linux launcher requires Node in `PATH`.

端口优先级依次为 `--port`/`-p`、`ONNXTTS_PORT`、`4317`。`ONNXTTS_HOST` 默认为 `127.0.0.1`。Windows 启动器先从 `PATH` 解析 Node，再扫描 C 到 F 盘的标准 `Program Files\nodejs` 路径；Linux 启动器要求 Node 位于 `PATH`。

The `-open` and `--open` flags take priority over `ONNXTTS_HOST` and force the bind address to `0.0.0.0`. In that mode `/api/health` reports `localOnly: false`; the application does not add authentication, TLS, or firewall rules.

`-open` 与 `--open` 的优先级高于 `ONNXTTS_HOST`，会强制把监听地址设为 `0.0.0.0`。此模式下 `/api/health` 返回 `localOnly: false`；应用不会自动增加身份验证、TLS 或防火墙规则。

`ONNXTTS_PYTHON`, `ONNXTTS_PIPER_RUNTIME`, and `ONNXTTS_FFMPEG` override managed paths for advanced debugging. The default runtime is considered required only for components without an override, but platform launchers still reject a visibly conflicting `.local-env` to prevent accidental reuse.

`ONNXTTS_PYTHON`、`ONNXTTS_PIPER_RUNTIME` 与 `ONNXTTS_FFMPEG` 可用于高级调试并覆盖受管路径。只有未被覆盖的组件才要求默认运行时就绪，但平台启动器仍会拒绝明显冲突的 `.local-env`，以防误用。

`ONNXTTS_SYNTHESIS_WORKERS` overrides the CPU-derived concurrency from 1 through 32. `ONNXTTS_SYNTHESIS_QUEUE_LIMIT` overrides the number of waiting jobs from 1 through 1000. Invalid values are ignored with a startup warning. `/api/health` exposes CPU parallelism and the current worker, active, queued, and limit values under `runtime.queue`.

`ONNXTTS_SYNTHESIS_WORKERS` 可把按 CPU 推断的并发数覆盖为 1 到 32；`ONNXTTS_SYNTHESIS_QUEUE_LIMIT` 可把等待任务数覆盖为 1 到 1000。无效值会被忽略，并在启动时给出警告。`/api/health` 会在 `runtime.queue` 下公开 CPU 并行度以及当前 worker、运行中、等待中和上限数值。

## Queue debug paths / 队列调试入口

The scheduler can be tested without HTTP, Piper, a model, or audio generation. This command uses fake timed jobs to assert FIFO start order, the concurrency ceiling, the waiting limit, and the exact HTTP-facing overload error:

调度器可以脱离 HTTP、Piper、模型和音频生成独立测试。下面的命令使用带假延迟的任务，断言 FIFO 启动顺序、并发上限、等待上限以及对 HTTP 暴露的准确过载错误：

```powershell
node tools\debug_synthesis_queue.mjs
```

The queue-full interface can be tested independently of synthesis by opening `http://127.0.0.1:4317/?queueDebug=full`. This explicit query mode supplies one fake voice and makes Generate return the same delayed 429 message entirely in the browser; URLs without the query use the real API.

满队列界面可以脱离合成独立测试：打开 `http://127.0.0.1:4317/?queueDebug=full`。这一显式查询模式会提供一个假语音，并让 Generate 完全在浏览器内延迟返回相同的 429 提示；不带该查询参数的 URL 仍使用真实 API。

## Maintenance checks / 维护检查

Run the following on Windows after relevant changes:

相关修改后，请在 Windows 执行：

```powershell
.\set_local_env.cmd -status
node --check server.mjs
node --check server\web.js
node --check server\onnx-runtime.js
node --check server\bounded-fifo-queue.js
node --check server\recording-library.js
node --test server\recording-library.test.js
node --check server\synthesis-worker.js
node --check public\app.js
node --check public\theme.js
node --check tools\download_runtime_asset.mjs
node tools\debug_synthesis_queue.mjs
& '.\.local-env\python\python.exe' -I -m py_compile tools\synthesize_piper.py
```

Run the following on Linux after relevant changes:

相关修改后，请在 Linux 执行：

```sh
sh -n set_local_env.sh
sh -n start_onnxtts.sh
sh ./set_local_env.sh -status
node --check server.mjs
node --check server/web.js
node --check server/onnx-runtime.js
node --check server/bounded-fifo-queue.js
node --check server/recording-library.js
node --test server/recording-library.test.js
node --check server/synthesis-worker.js
node --check tools/download_runtime_asset.mjs
node tools/debug_synthesis_queue.mjs
.local-env/python/bin/python3 -I -m py_compile tools/synthesize_piper.py
```

An end-to-end smoke test should start on a non-default port, inspect `runtime.queue` from `/api/health`, check `/api/models`, generate a multi-sentence WAV and MP3, verify each same-basename sidecar and monotonic timings, validate MP3 with project-local FFprobe, and stop the server cleanly. Browser QA should cover portrait ordering, sentence highlighting and seeking, the recording list/sort/load/long-press flow, both destructive confirmation counts, the queue-full debug mode, desktop/mobile widths, dialogs, theme restoration, and console errors.

端到端烟雾测试应使用非默认端口启动，从 `/api/health` 检查 `runtime.queue`，检查 `/api/models`，真实生成多句 WAV 和 MP3，验证每份同名 sidecar 和时间戳单调递增，再用项目内 FFprobe 校验 MP3，并正常停止服务。浏览器 QA 应覆盖竖屏顺序、句子高亮与跳转、录音列表、排序、加载与长按流程、两类破坏性操作的确认次数、满队列调试模式、桌面/移动宽度、对话框、主题恢复和控制台错误。

## Extension roadmap and developer takeover / 扩展路线与开发者接手

The current application is designed for one trusted local operator. The ideas in this section are extension points, not features that are already shipped. Any public or multi-user deployment must first replace the trust assumptions described under Overrides and startup; binding to `0.0.0.0` alone does not provide identity, authorization, encryption, or tenant isolation.

当前应用面向单个可信的本地操作者。本节内容是可扩展方向，不代表这些功能已经实现。任何公网或多用户部署都必须先替换 Overrides and startup 中描述的信任前提；仅监听 `0.0.0.0` 并不会自动提供身份、授权、加密或租户隔离。

User verification can be introduced as a request-context layer in `server/web.js`, with credentials and policy kept behind injected services in `server.mjs`. Possible methods include local accounts, passkeys, OIDC/OAuth 2.0, reverse-proxy identity headers, or scoped API tokens. A complete implementation also needs password hashing where applicable, secure and expiring sessions, cookie flags, CSRF protection, login throttling, account recovery, role-based permissions, and an explicit decision about which health or static routes remain public. Authentication answers who the caller is; every model, synthesis, recording, and deletion route must separately authorize what that caller may do.

用户验证可以作为 `server/web.js` 的请求上下文层加入，而凭据与策略仍通过 `server.mjs` 注入的服务封装。可选方式包括本地账户、Passkey、OIDC/OAuth 2.0、反向代理身份请求头或带权限范围的 API token。完整实现还需要视情况提供密码哈希、安全且会过期的会话、Cookie 安全属性、CSRF 防护、登录限流、账户恢复、基于角色的权限，以及明确决定哪些健康检查或静态路由可以公开。身份验证回答“调用者是谁”，模型、合成、录音和删除路由仍需分别判断“该调用者可以做什么”。

Multi-user sandboxing should derive an immutable tenant context immediately after authentication and carry it through model lookup, queue submission, worker data, recording metadata, and audit events. Replace global model/audio/temp roots with root-scoped tenant services, give each tenant independent storage and queue quotas, and ensure that ids valid for one tenant cannot be listed, loaded, downloaded, or deleted by another. Temporary files and failure cleanup must remain inside the same tenant root. Tests should attempt cross-tenant ids, guessed media URLs, concurrent deletion, quota exhaustion, and worker failures. Directory separation is an application boundary rather than a hardened operating-system sandbox; stronger isolation should use separate containers, users, or virtual machines.

多用户沙盒应在身份验证后立即生成不可变的租户上下文，并把它传递到模型查询、队列提交、worker data、录音元数据和审计事件中。需要把全局模型、音频和临时目录替换为限定根目录的租户服务，为每个租户提供独立存储空间与队列配额，并保证某个租户的 ID 无法被另一个租户列出、加载、下载或删除。临时文件和失败清理也必须留在同一租户根目录内。测试应主动覆盖跨租户 ID、猜测媒体 URL、并发删除、配额耗尽和 worker 失败。目录隔离属于应用层边界，并不是强化后的操作系统沙盒；需要更强隔离时应使用独立容器、系统用户或虚拟机。

Flat JSON sidecars are intentionally simple for a local installation. A shared deployment will probably need a transactional index such as SQLite for one node or PostgreSQL for several nodes, with tables for users, sessions, tenants, models, jobs, recordings, quotas, and audit events. Audio may remain on a versioned volume or move to object storage, while the database owns searchable metadata and access control. Schema migrations, backup and restore procedures, retention policies, export, account deletion, and reconciliation of missing audio/metadata should be designed before production data is accepted. Preserve the UUID audio/sidecar contract where practical, or provide an explicit versioned migration rather than silently changing it.

扁平 JSON sidecar 是为本地安装有意选择的简单方案。共享部署通常需要事务型索引：单节点可以使用 SQLite，多节点可以使用 PostgreSQL，并建立用户、会话、租户、模型、任务、录音、配额和审计事件等表。音频可以继续保存在带版本的 volume 中，也可以迁移到对象存储；数据库负责可搜索元数据与访问控制。在接收生产数据前，应先设计 schema migration、备份与恢复、保留策略、导出、账户删除，以及音频或元数据缺失时的对账流程。应尽量保留 UUID 音频/sidecar 契约；如确需改变，应提供明确且带版本的迁移，不能静默修改。

Related queue functions naturally include job ownership, queue position, progress events, cancellation, retry policy, per-user concurrency, tenant fairness, priority classes, and usage accounting. Server-Sent Events or WebSocket messages can report state without polling, but the queue then needs stable job records and reconnect behavior. Cancellation must propagate cooperatively from the HTTP/job layer through the worker thread to Python and FFmpeg, followed by the same partial-output cleanup guarantees used today. Preserve a finite global capacity even when tenant limits are added, and document whether overload returns HTTP 429, a queued job id, or both.

与队列自然相关的功能还包括任务归属、队列位置、进度事件、取消、重试策略、单用户并发、租户公平性、优先级和用量统计。Server-Sent Events 或 WebSocket 可以避免轮询并报告状态，但队列需要稳定的任务记录和断线重连行为。取消操作必须从 HTTP/任务层协作式传递到 worker thread、Python 与 FFmpeg，随后继续使用现有的不完整输出清理保证。即使增加租户限制，也应保留有限的全局容量，并明确记录过载时返回 HTTP 429、已排队任务 ID，还是同时返回两者。

A Docker Compose takeover should add a reviewed Linux `Dockerfile`, a non-root runtime user, a healthcheck against `/api/health`, an explicit container-internal bind address of `0.0.0.0`, a published host port, and named volumes for persistent models and recordings. The image build can install the pinned Linux runtime into its own image layer; do not share a host Windows `.local-env` with a Linux container. Compose settings should expose worker and queue limits, CPU and memory limits, restart and graceful-stop behavior, and optional model-cache volumes. A reverse proxy should terminate TLS and may supply authentication, request-size limits, and rate limiting. Multi-node synthesis should separate the web process, durable job broker, worker replicas, database, and shared/object storage instead of assuming an in-process queue is distributed.

Docker Compose 接手方案应加入经过审查的 Linux `Dockerfile`、非 root 运行用户、针对 `/api/health` 的 healthcheck、容器内部明确监听 `0.0.0.0`、对外发布的宿主机端口，以及用于持久化模型和录音的 named volume。镜像构建可以把固定版本的 Linux 运行时安装到独立镜像层；不要让 Linux 容器复用宿主 Windows 的 `.local-env`。Compose 配置应暴露 worker 与队列上限、CPU 与内存限制、重启和优雅停止行为，并可提供模型缓存 volume。反向代理应负责 TLS，也可以提供身份验证、请求体限制和限流。多节点合成需要拆分 Web 进程、持久任务 broker、worker 副本、数据库和共享或对象存储，不能把进程内队列当作分布式队列。

Operational extensions should include structured logs with request, job, user, and tenant ids; metrics for latency, queue depth, failures, storage, and model load time; readiness and liveness checks; secret injection; audit-log retention; alerts; backup verification; and graceful queue draining during deployment. Privacy controls should define who may inspect transcripts, how long text and audio remain, and how exports or deletions are proven complete. Security tests, migration tests, restore drills, load tests, and container smoke tests should join the existing unit and browser checks before a release is called multi-user ready.

运维扩展应包括带 request、job、user 与 tenant ID 的结构化日志，覆盖延迟、队列深度、失败、存储和模型加载时间的指标，readiness 与 liveness 检查，secret 注入，审计日志保留，告警，备份验证，以及部署期间的队列优雅排空。隐私控制应明确谁可以查看脚本、文字与音频保留多久，以及如何证明导出或删除已经完整完成。在版本被称为“多用户可用”前，安全测试、迁移测试、恢复演练、负载测试和容器 smoke test 都应加入现有单元与浏览器检查。

For a developer taking over the project, start by running every Maintenance check on a clean checkout and one real WAV/MP3 smoke test. Keep user workflows in `README.md` and implementation contracts in `DevNotes.md`; version persistent schemas and API changes; add temporary-root unit tests for every filesystem mutation; and add adversarial authorization tests before introducing tenants. Preserve the current boundaries: clients submit ids rather than paths, workers own synthesis cleanup, destructive UI actions require explicit confirmation, and platform runtimes are never silently reused or cleared. Document new environment variables, ports, volumes, secrets, migration order, rollback steps, and ownership of background jobs so the next maintainer can reproduce the deployment without private knowledge.

开发者接手项目时，应先在干净 checkout 上执行全部 Maintenance check，并完成一次真实 WAV/MP3 smoke test。用户操作流程继续写入 `README.md`，实现契约继续写入 `DevNotes.md`；持久化 schema 与 API 变更必须带版本；所有文件系统修改都应增加使用临时根目录的单元测试；引入租户前还要加入对抗性的授权测试。请保留现有边界：客户端提交 ID 而不是路径，worker 负责合成清理，破坏性界面操作需要明确确认，各平台运行时绝不被静默复用或清除。新增环境变量、端口、volume、secret、迁移顺序、回滚步骤与后台任务归属都应记录，使下一位维护者无需依赖私人知识即可复现部署。

Welcome to fork and add your own function.

欢迎 Fork 本项目并添加你自己的功能。

## Known constraints and licensing / 已知限制与许可

The bundled installers currently target Windows x64 and Linux x86_64. Only Piper-compatible ONNX voices are supported. The synthesis queue has no position/progress stream, cancellation, or active-worker termination during graceful shutdown. Hugging Face inspection is deliberately non-recursive; generated audio has no retention policy; `/media` supports one byte range per request but not multipart ranges.

内置安装器目前面向 Windows x64 与 Linux x86_64。只支持 Piper 兼容 ONNX 语音。合成队列不提供排位/进度流、取消，也不会在优雅关闭时主动终止正在运行的 worker。Hugging Face 检查有意不递归；生成音频没有保留策略；`/media` 每次请求支持一个字节范围，但不支持 multipart ranges。

Original ONNXTTS application source code and documentation use the MIT License recorded in [LICENSE](LICENSE). The standard English MIT text is authoritative; the Chinese text is a convenience translation. Files carrying a different notice remain governed by that notice.

ONNXTTS 原创的应用源代码与文档采用 [LICENSE](LICENSE) 中记录的 MIT 许可证。标准英文 MIT 原文具有准据效力，中文内容为方便理解的译文；带有其他许可声明的文件仍以其自身声明为准。

Piper is GPL-3.0-or-later. The selected Windows and Linux FFmpeg builds are GPLv3 builds. Python, ONNX Runtime, model, and model-card licenses remain independent. Any redistribution must preserve the applicable notices and satisfy the licenses for every included binary, package, model, and asset.

Piper 使用 GPL-3.0-or-later。当前选择的 Windows 与 Linux FFmpeg 均为 GPLv3 构建；Python、ONNX Runtime、模型和模型卡的许可证相互独立。任何再分发都必须保留适用声明，并满足每个随附二进制、软件包、模型与资源的许可要求。

The server accepts custom ONNX files up to 1 GB, JSON configurations up to 5 MB, and transcripts up to 50,000 characters. Synthesis uses a bounded first-in, first-out queue with a CPU-sized worker limit. If every worker and waiting slot is occupied, the page reports `Too Many Request, please wait for a while.`; retry after an earlier job finishes.

服务端接受最大 1 GB 的自定义 ONNX、最大 5 MB 的 JSON 配置以及最多 50,000 字符的文本。合成使用容量有限的先进先出队列，并按 CPU 推断 worker 上限。如果所有 worker 和等待位置都已占用，页面会显示 `Too Many Request, please wait for a while.`；请等前面的任务完成后重试。

Developer architecture, API, dependency pins, isolation rules, and maintenance notes are in [DevNotes.md](DevNotes.md).

开发架构、API、依赖固定版本、隔离规则和维护说明请参阅 [DevNotes.md](DevNotes.md)。

