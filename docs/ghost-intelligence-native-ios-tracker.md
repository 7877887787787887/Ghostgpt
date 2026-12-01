# Ghost Intelligence native iOS feature tracker

**Scope:** 119 engineering tasks decomposed from the available summary of the earlier 69 customization answers and the 50 advanced answers. The current context includes summaries rather than the verbatim earlier answers, so these rows are implementation work items grounded in the recorded requirements—not claims that every row was a separate questionnaire answer.

**Execution rules:** preserve existing behavior; test each phase; keep storage local unless the user explicitly enables a remote provider; label unimplemented capabilities honestly; do not reboot or perform destructive device actions.

**Current source baseline:** `7877887787787887/Ghostgpt` on `main` contained a native SwiftUI shell, three provider choices, a browser, tools/settings, a bounded local chat history, and an agent workspace. These are source-level observations; they do not prove physical-device behavior.

**Current implementation slice:** branch `feature/liquid-glass-chat-surface` adds an iOS 26 Liquid Glass effect with a material fallback, roomier prompt cards, a glowing send button, native selection/send haptics, and on-device draft persistence. A UI relaunch test now covers draft retention. CI is running on the current branch head; no physical iPhone test has been performed.

Status key: **In source** = code exists but still needs the listed validation; **In branch** = code changed and awaiting CI; **Partial** = only part of the user outcome is supported; **Planned** = not implemented; **Blocked** = requires signing, a physical device, or platform permission.

## P0 • Native visual system

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-001 | P0 | Native SwiftUI app shell (no web UI overlay) | In source; CI/device validation pending |
| GI-002 | P0 | Use iOS Liquid Glass on supported OS versions | In branch; CI pending |
| GI-003 | P0 | Retain translucent material fallback on older supported iOS | In branch; CI pending |
| GI-004 | P0 | Add subtle reflective edges and depth tint | In branch; CI pending |
| GI-005 | P0 | Use larger, more spacious home prompt cards | In branch; CI pending |
| GI-006 | P0 | Add fluid spring feedback to home prompt selection | In branch; CI pending |
| GI-007 | P0 | Add a premium animated welcome mark | In branch; CI pending |
| GI-008 | P0 | Use an adaptive translucent message composer | In branch; CI pending |
| GI-009 | P0 | Use a glowing gradient send action | In branch; CI pending |
| GI-010 | P0 | Add native haptic feedback to send | In branch; CI pending |
| GI-011 | P0 | Add selection haptics to quick prompts | In branch; CI pending |
| GI-012 | P0 | Respect Reduce Motion across animations | Planned |
| GI-013 | P0 | Offer coordinated dark and light themes | Planned |
| GI-014 | P0 | Let the user configure home shortcuts and action order | Planned |
| GI-015 | P0 | Keep a dedicated Tools navigation destination | In source; device validation pending |

## P0 • Chat and conversation continuity

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-016 | P0 | Keep message layout clean and readable like a modern chat app | Partial in source |
| GI-017 | P0 | Render code blocks with selectable monospace formatting | Planned |
| GI-018 | P0 | Copy assistant replies in one tap | In source; device validation pending |
| GI-019 | P0 | Edit the draft before sending | In source |
| GI-020 | P0 | Retry a failed request without retyping | In source; device validation pending |
| GI-021 | P0 | Save conversations locally on device | In source; local storage audit pending |
| GI-022 | P0 | Search conversation titles and message text | In source; device validation pending |
| GI-023 | P0 | Reopen a saved conversation | In source; device validation pending |
| GI-024 | P0 | Delete one saved conversation | In source; device validation pending |
| GI-025 | P0 | Clear all conversations only after confirmation | In source; device validation pending |
| GI-026 | P0 | Export a user-requested chat backup | In source; device validation pending |
| GI-027 | P0 | Persist an unsent draft across app restarts | In branch; simulator test pending |
| GI-028 | P0 | Handle long conversations with explicit context controls | Partial; request window is bounded |
| GI-029 | P0 | Stop an in-flight generation on user request | Planned |
| GI-030 | P0 | Resume queued or interrupted work after reconnect | Planned |

## P0 • Models and provider behavior

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-031 | P0 | Choose between Cloudflare, Ollama, and LM Studio | In source; device validation pending |
| GI-032 | P0 | Keep endpoint configuration separate by provider | In source |
| GI-033 | P0 | Keep model selection separate by provider | In source |
| GI-034 | P0 | Scan the selected provider's model inventory | In source; endpoint tests needed |
| GI-035 | P0 | Recover from a stale model ID using advertised models | In source |
| GI-036 | P0 | Require HTTPS and reject embedded credentials in endpoints | In source |
| GI-037 | P0 | Store provider tokens in iOS Keychain | In source; security audit pending |
| GI-038 | P0 | Keep local model calls behind the authenticated PC gateway | In source; end-to-end test needed |
| GI-039 | P0 | Never silently switch providers after a failure | In source |
| GI-040 | P0 | Recommend a model using verified capability and device limits | Planned |
| GI-041 | P0 | Choose speed/quality behavior per task | Partial; global response setting exists |
| GI-042 | P0 | Show actual provider, model, latency, and failure state | Partial in source |

## P1 • Native voice

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-043 | P1 | Provide a full-screen voice conversation view | Planned |
| GI-044 | P1 | Support two-way spoken conversation | Planned |
| GI-045 | P1 | Show a live microphone waveform | Planned |
| GI-046 | P1 | Offer voice selection | Planned |
| GI-047 | P1 | Offer noise reduction controls where supported | Planned |
| GI-048 | P1 | Show an editable voice transcript | Planned |
| GI-049 | P1 | Allow spoken requests to propose tool actions | Planned; approval flow required |
| GI-050 | P1 | Show listening, thinking, and speaking states | Planned |
| GI-051 | P1 | Support interruption and resume during speech | Planned |
| GI-052 | P1 | Explain microphone permission and local/network handling | Planned |

## P1 • Attachments and files

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-053 | P1 | Attach images to a chat | Planned |
| GI-054 | P1 | Attach documents and common file types | Planned |
| GI-055 | P1 | Support multiple attachments in one message | Planned |
| GI-056 | P1 | Preview and remove attachments before sending | Planned |
| GI-057 | P1 | Extract file text only after a successful read | Planned |
| GI-058 | P1 | Track generated files with clear provenance | Planned |
| GI-059 | P1 | Open, save, and share generated files from a file shelf | Planned |
| GI-060 | P1 | Recover interrupted file processing without duplicate work | Planned |

## P1 • Isolated AI browser

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-061 | P1 | Keep the built-in browser native to the app | In source; web-view tests needed |
| GI-062 | P1 | Provide back, forward, reload, home, and URL copy | In source; device validation pending |
| GI-063 | P1 | Accept HTTP/HTTPS URLs and safely encode search terms | In source |
| GI-064 | P1 | Create an isolated browser session for AI tasks | Planned |
| GI-065 | P1 | Show a live browser view while AI is working | Planned |
| GI-066 | P1 | Show browser activity and current action | Planned |
| GI-067 | P1 | Allow the user to take over a live browser task | Planned |
| GI-068 | P1 | Persist named browser workspaces locally | Planned |
| GI-069 | P1 | Separate cookies and data between task profiles | Planned |
| GI-070 | P1 | Stop browser automation cleanly on cancel or disconnect | Planned |

## P1 • Agent workspace and task execution

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-071 | P1 | Generate a readable plan before an agent task | In source; provider integration test needed |
| GI-072 | P1 | Expand and collapse individual plan steps | Planned |
| GI-073 | P1 | Show the exact command proposed for each step | In source; UI validation pending |
| GI-074 | P1 | Show live step status and exact command progress | Partial; explicit progress model needed |
| GI-075 | P1 | Run only one bounded tool step at a time | In source; gateway verification needed |
| GI-076 | P1 | Separate read-only actions from actions that change a PC | In source |
| GI-077 | P1 | Require a second confirmation for risky commands | In source; end-to-end test needed |
| GI-078 | P1 | Keep resumable execution logs | In source; persistence test needed |
| GI-079 | P1 | Pause, cancel, and resume an agent task | Partial; cancellation/resume not implemented |
| GI-080 | P1 | Recover from a failed step using observed output | Partial |
| GI-081 | P1 | Check returned evidence before reporting success | Partial; acceptance tests needed |
| GI-082 | P1 | Export a task report with evidence and outcomes | Planned |

## P1 • PC and device dashboard

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-083 | P1 | Discover authorized PCs through the connected device tool | Planned in app; external connector exists |
| GI-084 | P1 | Show MSI and desktop as separate device cards | Planned |
| GI-085 | P1 | Separate relay, control, and video connection health | Planned |
| GI-086 | P1 | Show a live remote desktop view | Planned; requires authorized stream integration |
| GI-087 | P1 | Gate remote input behind clear user authorization | Planned |
| GI-088 | P1 | Show current resolution, frame rate, and latency when measured | Planned |
| GI-089 | P1 | Show CPU, memory, disk, and GPU telemetry with timestamps | Planned |
| GI-090 | P1 | Recover from disconnects and report the actual error | Planned |
| GI-091 | P1 | Support named PC profiles without hard-coded host assumptions | Planned |
| GI-092 | P1 | Show device task history and last verified state | Planned |

## P1 • Tools and connectors

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-093 | P1 | Provide a searchable tools and capabilities directory | Partial in source |
| GI-094 | P1 | Enable or disable tools individually | In source |
| GI-095 | P1 | Keep PowerShell and SSH read-only by default | In source; gateway policy test needed |
| GI-096 | P1 | Configure each integration in its own settings screen | Partial in source |
| GI-097 | P1 | List and manage MCP connector configuration | In source; connector test needed |
| GI-098 | P1 | Use a real web research integration for current facts | Planned in app |
| GI-099 | P1 | Connect supported calendar and mail tools only after setup | Planned |
| GI-100 | P1 | Show which tool ran and the actual returned result | Partial; improve per-step evidence |

## P1 • Privacy and security

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-101 | P1 | Use HTTPS for remote provider and terminal gateways | In source |
| GI-102 | P1 | Keep provider credentials in separate Keychain entries | In source |
| GI-103 | P1 | Add optional Face ID app lock | Planned |
| GI-104 | P1 | Encrypt local chat, draft, and task data at rest | Planned; design and migration review needed |
| GI-105 | P1 | Offer a user-controlled retention window and deletion | Partial; clear-all exists |
| GI-106 | P1 | Show what data leaves the phone and which provider receives it | Planned |
| GI-107 | P1 | Validate tool targets and commands before execution | In source; full gateway review needed |
| GI-108 | P1 | Add Keycloak sign-in without committing host-specific values or credentials | Planned; integration details remain private |

## P2 • Tasks, notifications, and performance

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-109 | P2 | Show task completion and required user action in notifications | Planned |
| GI-110 | P2 | Measure per-task latency and completion time | Planned |
| GI-111 | P2 | Offer a glanceable device/task widget | Planned |
| GI-112 | P2 | Use Live Activities for long-running tasks where permitted | Planned |
| GI-113 | P2 | Allow user-controlled scheduled checks and quiet hours | Partial; platform automation exists outside the app |
| GI-114 | P2 | Show resource/performance limits per task without claiming unmeasured values | Planned |

## P2 • Web parity and release quality

| ID | Priority | Feature | Status |
|---|---|---|---|
| GI-115 | P2 | Apply the same design language to the web interface | Planned |
| GI-116 | P2 | Keep web and iOS feature names and status labels consistent | Planned |
| GI-117 | P2 | Identify unsupported or unfinished features visibly | Planned |
| GI-118 | P2 | Run native simulator and UI regression tests for each phase | Workflow exists; current run pending |
| GI-119 | P2 | Verify a signed install and physical-device behavior before calling a release ready | Blocked until signing and device validation |

## Acceptance gates

1. **Visual:** inspect iPhone and iPad layouts at standard and accessibility text sizes; compare iOS 26 glass with the older-iOS fallback; verify Reduce Motion and contrast behavior.
2. **Chat:** test draft editing, retry, history search/reopen/delete, retention, interrupted requests, long conversations, and clean-text/code rendering.
3. **Model and tools:** test each provider independently; confirm Keychain separation, HTTPS rejection cases, true model inventory, actual tool output, no fabricated execution, and explicit approval for changes.
4. **Voice, browser, files, and devices:** require real end-to-end tests before marking any capability complete; report OS permissions and unavailable hardware constraints.
5. **Release:** require successful simulator/UI CI, an appropriately signed IPA, and physical-device install/use checks before describing the app as ready to install.
