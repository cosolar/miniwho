<p align="center">
  <img src="docs/assets/logo-lockup.png" alt="极简简历 MiniWho · who.minims.cn" width="360" />
</p>

<h1 align="center">极简简历 · MiniWho</h1>
<p align="center">可自部署的开源在线简历工作台 · 60 套 A4 模板 · 服务端 PDF 导出</p>

<p align="center">
  <a href="https://github.com/cosolar/miniwho/actions/workflows/ci.yml"><img src="https://github.com/cosolar/miniwho/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License"></a>
  <a href="https://hub.docker.com/r/minimscn/miniwho/tags"><img src="https://img.shields.io/docker/v/minimscn/miniwho?label=docker&color=0a7d76" alt="Docker image"></a>
  <a href="https://who.minims.cn"><img src="https://img.shields.io/badge/demo-who.minims.cn-0a7d76.svg" alt="Demo"></a>
</p>

![logo-cover.png](docs/assets/logo-cover.webp)

**把履历写清楚，让机会看见你。**

极简简历（MiniWho） 是一个可自部署的开源在线简历工作台。它用结构化模块代替花哨排版，让你专注在「做了什么、怎么做的、结果如何」；同时提供 60 套官方 A4 实时模板（模板中心另有社区分享版式）、可导出导入的模板包、证件照上传、服务端 PDF 导出、可控的分享链接和基于固定规则的简历诊断。

前端 Vue 3 + Element Plus，后端 Java 17 + Spring Boot 3 + Sa-Token + MyBatis-Plus，默认 SQLite、可选 MySQL 8。**全部功能免费，无会员、无付费模板、无广告与第三方统计。**

📝 简历制作：**[who.minims.cn](https://who.minims.cn)**（官方站点）

📖 使用指南：**[https://docs.minims.cn/share/miniwho](https://docs.minims.cn/share/miniwho)**

---

## 💡 名字的含义

**Mini** 是最小可用的意思：一个单页、可自部署、没有会员体系的小工具，只保留「把履历说清楚」真正必需的部分。

**Who** 是你是谁——简历的本质就是回答这个问题。名字合起来是 **用最小的篇幅回答「我是谁」**：不靠花哨排版和堆砌形容词，让每段经历自己说话。品牌域名 `who.minims.cn` 取的也是这个 Who。

所以 Mini 不是「简陋」，而是克制：去掉多余的装饰，把注意力还给内容本身。

---

## 🖼️ 界面预览

**首页 · 所见即所得** — 左侧是产品主张，右侧直接渲染一份真实 A4 简历；首页示例与工作台共用同一套渲染，不是示意图。

![首页](docs/assets/shots/home.png)

**模板中心 · 60 套官方版式** — 随镜像发版，社区版式另计；缩略图全部来自真实结构化内容，切换版式不动简历内容。

![模板中心](docs/assets/shots/templates.png)

---

## ✨ 功能

### ✏️ 简历编辑

- 18 种结构化模块：基本信息、求职意向、教育背景、工作经历、项目经历、在校经历、个人技能、技能熟练度、论文发表、作品集、自我评价、考研信息、竞赛经历、获奖情况、资格证书、论文期刊、兴趣爱好、自定义模块。
- 模块可排序、显示 / 隐藏、重命名；基本信息与教育背景不可隐藏。
- 单模块独立保存，服务端使用 `contentVersion` 乐观锁，避免多标签页互相覆盖。
- 本地草稿恢复：刷新或意外关闭页面后，可恢复尚未保存的修改。
- 富文本描述、月份区间、标签输入、URL 校验；服务端使用 jsoup 白名单清洗 HTML。
- 附件简历：最多 3 个，支持 jpg / jpeg / png / pdf / doc / docx / txt，单文件 10MB，带文件头校验。
- 简历照片：独立头像通道，工作台内裁剪（证件照 / 圆形两种版式），服务端解码校验后降采样到 600px 以内并重编码，单张不超过 3MB。
- 条目 LOGO：教育背景与工作经历的条目可各挂一张院校 / 公司 logo，独立通道不占附件额度，压到长边 256px 以内重编码；所有版式都排进条目左侧的带框徽标栏（金石 15.1mm，其余 13mm），同模块内没上传的条目自动补占位徽记。
- 内置一份完整的虚构示例简历，方便快速体验。
- 首页与模板中心展示的示例简历全站共用一份，由管理员把工作台上任意一份简历标为「首页示例」，不登录时回落到随代码打包的出厂示例。
- 预览里的证件照按示例简历的「性别」挑随代码打包的静态照片（男 / 女各一张，性别留空或「不公开」时回落首字徽标），不走真实头像通道，所以十几张缩略图不会出现签名链接过期的情况。

### 🎨 模板与导出

- 60 套原创 A4 模板：初版 12 套版式（青禾、墨线、侧影、城市、简雅、秋叶、技术、学术、晨星、启航、青瓦、金石）+ 19 套随 jar 内置的设计版式（青领、素笺、紫锋、流彩、简牍、青岚、紫藤、蓝舟、苍岩、墨川、碧笺、松石、紫棠、青瓷、朱砂、竹隐、蓝屿、海川、云笺）+ 23 套按行业补充的版式（青霭、蓝辙、素白、研路、简青、雅黛、素钉、双影、旗墨、紫垣、朱绫、汐岸，以及碧波、橙意、天青、墨白、鎏金、素栏、青函、灰阶、绯樱、玄墨、夜航）+ 6 套带新骨架的版式（切影、表册、卡片、杂志、蓝图、折页）。
- 单栏、双栏、色带、居中、时间轴、头像单栏、经典、通栏照片侧栏、页眉证件照、标签式页眉、斜切色带旗标等不同版式，均有独立排版逻辑。
- 绝大多数在页眉留了照片位（秋叶的证件照在姓名左侧，其余按各自版式摆放；简牍、流彩、紫锋三套不带照片位）；未上传照片时会自动回落到姓名首字徽标，不会留白。
- 纸面滤镜（原色 / 暖纸 / 黑白）、字号与行距微调、页脚品牌标识开关。
- **服务端 PDF 导出**：由本机 Chrome / Edge 无头打印渲染同一套 A4 版面，结果按内容与样式版本缓存 24 小时；检测不到浏览器时前端自动回落到「浏览器打印 → 另存为 PDF」，功能不中断。
- 预览即所得，打印时自动恢复 210 × 297mm 物理尺寸，可直接「打印 → 另存为 PDF」。
- **多页分页所见即所得**：内容超过一页时，纸面按 A4 高度实算断点并画出虚线与「第 N 页 · 共 M 页」标签；屏幕虚线、浏览器打印、服务端 PDF 用的是同一批断点标记，续页自动补齐页边距。双栏模板的正文列与侧栏列共用同一条页边界（落刀点必须同时是两列的空隙），侧栏底色铺满每一页。
- 样式自动保存；切换模板不影响简历内容。
- **模板包（可分享、可备份）**：每套模板——包括上面 60 套官方的——都以一个 JSON 模板包的形式存在，可以一键导出、发给别人、在别人（或自己）的部署里导入。导入后与官方模板完全同权：可预览、可切页、可导出 PDF、分页规则一致。
- 模板包只表达「主题 token + 一段受约束的 CSS」。CSS 在服务端逐条规则重新生成后才注入页面：选择器强制限定在该模板的作用域类下，`<`、`@import`、`expression()`、`behavior`、`!important`、外链 `url()` 一律拒绝；**格式里根本没有 HTML 与 JS 的位置**，所以社区模板不可能拿到执行能力或改坏别人的简历。
- 导入校验一次返回全部不合规原因；同命名空间重复导入即升级该模板，正在使用的简历跟着换新版式，PDF 缓存自动失效。
- **「我的模板」页是模板包的唯一操作区**（`/my-templates`）：导入、导出、删除，以及两个开关——分享到模板中心、允许他人导出模板包。模板中心与预览页都不提供导入入口。
- **站内分享**：分享到模板中心后，本站所有用户（含访客）都能在「社区模板」组里选用；导出权限关掉时别人只能选用、不能下载包，服务端对非作者返回 403，前端只把按钮换成「仅可使用」。取消分享不会破坏别人已经在用的简历。
- 自己写模板包请看 [模板包格式](docs/02-开发指南/05-模板包格式.md)。

### 🔗 分享

- 生成高熵随机分享链接，可设置 4–20 位访问密码。
- 可选有效期（1–365 天或永久）、是否允许打印 / 下载。
- 手机号、邮箱、城市、个人主页等字段可隐藏；**隐藏字段在服务端被移除，不会发送到访客浏览器**。
- 支持查看次数、随时撤销；重新创建链接会使旧链接立即失效。
- 分享页同样渲染简历照片，照片链接是带 HMAC 签名的短时效地址，无法被猜测或长期转发。
- 分享页提供独立品牌页头、有效期提示与隐私说明。

### 🩺 简历诊断

- 五维规则评分：完整度 25 分、岗位匹配 25 分、表达质量 20 分、成果量化 15 分、格式规范 15 分。
- 输出总分、等级（优秀 / 良好 / 待提升 / 需打磨）、维度明细与最多 12 条可执行建议。
- 建议按优先级排序，可直接跳转到对应模块修改。
- 内容更新后提示报告已过期，支持一键重新诊断；结果可复现，不依赖外部 AI。

### 👤 账号与管理

- 用户名 / 密码注册登录，BCrypt 密码哈希，Sa-Token 会话令牌。
- 邮箱注册：6 位验证码走标准 SMTP 发送，验证码 bcrypt 存储、10 分钟有效、一次即废；同一邮箱 60 秒内不能重发、每小时最多 5 封，连错 5 次直接作废。
- GitHub 登录：标准 OAuth 授权码流程，首次登录自动建号并自动创建第一份简历；仅读取 GitHub 的主邮箱，且只与**已经通过验证码验证**的本地账号关联。
- 找回密码：登录页「忘记密码？」用同一条邮箱验证码链路自助重置，只认验证过的邮箱（邮箱注册的账号天生满足；用户名注册或 GitHub 建的账号在个人中心完成一次换绑验证后也算，其余由管理员兜底）；重置成功后该账号全部会话被吊销，接口不发登录态。验证码按「用途」分桶存储，注册 / 找回密码 / 注销确认 / 换绑邮箱四条链路互不通用。
- 换绑邮箱：个人中心改邮箱必须用新地址收一封验证码确认归属，验证通过才落库且新邮箱直接进入已验证状态——不会出现「改完邮箱丢掉自助找回密码」的情况；SMTP 通道未配置时换绑整体不可用。
- 注册 / 登录方式由管理后台「站点设置」控制：用户名注册、邮箱注册、GitHub 登录各自一个开关，且只有对应通道配齐了才算真正开放——开关是意愿，通道就绪才是事实。SMTP 与 GitHub 凭据也能直接在同一页的「通道配置」里在线填写，保存即生效、不必重启，环境变量退为兜底来源。
- **站点内容宽度可配**：后台「站点设置」里用滑杆调全站页面外壳的最大宽度（默认 1200px，可调 1100–1600px），首页、模板中心、工作台、预览页、个人中心、管理后台都同步跟随，窗口更窄时自动收缩不横向滚动；保存即生效，不用重启也不用改环境变量。
- **三种方式默认全部关闭**：不配置 SMTP / GitHub 凭据、也不手动打开用户名注册时，站点不提供任何自助注册，登录页只显示账号密码登录。
- **账号自主权**：个人中心可一键打包导出本账号的全部数据（zip：账号信息、每份简历的完整 JSON、自行导入的模板包、附件与图片原文件、清单与说明，不含密码），显示该账号在服务器上占的实际容量与上限，并申请自助注销——7 天宽限期内随时可撤销，到期才硬删除全部简历（含回收站）、文件、自行导入的模板与验证码；管理员账号不能自助注销。导出件是备份用，暂不支持导回站内。
- 个人中心：昵称、邮箱（含验证状态）、修改密码、简历统计；GitHub 建的号没有可用密码，那里显示「登录方式」而不是修改密码。
- 管理后台：运营概览（含上传占用与「运行环境」健康卡片）、用户列表与冻结 / 恢复（含邮箱验证状态）与重置密码（随机密码邮件发送）、站点设置（内容宽度 + 注册方式与通道配置）、模板启停、一键导出全部官方模板包（部署迁移备份）、首页示例简历设置、意见反馈回复。
- 用户反馈入口：登录后可在个人中心提交反馈，管理员在后台查看与处理。

### 🛡️ 工程与安全

- 默认 SQLite 零配置启动，一条 `SPRING_PROFILES_ACTIVE=mysql` 切换 MySQL 8。
- 后端统一响应信封、参数校验、全局异常处理。
- 上传文件扩展名 + 文件头校验：JPEG / PNG / PDF / docx / 老版 doc 各按自己的二进制签名核对，纯文本没有文件头可查、按 `text/plain` 存储；改扩展名与任意 ZIP 冒充 `.docx` 仍在边界内（附件不对公众暴露、服务端从不执行）。响应里的 MIME 由服务端按扩展名给出，不采信客户端声明。路径穿越防护，预览响应附 `nosniff` 与 CSP `sandbox`。
- 单账号存储配额：按上传目录里的实际字节统计（附件、头像、条目图片，回收站里的简历也算），超限返回 413 与「已用 / 本次 / 上限」三个数，默认 512MB，`MINIWHO_STORAGE_QUOTA_MB=0` 关闭。
- 头像走独立通道：仅接收真实 JPEG / PNG 像素流，解码后统一重编码落盘，原始文件不保留；读取使用 HMAC 签名 + 6 小时时效的媒体链接，密钥由 `MINIWHO_MEDIA_SECRET` 提供。
- 条目 LOGO 走独立通道：同样只接收真实像素流并重编码，文件名是 128 位随机 UUID，读取链接不带签名但不可枚举；未被简历内容引用且超过 10 分钟宽限期的文件在内容落库时由服务端回收，删除简历清空整个目录。
- 服务端 PDF 只渲染本机无头浏览器访问自身的导出地址，导出票据 5 分钟过期且一次性绑定模板与样式。
- **导出 PDF 的文字可抽取**：Debian / Alpine 的 `font-noto-cjk` 让「方、王、犬」这类部首与对应的正字共用一个字形 ID，Chrome 据此生成的 ToUnicode 表会把这些字打印成康熙部首码位——看着完全正确，复制出来和 ATS 解析出来的却是另一个字。服务端在打印完成后用 PDFBox 只重写这张映射表：版面一个像素不变，改写前核对映射条目数、任何异常都原样回退，因此本机字体齐全的用户用「浏览器打印」不会遇到这个问题，那条路不经过服务端。
- 全站响应头：`X-Content-Type-Options: nosniff`、`Referrer-Policy: same-origin`、`X-Frame-Options: SAMEORIGIN`、`Permissions-Policy` 关掉摄像头 / 麦克风 / 定位 / 支付；页面另有 CSP，其中 `style-src 'unsafe-inline'` 是模板运行时注入样式与 Element Plus 的必需项，风险由导入模板包的服务端 CSS 净化器兜住。走 HTTPS（或反代声明 `X-Forwarded-Proto: https`）时追加 HSTS 一年。
- 健康检查：`GET /api/health` 不要求登录，只回答核心依赖是否可用（数据库可查、上传目录可写并当场删掉探针文件）；`503` 只在核心项失败时出现，缺无头浏览器、没配 SMTP 属于「降级但能用」，返回 200。磁盘余量、上传占用、五项细节只有登录后的 `GET /api/admin/system` 才吐。
- 服务端内容清洗与长度 / 数量限制；单份简历最多 30 个模块、单模块 20 条内容。
- 导入模板包的 CSS 由服务端逐条规则重新生成后注入：选择器强制限定在该模板的作用域类下，属性名走白名单，`url()` 只接受 `data:`，`<`、`@import`、`expression()`、`behavior`、`-moz-binding`、`!important` 直接拒绝；模板包格式本身不给 HTML / JS 留任何入口。
- 分享密码 BCrypt 存储，公开接口失败码区分「需要密码 / 密码错误 / 已过期 / 已撤销」。
- 公开接口按 IP 限流（每窗口一分钟：登录与分享解锁 10 次，注册 / 各类验证码 / 找回密码 / 全量导出 / 注销 5 次，GitHub 跳转与回调合计 20 次，统计心跳 120 次），与邮箱维度的发信限制叠加；`X-Forwarded-For` 默认只在直连对端是回环或内网地址时才采信，并且取最右一跳（代理追加的真实来源），防止伪造左侧条目绕过限流，`MINIWHO_TRUST_FORWARDED_FOR` 可显式覆盖。GitHub 的 `state` 一次性、10 分钟过期。
- 登录带一次性滑块验证（tianai-captcha 现画底图与拼图，缺口位置不下发；落点与拖动轨迹都由服务端判定，通过后发一张 5 分钟有效、用一次即废的票据），挡脚本批量试密码。
- 同一账号 30 分钟内连错 3 次密码后关闭密码入口，改用邮箱验证码登录；验证通过直接进入，并可用 30 分钟有效的一次性票据免原密码设置新密码。账号没有已验证邮箱或 SMTP 不可用时按密码直接放行，避免永久锁死。
- Docker 一键部署：官方镜像 `minimscn/miniwho` 或 Compose 源码构建，MySQL 8 / SQLite 二选一，数据与上传持久化。
- 所有页面响应式适配，打印样式独立处理。

---

## 🧱 技术栈

| 层 | 技术 |
| --- | --- |
| 前端 | Vue 3.5、Vite 6、Element Plus 2.9、Pinia、Vue Router、Axios、vuedraggable、DOMPurify |
| 后端 | Java 17、Spring Boot 3.3、Sa-Token 1.39、MyBatis-Plus 3.5、Hutool、jsoup、Jackson、PDFBox（仅用于改写导出 PDF 的文字映射表，不参与排版） |
| 数据库 | SQLite（默认）/ MySQL 8 |
| 部署 | Docker 镜像（`minimscn/miniwho`）/ Docker Compose、Nginx、Maven、npm |

文档入口：[docs/README.md](docs/README.md)，按编号顺序阅读。

- **01–04 使用指南**：**01** [快速开始](docs/01-使用指南/01-快速开始.md) · **02** [新手应用镜像快速部署教程](docs/01-使用指南/02-新手应用镜像快速部署教程.md) · **03** [使用教程](docs/01-使用指南/03-使用教程.md) · **04** [部署指南](docs/01-使用指南/04-部署指南.md)
- **05–07 开发指南**：**05** [模板包格式](docs/02-开发指南/05-模板包格式.md) · **06** [模板主题开发指南](docs/02-开发指南/06-模板主题开发指南.md) · **07** [API 文档](docs/02-开发指南/07-API.md)
- [自定义模板资源](docs/template/模版资源.md)：作者仍在维护的 6 套社区模板包存档（更早 18 套已随发版升级为官方模板）
- [更新日志](CHANGELOG.md) · [贡献指南](CONTRIBUTING.md) · [安全策略](SECURITY.md)
- [Apache License 2.0](LICENSE)
---

## 🚀 快速开始

### 🧰 环境要求

- JDK 17+
- Maven 3.8+
- Node.js 18+（推荐 20 / 22）
- 可选：Docker 24+ 与 Docker Compose v2

### 1. ⚙️ 启动后端（SQLite 零配置）

```bash
cd backend
MINIWHO_ADMIN_PASSWORD='换成你自己的强密码' mvn spring-boot:run
```

首次启动会自动：

- 创建 `backend/miniwho.db` 与 `backend/uploads/`；
- 初始化 60 套模板（从 `backend/src/main/resources/template-packages/` 的模板包读入）；
- 按 `MINIWHO_ADMIN_PASSWORD` 创建管理员（未设置且库里还没有 admin 时拒绝启动）；
- 创建 `demo` 演示账号与一份示例简历（可用 `MINIWHO_SEED_DEMO=false` 跳过）。

后端地址：`http://localhost:8080`，健康检查：`GET /api/health`。

> 服务端 PDF 导出需要本机存在 Chrome / Edge / Chromium 可执行文件。桌面环境一般已具备；容器或无桌面的服务器请按[部署指南](docs/01-使用指南/04-部署指南.md)安装 chromium，否则导出接口返回 `PDF_ENGINE_UNAVAILABLE`，前端会自动回落到浏览器打印（页面进预览时先查 `GET /api/pdf/status`，探测到引擎不可用就直接走打印面板）。这一项缺失只让健康检查变成 `DEGRADED`，不影响登录与编辑。

### 2. 💻 启动前端

```bash
cd frontend
npm install
npm run dev
```

打开 `http://localhost:5173`。开发模式下 Vite 会将 `/api` 代理到 `http://localhost:8080`。

### 3. 🔐 登录体验

| 账号 | 密码 | 说明 |
| --- | --- | --- |
| `demo` | `demo123` | 普通用户，附带完整示例简历 |
| `admin` | 启动时设置的 `MINIWHO_ADMIN_PASSWORD` | 管理员，可进入 `/admin` |

> 以上账号仅用于本地演示。公开部署前请修改密码；正式部署应设置 `MINIWHO_ADMIN_PASSWORD`（管理员始终会创建）。Compose 与 `.env.example` 的 `MINIWHO_SEED_DEMO` 默认就是 `false`，直接 `java -jar` 部署时请同样显式设为 `false`，跳过 demo 与示例数据。

> 本地开发默认不开邮箱注册和 GitHub 登录（SMTP 与 OAuth 凭据都是空的），注册入口也默认关闭。
> 想试这两种方式，见 [部署指南 · 注册方式与邮件](docs/01-使用指南/04-部署指南.md)。

### 🐳 Docker 一键启动

**方式 A：直接用已发布镜像（不用装 JDK / Maven / Node）**

```bash
docker run -d --name miniwho \
  -p 8088:8080 \
  -v miniwho-uploads:/app/uploads \
  -e MINIWHO_DB=/app/uploads/miniwho.db \
  -e MINIWHO_ADMIN_PASSWORD='改成强密码' \
  -e MINIWHO_DEMO_PASSWORD='改成强密码' \
  -e MINIWHO_MEDIA_SECRET="$(openssl rand -hex 32)" \
  --shm-size=512m \
  minimscn/miniwho:latest
```

访问 `http://localhost:8088`。镜像仅 `linux/amd64`，内置 Chromium 与 Noto CJK 字体，服务端 PDF 开箱可用；`MINIWHO_DB` 指向卷内，删容器不丢数据。

**方式 B：Compose + MySQL 8（生产推荐，从源码构建）**

```bash
cp .env.example .env
# 编辑 .env，至少修改 MYSQL_ROOT_PASSWORD、DB_PASSWORD、MINIWHO_ADMIN_PASSWORD
docker compose up -d --build
```

访问 `http://localhost:8088`。前端页面与 API 打在**同一个镜像**里（前端产物随 jar 发布），对外只暴露一个端口；MySQL 仍是独立服务。

只想用 MySQL、又不想本地构建时，把 compose 里的 `app` 改成 `image: minimscn/miniwho:latest` 即可，现成文件与全部参数见 [部署指南](docs/01-使用指南/04-部署指南.md)。

---

## 📁 项目结构

```text
miniwho/
├── backend/                        # Spring Boot API
│   ├── src/main/java/cn/minims/who/
│   │   ├── common/                 # 响应信封、鉴权工具、异常处理
│   │   ├── config/                 # Sa-Token、CORS、初始化数据
│   │   ├── content/                # 内容清洗、模块定义、评分引擎
│   │   ├── controller/             # REST 接口
│   │   ├── dto/                    # 请求 / 响应记录类型
│   │   ├── entity/                 # MyBatis-Plus 实体
│   │   ├── mapper/                 # Mapper
│   │   ├── service/                # 业务逻辑
│   │   ├── template/               # 模板包解码 / 校验 / CSS 净化 / 内置包装载
│   │   └── util/                   # JSON 工具
│   ├── src/main/resources/
│   │   ├── application.yml         # SQLite 默认配置
│   │   ├── application-mysql.yml   # MySQL profile
│   │   ├── db/                     # SQLite / MySQL 建表脚本
│   │   ├── template-packages/      # 60 套官方模板包（JSON，含 19 套由社区模板升级而来）
│   │   └── seed/                   # 示例简历
│   └── pom.xml
├── frontend/                       # Vue 3 SPA
│   ├── public/                     # 品牌图形 + 示例证件照（按性别挑）
│   ├── src/
│   │   ├── api/                    # Axios 客户端与接口封装
│   │   ├── components/             # A4 渲染、编辑器、评分环等
│   │   ├── composables/            # 模板目录等跨页共享逻辑
│   │   ├── data/                   # 模块目录、模板预设、出厂示例（仅作兜底）
│   │   ├── layouts/                # 应用与公开页布局
│   │   ├── pages/                  # 首页、工作台、预览、分享、报告、后台
│   │   ├── router/ stores/ styles/ utils/
│   │   └── main.js
│   └── package.json
├── docs/
│   ├── README.md                   # 文档导航（01–07 阅读顺序）
│   ├── assets/                     # LOGO 原图与横版导出
│   ├── 01-使用指南/
│   │   ├── README.md
│   │   ├── 01-快速开始.md
│   │   ├── 02-新手应用镜像快速部署教程.md
│   │   ├── 03-使用教程.md
│   │   └── 04-部署指南.md
│   ├── 02-开发指南/
│   │   ├── README.md
│   │   ├── 05-模板包格式.md         # 字段、能力白名单、CSS 规则
│   │   ├── 06-模板主题开发指南.md    # 配方库、分页铁律、验收清单
│   │   └── 07-API.md
│   └── template/                   # 自定义模板包存档（6 套社区模板的 JSON 原件）
├── Dockerfile                      # 单镜像：前端产物 + Spring Boot
├── docker-compose.yml
├── .env.example
├── LICENSE
└── README.md
```

---

## 🔧 配置项

### 🗃️ 通用 / SQLite

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `SERVER_PORT` | `8080` | 后端端口 |
| `MINIWHO_DB` | `./miniwho.db` | SQLite 文件路径 |
| `MINIWHO_UPLOAD_DIR` | `./uploads` | 附件存储目录 |
| `MINIWHO_CORS_ORIGINS` | `*` | 允许的前端来源，逗号分隔；`*` 表示放行任意来源（不使用 Cookie 鉴权） |
| `MINIWHO_SEED_DEMO` | `true`（直接 `java -jar`）/ `false`（compose 与 `.env.example`） | 是否创建 demo 与示例数据；admin 不受此开关影响 |
| `MINIWHO_DEMO_PASSWORD` | `demo123` | demo 账号密码 |
| `MINIWHO_ADMIN_PASSWORD` | 空（首次创建 admin 时必填） | admin 账号密码；库里还没有 admin 且未设置时应用拒绝启动 |
| `MINIWHO_MEDIA_SECRET` | 空（每次启动随机） | 头像等媒体链接的 HMAC 签名密钥，**多实例或重启后仍需有效链接时必须显式设置** |
| `MINIWHO_PDF_ENABLED` | `true` | 是否启用服务端 PDF 导出 |
| `MINIWHO_PDF_BROWSER_PATH` | 空（自动探测） | 指定 Chrome / Edge / Chromium 可执行文件路径 |
| `MINIWHO_PDF_RENDER_BASE_URL` | `http://127.0.0.1:5173` | 无头浏览器访问前端的地址，容器部署需指向可达的前端源 |
| `MINIWHO_PDF_TIMEOUT` | `45` | 单次渲染超时秒数 |
| `MINIWHO_PDF_MAX_CONCURRENT` | `2` | 同时运行的 Chromium 实例上限，超出排队；小内存机器不要再调大 |
| `MINIWHO_PDF_QUEUE_TIMEOUT` | `20` | 排队等待秒数，超过后返回 429「任务繁忙」 |
| `MINIWHO_STORAGE_QUOTA_MB` | `512` | 单个账号在上传目录里的容量上限（附件、头像、条目图片，回收站里的简历同样计入），超限返回 413；`0` 表示不设限 |
| `MINIWHO_TRUST_FORWARDED_FOR` | `auto` | 限流按哪个地址计桶：`auto` 只在直连对端是回环 / 内网地址时才采信 `X-Forwarded-For`（反代部署的常见形态）；代理从公网地址连进来改 `always`，确定没有代理改 `never` |
| `MINIWHO_DELETION_PURGE_DELAY` | `21600000` | 到期注销账号的清库扫描间隔（毫秒），默认 6 小时；7 天宽限期本身固定在代码里，这里只调扫描频率 |
| `MINIWHO_DELETION_PURGE_INITIAL_DELAY` | `90000` | 进程启动后首扫的延迟，用来接住重启窗口里到期的账号 |

### 🔑 注册方式 / 邮件 / GitHub 登录

这些凭据既可以走环境变量，也可以登录后门 `/admin` → 站点设置 → 通道配置在线填，**保存即生效、不用重启也不用重拉容器**：取值按项判定，后台填过的用后台的，没填的才回落到下面的环境变量；某一项在后台清空后重新回落到环境变量。授权码与 Client secret 只写不读，但会和开关一起明文存进 `site_settings` 表——别让数据库暴露到公网。

环境变量与后台都没配的通道就是关的：后台开关打了也不生效，登录页也不会渲染对应入口。

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MINIWHO_PUBLIC_BASE_URL` | 空 | 站点对外的完整地址（`https://resume.example.com`）。GitHub 回调地址与登录完成后的跳转都从它拼出来，留空则 GitHub 视为未配置 |
| `MINIWHO_MAIL_HOST` | 空 | SMTP 服务器地址，留空即关闭邮箱注册通道 |
| `MINIWHO_MAIL_PORT` | `465` | 465 配 `MINIWHO_MAIL_SSL=true`；587 改成 `ssl=false` + `starttls=true` |
| `MINIWHO_MAIL_USERNAME` | 空（取 `MINIWHO_MAIL_FROM`） | SMTP 登录名，多数个人邮箱就是发件地址本身 |
| `MINIWHO_MAIL_PASSWORD` | 空 | QQ / 163 等个人邮箱要填**授权码**，不是邮箱登录密码 |
| `MINIWHO_MAIL_FROM` | 空 | 发件地址，需与授权账号一致 |
| `MINIWHO_MAIL_FROM_NAME` | `极简简历` | 收件人看到的署名，中文会按 RFC 2047 编码 |
| `MINIWHO_MAIL_SSL` | `true` | 隐式 SSL |
| `MINIWHO_MAIL_STARTTLS` | `false` | 显式 STARTTLS |
| `MINIWHO_GITHUB_CLIENT_ID` | 空 | GitHub OAuth App 的 Client ID |
| `MINIWHO_GITHUB_CLIENT_SECRET` | 空 | GitHub OAuth App 的 Client secret |

GitHub OAuth App 的回调地址填 `https://<你的域名>/api/auth/oauth/github/callback`，与后台「站点设置」页面显示的那一条完全一致，直接复制即可。

### 🐬 MySQL profile

| 环境变量 | 默认值 |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | `mysql` |
| `DB_HOST` / `DB_PORT` | `127.0.0.1` / `3306` |
| `DB_NAME` | `miniwho` |
| `DB_USER` / `DB_PASSWORD` | `root` / `root` |

前端构建期变量见 `frontend/.env.example`：`VITE_API_BASE` 默认 `/api`。

---

## 🔒 数据与隐私

- 简历正文以 JSON 存储在 `resumes.content`，模块偏好与样式分别存储。
- 简历照片独立存储于 `uploads/avatars/{简历 ID}/`，只保留服务端重编码后的版本；更换形状不会重新上传图片，删除头像或删除简历会一并清理磁盘文件。
- 账号头像走另一条通道 `uploads/user-avatars/{用户 ID}/`，不属于任何一份简历，只用在登录后的站内界面（分享页与导出 PDF 里出现的仍是那份简历自己的照片）；上传限 1MB，服务端压到长边 256px，注销账号时一并清除。
- 删除简历会同时清理该简历的附件记录与磁盘文件、诊断报告记录，并撤销有效分享链接。
- 分享页按白名单移除隐藏字段后返回，前端无法还原被隐藏的手机号或邮箱。
- 评分在服务端本地计算，不调用第三方分析服务。
- 附件默认保存在本地磁盘；容器部署使用 named volume。
- 项目不包含广告或第三方统计脚本。页脚的访问次数与在线人数由本项目自己统计：只用一个前端本地生成的随机访客 id 去重与心跳，不采集 IP、UA 或浏览行为，也不会发往任何外部服务。
- 演示数据均为虚构，请勿在公开实例中填写真实身份证号等敏感信息。

---

## 🗺️ 已知边界与路线图

当前版本聚焦「可运行、可自部署、可验证」的完整 MVP，以下能力暂未实现：

- 服务端 Word / Markdown 导出：PDF 已由无头浏览器生成，Word 与 Markdown 导出在路线图中。
- 简历导入解析 / OCR：暂不支持上传旧简历自动识别。
- AI 润色与岗位匹配：诊断完全基于固定规则，结果可解释、可复现。
- 40+ 模板与集中式模板市场：当前 60 套官方模板全部免费，模板包机制已支持导出、导入与本站内分享（作者可选是否允许他人下载包）；还没有的是跨部署的中央市场（搜索、评分、精选位与人工审核），以及社区模板的异步试渲染校验。
- 模板骨架与 token 的彻底解耦：版式的 DOM 结构与分页契约目前仍由代码持有（这是分页一致性的前提），模板包只能改 token 与作用域 CSS。
- 版本历史、协同编辑、短信 / 微信登录。
- 对象存储：默认本地文件系统，横向扩容前建议接入 S3 / OSS。

欢迎通过 Issue / PR 补充能力，也欢迎直接 Fork 改造成团队内部工具。

---


## 🤝 贡献

欢迎 issue、PR 和模板投稿，也欢迎直接 Fork 改造成团队内部工具。

- [贡献指南](CONTRIBUTING.md)：本地怎么跑、测试命令、代码约定、提交与 PR 规范。
- 遇到功能异常用 [Bug 模板](https://github.com/cosolar/miniwho/issues/new?template=bug_report.yml)；新想法用 [功能建议模板](https://github.com/cosolar/miniwho/issues/new?template=feature_request.yml)。
- **安全问题不要发公开 issue**，请按[安全策略](SECURITY.md)走私密报告。
- 每个版本的用户可见变化记在[更新日志](CHANGELOG.md)。

提交前请确认：后端 `mvn -B test --file backend/pom.xml` 通过，前端 `npm test` 与 `npm run build` 通过，并且没有带上 `.env`、数据库文件、上传附件或任何真实个人信息。

## 📜 License

[Apache License 2.0](LICENSE) © 2026 MiniWho contributors

可以自由使用、修改、商用与再分发，但必须保留 `LICENSE` 与 [`NOTICE`](NOTICE)，保留原作者的版权与署名信息，并在修改过的文件里注明改动。详见 [NOTICE](NOTICE)。

简历内容归创建者所有；使用本项目时请遵守所在地法律法规与目标企业的投递规范。
