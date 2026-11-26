# 衣想天开 · 穿搭灵感与角色创作

把人像、服装和姿势参考整合到一个创作空间，支持 ComfyUI 生图、作品管理、参考对比与制卡导出。个人版由 H-Bole 维护，基于 Anhao 中文版持续改进。

## 日常入口与当前功能

[个人首页](https://pose.boledev.dpdns.org/) · [创作间](https://pose.boledev.dpdns.org/studio) · [作品与搭配库](https://pose.boledev.dpdns.org/library) · [接口配置](https://pose.boledev.dpdns.org/settings) · [个人仓库](https://github.com/H-Bole/ai-pose-gallery-zh) · [X · Xiaoyao_111](https://x.com/Xiaoyao_111)

从图库挑选或上传人像、服装、姿势，按需单槽“换一个”，配置服务后生成；结果可对比当次参考、保存作品、载入配方继续创作，也可进入独立制卡工作台。

| 使用事项 | 入口与行为 |
| --- | --- |
| 收藏、保存与续创 | [作品、配方与任务恢复](docs/创作保存与任务恢复.md)：作品独立于最近生成记录保存，旧搭配继续可用 |
| 卡面展示 | [制卡工作台](docs/card-workspace.md)：全屏预览；材质／版式／文字；83 项效果及变体；采用光位、保存样式、2048 px PNG |
| 工作流参考与参数 | [高级参数说明](docs/comfyui-workflow-parameters.md)：按钮选择／替换图片，显示实际文件名；“已选择，生成时上传”；未选择可沿用工作流原图 |
| ComfyUI 连接 | 接口配置与创作间显示 HTTP 检测状态；8 秒超时，页面可见时每 30 秒静默检测，手动“检测连接”更新同一通知；HTTP 可达不代表任务 WebSocket 已连接 |
| 待确认任务 | 位于创作间右栏生成结果下方，可恢复原任务跟踪或停止跟踪；停止跟踪不会取消后端任务。详见[任务连接与恢复](docs/comfyui-task-tracking.md) |
| 界面与通知 | [界面规范](docs/界面规范.md)：统一控件、大图查看、通知排队与动效偏好 |

图库共 **6,162 条参考 / 12,022 个本地图库图片文件**：姿势 1,439 条、服装 3,224 套／表现、人像 1,499 位；另有 1,760 条服装图片参考从来源站按需读取。83 张卡面目录缩略图为界面资源，不计入参考主体。应用保留 **5 大 AI 图像协议**和 **ComfyUI 原生自定义节点**。数量及来源分类见下方数据表。

品牌采用 I 标志（环抱弧线与层叠衣料），发布素材见 [public/brand](public/brand/README.md)。仓库名、插件标识与已有数据保持兼容。

默认开启安全模式；素材使用条件见[来源与许可](#来源与许可)。

## 核心功能

### 个人版的主要调整

在上游三库与合成台基础上，个人版扩展了本地 ComfyUI API 工作流接入：导入后可识别与调整工作流高级参数、恢复原值，并导出当前参数副本；支持为工作流中的额外图片节点上传参考图，以及通过元数据声明角色设定集入口。具体能力与限制见 [ComfyUI 工作流高级参数](docs/comfyui-workflow-parameters.md)。

### 1. 三大参考图库（姿势 / 服装 / 人像）
- **姿势参考库（`/poses`）**：4 大体系（全身单人・标准系 / 全身单人・性感系 / 上半身单人 / 双人缠绵）、26 个动作分类、288 组姿势、5 种视角（正面 / 斜前 / 侧面 / 背面 / 俯视），支持**按姿势分组 / 逐张浏览**双模式、卡片内多角度切换，以及 **`[ 素体白模 | 深度图 (Depth) ]` 一键切换预览与下载**。
- **服装参考库（`/costumes`）**：8 大穿搭分类（春季 / 夏季 / 秋季 / 冬季 / 内衣・睡衣 / 性感穿搭 / 泳装・度假 / 派对・礼服）、86 个中文细节标签与英文 Prompt 关键词。
- **人像参考库（`/portraits`）**：2 大分区（正脸参考 893 / 造型氛围 606）、4 种发长（短发 / 中发 / 中长发 / 长发）、51 种细分发型，支持**精选题集**与**热门榜单**一键筛选。
- **统一交互体验**：中文关键词实时检索、灯箱高清原图预览与下载、一键「加入合成配方」。

### 2. 创作间（`/studio`）
- **3+N 参考图组合**：3 个核心槽位（人像 / 服装 / 姿势，姿势槽位内置 `[ 白模 | 深度 ]` 实时切换）+ 任意张自定义附加参考图（点击上传、拖拽文件、剪贴板粘贴、填写图片 URL）。
- **参考拼图预览与导出**：弹窗查看三合一高清参考拼图（`1800×1200` Canvas 实时合成），支持一键下载拼图 PNG。
- **12 种画风预设 & 纯中文结构化提示词**：内置「无预设（跟随参考图）」、写实人像写真、日韩杂志画报、复古胶片写真、2.5D 游戏原画立绘、日系二次元插画、新海诚感动画电影、日式黑白漫画网点、3D 次世代角色渲染、3D 潮玩手办质感、赛博朋克霓虹、角色设定集立绘（纯白底）共 12 种画风，根据已选素材自动组装提示词。
- **5 大 AI 图像协议与高级参数**：
  - **Google Gemini**：`gemini-3.1-flash-image-preview`、`gemini-3-pro-image-preview`、`gemini-2.5-flash-image`（支持宽高比 `aspectRatio`、分辨率 `1K/2K/4K`）
  - **OpenAI GPT Image**：`gpt-image-2.5`、`gpt-image-2`、`gpt-image-1.5`、`gpt-image-1`（支持 `/v1/images/edits` JSON URL 直传 / Multipart 上传、尺寸、质量、背景透明度）
  - **阿里云百炼 Qwen**：`qwen-image-3.0-pro`、`qwen-image-2.1-pro`、`qwen-image-2.0-pro`、`qwen-image-edit-plus`（支持 `multimodal-generation` 多图参考输入、智能改写 `prompt_extend`、水印开关）
  - **字节火山方舟 Doubao**：`doubao-seedream-5-0`、`doubao-seedream-4-5-251128`、`doubao-seedream-4-0-250828`、`doubao-seededit-3-0-i2i-250628`（支持多图融合 `image: [...]`、2K/4K 分辨率）
  - **本地 ComfyUI 工作流引擎**：支持自动将三合一拼图及单张人像/服装/姿势图上传至本地 ComfyUI（`/upload/image`），注入自定义 API 工作流占位符或自动识别节点提交 `/prompt` 队列并轮询取回成品图；支持导入/导出通用 `.api.json` 工作流模板。
- **跨页面后台生图 & IndexedDB 历史记录**：切换页面不会中断正在进行的生图请求；生成结果自动存入浏览器 IndexedDB（避免 `localStorage` 容量限制），支持复用提示词与原图下载。

> 本地 ComfyUI 三图合成（Qwen Image Edit 2509）的模型清单、工作流说明和本地运行方法见 [docs/comfyui-local.md](docs/comfyui-local.md)。

> 导入 API 后的动态高级参数、设定集参考上传与可选显示声明见 [ComfyUI 工作流高级参数](docs/comfyui-workflow-parameters.md)。

> WebSocket 实时进度、HTTP 保底与刷新恢复见 [ComfyUI 任务连接与恢复](docs/comfyui-task-tracking.md)。

### 3. ComfyUI 原生自定义节点插件（`comfyui_plugin/`）
将本仓库克隆到 `ComfyUI/custom_nodes/ai-pose-gallery-zh` 后，ComfyUI 画布右键菜单 **「AI角色三合一参考图集」** 下自动提供 4 个节点：
- **AI 姿势参考图 (`PoseGalleryNode`)**：输出 `姿势图 (IMAGE)`、`图片ID`、`姿势提示词`（支持 `use_depth` 开关一键切换输出素体白模或深度图）
- **AI 服装参考图 (`CostumeGalleryNode`)**：输出 `服装图 (IMAGE)`、`图片ID`、`中文服装描述`、`英文服装Prompt`
- **AI 人像参考图 (`PortraitGalleryNode`)**：输出 `人像图 (IMAGE)`、`图片ID`、`人像发型描述`
- **AI 角色三合一合成配方 (`CharacterRecipeNode`)**：单节点同时输出 `人像图`、`服装图`、`姿势图（支持 use_depth 深度图切换）`、`三合一拼图` 以及自动组装的 `中文合成Prompt` 与 `英文合成Prompt`，并内置 **6,162 条中文可视化弹窗选图器（含 🌗 深度图预览开关）**与节点内实时缩略图预览。


### 4. 界面语言：中文（默认）/ English / ไทย
- 页面右上角的国旗按钮可切换 **中文 / English / ไทย**，选择会保存在浏览器 `localStorage`；首次访问按浏览器语言自动选择（`th*` → 泰文，`en*` → 英文，其余一律中文）。
- 中文为默认语言且数据不变：英文 / 泰文只是附加的显示层，界面文案在 `src/i18n/locales/`，数据标签（姿势名称、服装名称、分类、标签、发型等）在 `data/i18n/<lang>/`，按原有 id 索引；未翻译的内容自动回退为中文。
- 发送给图像模型的提示词始终使用原始数据，与界面语言无关；安全模式（SFW）规则不变。

---

### 单槽换样与提交参考对比

创作间每个参考槽可点“换一个”，同类范围遵循人像分区与发长、服装来源/类型/分类、姿势体系与动作分类；可切换全部。操作不会自动生成，保留其他槽、参数和手动提示词。无候选时提示，上传内容不进入随机池，整套随机沿用原有写实候选池。

生成结果、历史和个人作品均可“对比参考”，依据当次提交快照显示人像、服装、姿势、附图和有效工作流参考，支持并排、滑杆、共同缩放移动与键盘操作。旧记录没有快照时明确提示，不使用当前配方替代。

### 新增服装与多视角

ギア动漫源新增1,320条同款穿搭的动漫表现；只保存固定元数据和原站地址，图片按需读取，失效时可重试。Shisei新增57套中国历代服装，227个有效视角；详情、收藏、已选槽、配方与提交快照保留选定视角。ComfyUI服装与配方节点的可选 `costume_view` 默认 `front`，旧节点名称和端口保持兼容。

图片许可、固定修订、数量与哈希、复现导入方法见 [素材来源说明](docs/COSTUME-SOURCES.md)。Shisei按发布者CC0 1.0声明使用，标注AI生成参考，不视为专业服饰考据。

### 二次元服装（CharaDB）

新增 **たき AI（[@taki_auto](https://x.com/taki_auto)）** [CharaDB](https://charadb-2fi.pages.dev/) 公开版 **440 套**二次元服装：服装页与 ComfyUI 选图器均支持按 **`[ 全部 | 现实 | 二次元 ]`** 一级分类、15 个二级分类及单品颜色标签筛选，支持中文名称、英文 Danbooru 标签和编号检索。

- **在线原图加载**：根据[原作者 LICENSE](https://github.com/taki-ttt/charadb/blob/main/LICENSE)（标签为 CC0，图片仅作参考且禁止再分发、禁止用于真人或未成年人用途），本仓库仅收录中文翻译与标签元数据（`data/costume-anime-zh.json`），图片直接从原站在线加载，不随本仓库打包分发。
- **数据更新脚本**：
  ```bash
  python3 scripts/import_charadb.py
  ```

## 数据规模

| 图库 | 分类 / 体系划分 | 记录数 | 本地图片文件数 |
| --- | --- | ---: | ---: |
| **姿势库（Pose 白模）** | 全身标准 (365) · 全身性感 (399) · 上半身 (400) · 双人缠绵 (275) | 1,439 | 2,878 张（缩略图 `.jpg` + 原图 `.png`） |
| **姿势深度图（Pose Depth）** | 与 1,439 条姿势 ID 一一对应（`POSE-DB-02`） | 1,439（共享索引） | 2,878 张（缩略图 `.webp` + 原图 `.webp`） |
| **服装库（Costume）** | 春季 (215) · 夏季 (254) · 秋季 (244) · 冬季 (253) · 内衣睡衣 (199) · 性感 (140) · 泳装 (54) · 礼服 (48) | 1,407 | 2,814 张（缩略图 `.webp` + 原图 `.webp`） |
| **人像库（Portrait）** | 正脸参考 (893) · 造型氛围 (606) / 短发 (727) · 中发 (376) · 中长发 (260) · 长发 (136) | 1,499 | 2,998 张（缩略图 `.webp` + `1600×2000` 原图 `.webp`） |
| **二次元服装（CharaDB）** | 15类，中文名称与原始Danbooru标签 | 440 | 原站热链，仓库与发布包不存图 |
| **动漫服装表现（ギア）** | 8类，同款穿搭的动漫表现，非新增设计 | 1,320 | 原站按需读取，不镜像 |
| **中国历代（Shisei）** | 57套、227有效视角，CC0 AI生成参考 | 57 | 454张WebP（300px与900px），约5.77 MiB |
| **合计** | **3 大图库索引；服装共3,224套/表现** | **6,162** | **12,022个图片文件** |

---

## 在 ComfyUI 中使用（双模式支持）

### 模式 A：作为 ComfyUI 原生插件安装（在 ComfyUI 画布内选图）

无需安装额外 Python 依赖（直接复用 ComfyUI 自带的 `torch`、`numpy`、`Pillow`、`aiohttp`）：

```bash
cd /path/to/ComfyUI/custom_nodes
git clone --depth 1 https://github.com/H-Bole/ai-pose-gallery-zh.git
```

重启 ComfyUI 后：
1. 在画布空白处右键 → **新建节点** → **AI角色三合一参考图集**；
2. 选择 **「AI 角色三合一合成配方 (3-in-1 Recipe)」** 或单个姿势 / 服装 / 人像节点；
3. 点击节点上的 **「🎨 打开三合一选图器 (6,162张)」** 按钮（或直接点击节点上的缩略图），即可在弹窗中按分类、视角、发长筛选或中文搜索，一键填入节点并输出 `IMAGE` 张量与中英文 Prompt。

### 模式 B：从 Web 合成台直连本地 ComfyUI API

如果您使用线上网页端（或本地 `pnpm dev`）选图，希望直接调用本机 ComfyUI 生图：
1. 启动本地 ComfyUI 时开启跨域参数：
   ```bash
   python main.py --enable-cors-header "*"
   ```
2. 打开本工作台 **「接口配置」** 页面 → 切换到 **「本地 ComfyUI」** → 点击「检测连接」（本地网页可用 `/comfy` 同源代理；直连 Desktop 默认端口 8000、便携版默认 8188）；
3. 可直接导入您在 ComfyUI 中通过 `工作流 -> 导出 (API)` 保存的 `.json` 文件（支持 `{{prompt}}`、`{{seed}}`、`{{width}}`、`{{height}}`、`{{composite_image}}`、`{{portrait_image}}`、`{{costume_image}}`、`{{pose_image}}` 占位符，或由系统自动匹配 `CLIPTextEncode` / `KSampler` / `LoadImage` 节点），也可在 **「合成台」** 一键导出内置通用工作流模板。

---

## 本地开发与构建

需要 **Node.js 24** 与 **pnpm 11.22.0**：

```bash
# 1. 安装依赖
pnpm install

# 2. 启动本地开发服务器（默认 http://localhost:5173）
pnpm dev

# 3. 类型检查 + 生产构建 + 代码规范检查
pnpm build && pnpm lint
```

### 数据与图片维护脚本（Python 3）

```bash
# 拉取/补全三站图片（已存在的文件自动跳过，支持断点续传）
python3 scripts/download.py
WORKERS=64 python3 scripts/download.py   # 调整并发线程数

# 修改 scripts/i18n.py 词典后，重新生成三库中文 JSON
python3 scripts/apply_translation.py

# 校验全部图片文件是否完整
python3 scripts/verify.py
```

---

## 技术栈与目录结构

- **前端框架**：React 19.3 + TypeScript 7.0 + Vite 8 (Rolldown)
- **路由与状态**：TanStack Router + TanStack Query + IndexedDB 本地存储
- **样式与组件**：Tailwind CSS 4.3 + shadcn/ui (Radix UI) + Lucide Icons
- **ComfyUI 插件**：Python (`aiohttp` + `Pillow` + `torch`) + LiteGraph Frontend Extension
- **代码质量**：Oxlint + Oxfmt

```text
.
├── __init__.py             # ComfyUI 自定义节点插件根入口 (NODE_CLASS_MAPPINGS / WEB_DIRECTORY)
├── comfyui_plugin/         # ComfyUI 原生插件模块
│   ├── nodes.py            # 姿势 / 服装 / 人像 / 三合一角色配方 4 个 ComfyUI 节点实现
│   ├── routes.py           # ComfyUI PromptServer 本地目录与图片静态服务路由
│   └── web/                # ComfyUI 画布节点缩略图预览与 6,162 张可视化弹窗选图器 (extension.js / style.css)
├── src/
│   ├── components/         # 通用组件、AppLayout 响应式导航、GalleryLightbox 灯箱、RecipeDock
│   ├── routes/             # 页面路由：概览(index)、姿势(poses)、服装(costumes)、人像(portraits)、合成台(studio)、配置(settings)、指南(guide)
│   ├── i18n/               # 界面多语言（中文默认，附加 en / th；locales/ 为界面文案）
│   ├── services/           # 5 大 AI 图像协议客户端 (aiGenerator.ts) 与 Canvas 拼图合成 (canvasComposer.ts)
│   ├── store/              # 全局配方、生图状态与 IndexedDB 历史管理 (studioStore.tsx)
│   ├── lib/                # 数据加载器 (dataLoader.ts) 与 IndexedDB 工具 (idbStorage.ts)
│   └── types/              # 三库数据结构与 5 大 AI 协议类型定义 (gallery.ts)
├── functions/api/proxy.ts  # Cloudflare Pages Functions / Workers 同源 CORS 代理 (/api/proxy)
├── worker.ts               # Cloudflare Workers 入口（静态资源 ASSETS + /api/proxy 路由）
├── wrangler.jsonc          # Cloudflare Workers 配置文件
├── data/
│   ├── pose.json / pose-zh.json                 # 姿势库原始数据 & 中文数据（1,439 条）
│   ├── costume.json / costume-zh.json           # 服装库原始数据 & 中文数据（1,407 条）
│   ├── portrait.json / portrait-zh.json         # 人像库原始数据 & 中文数据（1,499 条）
│   ├── meta-zh.json / *-meta-zh.json            # 三库中文体系分类元数据与热门榜单
│   ├── i18n/en/ · i18n/th/                      # 英文 / 泰文数据标签（按原有 id 索引，仅用于界面显示）
│   └── translations.csv                         # 日⇄中翻译对照表
├── thumbs/                 # 缩略图目录（姿势根目录 + depth/ + costume/ + portrait/）
├── img/                    # 高清原图目录（姿势根目录 + depth/ + costume/ + portrait/）
├── scripts/
│   ├── download.py         # 四站并发下载器（支持 DATASET=all|pose|depth|costume|portrait）
│   ├── i18n.py             # 日译中词典与人像发型/服装标签映射
│   ├── apply_translation.py# 生成三库 *-zh.json 纯中文数据与检索索引
│   ├── verify.py           # 校验本地图片完整性（存在性 / 大小 / 文件头）
│   └── build.sh            # 构建 Cloudflare 发布目录 dist/
├── skills/                 # Claude Code / Agent 姿势・服装・人像检索技能包
└── README.md
```

---

## 部署到 Cloudflare（Workers / Pages）

### 本 fork 的部署

本 fork 使用独立 Worker `h-bole-ai-pose-gallery`，生产来源为 `H-Bole/ai-pose-gallery-zh` 的 `main`。作者仓库的 PR 不承担个人部署配置。自定义域名 `pose.boledev.dpdns.org` 已在 `wrangler.jsonc` 中声明，后续自动部署会保留绑定；原 workers.dev 地址继续可用。

Node.js 24、pnpm 11.22.0 和 Wrangler 4.156.0 已在仓库中指定。`pnpm run build` 包含前端与完整图库素材，`pnpm run deploy` 可以完成构建和部署。请完整检出仓库，稀疏检出可能缺少图片。

连接现有 Worker 的 Git 自动部署时，选择 `H-Bole/ai-pose-gallery-zh`、分支 `main`，构建命令留空，部署命令填写 `pnpm run deploy`。该命令包含完整构建，无需分别填写素材复制脚本或版本变量。GitHub 账户授权仍需由账户本人在 Cloudflare 官方控制台完成。

使用现有 fork 时，不要另点会克隆新仓库的 Deploy to Cloudflare 模板按钮，以免建立第二份源码仓库。

连接完成后，向 `main` 推送新提交即可触发首次自动构建；在 Cloudflare 的部署记录中确认该提交构建并发布成功，才能证明自动部署链路可用。仅看到仓库已连接或旧的 Wrangler 手动部署记录不足以确认。参见 [Workers Builds 官方说明](https://developers.cloudflare.com/workers/ci-cd/builds/)。

网站提供静态图库与原有 `/api/proxy`；ComfyUI 连接在浏览器设置中填写自己的 HTTPS 网关。域名变化后浏览器配置与历史不会自动迁移，API Key 不应提交到仓库或构建变量。

本项目自带 [wrangler.jsonc](wrangler.jsonc) 与 [worker.ts](worker.ts)，同时支持 **Cloudflare Workers（含静态 Assets + `/api/proxy` 同源代理）** 与 **Cloudflare Pages** 部署。仓库总体积约 `1.1 GB`、总文件数约 `11,600` 个、单文件全部 `< 2 MB`，完全符合 Cloudflare 免费版限制（单文件 ≤ 25 MiB，文件数 ≤ 20,000）。

> 💡 **自定义代理域名白名单（可选）**：`/api/proxy` 默认放行五大官方 AI 接口域名，并在切换至阿里云百炼（Qwen）或火山方舟（Doubao）时自动开启。若需通过服务端代理转发自定义中转站，可在 Cloudflare 环境变量或 `wrangler.jsonc` 的 `vars.PROXY_ALLOWED_ORIGINS` 中配置逗号分隔的来源白名单（支持精确域名与泛子域名，如 `https://api.example.com,https://*.openai.com`）。

### 方式一：Cloudflare Workers 自动/命令行部署（推荐，内置 `/api/proxy` 解决千问/豆包跨域）

```bash
# 构建前端、复制完整图库素材并正式部署到 Cloudflare Workers
pnpm run deploy
```

若使用 Cloudflare Dashboard 连接 GitHub 自动构建 Workers：
- **Build command**：留空
- **Deploy command**：`pnpm run deploy`

### 方式二：Cloudflare Pages 部署

1. 登录 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. 选择本仓库 → 生产分支 `main`
3. 构建设置：

   | 字段 | 值 |
   | --- | --- |
   | Framework preset | `None`（或 `Vite`） |
   | Build command | `pnpm run build` |
   | Build output directory | `dist` |

---

## 访问统计与隐私

个人在线版使用 Cloudflare Web Analytics 查看访问量与页面性能，支持 SPA 页面切换；未添加自定义事件，不向统计服务发送 API Key、提示词、上传参考图或生成内容。生图请求仍由使用者配置的服务处理，本地生成历史保存在浏览器中。

维护者可登录 [Cloudflare Web Analytics 控制台](https://dash.cloudflare.com/708e9e2d5397e0c2642bedf36b1aebf4/web-analytics)，选择个人站点查看统计；该入口需要账户权限，不是公开统计报表。若控制台入口调整，从该账户首页进入 **Analytics & logs → Web Analytics**。

---

## Agent 技能（Skills）

`skills/` 下提供 9 个 `SKILL.md` 格式的 Agent 技能，让 AI Agent 检索姿势、服装、人像参考。原有技能的 `references/catalog.csv` 用**相对路径**（`../../img/…`）指向本仓库 `img/`；二次元技能使用原站URL，不重复存图：

| 技能 | 图片数 | 范围 |
| --- | ---: | --- |
| `pose-reference-standard` | 365 | 全身单人・标准系 |
| `pose-reference-upper` | 400 | 上半身单人 |
| `pose-reference-sexy` | 399 | 全身单人・性感系（18+） |
| `pose-reference-couple` | 275 | 双人缠绵（18+） |
| `pose-reference-all` | 1,439 | 全部姿势 |
| `costume-reference` | 1,068 | 服装：春夏秋冬・派对礼服・泳装度假（按单品 / 颜色 / 英文关键词检索） |
| `costume-reference-anime` | 440 | CharaDB 二次元服装，联网参考图，独立来源限制 |
| `costume-reference-sexy` | 339 | 服装：内衣睡衣・性感穿搭（18+） |
| `portrait-reference` | 1,499 | 人像：正脸参考・造型氛围，按发长 / 51 种发型检索 |

```bash
git clone --depth 1 https://github.com/H-Bole/ai-pose-gallery-zh.git ~/ai-pose-gallery-zh
mkdir -p ~/.claude/skills
for d in ~/ai-pose-gallery-zh/skills/*-reference*; do ln -s "$d" ~/.claude/skills/; done
```

原有技能靠相对路径读取 `img/`，请**软链**而不是复制，并保留整个仓库。`costume-reference-anime` 使用原站URL，不保存图片，且适用独立来源限制。组合参考时须分别遵守各来源条件。

---

## 界面示意与项目沿革

<details>
<summary>查看上游界面示意</summary>

以下 `docs/` 截图为上游中文版界面示意，个人版的当前界面以在线站点为准。

![上游中文版画廊界面示意](docs/preview.jpg)

![上游中文版角色合成台界面示意](docs/studio.jpg)

<details><summary>手机端预览</summary>

![上游中文版手机端界面示意](docs/mobile.jpg)

</details>

</details>

<details>
<summary>查看三库合一的早期实现说明</summary>

原站是ギア（@giaaibusi）发布的三大 AI 绘画参考图库（姿势、服装、人像），元数据全部为日文，且分散在三个独立站点。本仓库（v2.0）完成了**三站合一、全量中文化、AI 角色合成工作台与 ComfyUI 原生插件升级**：

1. **原始三库本地镜像基线（11,568 张图）** —— 完整收录姿势库（素体白模 2,878 张 + 深度图 Depth 2,878 张 WebP）、服装库（2,814 张 WebP）、人像库（2,998 张，全尺寸 `1600×2000` 高清 WebP）的全部缩略图与高清原图，支持纯离线浏览与静态托管。
2. **原有图库全中文元数据** —— 动作体系、姿势分类、服装款式、穿搭标签、人像分区、发长与 51 种细分发型全部译为地道中文，自动组装的生图提示词纯净无日文干扰。
3. **三合一 AI 角色合成工作台（Web Studio）** —— 基于 **React 19 + Tailwind CSS 4 + TypeScript 7 + shadcn/ui + TanStack Router** 构建的响应式多页面应用（兼容 PC / 平板 / 手机）：
   - 从三大图库任意挑选 **人像 + 服装 + 姿势（支持素体白模 / 深度图一键切换）** 组合配方，或一键随机捏人；
   - 支持拖拽、剪贴板粘贴（`Cmd+V` / `Ctrl+V`）或 URL 添加多张自定义附加参考图；
   - 内置 **5 大 AI 图像协议直连**（Google Gemini、OpenAI GPT Image、阿里云百炼 Qwen、字节火山方舟 Doubao、**本地 ComfyUI**），生成记录通过 **IndexedDB** 本地持久化保存。
4. **原生 ComfyUI 自定义节点插件（`custom_nodes`）** —— 本仓库同时是一个即插即用的 ComfyUI 插件！直接 `git clone` 到 `ComfyUI/custom_nodes/` 即可在 ComfyUI 画布内使用 **姿势 / 服装 / 人像 / 三合一角色配方** 4 个自定义节点（姿势与配方节点内置 `use_depth` 深度图切换，可直接接入 ControlNet Depth）与内置的 **6,162 条中文可视化弹窗选图器**。

---

</details>

## 来源与许可

**上游中文版站点：** <https://ai-pose-gallery.anhao.app/>
**原始站点：**
- 姿势库（白模）：<https://ai-pose-gallery.pages.dev/>
- 姿势深度图库（Depth）：<https://ai-pose-depth-gallery.pages.dev/>
- 服装库：<https://ai-costume-gallery.pages.dev/>
- 人像库：<https://ai-portrait-gallery.pages.dev/>

**原有图库作者：** ギア（@giaaibusi）；二次元服装作者：たき AI（[@taki_auto](https://x.com/taki_auto) · [CharaDB](https://charadb-2fi.pages.dev/)）。
**上游中文版维护：** Anhao · [X @anhao_ai](https://x.com/anhao_ai)
**上游仓库：** <https://github.com/anhao/ai-pose-gallery-zh>

## 免责声明与版权说明（Disclaimer）

1. **合法合规与学习用途声明（严禁违法）**
   - 本项目（含前端工作台、ComfyUI 插件、工作流模板及 Agent 技能）**仅供个人学习、人体结构研究、绘画动作参考与技术交流使用**。
   - **严禁将本项目用于任何违法违规用途**，包括但不限于生成制作传播淫秽色情物品、暴力恐怖内容、虚假违法信息，或未经他人明确授权使用真实人物照片进行换脸/深伪合成（Deepfake）等侵犯他人肖像权、隐私权与名誉权的行为。
   - 本工作台为纯前端/本地工具，所有 AI 生图请求均由使用者自行配置的云端 API 或使用者本机 ComfyUI 环境执行，平台不收集、不存储任何用户上传的图片或生成结果。**使用者对其上传素材及生成内容承担全部法律责任，本仓库作者及贡献者不对使用者的任何不当或违法行为承担责任。**
2. **NSFW（18+）敏感内容声明**
   - 图库中包含部分成人向 3D 素体姿势（全身单人・性感系、双人缠绵）及性感/内衣穿搭参考，旨在服务插画师与创作者的人体动态与光影练习。
   - 站点与插件默认开启 **「安全模式 (SFW)」** 屏蔽上述分类；**未满 18 周岁的未成年人严禁关闭安全模式或访问相关内容**。
3. **数据来源与版权归属声明**
   - 本仓库原有姿势（`ai-pose-gallery.pages.dev`）、服装（`ai-costume-gallery.pages.dev`）、人像（`ai-portrait-gallery.pages.dev`，CC0 1.0 协议）图片与原始数据的著作权归原作者 **ギア（@giaaibusi）** 所有。
   - 新增动漫服装表现来自同作者动漫站，仅远程按需读取；不得将镜像仓库的代码许可套用到图片。CharaDB图片继续遵守其独立来源说明。
   - 中国历代服装来自 [wquguru/shisei](https://github.com/wquguru/shisei)，按发布者CC0 1.0声明使用，保留来源与固定版本许可。各来源条件分别适用，详见[素材来源说明](docs/COSTUME-SOURCES.md)。
   - CharaDB 作者为たき AI（[@taki_auto](https://x.com/taki_auto)），遵循其[独立许可证](https://github.com/taki-ttt/charadb/blob/main/LICENSE)；禁止将图库图片打包倒卖。
4. **开源协议**
   - 前端应用代码（`src/`）、ComfyUI 插件（`comfyui_plugin/`）与数据处理脚本（`scripts/`）以 [MIT 协议](LICENSE) 开源；该协议**不覆盖** `img/`、`thumbs/` 与 `data/` 中的图片及原始数据。

## 贡献与历史说明

已合并的上游贡献：[参考槽直接上传与工作流校验 #19](https://github.com/anhao/ai-pose-gallery-zh/pull/19)、[动态高级参数与设定集参考 #23](https://github.com/anhao/ai-pose-gallery-zh/pull/23)、[响应式布局边界修复 #29](https://github.com/anhao/ai-pose-gallery-zh/pull/29)、[CharaDB 二次元服装接入 #30](https://github.com/anhao/ai-pose-gallery-zh/pull/30)。合并状态已于 2026-11-03 核对。

该日期快照只记录当时核对结果，不代表后续全部 PR 或本轮发布状态。本地跨目录部署、迁移与验收资料由父目录项目总览统一索引，随源码发布的使用说明继续放在本仓库 `docs/`。
