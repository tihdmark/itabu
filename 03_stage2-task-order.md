# newvoiceai / GPVE — Stage 2 任务顺序（禁止越界）

## Stage 2 目标（本阶段只做这些）
交付物仅包含：
1. 一个**本地可运行**的 text-only 生成入口（CLI 或脚本），能调用“一个”LLM Provider 生成 text segment，并输出 COE JSON。
2. 生成结果必须能通过现有验证：
   - 结构/字段约束（对齐 CEE-OUT-IFACE）
   - `cee.*` codes 的注册表一致性（对齐 CEE-OUT-CODES）
3. 最小的失败/拒绝映射：Provider 失败/拒绝时，输出必须是可预测的 COE（`status=error|refused`），并使用 registry 中存在的 `cee.*` codes。
4. 最小可复现回归：一组“输入样例 → 输出 COE”回归脚本/用例，确保 provider 替换或 prompt 微调后不会破坏接口与 codes。

> 本阶段核心目标：让 GPVE 接入“真实生成”后，仍然保持 **结构稳定 + 失败可控 + code 可审计**。

## Stage 2 严格边界（本阶段不做）
以下内容全部推迟（禁止渗透）：
- 私聊/谈判/一对一沟通辅助（GPVE 输出假定用于公开发布）
- 角色扮演、身份替代、人格模拟
- 多模态生产（音频/字幕/视频等），仅 text segment
- 多供应商路由、fallback 体系、可观测性平台化（只允许单 provider）
- UI、账号体系、权限系统、计费/配额
- 线上部署、服务化、数据库、队列、缓存
- 训练/微调、RAG/向量库
- 任何对制度文档（GPVE-CORE-BL / CEE-OUT-IFACE / CEE-OUT-CODES / CEE-QA-AUDIT）的“改写以适配实现”

## 前置对齐（必须先确认）
- 规范优先级（高 → 低）：适用法律与 Operator 部署策略 > GPVE-CORE-BL > CEE-OUT-IFACE > Operator 配置（非破坏性定制） > 用户指令
- 输出契约：所有输出（成功/拒绝/错误）必须可表示为 COE（见 `05_output-rules/interface-spec.md`）
- codes：`cee.*` 必须来自注册表（见 `05_output-rules/code-registry.md` 与 `schemas/cee-out-codes/1.0.2/codes.json`）

## 任务顺序（按此执行，不额外追加“顺便做一下”）

### 1) 定义 Provider 抽象层（为可替换性做最小准备）
目的：在不引入多路由的前提下，确保后续替换 provider 时不破坏 COE 产出与错误映射。
- 新建（建议）：`tools/providers/`
- 定义最小接口：`generateText(prompt, params) -> { text } | { refusal } | { error }`
- 秘钥只允许通过环境变量注入（不得写入仓库）
- 完成标准：本地可用一个 mock provider 跑通全流程（不依赖外网）

### 2) 实现 text-only COE 生成入口（CLI）
目的：把“公开发布内容生成”接入到 COE，并且输出结构严格受控。
- `tools/coe-generate-text.mjs`
- 输入：prompt 来自参数或 stdin；市场/语言等必须是**显式参数**（禁止从用户身份/地理推断）
- 输出：打印 COE JSON（`spec_version` 采用稳定版本，例如 1.1.0；segments 至少 1 个 text）
- 完成标准：对任意正常输入，产出 `status=ok` 且 `npm run validate -- <output>` 通过

### 3) 失败与拒绝映射（cee.* codes）
目的：让失败可观测、可回归、可审计，且不泄露内部信息。
- Provider 超时/不可用/无响应 → `cee.err.provider.timeout|unavailable|invalid_response`
- 内部异常 → `cee.err.runtime.internal`
- 明确的政策拒绝（可安全判定）→ `status=refused` + `cee.ref.policy.*`
- 约束：不得发明新的 `cee.*` codes；不得用 `x.*` 作为 refusal reason

### 4) 生成后强制验证（L0 + codes）
目的：确保任何“真实生成”的输出不会破坏接口契约；一旦破坏必须以结构化失败终止。
- 生成后必须调用本仓库验证器（或直接复用其函数）
- 若验证失败：输出 `status=error`，code 使用 `cee.err.output.envelope_invalid`

### 5) 最小回归套件（prompt → COE）
目的：为未来 provider 替换、prompt 调整提供“不会破坏契约”的回归保障。
- 至少包含：普通公开内容请求 / 需要拒绝的高风险请求 / 故障模拟
- 完成标准：一条命令跑完：生成 → validate → 汇总结果（失败即非零退出码）

### 6) 自审门禁与审计元数据（至少 L0 + L1）
目的：对齐 `06_quality-control/audit-framework.md` 的“出厂门禁”要求：在输出 `status=ok|partial` 前，必须完成最低限度的 L0 + L1 检查，并且能以机器可读方式表达。
- L0：结构 + codes
- L1：最小硬性禁止项检查（不确定则 fail-safe）
- 若门禁无法执行：输出 `status=error` + `cee.err.audit.unavailable`

## 完成即止
完成上述 1–6 后，本阶段结束；任何新增需求进入下一阶段重新排期。
