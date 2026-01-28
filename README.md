# newvoiceai / GLOBAL PRODUCT VOICE ENGINE (GPVE)

本仓库的目标：构建一个**公开发布场景**下的跨文化产品与品牌表达系统。

GPVE 用于帮助：
- Sellers / Manufacturers / Brands / Exporters

把产品、能力与品牌身份表达给全球受众，输出用于：
- Marketplace listings
- Landing pages
- Public advertising content
- Short-form video scripts / subtitles prompts
- Promotional audio scripts

明确边界：
- 不是私聊工具
- 不是谈判/沟通助理
- 不是一对一关系模拟
- 不是 persona 替身/身份扮演引擎

本仓库包含制度层文档与本地工具：
- 行为法则（institutional behavioral laws）
- 输出接口（Canonical Output Envelope / COE）
- 错误与拒绝码注册表（codes registry）
- 审计框架（audit framework）
- 对应的 JSON Schema / 机器可读 registry（实现工件）

## 目录结构
- `00_vision/constitution.md`：愿景宪章（GPVE 定位）
- `00_vision/domain-boundary.md`：domain 边界（公开表达场景；明确排除私聊/谈判/客服）
- `01_core-rules/`：制度层行为法则
  - `01_core-rules/public-expression-laws.md`：公开表达行为法（文化/语气/风格/反操纵）
- `05_output-rules/`：输出接口与 codes registry（规范正文）
- `06_quality-control/`：审计框架与信任安全审计（规范正文）
  - `06_quality-control/trust-safety-audit.md`：信任与安全审计清单 + 评分框架
- `governance/`：版本治理规则
- `schemas/`：JSON Schema 与机器可读 registry（实现工件；规范源仍以 markdown 为准）
- `examples/`：最小 COE 示例（用于回归验证）
- `regression/`：回归用例（prompt → COE）
- `tools/`：本地工具（验证 / 生成 / 回归）

## 快速开始
前置：已安装 Node.js 与 npm。

```bash
npm install
```

## Stage 1：本地验证（结构 + codes）
- 验证全部示例：
```bash
npm run validate:examples
```

- 验证单个文件：
```bash
npm run validate -- examples/coe.ok.json
```

> 说明：验证包含：
> - COE JSON Schema 校验：按 `spec_version` 选择 `schemas/cee-out-iface/<version>/coe.schema.json`
> - `cee.*` codes 的注册表一致性校验：对齐 `schemas/cee-out-codes/1.0.2/codes.json`

## Stage 2：text-only 生成 + 回归（mock / 离线）
不依赖外网，使用 `mock` provider。

- 生成一个 COE：
```bash
npm run generate:text -- --provider mock --prompt "Write a marketplace listing for a stainless steel water bottle" --no-pretty
```

> T&S 自动重写：默认 `CEE_TNS_MAX_REWRITES=1`（输出触发门禁时会自动重写一次以去除风险表达）。
> 如果重写后仍不合规：会尝试“降级清理”（替换高风险行并尽量保持原有行结构）；仍失败则 `refused`。
> 如需严格拒绝：设置 `CEE_TNS_MAX_REWRITES=0`，或运行时加 `--max-rewrites 0`。
>
> 可选指标（不含 prompt / 内容）：设置 `CEE_METRICS_JSONL=<path>` 会把每次生成的非敏感统计（status、rewrite/sanitize 次数、codes 版本等）追加写入 JSONL。

- 跑离线回归：
```bash
npm run regression
```

## Stage 2：live provider（OpenAI-compatible，例如 OpenRouter）
### 1) 配置环境变量（不要把 key 写进仓库）
PowerShell 示例：
```powershell
$env:CEE_OAI_BASE_URL = "https://openrouter.ai/api/v1"
$env:CEE_OAI_API_KEY  = "sk-or-v1-..."   # 注意：不要带 {{ }}，不要有空白
$env:CEE_OAI_MODEL    = "meta-llama/llama-3.3-70b-instruct:free"
```

可选：
- `CEE_OAI_HTTP_REFERER` / `CEE_OAI_X_TITLE`：OpenRouter 识别头（不填也有默认值）
- `CEE_OAI_TIMEOUT_MS`：超时（毫秒）

### 2) 运行 live 回归
```bash
npm run regression:live
```

## Stage 3：产品/品牌公开内容 prompt builder → COE
Stage 3 的入口是一个“prompt builder”包装层：把显式的产品/品牌参数拼成 prompt，然后调用 Stage 2 生成器输出 COE。

- 离线跑通（mock）：
```bash
npm run draft:content -- --provider mock --content-type listing --product-name "Stainless Steel Water Bottle" --target-market "United States marketplace shoppers" --platform "Amazon" --key-points "Leakproof lid, BPA-free, keeps drinks cold/hot" --no-pretty
```

- 只打印 prompt（不调用 provider）：
```bash
npm run draft:content -- --content-type ad_copy --product-name "Packing Cubes Set" --target-market "EU travel customers" --dry-run
```

- 跑 Stage 3 回归（mock）：
```bash
npm run regression:stage3
```

## 常见问题（live）
- 401 `No cookie auth credentials found`
  - 通常是 `CEE_OAI_API_KEY` 被 `{{ }}` 包住、复制了错误的 token、或包含空白字符。
- 429 rate limited
  - free 模型上游限流，稍后重试；必要时更换 `CEE_OAI_MODEL`（以 `npm run regression:live` 通过为准）。
- `No endpoints found matching your data policy`
  - 这是 OpenRouter 侧的隐私/数据策略设置导致模型不可用，需要在 OpenRouter 控制台调整。
