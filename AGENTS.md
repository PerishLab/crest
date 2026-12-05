# Crest

开始工作以及交付或关闭 Issue 前，阅读规范的 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文档拥有组织级 Issue、拉取请求与验收政策；本文只记录本仓库约束。

## Question

单一基底几何如何跨产品复用，同时让每个产品徽标保持独立、可验证且不被设计系统外观所误读？Crest 为 `perish.code` 定义一套数学基底、每个产品自己的中心标记，以及二者允许变化的轴。

## Responsibility

`packages/crest` 发布纯源码包 `@perishlab/crest`，拥有品牌数学模型、绘制 API 和图像构建；不依赖 Svelte 或设计系统，消费者无需模型运行时或栅格器。它独立于 `@perishlab/design`：设计系统沿外观×组件演进，语言变化时必须改变；品牌沿产品演进，不因语言变化而改变。`@perishlab/sign` 同理独立于设计包：形状沿系统×偏好演进，生成器不随之改变。

## Invariants

### 几何与绘制

采用的 U22 full 形状由两个中断方环与代表 `perish.code` 的有机脑形构成，数学源位于 `packages/crest/src/model`。其他明确登记的产品使用官方共享双环基底；共享资产不表示其中心标记已设计。基底几何只导出一次，产品只声明自己的标记，因此变体无法重画基底；其余可证伪约束写成 law。

保留的 B0 绘制 API 轴如下；U22 媒体选择与输出另由模型和资产清单声明：

| 轴 | 值 | 所属 |
|---|---|---|
| product | `perish.code`, `design`, `plumb`, `concord` | `marks`, `named` |
| step | `full`, `tight` | `base` |
| form | sign, lockup, wordtype | `crest`, `named` |
| medium | svg, png, og | `media`, `vector`, generated package media |

step 必须直接绘制，禁止缩放代替：16 像素与 96 像素 crest 是不同几何；law 拒绝命令数不少于 full 的 tight。tight 不含任何产品标记，favicon 只表达域名。新增 U22 tight、产品中心标记、lockup 或媒体须各自构造并验收，full 不得改称 tight。B0 `crest`/`media` 绘制 API 及既有 favicon/touch/share 文件继续保留，均不作为 U22 回退。相关决定及起源为 PerishLab/.github#186 与本次 Crest#45。

### 颜色与资产

现有 palette 为权威：`ink` 是品牌色，`palette` 管理深色表面对应色、中性底色与反白色；无表面的 bearing 必须显式取色。消费者不得把 crest 重绘或改色为设计系统语言。媒体契约从相同基底和产品路径生成浏览器、触控、分享图像。

模型生成 light、dark、reverse 表面的 full SVG 与 48/96/180 PNG。`@perishlab/crest/assets` 是公开入口，交付生成的 JavaScript 与声明，供原生 Node 配置消费者及具源码识别能力的 workspace loader 使用。构建前自身类型检查须绑定 selector 源码；消费者读取官方元数据不安装 TypeScript loader。Crest#48 记录确立此边界的 node_modules 回归。

`@perishlab/crest/media/manifest.json` 列出生成的 U22 图像、selection、exact/shared kind、尺寸、路径和 SHA-256 digest。assets 校验内容契约并解析 exact 请求；它证明元数据一致性，不证明包真实性，正式包身份仍由发布与分发权威确立。模型和文件 digest 标识内容，不自称稳定版本。仅资产构建器获得窄范围 embed grant：对构建所用模型资源（含 canonical palette 源）计算哈希。测试验证已发布 selection 和物化文件，不导入私有 builder。下游应用只能原样物化官方图像，不得自行重绘、改色或转换。未知 schema、不完整清单、重复项或不一致 selection 必须拒绝。

`pnpm --filter @perishlab/crest build` 从模型物化包资产；`packages/crest/media/` 是忽略的生成目录，每次构建整体替换。测试在验证前生成，`prepack` 在打包前生成；npm 包通过既有 media exports 携带可直接使用的图像。消费者无需栅格器，workspace 源码消费者读取媒体前先构建包。

### Review 与发布边界

`apps/review` 是私有包的静态 review 面：Vite 将 Svelte/Less 预渲染为静态 HTML/CSS/SVG，以现有几何呈现 B0 基线，以私有 SVG shape studies 呈现明确未选中的候选，绝不表示采纳方向。研究只留在 review app，不改变发布品牌；app 不在 npm allowlist。获准公开的初始示例仅为 B0-full/B0-tight、named marks、尺寸、明暗与上下文。平台 app 名为 `crest`；`apps/review` 路径及私有包 `crest-review` 只是实现细节。

显式 `preview`、`design`、`review`、`canarya`、`canaryb`、`canaryc` 绑定使用 static adaptor 与 PerishLab/.github#80 建立的专用非生产 `crest-development` parent，并禁用普通 workers.dev 部署。已退役 PerishLab/.github#78 中失效的 `crest-review` Worker；私有包名不继承其 provider 身份。每个平面名称是独立 lane；`preview` 没有 family、key、default 或 fallback 身份。历史注册、未知 reservation 与 provider 资源不得因源码绑定变更而重命名、别名化、重放或迁移；新声明代际也不迁移既有注册。

每个绑定分别指定 Wharf 授权与发布：可信控制面检查 caller/source/target 准入，独立公开证据读取器验证不可变记录。名称不授予凭据，也不证明 workflow 可用。三个 `canary` 名称是 PerishLab/.github#91 下彼此独立的生命周期试验，不复用历史身份或解决未知 reservation。lane app 同时排除普通 Worker shipping 与 npm 发布；公共静态渲染仅采用获准 B0 基线，不包含未选研究。配置不授予部署，也不证明存在在线 Preview URL；运行集成另属 #12。私有 Concord Artifacts 不属于公开 review 材料。

`plumb.toml` 声明产品 `crest`、authority 与 npm attachment，不声明 binary shape；唯一发布物 `@perishlab/crest` 发布到 GitHub Packages，`.npmrc` 将 scope 映射至该源，包自身版本为 `0.0.0`。发布遵循 Plumb 生命周期（`plumb release --help`）；wharf 写入版本并发布，stable 的 changelog 进入 Depot。

### 本地工作台与源码身份

在仓库根运行 `sidecar start review --wait`。Sidecar 管理租用的 loopback 端口、生命周期和日志；Vite 管热更新。`sidecar status --format json` 报告实时端点，`sidecar logs review` 读取日志，`sidecar stop review` 停止服务。私有 workspace 仅为 review app 提供 Svelte、Less、Vite；注册 app manifest 保持稳定，工具属于 workspace 开发依赖与检查。公共 lane 输出按既有静态策略预渲染，不含浏览器脚本。

Review build 可接受 `--source` JSON 对象，含完整小写 Git `commit`、`tree` ID。具备合格源码 checkout 的调用者可用 `pnpm --filter crest-review build --source "$identity"` 传入；构建在打包前后检查精确 checkout 干净且两 ID 匹配。Wharf 目前仅在构建前后检查自身 commit/tree，不传此输入。页面标签仅报告源码观察，不具发布权威。

未传该输入时，静态 build 只观察一次 HEAD 与 Git status；Vite 在本地开发服务器启动时观察 checkout 并保留本地开发标签。二者均以 app 所属仓库为 Git 根，拒绝发现父仓库，并隔离继承的 Git 环境变量与用户/系统 Git 设置。Git 失败时，本地开发及未指定身份的 build 显示未知源码标签；显式身份遇到源码不可用、脏或不匹配则构建失败。脏状态含 Git 可见的已跟踪与未跟踪变更，不含忽略的构建产物。

## Non-goals

Crest 不把品牌并入会随语言改变的设计系统，不由消费者绘制基底，不以缩放冒充 tight，也不把共享基底说成各产品中心标记已设计。Shape studies、私有 Concord Artifacts 与运行部署不属于已发布品牌或公开 review 资产；lane 配置不承诺部署、工作流可用性或在线 Preview。稳定发布、平台集成与新增形态须分别依其自身边界建设和验收。

## Authorities

`packages/crest/src/model` 是数学几何源，canonical `palette` 是颜色源；模型和 asset manifest 分别声明 U22 选择与输出，生成媒体及其 manifest 是构建结果。`@perishlab/crest/assets` 是消费者校验与精确解析入口，不是包身份权威。`plumb.toml` 声明产品、发布及 lane 配置；正式发布身份由包分发权威决定。PerishLab/.github#186、#80、#91 记录对应品牌与 lane 决策；Crest#45、#48 记录本交付起源及 Node 消费边界。

## Verification

`svelte-check` 负责模板类型、未使用声明与无障碍诊断；Biome 格式化组件脚本；Ectropy 扫描完整 Svelte 组件（含 Less 样式块）。运行 `pnpm check`、`pnpm typecheck`、`pnpm test`、`plumb doctor .`、`ectropy .`，以退出码判定结果。`plumb configuration install` 投影 guard hooks；每次提交均须携带 Plumb guard 对确切 staged tree 的证明。

`pnpm look` 是浏览器验证 lane，不属于 guard chain。它测量只有渲染器才能验证的比例关系：每个标记均位于基底留出的 hold 内，每个基底均填满画框；需要 `playwright-cli`。

## Exit

交付前重新阅读 PerishLab 交付治理；完成相应验证并保留其证据。新增产品标记、几何步骤、形态或媒体须有独立 Crest 构造及验收，不得借用 full、共享图或旧 B0 export 作为未声明回退。
