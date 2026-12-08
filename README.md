<h1 align="center">Nailongbot — 从零开始组装设计桌面陪伴机器人</h1>

<p align="center">从零件、外壳和固件开始，做一只会对话、会走路的桌面 AI 伙伴。</p>

<p align="center">
  <a href="https://nailong.nekokax.com/">在线阅读</a> ·
  <a href="https://nailong.nekokax.com/docs/intro/path">学习路线</a> ·
  <a href="https://nailong.nekokax.com/docs/intro/status">功能状态</a> ·
  <a href="https://nailong.nekokax.com/docs/assembly/print">模型下载</a> ·
  <a href="https://github.com/jackhuang978-spec/nailongbot-wiki/issues">问题反馈</a>
</p>

<p align="center">
  <img src="source/static/img/photos/hero-three-robots.jpg" width="80%" alt="黑客松现场的奶龙和看山机器人样机，白色双腿、蓝色脚，胸前抱着屏幕" />
  <br />
  <sub>黄色奶龙与灰白色看山，使用同一套 Otto 双足结构。</sub>
</p>

## 🎯 项目介绍

奶龙机器人是 **知造 ZhiForge（catnipent）** 团队在 2026 知乎黑客松 · 校园新锐季「社交灵魂局」赛道制作的桌面 AI 伙伴。它以开源的 **小智 AI Otto 双足机器人**为基础：ESP32-S3 连接圆屏、麦克风、喇叭和四个舵机，奶龙外壳包住机器人本体，xiaozhi.me 提供语音对话与角色配置。

这份 Wiki 按 **备料 → 打印与组装 → IDE 入门 → 烧录 → 调试 → 绑定后台 → 二次开发** 的顺序，记录从零件到可对话、可运动作品的过程。仓库包含九章课程、网站源码、样机照片与演示视频，以及 **8 个 STL 和 1 个 3MF** 结构件文件。

### 先选固件路线

| 路线 | 适合做什么 | 使用前先看 |
| --- | --- | --- |
| 官方小智 AI Otto 固件 | 先完成组装、烧录、配网、对话和基础动作 | [官方固件烧录](https://nailong.nekokax.com/docs/flash/online) |
| 奶龙定制固件 NaiFirmware | 尝试“你好奶龙”唤醒、彩色场景图、本地笑声与动作开发 | [功能状态](https://nailong.nekokax.com/docs/intro/status) · [源码编译](https://nailong.nekokax.com/docs/flash/build) |

两条路线的烧录包和资源不能混用；网页在线烧录入口目前提供的是官方固件。NaiFirmware 的公开源码、已验证范围和待实测功能见[功能状态](https://nailong.nekokax.com/docs/intro/status)。

### 适合谁学习

- **第一次接触 DIY 机器人的同学**：从零部件和装配步骤开始，使用套件路线学习。
- **对智能硬件和 AI 交互感兴趣的同学**：了解语音、屏幕、舵机与对话后台如何配合。
- **希望继续改造机器人的开发者**：具备一些 C++ 和 Git 基础后，进入固件与 MCP 二次开发。

具体前置要求见[学前须知](https://nailong.nekokax.com/docs/intro/path)。可以选择套件路线或自行购买元件并焊板；清单和工具要求见[物料与工具](https://nailong.nekokax.com/docs/assembly/prepare)。

## ✨ 教程亮点

- **从装配到交互**：按外壳打印、舵机归中、整机组装、烧录、配网和设备绑定的顺序学习，每一步都有对应文档。
- **带着完成目标学习**：Task 0—5 列出阅读入口和完成标志，方便分阶段检查自己的进度。
- **用照片和视频辅助操作**：结合样机照片、结构示意图、演示视频与组装参考资料，观察零件位置和动作效果。
- **做出自己的角色**：配置人设、音色和模型；使用定制固件时，进一步修改动作、表情、声音和唤醒词。
- **保留排错入口**：串口日志、舵机校准、配网问题和 FAQ 分页整理，便于边做边查。

## 🔍 效果展示

<table>
  <tr>
    <td width="50%" align="center">
      <img src="source/static/img/demo/pair.jpg" width="100%" alt="看山和奶龙机器人并排站立" />
      <br />
      <strong>奶龙与看山两种外壳</strong>
      <br />
      <sub>用不同造型和配色制作自己的桌面伙伴。</sub>
    </td>
    <td width="50%" align="center">
      <img src="source/static/img/photos/lineup-lit.jpg" width="100%" alt="一排亮着屏幕的机器人样机" />
      <br />
      <strong>屏幕与表情</strong>
      <br />
      <sub>观察样机亮屏后的表情与显示效果。</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://nailong.nekokax.com/video/walk-three-back.mp4">
        <img src="source/static/video/walk-three-back.jpg" width="100%" alt="三只机器人从背面向前行走的演示视频封面" />
      </a>
      <br />
      <strong>双足行走演示</strong>
      <br />
      <sub>点击图片观看样机行走视频。</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://nailong.nekokax.com/video/three-lit.mp4">
        <img src="source/static/video/three-lit.jpg" width="100%" alt="三只样机亮屏站立的演示视频封面" />
      </a>
      <br />
      <strong>样机亮屏演示</strong>
      <br />
      <sub>点击图片查看实机效果。</sub>
    </td>
  </tr>
</table>

更多功能和系统框图见[产品介绍](https://nailong.nekokax.com/docs/intro)。

## 📖 内容导航

| 章节 | 学习内容 | 在线阅读 | 文档源码 |
| --- | --- | --- | --- |
| 第一章 · 产品介绍 | 项目背景、规格、部件与引脚、功能状态、学习路线 | [阅读](https://nailong.nekokax.com/docs/intro) | [5 篇](source/docs/01-intro/) |
| 第二章 · 组装 | 物料、外壳打印、焊接、舵机归中、腿脚和主板装配、自检 | [阅读](https://nailong.nekokax.com/docs/assembly) | [8 篇](source/docs/02-assembly/) |
| 第三章 · IDE 入门 | Catnip Forge 编译、烧录、串口与改代码两个示例 | [阅读](https://nailong.nekokax.com/docs/ide) | [4 篇](source/docs/09-ide/) |
| 第四章 · 烧录 | 在线烧录、工具烧录、源码编译、固件合并 | [阅读](https://nailong.nekokax.com/docs/flash) | [5 篇](source/docs/03-flash/) |
| 第五章 · 调试 | 串口日志、配网、舵机校准、唤醒、笑声与按键 | [阅读](https://nailong.nekokax.com/docs/debug) | [5 篇](source/docs/04-debug/) |
| 第六章 · xiaozhi 后台 | 登录、绑定设备、人设与音色、MCP 接入 | [阅读](https://nailong.nekokax.com/docs/xiaozhi) | [5 篇](source/docs/05-xiaozhi/) |
| 第七章 · 二次开发 | 固件结构、动作、MCP 工具、唤醒词、表情、音效、服务端与原理 | [阅读](https://nailong.nekokax.com/docs/dev) | [11 篇](source/docs/06-dev/) |
| 第八章 · FAQ | 项目、组装、烧录、网络与使用中的常见问题 | [阅读](https://nailong.nekokax.com/docs/faq) | [1 篇](source/docs/07-faq/) |
| 第九章 · 下载与分享 | 固件和工具入口、更新日志、联系与作品分享 | [阅读](https://nailong.nekokax.com/docs/download) | [5 篇](source/docs/08-download/) |

### 按 Task 0—5 开始实践

| 任务 | 要做什么 | 完成目标 |
| --- | --- | --- |
| Task 0 · 学前准备 | 认识机器人，选择套件或自行焊接路线 | 明确所需零件、工具和前置知识 |
| Task 1 · 把奶龙装起来 | 归中舵机，装配腿脚、主板和外壳 | 完成装配并检查舵机与站姿 |
| Task 2 · 让它亮起来 | 选择对应固件，完成烧录 | 屏幕亮起并显示表情 |
| Task 3 · 站直、会说话 | 配网、绑定设备、校准舵机 | 能对话，并能按指令完成动作 |
| Task 4 · 配置角色 | 设置人设、音色和交互方式 | 机器人按设定的角色回应 |
| Task 5 · 增加新本领 | 选做动作、表情、声音或 MCP 扩展 | 完成并验证一项自己的修改 |

步骤与验收说明见[完整学习路线](https://nailong.nekokax.com/docs/intro/path)。

## 🎮 首页互动

Wiki 首页还有“奶蛙 · 奇点实验室”小游戏：[直接试玩](https://nailong.nekokax.com/games/naiwa-lab/index.html) · [游戏源码与说明](games-source/naiwa-lab/README.md) · [素材来源](games-source/naiwa-lab/THIRD_PARTY_NOTICES.md)。游戏进度保存在浏览器本地。

## 🗺️ 已提供内容与下一步规划

### 已提供

- 9 章课程文档，以及配套图片、示意图和演示视频。
- 完整模型包（2026-11-13）：[本站 ZIP 下载](https://nailong.nekokax.com/downloads/models/2026-11-13/nailong-models-20261113.zip) · [单件清单与打印说明](https://nailong.nekokax.com/docs/assembly/print) · [仓库文件](source/static/downloads/models/2026-11-13/)。8 个 STL 各打印 1 件；3MF 仅含外壳、底座与左右卡销四个对象，不应重复打印。
- [在线 Wiki](https://nailong.nekokax.com/)，支持目录导航和站内搜索。
- 基于 Docusaurus 的网站源码与当前发布文件，支持本地预览和修改。
- [奶龙固件与 server 源码](https://github.com/cccatnipent/NaiLongFirmware)，附快速开始、配置模板和验证记录。

### 后续完善方向

- 根据学习者反馈补充装配照片、操作说明与故障排查案例。
- 补齐 IDE 公开仓库与发布包、奶龙可烧录固件下载，并完成公开版实机验收。
- 收集不同配色、动作和交互方案，整理可复现的二次开发案例。

课程部分页面仍有待核实或待补充内容，阅读时请以对应页面的说明为准。欢迎在 Issue 中提供实测记录、环境信息和修正建议。

## 💻 本地阅读与网站开发

只阅读课程可以直接打开[在线 Wiki](https://nailong.nekokax.com/)。修改文档或 UI 时，先准备 **Node.js 20 或以上版本**；当前网站已在 Node.js 24 下构建通过。

```bash
git clone https://github.com/jackhuang978-spec/nailongbot-wiki.git
cd nailongbot-wiki/source
npm ci
npm run start
```

在浏览器打开终端输出的本地地址。生产构建与预览：

```bash
npm run build
npm run serve
```

主要编辑入口：

```text
nailongbot-wiki/
├── README.md                  # 项目与课程入口
├── wrangler.jsonc             # Cloudflare Worker 名称与静态资源目录
├── source/
│   ├── docs/                  # 九章课程正文
│   ├── src/                   # 首页、组件和样式
│   ├── static/                # 图片、视频、STL 等资源
│   ├── docusaurus.config.js   # 导航、页脚、站点地址等配置
│   ├── sidebars.js            # 文档侧边栏
│   └── package.json           # 开发与构建命令
└── site/                      # 当前发布的静态网站文件
```

线上网站由 Cloudflare Workers 托管。仓库迁移后，须在 Cloudflare 控制台核对 Worker 的 Git 仓库连接是否已切到本仓库；未切换前，推送此仓库不会更新线上网站。修改 `source/` 后，请先构建并检查结果，再将 `source/build/` 中的内容同步到 `site/`，随源码一起提交，保持阅读站与课程正文一致。`node_modules/` 和 `source/build/` 不需要提交。

现有 Worker 名为 `nailongbot-wiki`。连接本仓库时使用 `main` 分支、仓库根目录 `/`、空构建命令与 `npx wrangler deploy` 部署命令；`wrangler.jsonc` 会把 `site/` 作为静态资源发布。连接前后请在 Cloudflare 的部署记录中核对提交，再检查线上页面。

## 🤝 如何贡献

[创作者名单与共创指南](https://nailong.nekokax.com/docs/contributors) · [贡献说明](CONTRIBUTING.md)

| 成员 | 职责 |
| --- | --- |
| Kyle（[jackhuang978-spec](https://github.com/jackhuang978-spec)） | 项目负责人、课程设计 |
| Howtion0 | 技术方案 |
| Spida、李浩远、猫猫草、mean179、李鑫浩、致远Lyu | 项目共创 |

欢迎通过 [Issue](https://github.com/jackhuang978-spec/nailongbot-wiki/issues) 或 [Pull Request](https://github.com/jackhuang978-spec/nailongbot-wiki/pulls) 参与：

- **修正文档**：错别字、失效链接、步骤遗漏、图片或参数说明。
- **反馈实际问题**：说明所用主板、固件版本、操作步骤，附上日志或照片。
- **改善阅读体验**：导航、搜索、排版、手机浏览和图片说明。
- **分享实践**：外壳配色、动作设计、MCP 工具或自己的装配记录。

改动正文时，请编辑 `source/docs/` 中对应的 Markdown 文件。修改 UI 时，编辑 `source/src/`。提交前运行 `npm run build`，确认构建通过，并在 PR 中说明改了什么、怎样验证。大幅调整章节或增加新的实践方向，可以先开 Issue 讨论。

## 🙏 致谢与资料来源

| 项目 / 团队 | 本课程中的关联 |
| --- | --- |
| 知造 ZhiForge（catnipent） | 奶龙 / 看山样机制作与黑客松实践 |
| [小智 AI · xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) | 对话固件基础与源码参考 |
| [ottoRobot · txp666](https://github.com/txp666/ottodiy-docs) | 机器人结构、PCB 和相关资料 |
| [ESP-IDF](https://github.com/espressif/esp-idf) | ESP32 嵌入式开发、编译与烧录框架 |
| [ottodiy.tech](https://ottodiy.tech/docs/downloads/) | 组装、焊接、烧录等参考教程 |
| [Hello-Robot](https://github.com/datawhalechina/hello-robot) | README 信息结构参考 |

原创课程文字、自制图片与自有外壳模型在团队有权授权的范围内采用 [CC BY-NC-SA 4.0](LICENSE.md)。第三方图片与资料的出处见对应页面图注、[资料整理](source/sources.md)和[第三方来源说明](THIRD_PARTY_NOTICES.md)；上游固件、PCB 与其他素材遵循各自的原始授权。

感谢提供问题反馈、实测记录和内容修正的参与者。

## 当前固件与 IDE 教程

固件正文以 [NaiLongFirmware 公开源码](https://github.com/cccatnipent/NaiLongFirmware) 为准，基础版本、候选修订与实测边界见[功能状态](source/docs/01-intro/03-status.md)。固件在 `nailong-firmware/` 下执行 `python scripts/build_nailong.py`，配套 server 位于同仓库的 `xiaozhi-esp32-server/`。公开版已移除个人身份覆盖，可直接烧录的奶龙发布包仍待发布。

[Catnip Forge IDE 入门](source/docs/09-ide/index.md)沿用全站排版，使用 ESP32-S3 Hello World 验证编译、烧录和串口，再改一句输出。示例工程成功不等于已经适配奶龙工程。
