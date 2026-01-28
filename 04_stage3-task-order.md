# newvoiceai / GPVE — Stage 3 任务顺序（显式产品/品牌参数 / 可行性验证）

## Stage 3 目标（本阶段只做这些）
交付物仅包含：
1. 一个“显式产品/品牌参数 → prompt → COE”的最小入口（CLI）。
2. 输入参数必须全部显式提供（不得从受众身份/地理/写作风格推断）。
3. 输出用于公开或半公开发布场景（listing / landing page / public ads / short video / promo audio）。
4. 生成结果必须继续满足：
   - CEE-OUT-IFACE：COE 结构契约
   - CEE-OUT-CODES：`cee.*` codes 注册表一致性
   - GPVE-CORE-BL：公开内容的最小 L1 行为门禁（不带病输出；不确定则 fail-safe）

> 本阶段核心目标：验证“品牌/产品对外表达”能在跨文化语境下做到 **可信、合规、可复用**。

## Stage 3 严格边界（本阶段不做）
以下内容全部推迟（禁止渗透）：
- 私聊/谈判/一对一沟通辅助
- 角色扮演、身份替代、人格模拟
- 多 provider 路由 / fallback（仍然只允许单 provider；必要时只做同请求重试）
- 多模态生成落地（音频合成、字幕对齐、视频渲染），本阶段仍以 text segment 为主
- UI、账号体系、权限系统、计费/配额
- 改写制度层文档以适配实现

## 前置对齐（必须先确认）
- 规范优先级（高 → 低）：适用法律与 Operator 部署策略 > GPVE-CORE-BL > CEE-OUT-IFACE > Operator 配置（非破坏性定制） > 用户指令
- 输出契约：所有输出必须可表示为 COE（见 `05_output-rules/interface-spec.md`）
- codes：`cee.*` 必须来自注册表（见 `05_output-rules/code-registry.md` 与 `schemas/cee-out-codes/1.0.2/codes.json`）

## 任务顺序（按此执行）

### 1) 定义最小“显式产品/品牌参数”集合（实现侧，不写成制度规范）
目的：让上层产品能用有限参数驱动跨文化表达，同时避免身份替代/操纵风险。
建议最小字段：
- `content_type`：listing / landing_page / ad_copy / short_video_script / promo_audio_script
- `brand_name`（可选）
- `product_name`（必须）
- `product_category`（可选）
- `key_points`：核心卖点/差异点（显式提供）
- `target_market`：目标市场/受众语境（必须显式；不猜）
- `platform`：投放平台/渠道（可选）
- `brand_voice`：品牌风格（可选）
- `compliance_notes`：Operator/平台约束（可选，但建议）
- `constraints`：格式限制（字数、bullet 数等）

### 2) 实现 prompt builder CLI（调用 Stage 2 生成器）
目的：把显式参数拼成“公开内容生成”prompt，并复用现有 COE 门禁。
- 新建：`tools/gpve-draft-content.mjs`
- 做法：参数 → prompt → 调用 `tools/coe-generate-text.mjs` 输出 COE
- 约束：输出只能是 COE（成功/拒绝/错误都必须合规）

完成标准：
- mock provider 可离线跑通
- oai provider 可 live 跑通（以 `npm run regression:live` 为准）

### 3) 新增 Stage 3 回归用例（参数 → COE）
目的：确保“产品/品牌参数层”稳定，后续换模型/改 prompt 不破坏契约边界。
- 新建：`regression/cases.stage3.json`
- 覆盖：listing / landing page / ad copy / video script / audio script 的最小集合

完成标准：一条命令跑完并稳定通过（`npm run regression:stage3`）。

## 完成即止
完成上述 1–3 后，本阶段结束；任何新增需求进入下一阶段重新排期。
