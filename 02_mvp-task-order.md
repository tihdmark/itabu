# newvoiceai / GPVE — MVP 任务顺序（禁止越界）

## MVP 交付定义（本阶段只做这些）
交付物仅包含：
1. 现有制度文档与 schemas 的“可运行验证”能力（本地验证 COE 输出是否符合 schema 与 codes registry）。
2. 一组最小可用的示例输出（COE JSON），用于回归验证。

> 本 MVP 目标：让任何人拿到这些规范后，能用一条命令验证“输出结构与错误/拒绝码是否合规”。

## MVP 严格边界（本阶段不做）
以下内容全部推迟到下一阶段（禁止在本阶段渗透）：
- 任何真实的生成引擎/模型调用（LLM、TTS、ASR、视频生成等）
- 音频/字幕/视频等多模态生产能力（只保留接口层面的结构，不做产出实现）
- 多供应商路由、fallback 体系、可观测性平台化
- UI、账号体系、权限系统、计费/配额
- 线上部署、服务化、数据库、队列等工程化扩展

## 任务顺序（按此执行，不额外追加“顺便做一下”）

### 1. 建立使用入口文档
- 新建：`README.md`
- 内容仅包含：项目目的、目录说明、如何运行验证命令（不写产品路线图）
- 完成标准：新人只读 README 就能在本地跑通验证示例。

### 2. 准备最小示例输出（COE）
- 新建目录：`examples/`
- 新建 3 个示例 JSON：
  - `examples/coe.ok.json`（status=ok，至少 1 个 text segment）
  - `examples/coe.refused.json`（status=refused，带 `refusal.reason_code`）
  - `examples/coe.error.json`（status=error，带 `errors[].code`）
- 完成标准：3 个示例都能通过 schema 校验；并且 `cee.*` codes 均存在于 codes registry。

### 3. 初始化本地验证工具链（Node）
- 新建：`package.json`
- 仅安装必需依赖（用于 JSON Schema 校验）
- 完成标准：`npm run validate -- examples/coe.ok.json` 可运行。

### 4. 实现 COE 验证 CLI（结构 + codes）
- 新建：`tools/coe-validate.mjs`
- 功能仅包含：
  1) 根据 `spec_version` 自动选择 `schemas/cee-out-iface/<version>/coe.schema.json`
  2) JSON Schema 校验（COE 结构）
  3) 校验 `errors[].code` / `refusal.reason_code` 中的 `cee.*` 是否存在于 `schemas/cee-out-codes/1.0.2/codes.json`
- 完成标准：对 examples 逐个执行验证均通过；故意篡改一个 code 时能失败并提示原因。

### 5. 回归命令固化
- 在 `package.json` 增加脚本：
  - `validate`：验证单个文件
  - `validate:examples`：验证 `examples/` 下所有示例
- 完成标准：一次命令能完成全量示例回归。

## 完成即止
完成上述 1–5 后，本阶段结束；任何新增需求进入下一阶段重新排期。