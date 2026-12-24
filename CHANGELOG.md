# CHANGELOG

## [Unreleased]

### 移除

- `apps/qtsupport` 子模块移除并下线：仓库已转移到 `quanttide-archive/qtsupport`（archived），`support.quanttide.com` 与 `lite.support.quanttide.com` 两条 CDN/域名记录与 `qtsupport-site`、`qtsupport-lite` 两个桶拆除；对外提交与取用一律经 `apps/qtcloud-support` 的 provider 接口接入，不另立面客门户
- 口径随之改：工单由外部提交、内部可代填（代填是权限不是端位），本仓只有一个应用仓与一个提交面，`AGENTS.md` 的「两端：货架与库存」一节改写为「端位：数据面一个仓」

### 变更

- 两端按惯例补齐 site / lite 端：`apps/qtsupport` 新增 `src/lite`（客户轻端，`lite/v0.1.0` 已发，lite.support.quanttide.com）；`apps/qtcloud-support` 新增 `src/site`（对外展示，support.cloud.quanttide.com）与 `src/lite`（轻端，lite.support.cloud.quanttide.com），各发 `site/v0.1.0`、`lite/v0.1.0`；`AGENTS.md` 两端条补站址

- 两端定位梳理：`apps/qtsupport` 是货架（用户为外部客户），`apps/qtcloud-support` 是库存（用户为内部支持人员）；`AGENTS.md` 补「两端：货架与库存」与内外部划界，`README.md` 子模块表同步
- 认知改写：档案 = 去重后的问答库，进档案两条路（慢路=确认过的日志带背书，快路=原始问答去重标未确认）；`data/profile`、`data/journal`、领域认知同步改写，条目字段四样改六样（加来源与置信）
- `CONTRIBUTING.md` 新增：提交规则、子模块纪律与人机协作流程从 `AGENTS.md` 分解而来；`AGENTS.md` 保留领域认知、边界与越界禁令
- `AGENTS.md` 认知段按修正过的模型改写：工单 → 工作日志 → 客户确认（记录段），确认过的日志 → 解决方案带适用条件（加工整理段）；替换原「AI 先应答、蒸馏回资产」的核心循环与「无需人参与的比例」指标（人回答在环路里是设计）
- `data/journal`、`data/profile`、`data/brochure` 三仓 `AGENTS.md` 冷启动（工单日志怎么记 / 解决方案怎么提炼 / 对外口径骨架），指针同步更新

- 实验室子模块改名：`examples/default` → `examples/quanttide-support-lab`（仓 quanttide-laboratory-of-customer-support → quanttide-support-lab）


### Added
- 初始版本：新增 `apps/qtcloud-support`、`packages/quanttide-support-toolkit`、`examples/default` 子模块
- 新增 `data/context`、`data/intention`、`data/roadmap`、`data/insight`、`data/brochure`、`data/report`、`data/library`、`data/history`、`data/archive`、`data/profile`、`data/journal` 子模块
- 新增 `docs/bylaw`、`docs/specification`、`docs/tutorial`、`docs/gallery`、`docs/handbook`、`docs/essay` 子模块
