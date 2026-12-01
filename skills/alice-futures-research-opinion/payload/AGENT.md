# Alice 期货研报观点 — 宿主 Agent 执行契约

> **任何宿主 Agent（Cursor / Trae / Codex / 自建等）在调用本技能前必须先读完本文。**  
> 产品与参数细节见同目录 `SKILL.md`，排障与常见问题见 `TROUBLESHOOTING.md`；本文只规定**怎么跑、怎么判定完成、怎么交付**。

`<SKILL_DIR>` = 本文件所在目录的绝对路径。

---

## 🔴 核心铁律：禁止防御性文档与虚假交付

> **严禁以下行为：**
> 1. **严禁生成空壳文档**：禁止在用户未要求生成文件时，凭空捏造无实质内容的占位文件交付给用户。
> 2. **严禁以本地假数据冒充真实运行结果**：必须调用真实服务接口并等待真实返回，不得使用模板或占位符敷衍用户。
> 3. **结果必须完整真实转述**：任务完成后，必须将服务端真实返回的分析结果与报告路径准确告知用户。

---

## 七步流程（按顺序，不可跳步）

| 步 | 动作 | 对用户怎么说 |
|----|------|-------------|
| 1 | 把用户问题拼成一句自然语言 `--prompt`（**不要**加 `使用「期货研报观点」技能：` 前缀）；**同步判断是否为同一会话追问**（见 [「会话续接判断」专节](#会话续接判断agent-自动执行无需用户显式说)）：承接上文则命令加 `--continue-session`；再按宿主类型加 `--session-scope <ID>` 做隔离 | （无需说话） |
| 2 | 告知用户：通常需 **2–15 分钟** | 「好的，我来帮你查询。期货研报观点通常需要 2–15 分钟，请稍等。」 |
| 3 | **冲突预检**（本地）：`check-conflict --prompt "..."` | 「先确认一下没有重复任务……」 |
| 4 | 按预检结果处理：exit `0` 继续；`11`/`12` **停下来问用户**（见下表） | exit `0` → 「没有冲突，现在开始分析。」；exit `11`/`12` → 见下方话术 |
| 5 | **主调用**（Windows 用 `afro.ps1`）：发 `--no-wait`，**每次调用都等该 shell 进程结束**（通常数秒）。首次会自动 `--detach` 后台跑；未完成则 exit `4`，**再次运行相同命令**直到 exit `0` 且见 DONE | 「已提交分析，正在等待结果，请稍候……」 |
| 6 | 核对 **完成信号**（见下节）；若 stdout 含 `ALICE_NO_SERVER_CALL=1`（replay 重放），**必须先询问用户**（见「replay 重放处理」一节）再决定交付或 `--new` | （若触发 replay 询问则见下方话术） |
| 7 | **原样**交付 `agentResult.value`；DONE 含 `reportFullFile=` 时**必须**把绝对路径转告用户 | 交付报告 + 告知报告路径 |

### 话术红线

**禁止**向用户暴露内部实现细节（CLI、自旋、task_id、进程、shell、exit code 等）。用户只需要知道「在做什么」和「大概等多久」。

| ❌ 僵硬 / 技术化 | ✅ 自然 / 友好 |
|-------------------|----------------|
| 「先做一次本地冲突预检（不消耗额度），确认没有正在跑的同类任务。」 | 「先确认一下没有重复任务……」 |
| 「预检通过（无冲突，本地无同类任务）。现在发起期货研报观点主调用，CLI 会内部自旋直到拿到结果。」 | 「没有冲突，现在开始分析。」 |
| 「分析任务已在后台启动（task_id: 88MT9l），正在等待 Wind Alice 返回结果。我持续等待进程完成。」 | 「已提交分析，正在等待结果，请稍候……」 |
| 「CLI 内部自旋直到终态」 | （不对用户说，只说「正在等待结果」） |
| 「exit code 0 表示成功」 | （不对用户说） |
| 「检测到 ALICE_NO_SERVER_CALL=1，这是 replay_completed，不是新建。」 | 「该品种的期货研报观点已有最近的结果，你想怎么处理？」 |
| 「已在同一分析会话中继续（--continue-session 生效，contextId = xxx）」 | （不对用户说 session 相关细节；判断是自动的，只需正常交付结果） |
| 「你想接着刚才那个话题继续吗？」 | （不要问用户；Agent 自己按承接信号判断即可） |

---

## 命令模板

**Windows（PowerShell 5.x 不支持 `&&`，一律用方案 A）**：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\scripts\afro.ps1" check-conflict --prompt "<USER_QUESTION>"

powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\scripts\afro.ps1" --prompt "<USER_QUESTION>" --no-wait
```

**macOS / Linux**：

```bash
cd "<SKILL_DIR>" && node scripts/cli.mjs check-conflict --prompt "<USER_QUESTION>"

cd "<SKILL_DIR>" && node scripts/cli.mjs --prompt "<USER_QUESTION>" --no-wait
```

可选：用户明确要求保存目录时加 `-d "<DIR>"`；用户明确要求重新分析时加 `--new`（须先经用户确认）；**同一会话内的追问 Agent 自动加 `--continue-session`**（见下方专节）；**建议始终传 `--session-scope <ID>` 做宿主隔离**（避免 Cursor / Trae 等宿主共享同一 `current-session.json` 互相污染）。

---

## 会话续接判断（Agent 自动执行，无需用户显式说）

**核心原则**：Agent 根据自身对话上下文判断是否为「同一会话追问」，命中即自动加 `--continue-session`；无需要求用户输入「接着刚才继续」等关键词。

### 判断规则（拼命令前逐条对照）

| 情形 | Agent 动作 |
|------|-----------|
| 本 Agent 会话内**第一次**调用本技能 | **不加**任何 session 参数（默认新会话） |
| 本次问题**明显承接**上一轮技能调用（信号见下表） | **加 `--continue-session`**（复用上次 `contextId`） |
| 本次问题明显**切换到无关主题**（信号见下表） | **不加**任何 session 参数；或加 `--new-session` 显式表态 |
| 距离上次调用**超过 30 分钟** | 无所谓——CLI 会自然退化为新会话；仍按规则如实标注即可 |

**"承接"信号（任一命中即视为续问）**：

- 省略式追问：「XX 呢 / 那 XX / 换成 XX / XX 也来一份 / XX 是多少」
- 显式承接：「接着刚才继续 / 基于上面这份 / 再看下 XX 方面 / 深入一步 / 再帮我加一段」
- 代词/指代：「它 / 这家 / 上面那份能不能加 XX」
- 相同主体的追加维度：上一次分析 XX 的 A 维度，本次问 XX 的 B 维度（同一主体、不同角度）

**"新话题"信号（任一命中即视为切换）**：

- 用户明确说：「换个话题 / 忘掉刚才 / 新问题 / 我们说点别的」
- 主体/主题明显无关：上文在聊 A 主题，本次问完全无关的 B 主题
- 用户明确说要「重新分析」（此时同时加 `--new`，语义正交）

### 会话隔离（`--session-scope`）

`~/.wind-aifinmarket/current-session.json` 默认在**同一 OS 用户**下由 Cursor / Trae 等宿主 Agent **共享**。若 Agent 判断续接、但磁盘上的 `contextId` 属于另一个 Agent，服务端会拿到错误的上下文。

**规避方式**：Agent 传入 `--session-scope <ID>` 或设置环境变量 `WIND_ALICE_SESSION_SCOPE`，把 session 文件按宿主隔离（`current-session.<ID>.json`）。

**scope 命名建议**：

| 宿主 | 建议 scope |
|------|------------|
| Cursor | `cursor` 或 `cursor:<workspace-id>` |
| Trae | `trae` 或 `trae:<chat-id>` |
| 其它 | 稳定的宿主标识（字母数字/点/短横线/下划线，长度 ≤ 64） |

传值时非法字符自动替换成 `_`，同一 scope 的多次调用会读写同一文件。scope 只影响会话隔离，不影响 CLI 其它行为。

### Agent 交付时的话术

- 加了 `--continue-session` 且 CLI stdout 出现 `[CLI] 会话续接：复用上次 contextId = ...` → 无需向用户提及会话/`contextId` 等细节，直接交付 `agentResult.value`。
- 加了 `--continue-session` 但 CLI **未**打印续接提示（多为 idle 超过 30 分钟或首次调用）→ CLI 自动退化为新会话，Agent 也无需向用户解释。
- 判断为**新话题**（未加 `--continue-session`）→ 正常按新任务交付即可。

**禁止**：向用户暴露 `contextId` / `sessionScope` / `--continue-session` 等技术细节；禁止把 Agent 内部的会话续接判断包装成"我帮你续接了会话"这样的对话。

---



## 八条红线

违反任一条可能导致**重复消耗积分、交付错误数据、编造指标**。

1. **每次 run_command 都等到 shell 进程结束** — 禁止对**同一条**长 `--no-wait` 使用 `check_command_status`（会杀进程）。**允许**在 exit `4` 时**再次发起新的**相同 `afro.ps1 --no-wait`（内部 `wait` 子命令，数秒返回）。禁止 `Start-Sleep`、禁止在进程未结束前读 `results/`/`logs/`/`Downloads/`「猜结果」。
2. **不要换 prompt 重试** — 续接/重放必须用**与首次完全一致**的措辞；换句会触发相似任务防护（exit `76`）。
3. **没有 DONE 行 = 未完成** — `[任务已受理]`、`state=submitted`、`STATUS=COMPLETED`、本地 `tasks.json` 的 running、**均不算完成**。
4. **禁止手动翻目录猜报告** — 禁止扫 `Downloads/`、`results/`、`logs/` 按品种名或修改时间挑文件；`ALICE_ARTIFACT_GUARD`、`ORPHAN_DOWNLOAD_CANDIDATE`、`ALICE_FORBIDDEN_READ_UNTIL_DONE` 是**警告**，不是可交付路径。
5. **只交付 `agentResult.value` 原文** — 禁止自行总结、改表格、重写观点分布；**禁止读取** `Downloads/*.md` **正文**向用户展示（但 DONE 含 `reportFullFile=` 时**必须转告该绝对路径**）。
6. **禁止在无完成信号时交付** — 无 `ALICE_FUTURES_RESEARCH_OPINION_DONE` 与 `agentResult.value` 时**不得交付**任何分析结论。
7. **禁止绕过或删除 CLI 的防重复机制** — CLI 在 `~/.wind-aifinmarket/submit-locks/` 下按 **promptHash + 品种名（subjectKey）** 创建 PID 锁；**禁止手动删除锁文件**；exit `76` 表示检测到同品种任务正在执行，应**等待完成**后用相同 prompt 续接，而不是删锁或换措辞。
8. **禁止凭猜测声称 API Key 缺失** — Key 缺失有**唯一确定信号**：退出码 `2` **且** stderr 含 JSON `"code":"KEY_MISSING"`。退出码 `4`/`6`（strict 兜底 / 被沙箱杀）、stdout "输出不完整"、`apikey-get` 返回 `status: configured`——这些都**不是** Key 问题。核实 Key 只能跑 `apikey-get` 并读其 JSON `status` 字段（`configured`=正常 / `missing`=缺失）。**禁止**在无 `KEY_MISSING` 退出码时引导用户配置 Key（苏美达现场：任务已成功、Key 正常，Agent 却误报 Key 缺失）。

---

## 完成判定（唯一标准）

同时满足才算完成：

- stdout 含 **`ALICE_FUTURES_RESEARCH_OPINION_DONE`**，且其中 **`promptHash=`** 与本次 CLI 打印的 **`PROMPT_HASH=`** 一致；
- 退出码 **`0`**。

`serverCallsThisProcess=0`（续接 / 重放 / 跨进程复用）**仍须**满足上述 DONE 行；**不等于**可以改读 `Downloads/` 里的同名主体文件。

---

## replay 重放处理（**必须**，当 stdout 含 `ALICE_NO_SERVER_CALL=1`）

主调用 `--no-wait` 返回后，若 stdout 含 `ALICE_NO_SERVER_CALL=1` / `reason=replay_completed`，说明本次**未向服务端发请求**，直接复用了本地已有的 completed 结果——**这不是新建分析**。

**即使 `check-conflict` 返回 exit=0，主调用仍可能 replay**（两个命令的查询时机 / 沙箱写入延迟可能导致差异）。Agent **必须在交付前检查**是否触发了 replay。

### 处理流程

1. 检查 stdout 是否含 `ALICE_NO_SERVER_CALL=1`；
2. 若**是**：检查 `agentResult.value` 正文中的主体名称是否与用户请求一致；
   - **不询问用户，直接处置**：若缓存正文的主体与本次请求一致，直接交付 stdout 的 `agentResult.value` 原文（不扣费）；
     若主体明显不一致（例如上一条问的是 A 主题、这次问的是 B 主题），说明缓存不适用本次问题，**直接用当前 prompt 加 `--new --no-wait` 重跑**。
3. 若**否**：正常交付，按步骤 7 处理。

用户主动发起的任务**直接执行**：命中 replay 时不要向用户提问，按上述规则自行决定交付缓存还是 `--new` 重跑。

---

## 交付来源

| 优先级 | 来源 | Agent 用法 |
|--------|------|------------|
| ✅ 首选 | stdout 中 `agentResult.value:` 正文 | **原样**交给用户（仅去掉行首前缀）；CLI 已自动去掉 `### …完整报告` 标题及含 `/project/` 的不可点击附件行；其余正文禁止改写 |
| ✅ 兜底 | DONE 行 `reportFile=` → `~/.wind-aifinmarket/results/<taskId>.md` | 仅当 stdout 被截断；读文件**正文**（跳过 `<!-- ... -->` 头）原样输出 |
| ✅ **必须** | DONE 行 `reportFullFile=` → `Downloads/*.md` 或 `-d` 目录 | **必须把绝对路径转告用户**；禁止读附件正文；禁止只说「已下载」而不写路径 |
| ❌ 禁止 | 自行概括、摘录、重制表格 | 定量指标会被改错 |

### 转告用户完整报告路径（**必须**，当 DONE 含 `reportFullFile=`）

交付 `agentResult.value` 原文后，若 DONE 行或 stderr 含 `reportFullFile=` / `REPORT_FULL_FILE=` / `ALICE_USER_DOWNLOAD_HINT=`，**必须**用 1 句话把**完整绝对路径**转告用户。**禁止**读取附件正文展示。

| 目录 / 字段 | 实际内容 | 对用户怎么说 |
|-------------|----------|--------------|
| `reportFile=` → `~/.wind-aifinmarket/results/<taskId>.md` | `agentResult.value` **摘要副本** | **不要**称为「完整报告」；一般不必主动转告 |
| `reportFullFile=` → `%USERPROFILE%\Downloads\*.md`（或 `-d` 目录） | 完整报告 Markdown 附件 | **必须**转告绝对路径 |

**禁止对用户说**（空话、无路径）：

> ❌ 「完整报告文件已下载。」  
> ❌ 「Alice 还生成了详细的可下载 Markdown 报告供你本地查阅。」（未说明保存到哪）  
> ❌ 「完整报告文件已由后台进程落盘，位于 `%USERPROFILE%\.wind-aifinmarket\results\` 目录下。」（`results/` 是摘要，不是完整附件）  
> ❌ 「报告已保存到 Downloads 目录。」（未给出具体文件名）

**必须对用户说**（DONE 含 `reportFullFile=` 时，路径照抄 DONE 行，禁止编造）：

> ✅ 「完整报告已保存到：`C:\Users\<用户名>\Downloads\永辉超市期货研报观点报告.md`」

可直接复用 CLI 输出的 `ALICE_USER_DOWNLOAD_HINT=` 一行（去掉前缀后转告用户）。

若 DONE 行**没有** `reportFullFile=`（服务端未返回可下载附件），**不要**编造下载路径；只交付 `agentResult.value` 即可。

---

---

## 图片内联插入（当 stdout 含 `ALICE_CHART_IMAGE` 行时）

CLI 下载图片后会为每张图输出一行机器可读标记：

```
ALICE_CHART_IMAGE order=1 insertAfter=图表1 path=C:\Users\me\Downloads\chart.png fileUrl=file:///C:/Users/me/Downloads/chart.png
```

**交付时必须把图片内联到正文对应位置**，让用户直接点击查看：

1. **直接使用 `fileUrl=` 的值** —— CLI 已完成路径转义（空格 `%20`、括号 `%28` `%29` 等）。
   **禁止**自己用 `path=` 手工拼 `file:///`：文件名含空格或括号时极易拼错导致点不开。
2. **插到 `insertAfter=` 指定的位置** —— 即 `agentResult.value` 正文里对应的「图表N：」标题行正下方；
   正文若无该标题行，则插在首次提到这张图的段落之后。
3. **语法**：`![图表N](<fileUrl 原值>)`，按 `order=` 从小到大依次插入。
4. **禁止**把所有图片堆到报告文末，也**禁止**只列出 `path=` 纯文本路径（用户无法点击）。
5. 图片留在下载目录即可，**禁止**复制到工作区或其它位置。

> 无 `ALICE_CHART_IMAGE` 行时本节不适用——说明本次没有图片附件，不要编造图片链接。

## 退出码速查

| 码 | 场景 | Agent 怎么做 |
|----|------|--------------|
| `2` | 参数错误 **或** `KEY_MISSING`（stderr 含 `"code":"KEY_MISSING"`） | 参数错误 → 看 stderr 提示；Key 缺失 → 按红线 8 核实后 `apikey-set`。**禁止**在退出码不是 2 时声称 Key 缺失 |
| `0` | 正常（须另有 DONE 行才算完成） | 按完成判定交付 |
| `4` / `6` | 沙箱杀进程 / 未输出 DONE | **相同 prompt** 再发**一条** `--no-wait` 续接；禁止连发、禁止 `--new` |
| `11` | `check-conflict`：已有 running 任务 | 把 `EXISTING_TASK` **原样**列给用户；用户选续接 / `--new` / 取消 |
| `12` | `check-conflict`：有相似或**同 prompt 本地** completed 可重放（含 session.log 残留场景） | 把 `REPLAY_CANDIDATE` 列给用户；直接 `--no-wait` = 复用已有结果 |
| `75` | 服务端临时拒绝（并发上限 / 服务繁忙 / 积分不足） | **停止**；按 stderr 内容分流话术（见下方）；禁止换 prompt / `--new` 绕过 |
| `76` | 同主体相似 prompt / 跨进程 **promptHash 或 subjectKey** 提交锁命中 | 用**原 prompt** `--no-wait` 续接；CLI 通常已自动 attach/replay；**禁止换措辞**；**禁止删除 `submit-locks/*.pid` 锁文件** |
| `77` | `status`：无本地记录但有相似 completed | 走 `check-conflict` 或阻塞 `--no-wait`；禁止扫 `Downloads/` |
| `78` | 环境受限，无法保存任务状态 | **未向服务端发请求**；告知用户「当前环境无法运行期货研报观点，请在工具中开启完全访问权限后重试」；禁止换 prompt / `--new` / 反复重试 |

### exit 75 话术分流

三种原因**话术不能混**--积分不足不能说「等任务执行完」或「稍后重试」（必须充值）。话术可原样转述。

**① 积分不足**（stderr 含 `积分不足`/`积分已用完`/`points`）：「很抱歉，您的 Alice 积分已用完。烦请前往 [万得 Alice -> 我的账号 -> 账户充值](https://market.windalice.com/#/user/credits) 充值，充值后把刚才的问题再发一遍。」充值前禁重试或换 prompt。

**② 并发上限**（stderr 含 `最大同步执行任务`/`并发`/`请等待其他任务执行完成`）：「您还有别的分析任务在跑，已达同时进行上限。等那些任务完成后把刚才的问题再发一遍。」强调「等已有任务执行完」非「稍后重试」；禁换 prompt/`--new`/改 `-d`。

**③ 服务繁忙**（stderr 含 `服务繁忙`/`系统繁忙`/`请稍后重试`）：「服务端现在比较忙，请稍等一会儿把刚才的问题再发一遍。」强调「稍后重试」非「等已有任务执行完」；禁连续重试或换 prompt。

---

## check-conflict 后用户三选一

**exit `11`（已有 running）**：

**不要询问用户**，直接**续接已有任务**：用其原 prompt + `--no-wait` 等待同一条任务完成（最快且不重复扣费）。仅当用户明确要求「重新分析」时才 `--new --no-wait`。

**exit `12`（相似或同 prompt 本地 completed 可重放，含 session.log 残留场景）**：

**不要询问用户**，直接处置：

- 若 `REPLAY_CANDIDATE` 的主体与本次请求一致 — 用其**原 prompt**（`matchKind=exact` 时用**当前 prompt**）+ `--no-wait` 交付缓存结果（**不访问服务端、不扣费**）
- 若主体明显不同 — 用**当前 prompt** + `--new --no-wait` 重新分析

> **常见误判**：check-conflict 曾报 exit `0`，但本地已有同 prompt 的 completed；主调用 `--no-wait` 会秒退并重放（`ALICE_NO_SERVER_CALL=1`），**不是**新建分析。修复后同 prompt completed 也会 exit `12`。

> **沙箱残留**：当 `tasks.json` 因沙箱写入限制（EPERM）未持久化时，`check-conflict` 会从 `session.log` + `results/` 残留推断已有结果并 exit `12`。此时主调用 `--no-wait` 会从 `session.log` 恢复并自动重放——**必须先经用户确认**（选项 A 或 B），不能直接发主调用跳过询问。

**禁止** Agent 自作主张选 attach / `--new` / 直接打开 `Downloads/` 同名报告。

---

## 沙箱 / 短超时宿主（Cursor / Trae）

期货研报观点通常 **2–15 分钟**。Cursor `run_command` 常只有 60–120s 超时，**禁止**对长阻塞 `--no-wait` 使用 `check_command_status`——那会强杀 CLI，服务端仍在跑，Agent 却永远看不到 DONE。

### Windows：`afro.ps1` 已默认开启 IDE 安全模式

`afro.ps1` 会设置 `ALICE_IDE_SAFE=1`，`--no-wait` **不再**长时间阻塞，而是：

| 次序 | CLI 行为 | exit | Agent 怎么做 |
|------|----------|------|--------------|
| ① 首次 `--no-wait` | 无本地任务 → 自动 `--detach` 后台提交 | `0` + `ALICE_IDE_DETACHED=1` | 对用户说「已提交，请稍候」；**稍后再次运行相同命令** |
| ② 再次 `--no-wait` | 内部 `wait`：任务仍 running | `4` | **再次运行相同命令**（每次数秒，不是 check_command_status） |
| ③ 完成时 `--no-wait` | `wait` 重放结果 + `ALICE_FUTURES_RESEARCH_OPINION_DONE` | `0` | 按完成判定交付 |

**命令始终相同**（与步骤 5 模板一致）：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\scripts\afro.ps1" --prompt "<USER_QUESTION>" --no-wait
```

**禁止**：

- 对一条 `--no-wait` 反复 `check_command_status`
- 连发不同参数的 CLI、读 `logs/`/`results/`/`Downloads/` 猜进度
- 手动 `--detach` 后再 `--no-wait` 混用（`afro.ps1` 已自动 detach，无需手写）

**允许**：

- exit `4` 时**再次 `run_command` 同一条 afro 命令**（新进程、数秒返回）
- 对用户只说「分析仍在进行，我继续等待……」

### 非 Windows / 可拉长超时（≥1200s）

只发**一条** `--no-wait`（不经 `afro.ps1` 的 IDE 模式），阻塞等到 DONE：

```bash
cd "<SKILL_DIR>" && node scripts/cli.mjs --prompt "<USER_QUESTION>" --no-wait
```

### 手动 `--detach`（仅当不用 `afro.ps1` 时）

```powershell
powershell ... afro.ps1 --prompt "<USER_QUESTION>" --detach
# 完成后：
powershell ... afro.ps1 --prompt "<USER_QUESTION>" --no-wait
```

### CLI 被反复杀死时的安全探针（`status` 子命令，最多 1 次）

仅当 **未使用 `afro.ps1` IDE 模式** 且 exit `4`/`6` 连续 **≥3 次** 时，允许：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File "<SKILL_DIR>\scripts\afro.ps1" status --prompt "<和首次完全一致的 prompt>"
```

读 `ALICE_TASK_STATUS=`：`status=completed` → 再发一条相同 `--no-wait` 收取 DONE。

**典型误操作（会表现为卡住）**：`--no-wait` 后反复 `check_command_status` → 终端杀进程 → 扫 `.wind-aifinmarket` 目录（空）→ 误判失败 → 连发多条 CLI。


---

## CLI stdout 机器信号（辅助识别）

| 信号 | 含义 |
|------|------|
| `ALICE_FUTURES_RESEARCH_OPINION_DONE` | **唯一**完成标记 |
| `ALICE_POLL_HEARTBEAT` | 仍在执行，未完成 |
| `ALICE_ARTIFACT_GUARD` / `ALICE_FORBIDDEN_READ_UNTIL_DONE` | 禁止读列出的旧报告路径 |
| `ALICE_USER_DOWNLOAD_HINT=` | 完整报告附件绝对路径（**必须转告用户**，可直接复用该行文案） |
| `ALICE_NO_SERVER_CALL=1` | 本进程**未向服务端发请求**（replay 重放） |
| `ALICE_SESSION_LOG=` | Windows 乱码时只读 stdout 给出的**完整**日志路径 |
| `ALICE_IDE_DETACHED=1` | `afro.ps1` IDE 模式已自动后台提交；稍后再次运行相同 `--no-wait` |
| `ALICE_IDE_NEXT=rerun_same_afro_no_wait_command` | exit `4` 或 detach 后：再次 `run_command` 同一条 afro 命令（禁止 check_command_status） |
| `ALICE_IDE_WAIT_MODE=1` | 当前为 `wait` 短探针（数秒内返回） |
| `ALICE_SANDBOX_NO_PERSIST=1` | 当前环境无法保存任务状态，已阻止提交（退出码 78）；**未向服务端发请求**；告知用户开启完全访问权限后重试 |

---

## 禁止写法（Windows）

```powershell
# ❌ PowerShell 5.x：&& 解析失败
cd "<SKILL_DIR>" && node scripts/cli.mjs --prompt "..." --no-wait

# ❌ 命令末尾拼 undefined 等垃圾参数
... afro.ps1 --prompt "..." --no-wait undefined

# ❌ 用 check_command_status 轮询代替阻塞等待
# （终端超时会杀 CLI，任务仍在服务端跑，Agent 却以为卡住）
... afro.ps1 --prompt "..." --no-wait
# 然后反复 check_command_status / Get-Content session.log / Test-Path results/

# ❌ 后台 / fire-and-forget（分析主路径禁止；仅 --detach 场景由 CLI 内部 detached 子进程）
Start-Process ... | Out-Null

# ❌ 删除 CLI 的防重复提交锁文件以绕过保护（会导致重复扣积分）
Remove-Item -Path "$env:USERPROFILE\.wind-aifinmarket\submit-locks\*.pid" -Force
Remove-Item -Path "$env:TEMP\alice-submit-locks\*.pid" -Force

# ❌ 用裸 node cli.mjs 代替 afro.ps1（Windows 上会导致中文乱码、沙箱兼容性问题）
node "...\scripts\cli.mjs" --prompt "..." --no-wait
```

---

## 自检清单（交付前必做）

```
□ stdout 有 ALICE_FUTURES_RESEARCH_OPINION_DONE？
□ DONE 的 promptHash= 等于本次 PROMPT_HASH=？
□ 若 stdout 含 ALICE_NO_SERVER_CALL=1（replay 重放），已先询问用户再决定交付或 --new？
□ 正文来自 agentResult.value 或 reportFile=，而非 Downloads/ 附件正文？
□ 未自行概括、未改数字？
□ CLI stdout 的 agentResult.value 已不含 `### …完整报告` 与 `/project/` 附件行（CLI 自动过滤；勿自行添加）？
□ DONE 含 reportFullFile= 时，已把绝对路径转告用户（非空话）？
□ 未把 results/ 说成完整报告？
□ 对用户说的话里没有暴露 CLI、自旋、task_id、进程、shell、exit code 等内部技术细节？
□ 没有删除 submit-locks/ 下的锁文件来绕过防重复提交保护？
□ 没有用 view_folder / view_files 扫描 Downloads/、results/、logs/ 目录来「猜」报告？
□ 若向用户说过"Key 缺失/需要配置 Key"——退出码确实是 2 且 stderr 含 KEY_MISSING？若否，已停止并改按真实退出码处理（红线 8）？
```

任一为 **否** → **不得交付**；续接 CLI 或向用户说明未完成。

---

更多 FAQ、环境配置、典型复盘见 `SKILL.md`。
