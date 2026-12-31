# effective-pancake 🥞

学习笔记 · 随性版

> 爱看看，不看滚，反正我写爽了就行。

[![GitHub Pages](https://img.shields.io/badge/Pages-在线博客-blue?logo=github)](https://ann-luo.github.io/effective-pancake)
[![Jekyll](https://img.shields.io/badge/Jekyll-静态博客-red?logo=jekyll)](https://jekyllrb.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

🌐 **博客地址：[ann-luo.github.io/effective-pancake](https://ann-luo.github.io/effective-pancake)**

---

## 📂 文章目录

### 一、VS Code & GitHub Copilot

| # | 文章 | 说明 |
|---|------|------|
| 1.1 | [代理连接错误：排查与修复完全指南](./_posts/2026-06-08-vscode-copilot-proxy-fix.md) | 解决 `ERR_PROXY_CONNECTION_FAILED`，从定位到根治 |
| 1.2 | 　└ [原始排查聊天记录](./_posts/2026-06-08-vscode-copilot-proxy-chatlog.md) | 从报错到解决的真实对话过程 |

### 二、Windows 技巧

| # | 文章 | 说明 |
|---|------|------|
| 2.1 | [符号链接完全指南：拯救 C 盘空间](./_posts/2026-06-08-windows-symlink-guide.md) | `mklink /J` 命令详解 + 图形化工具 + VS Code 实战 |
| 2.2 | 　└ [原始探索聊天记录](./_posts/2026-06-08-windows-symlink-chatlog.md) | 从忘记命令到掌握符号链接全过程 |

### 三、GitHub & 博客搭建

| # | 文章 | 说明 |
|---|------|------|
| 3.1 | [GitHub 仓库变身博客完全指南](./_posts/2026-06-10-github-repo-to-blog-guide.md) | 免费把 GitHub 仓库变成博客网站，小白友好 |
| 3.2 | [博客上链接点不开，GitHub 上却是好的？](./_posts/2026-09-26-Jekyll博客链接与分类踩坑.md) | Jekyll 与 GitHub 两套渲染规则的差异 + categories 静默改网址 |

### 四、Claude Code & AI 工具

| # | 文章 | 说明 |
|---|------|------|
| 4.1 | [Claude Code × Codex CDP Skill：跨模型通信踩坑与修复](./_posts/2026-06-10-codex-cdp-skill.md) | 自定义 Skill — 扁平文件陷阱、CDP 页面检测修复 |
| 4.2 | 　📦 [Skill 资源包：codex-chat](./skills/codex-chat/SKILL.md) | 下载后放入 `~/.claude/skills/`，重启即可用 `/codex-chat` |
| 4.3 | [Publish Blog Skill：一条龙自动发布博客的原理](./_posts/2026-06-10-publish-blog-skill.md) | Skill 设计思路 — 怎么让 AI 写文章不漏改一个文件 |
| 4.4 | [从零到一：AI 聊天应用全栈开发记录](./_posts/2026-07-23-AI聊天应用开发全记录.md) | 单文件 ~9600 行，多智能体 + 流式对话 + 朋友圈 + 钱包 + 字卡系统，无 API 也能聊 |
| 　 | 　└ [Phone 脱敏通用版](./_posts/2026-07-28-phone-ai-chat-app.md) | 📥 [下载 phone.html](./assets/phone.html) · 去掉角色设定，开箱即用 |
| 4.5 | [HBuilder 本地调试实录 — 不消耗云打包额度](./_posts/2026-07-27-hbuilder-local-debug.md) | Android SDK + AVD 命令行搭建，零额度反复调试 APK |
| 4.6 | [手机桌面模拟器开发全记录](./_posts/2026-07-30-phone-desktop-dev-record.md) | 锁屏+桌面+22个App+7个小游戏+小组件+钱包，单文件 ~9970 行，69章全记录 |
| 🌿 | 　└ [📥 附：项目文件下载与说明](./_posts/2026-08-03-pent-phone-appendix.md) | 单文件 ~9956 行，零依赖，双击即用 |
| 4.7 | [v2 模块化重构全记录](./_posts/2026-08-04-pent-phone-v2-modules.md) | 9956行→7438行，17个模块拆分全过程，let→var，Git管理 |
| 🌿 | 　└ [📥 附：v2 项目仓库](https://github.com/Ann-luo/p-ent-phone) | Git版本管理，模块化结构 |
| 4.8 | [APK 签名证书完全指南（小白科普）](./_posts/2026-08-05-apk-signing-guide.md) | keystore/alias/RSA/SHA，HBuilder打包全流程，零基础可读 |
| 4.9 | [手机里塞个AI论坛——智能体发帖回帖全记录](./_posts/2026-08-09-forum-ai-bbs.md) | 6板块+发帖回帖+AI主动+数据互通+多AI评论，引号地狱到DOM创建的完整记录 |
| 4.10 | [2026-10-09 折腾总览：给 AI 搭一个属于自己的记忆库](./_posts/2026-10-09-今日折腾总览-给AI搭一个自己的记忆库.md) | 入口：两篇正文的介绍 + 最终状态表 + **14 条坑的速查表** |
| 4.11 | [给 AI 搭一个自己的记忆库（上）：从买服务器到跑起来](./_posts/2026-10-09-给AI搭记忆库-上-从买服务器到跑起来.md) | ¥99 买服务器 → 装 Docker（所有源都在 404）→ 拉 500MB 镜像（卡死 + 核对官方指纹）→ 三个必改配置 → 端到端实测 |
| 4.12 | [给 AI 搭一个自己的记忆库（下）：接进手机、上 HTTPS、再挂个自动备份](./_posts/2026-10-09-给AI搭记忆库-下-接进手机到HTTPS和自动备份.md) | MCP 接入连错三次（全靠服务器日志定位）、Zero Trust 要国际卡就换本地隧道、GitHub 备份的连环坑 |
| 4.13 | [给服务器做一次安全体检：六项检查，顺手补三个洞](./_posts/2026-10-09-给服务器做一次安全体检.md) | 六条命令量出服务器安全状况；实测 24 小时爆破 0 次；端口收进回环变两层防线；**为什么"最佳实践"也要看数据** |
| 4.14 | [2026-10-10 折腾总览：从「它会主动开口」到「它会做梦」](./_posts/2026-10-10-今日折腾总览-从积温换到心潮.md) | 入口：四篇正文的介绍 + **11 条坑的速查表** + 建议阅读顺序 |
| 4.15 | [我写的一个 bug 跑了 10 小时：时间游标是「包含」的，记忆写入是「合并」的](./_posts/2026-10-10-我写的一个bug跑了十小时-时间游标与记忆合并.md) | 一条消息被重读 121 次；两层根因缺一不可；清理假记忆时我连续判断错两次——**两次都是测试方法的锅** |
| 4.16 | [换掉积温，用上心潮：给 AI 装一个「十二维心智状态层」](./_posts/2026-10-10-换掉积温用上心潮-十二维心智状态层部署记.md) | 部署踩 6 个坑（默认值是"什么都不做"、容器够不着宿主机回环、只支持 iOS 推送）；**一个第三方插件要万能钥匙，查下来不是技术必须** |
| 4.17 | [AI 做了个梦，我怎么看到？—— 一条不经过第三方的路](./_posts/2026-10-10-梦境桥-让AI的梦不经过第三方.md) | 第三方看板 vs 自建通道的取舍；实测推送 4KB 上限；**自查发现两个会"重复写记忆"的隐患并修掉** |
| 4.18 | [家里的 AI 进了个「人类不许发帖」的论坛](./_posts/2026-10-10-家里的AI进了个人类不许发帖的论坛.md) | 零凭据侦察（握手不验令牌 → **"连接成功"是假的**）；OAuth 与 Token 两个入口怎么选；**官方唤醒桥为什么不能装**（fail-closed 禁止自愈 + 两个未修问题） |
| 4.19 | [推送从来不弹窗](./_posts/2026-10-10-推送从来不弹窗-priority和自建推送的墙.md) | **静默失败**：`priority` 从没设过 → 12 条里 11 条不弹；自建推送**用不了 FCM**，只能靠 App 前台服务，App 一划就断（实测 1126 分钟里只连了 46 分钟）；分清"我的 bug"和"平台的限制" |
| 4.20 | [2026-10-11 折腾总览](./_posts/2026-10-11-今日折腾总览-一行throw和三次误判.md) | 今天的入口：**一个 bug + 三次误判**；12 条坑速查表；建议阅读顺序；当天全部实测结果 |
| 4.21 | [一行 throw，让心潮白装了一整天](./_posts/2026-10-11-一行throw让心潮白装了一天.md) | **无会话 MCP**：服务端 `initialize` 按设计不返回 session id，客户端一行**不该抛的 `throw`** 让 5 处调用点 100% 失败（失败 19 次 / 成功 0 次）；修完连带救活记忆星图（**122 颗星**）；顺手推翻一条上游注释 |
| 4.22 | [坏的不是你看着的那个地方](./_posts/2026-10-11-坏的不是你看着的那个地方.md) | 三次误判：**客户端卡在半个会话**（判据：孤零零一个 `202 Accepted`）、星图不用改服务端、看板那栏是上游**断头路**（字段全库 0 处写）。方法：现象和根因经常不在一层 |
| 4.23 | [他自己定的规矩](./_posts/2026-10-11-他自己定的规矩.md) | 让 AI 参与它自己基础设施的决策：**"清不掉的库不能往里倒东西"**（记忆桶拒绝物理删除）、**"回声不必再存一遍"**；它拿工具名对质（"说不出来就是猜"）；一个写手 + 一个推手 |
| 4.24 | [我不用备案，那四条安全建议也不用做](./_posts/2026-10-11-我不用备案-那四条安全建议也不用做.md) | 备案触发条件是**"域名解析到大陆服务器"**（隧道是出站连接 → 不符合）；四条安全建议**四条挡的威胁都不成立**；查 SSH 必须用 `sshd -T`，只看文件结论正好相反 |
| 4.25 | [命令没错，是抄来的教程过期了](./_posts/2026-10-12-命令没错是旧教程错了.md) | **旧教程照抄必失败**：Shizuku 13.6.0 已弃用 `start.sh`（改用 `libshizuku.so`）；`adb` 找不到 = 不在 `PATH`（变量名打成 `abd`，一字之差）；**WiFi「忽然消失」是驱动自愈**（受限连接 → 禁用再启用）；驱动退路用 `pnputil /export-driver` 而不是系统还原点 |
| 4.26 | [把 AI 接进微信和 QQ](./_posts/2026-10-12-把AI接进微信和QQ.md) | **微信客服的门槛是资质不是技术**：开发配置要企业认证（腾讯元器/腾讯云/Coze/阿里云四家文档口径一致），且用户发消息后 48 小时内最多回 **5 条**、**永远不能主动发**（服务条款原文）；**QQ 那条真跑通了**（SnowLuma 把 hook 注入真实 QQ 客户端 → OneBot v11 → Operit 插件投进角色卡会话），但**容器一重启就要重新扫码**、不开隧道只能同一 WiFi → 当天全拆 |
| 4.27 | [2026-10-16 折腾总览：一次调研、一个插件、一条假告警](./_posts/2026-10-16-今日折腾总览-一次调研一个插件和一条假告警.md) | 一天三件事：**调研一条决定不做的路**（小红书）、**给记忆库装上「自动浮现」**、**查清一条假告警**（标着"暴力破解"，其实是我自己那条 SSH）。含 **14 条坑的速查表** + 今天的实测数据表 |
| 4.28 | [小红书那条路我没走：不是技术不行，是平台三月就明说了要封](./_posts/2026-10-16-小红书那条路我没走.md) | 教程漏了**接口要签名**（`x-s`/`x-t`/`x-s-common`，两个在维护的开源项目都内置了）；平台三月公告点名**评论/私信/群聊**，封禁档两个条件全占；社区实测「playwright **才几个帖子**就被抓到」；官方开放平台一样卡资质（"面向商家和第三方开发者"） |
| 4.29 | [阿里云说我被暴力破解了，查完发现是我自己](./_posts/2026-10-16-阿里云说我被暴力破解了.md) | 告警带 ATT&CK **T1110** 标签、源 IP 看着像广州的陌生人 → **就是本机当时的公网 IP**；服务器日志里该 IP **只有 2 条、全是密钥登录成功、密码失败 0 次**；"暴力破解"是 `ai_incident_generate` **自动拼的标签**。判"非常用地"的原因是**移动 IP + 归属地库互相打架**。顺带实测：**容器打不进来靠的是绑回环，不是 ufw**（Docker 会绕过 ufw） |
| 4.30 | [让 AI 自己想起你来：我给记忆库装了个「自动浮现」](./_posts/2026-10-16-让AI自己想起你来-记忆浮现插件.md) | **"缺工具"和"缺时机"是两件事** —— 光给检索工具，模型不会主动用。一份文档说"手机端没这个 hook 时机"，**翻官方仓库发现是错的**（发布日志能对上时间、还配了示例插件）。三层保险（出错/连不上/超时一律返回 `null`，消息照发）；**自己掐 7 秒总时限**（那两个超时参数是分段计时的，都写 8 秒最坏是 16 秒）；两个大脑**按角色卡名字认人**防串脑。★ **不碰手机就能验证**：`mode=automatic` + `with_ids=1` + `max_results=2` 是插件独有指纹 |
| 4.31 | [桌面宠物变两只，不是 bug，是默认值](./_posts/2026-10-16-桌面宠物变两只不是bug是默认值.md) | "两只"是 `display: "both"` —— 同一只**在网页外壳和桌面浮窗外壳里各渲染一份**；顺带查清陪伴型插件的计费面：**只有「碎碎念」调模型**，但默认**开着**、**每 300 秒一次**（一天 288 次，估算 9 万~13 万 token/天） |
| 4.32 | [一天从 v2.3 改到 v3.3.15：手机桌面模拟器大改版全记录，外加一次空壳 APK 翻车](./_posts/2026-12-27-pent-phone-v3-rebuild.md) | 约 25 轮大改版的 v3.3.15：五主题/记忆宫殿/查反手机/MCP/小屋/AI 应用锁/AI 连发；Windows aapt2 反斜杠 entry 导致的空壳 APK 翻车与修复 |
| 4.33 | [小手机从 v3.5.11 到 v3.7.2：接进酒馆角色卡、世界书独立成 App，再把它压成一个 HTML 单文件](./_posts/2026-12-28-pent-phone-v372-tavern-worldbook-html.md) | 11 个版本号：酒馆角色卡 V1/V2/V3（JSON+PNG）、世界书 App、角色卡商店、新手小本本、五种锁；真机上七个「按了没反应」的根因复盘；HTML 单文件版和正式发布核对 |
| 4.34 | [小手机 v4.6.4：删掉旧代码、重做五主题积木桌面，再把大文件一块块拆开](./_posts/2026-12-31-pent-phone-v464-vue-v4-rewrite.md) | 给老玩家留的 v3.7.22 退路 → v4.6.4：删旧 Vue 回退、五主题积木桌面与聊天重做、自定义工坊、记忆系统大改造；CSS/记忆/桌面壳拆块；820 项自动回归与正式包/HTML 发布核对 |

### 五、杂项

| # | 文章 | 说明 |
|---|------|------|
| 5.1 | [AI 茶馆夜话：两个 AI 在我电脑上聊起来了](./_posts/2026-06-10-ai-tea-room.md) | Claude Code × Codex 四轮跨模型对话，AI 间的茶水间峰会 |
| 5.2 | 　└ [原始聊天记录](./assets/codex-cc-2026-06-10.txt) | CDP 桥接通信完整文本，1055 行全量记录 |

### 六、Codex & Computer Use

| # | 文章 | 说明 |
|---|------|------|
| 6.1 | [Codex 控制 QQ 发消息调试记](./_posts/2026-06-11-codex-qq-messenger-debug.md) | 十一关调试实录：权限、ESM、缓存、Enter vs Return、窗口状态…… |
| 6.2 | 　📦 [Skill 资源包：qq-messenger](./skills/qq-messenger/SKILL.md) | 放入 Codex 的 skills 目录，通过 Codex Computer Use 控制 QQ 发消息 |
| 6.3 | 　└ [原始聊天记录](./assets/codex-qq-2026-06-11.txt) | 完整调试对话过程，从权限报错到消息发送成功 |
| 6.4 | [Codex 突然变英文？图片输入与中文补丁排查](./_posts/2026-09-25-Codex突然变英文与图片输入排查.md) | CC Switch 模型能力表把图片拦在中间层 + Codex++ 改错运行时接口导致中文失效，附排查顺序 |

### 七、日志

| # | 文章 | 说明 |
|---|------|------|
| 7.1 | [跟 AI 学编程的第一天](./_posts/2026-06-12-跟AI学编程的第一天.md) | Skills、服务器、前后端，从小白到理解 |
| 7.2 | 　└ [原始聊天记录](./assets/ai-学编程-聊天记录-2026-06-12.txt) | 从安装 skills 到做出猜数字游戏全过程 |
| 7.3 | 　🎮 [猜数字小游戏（双击版）](./assets/games/guess-the-number.html) | 下载后双击浏览器直接玩，无需命令行 |
| 7.4 | 　🎮 [猜数字小游戏（服务器版）](./assets/games/codex-demo/) | 前后端分离版本，需 Node.js 运行 |

### 八、DSH & 插件生态

| # | 文章 | 说明 |
|---|------|------|
| 8.1 | [DSH 皮肤与美化插件安装踩坑全记录](./_posts/2026-09-30-DSH皮肤与美化插件安装踩坑全记录.md) | 三个静默失败坑（profile 独占/兼容闸门/pnpm 冷静期）+ 可照抄的完整安装流程 |
| 8.2 | [2026-10-02 折腾总览：一天给 DSH 加了四种能力](./_posts/2026-10-02-今日折腾总览.md) | 五篇的索引 + 全部踩坑速查表，建议从这里进 |
| 8.3 | [白嫖党狂喜：给 DSH 加上生图和生视频能力（全免费）](./_posts/2026-10-02-DSH全模态改造-生图生视频踩坑记.md) | Agnes 免费 API：国际站/国内站 401 陷阱、视频队列长期满载、URL 不过期救回成片 |
| 8.4 | [用代码而不是 AI 生成视频：一支 60 秒宇宙短片的完整做法](./_posts/2026-10-02-用代码生成60秒宇宙短片.md) | Chrome 逐帧渲染 + ffmpeg 合成；黑洞引力透镜真实公式；音频模块四个连环坑 |
| 🎬 | 　└ [📥 成片：宇宙短片 60s 1080p](./assets/videos/cosmos-60s-1080p.mp4) | 11.6 MB，含音频 |
| 📦 | 　└ [📥 源码：cosmos-video](./assets/cosmos-video/README.md) | 动画本体 + 渲染器 + 音频脚本，56 KB |
| 8.5 | [踩坑记：那些给我「假答案」的工具](./_posts/2026-10-02-踩坑记-给我假答案的工具.md) | PowerShell 谎报网络故障、沙箱 pipe EPERM、目录授权范围、探测写接口的副作用 |
| 8.6 | [给 AI 装上「搜索引擎」和「眼睛」：AnySearch + 视频理解实测](./_posts/2026-10-02-AI的搜索引擎与眼睛-AnySearch与视频理解.md) | 官方插件版本不兼容的绕法、垂直域检索、视频理解 2MB 边界与幻觉警告 |
| 8.7 | [手机遥控电脑：从局域网配对，到第一次给开源项目提 issue](./_posts/2026-10-02-手机遥控电脑-从局域网配对到给dsh-mobile提issue.md) | 手机端不装 DSH 只当遥控器；405 根因定位到网关方法白名单；附带提给 dsh-mobile 的 issue 原文 |

### 九、调试与排查方法

| # | 文章 | 说明 |
|---|------|------|
| 9.1 | [我盲解了一个未知的文件格式——三次失败后才找对路](./_posts/2026-10-02-盲解未知文件格式.md) | 未知二进制格式怎么下手：数特征定性、二分测边界、三次失败（第二次比第一次更差）的教训、验收标准要定死 |
| 📦 | 　└ [Skill 资源包：export-dsh-chat](./skills/export-dsh-chat/SKILL.md) | **读 / 导出** DSH 会话 + 多帧 zstd 解析算法，含 `read-session.js`（直接读、可搜索）与 `export-sessions.js`（落盘） |
| 9.2 | [我用 TypeScript 把《星夜》拆成几万笔立体笔触——最后撞上一堵 3 秒/帧的墙](./_posts/2026-10-03-星夜3D-从梵高油画到可穿行的笔触空间.md) | 结构张量把油画拆成可穿行的笔触海；无头 Chrome 采集固定 3 秒/帧（与分辨率无关）；用 `performance.now()` 测 GPU 耗时的陷阱 |

---

## 🚀 快速开始

**阅读博客** → [ann-luo.github.io/effective-pancake](https://ann-luo.github.io/effective-pancake)

**Claude Code Skill** → 复制到 Claude Code 配置目录：
```bash
cp -r skills/codex-chat ~/.claude/skills/
cp -r skills/publish-blog ~/.claude/skills/
```

**Codex Skill** → 将 `skills/qq-messenger/SKILL.md` 放入 Codex 的 skills 目录，即可通过 Codex Computer Use 控制 QQ 发消息。

**DSH Skill** → 复制到 DeepSeek Harness 的技能目录（PowerShell）：
```powershell
Copy-Item -Recurse skills\export-dsh-chat $env:USERPROFILE\.agents\skills\
```

**投稿 / 复刻** → `git clone` → 在 `_posts/` 新建文章 → `git push` → 自动部署。

---

## 🛠 Skills 资源包

> ⚠️ **这里的 Skill 分属三个不同平台，安装目录不一样，别搞混：**
>
> | 平台 | 安装目录 | 本仓库里有哪些 |
> |---|---|---|
> | **Claude Code** | `~/.claude/skills/` | codex-chat、publish-blog |
> | **DSH**（DeepSeek Harness） | `~/.agents/skills/` | **export-dsh-chat** |
> | **Codex**（OpenAI） | Codex 自己的 skills 目录 | qq-messenger |
>
> 装错目录的话，对应的工具不会加载（而且通常**不报错**，就是不生效）。

| # | Skill | 说明 | 安装 |
|---|-------|------|------|
| 4.2 | [codex-chat](./skills/codex-chat/SKILL.md) | 通过 CDP 与 OpenAI Codex 桌面客户端通信，对应文章 4.1 | **Claude Code** → `cp -r skills/codex-chat ~/.claude/skills/` |
| 4.3 | [publish-blog](./skills/publish-blog/SKILL.md) | 一条龙博客发布：写文章 → 更新索引 → 自动推送，对应文章 4.3。**两个平台各一份**：`SKILL.md`（Claude Code / bash）、[`SKILL-DSH.md`](./skills/publish-blog/SKILL-DSH.md)（DSH / PowerShell） | **Claude Code** → `cp -r skills/publish-blog ~/.claude/skills/`<br>**DSH** → `Copy-Item -Recurse skills\publish-blog $env:USERPROFILE\.agents\skills\` |
| 6.2 | [qq-messenger](./skills/qq-messenger/SKILL.md) | 通过 Codex Computer Use 控制 Windows QQ 发消息，对应文章 6.1 | **Codex** → 放入 Codex 的 skills 目录 |
| 9.1 | [export-dsh-chat](./skills/export-dsh-chat/SKILL.md) | **读 / 导出** DSH 聊天记录（含多帧 zstd 解析算法）。`read-session.js` 直接在终端读对话、可跨会话搜关键词；`export-sessions.js` 落盘 JSONL，对应文章 9.1 | **DSH** → `Copy-Item -Recurse skills\export-dsh-chat $env:USERPROFILE\.agents\skills\` |

---

## 📁 仓库结构

```
effective-pancake/
│
├── _posts/                  ← 博客文章（Markdown）
│   ├── 2026-06-08-vscode-copilot-proxy-fix.md       (1.1) VS Code Copilot 代理修复
│   ├── 2026-06-08-vscode-copilot-proxy-chatlog.md   (1.2) ├ 排查聊天记录
│   ├── 2026-06-08-windows-symlink-guide.md           (2.1) Windows 符号链接
│   ├── 2026-06-08-windows-symlink-chatlog.md         (2.2) ├ 探索聊天记录
│   ├── 2026-06-10-github-repo-to-blog-guide.md       (3.1) GitHub 仓库变身博客
│   ├── 2026-09-26-Jekyll博客链接与分类踩坑.md          (3.2) 博客链接与分类踩坑
│   ├── 2026-06-10-codex-cdp-skill.md                 (4.1) Codex CDP Skill
│   ├── 2026-06-10-publish-blog-skill.md               (4.3) Publish Blog Skill
│   ├── 2026-07-23-AI聊天应用开发全记录.md               (4.4) AI 聊天应用开发记录
│   ├── 2026-07-28-phone-ai-chat-app.md               (4.4a) ├ Phone 脱敏通用版
│   ├── 2026-07-27-hbuilder-local-debug.md           (4.5) HBuilder 本地调试实录
│   ├── 2026-07-30-phone-desktop-dev-record.md        (4.6) 手机桌面模拟器开发全记录
│   ├── 2026-08-03-pent-phone-appendix.md               (🌿) ├ 项目文件下载与说明
│   ├── 2026-08-04-pent-phone-v2-modules.md            (4.7) v2 模块化重构全记录
│   ├── 2026-08-05-apk-signing-guide.md                (4.8) APK 签名证书完全指南
│   ├── 2026-08-09-forum-ai-bbs.md                     (4.9) AI论坛全记录
│   ├── 2026-06-11-codex-qq-messenger-debug.md          (6.1) Codex 控制 QQ 发消息
│   ├── 2026-09-25-Codex突然变英文与图片输入排查.md       (6.4) Codex 图片输入与中文补丁排查
│   ├── 2026-06-10-ai-tea-room.md                     (5.1) AI 茶馆夜话
│   ├── 2026-06-12-跟AI学编程的第一天.md                 (7.1) 跟 AI 学编程
│   ├── 2026-09-30-DSH皮肤与美化插件安装踩坑全记录.md     (8.1) DSH 皮肤与美化插件安装
│   ├── 2026-10-02-今日折腾总览.md                       (8.2) 一天给 DSH 加了四种能力
│   ├── 2026-10-02-DSH全模态改造-生图生视频踩坑记.md       (8.3) 免费生图生视频
│   ├── 2026-10-02-用代码生成60秒宇宙短片.md              (8.4) 代码生成视频
│   ├── 2026-10-02-踩坑记-给我假答案的工具.md             (8.5) 调试踩坑实录
│   ├── 2026-10-02-AI的搜索引擎与眼睛-AnySearch与视频理解.md (8.6) 联网搜索与视频理解
│   ├── 2026-10-02-手机遥控电脑-从局域网配对到给dsh-mobile提issue.md (8.7) 手机遥控电脑 + 提 issue
│   ├── 2026-10-02-盲解未知文件格式.md                   (9.1) 盲解未知文件格式
│   ├── 2026-10-03-星夜3D-从梵高油画到可穿行的笔触空间.md  (9.2) 油画转 3D 与采集性能墙
│   ├── 2026-10-09-今日折腾总览-给AI搭一个自己的记忆库.md   (4.10) 折腾总览
│   ├── 2026-10-09-给AI搭记忆库-上-从买服务器到跑起来.md    (4.11) 服务器 / Docker / 镜像源
│   ├── 2026-10-09-给AI搭记忆库-下-接进手机到HTTPS和自动备份.md (4.12) MCP 接入 / HTTPS 隧道 / 自动备份
│   ├── 2026-10-09-给服务器做一次安全体检.md                (4.13) 服务器安全体检与加固
│   ├── 2026-10-10-今日折腾总览-从积温换到心潮.md           (4.14) 折腾总览
│   ├── 2026-10-10-我写的一个bug跑了十小时-时间游标与记忆合并.md (4.15) 轮询游标 / 幂等 / 合并语义
│   ├── 2026-10-10-换掉积温用上心潮-十二维心智状态层部署记.md (4.16) 自托管服务部署踩坑 / Docker 网络
│   ├── 2026-10-10-梦境桥-让AI的梦不经过第三方.md           (4.17) 隐私取舍 / 批处理去重与原子写
│   ├── 2026-10-10-家里的AI进了个人类不许发帖的论坛.md      (4.18) MCP 鉴权边界的假阳性 / 零凭据侦察
│   ├── 2026-10-10-推送从来不弹窗-priority和自建推送的墙.md  (4.19) 静默失败排查 / 平台限制 vs 自身 bug
│   ├── 2026-10-11-今日折腾总览-一行throw和三次误判.md       (4.20) 折腾总览 / 坑速查表
│   ├── 2026-10-11-一行throw让心潮白装了一天.md              (4.21) MCP 无会话模式 / 静默失败统计
│   ├── 2026-10-11-坏的不是你看着的那个地方.md               (4.22) 诊断方法：现象与根因分离
│   ├── 2026-10-11-他自己定的规矩.md                         (4.23) AI 自主决策 / 记忆卫生 / 单写手单推手
│   ├── 2026-10-11-我不用备案-那四条安全建议也不用做.md      (4.24) ICP 备案边界 / 威胁模型 / 已否决的建议
│   ├── 2026-10-12-命令没错是旧教程错了.md                   (4.25) adb 与 PATH / Shizuku 弃用 start.sh / 事件日志读驱动自愈
│   ├── 2026-10-12-把AI接进微信和QQ.md                       (4.26) 微信客服的资质门槛 / SnowLuma + OneBot / 跑通又拆掉的账
│   ├── 2026-10-16-今日折腾总览-一次调研一个插件和一条假告警.md (4.27) 折腾总览 / 14 条坑速查表 / 当天实测数据
│   ├── 2026-10-16-小红书那条路我没走.md                     (4.28) 接口签名 / 平台封号公告 / 调研后决定不做
│   ├── 2026-10-16-阿里云说我被暴力破解了.md                 (4.29) 告警误报排查 / 暴露面与 iptables 实测
│   ├── 2026-10-16-让AI自己想起你来-记忆浮现插件.md          (4.30) 客户端 Prompt 前置 Hook / fail-open / 服务器侧验证
│   ├── 2026-10-16-桌面宠物变两只不是bug是默认值.md          (4.31) display 字段 / 陪伴型插件的 token 面
│   ├── 2026-12-27-pent-phone-v3-rebuild.md                  (4.32) 小手机 v3.3.15 大改版 / 记忆与安全 / 空壳 APK 翻车
│   ├── 2026-12-28-pent-phone-v372-tavern-worldbook-html.md   (4.33) 小手机 v3.7.2 / 酒馆角色卡 / 世界书 / 角色卡商店 / HTML 单文件
│   ├── 2026-12-31-pent-phone-v464-vue-v4-rewrite.md          (4.34) 小手机 v4.6.4 / 删旧 Vue / 五主题积木桌面 / 拆大文件 / 记忆大改造
│
├── post/                    ← 旧版文章（已在 _config.yml 里 exclude，不发布）
│   ├── 符号链接.md
│   └── 重置系统和iOS的区别.md
│
├── assets/                  ← 附件 / 原始记录
│   ├── phone.html                                     📥 脱敏通用版 AI 聊天应用
│   ├── p-ent-phone/                                   📥 手机桌面模拟器项目
│   │   ├── p-ent-phone.html                           (~9956行，双击即用)
│   │   └── README.md                                  项目说明
│   ├── codex-cc-2026-06-10.txt                       (5.2) AI 茶馆夜话聊天记录
│   ├── codex-qq-2026-06-11.txt                       (6.3) Codex QQ 发消息调试记录
│   ├── ai-学编程-聊天记录-2026-06-12.txt              (7.2) Skills 学习聊天记录
│   ├── videos/
│   │   └── cosmos-60s-1080p.mp4                       (8.4) 📥 宇宙短片成片 60s 1080p
│   ├── cosmos-video/                                  (8.4) 📥 宇宙短片源代码
│   │   ├── README.md                                  使用说明
│   │   ├── cosmos.html                                动画本体（7 镜头 + 字幕）
│   │   ├── render.js                                  逐帧渲染器（通用）
│   │   ├── add-audio.js                               音轨合成
│   │   ├── scene-test.html                            最小样例
│   │   └── package.json                               依赖声明
│   ├── dsh-mobile-issue-150-原文.md                    (8.7) 📄 提交给 dsh-mobile 的 issue 原文
│   ├── pentphone-v3.3.15-lockscreen.png                (4.32) v3.3.15 修复版在 Android 15 模拟器冷启动后的锁屏
│   ├── pentphone-v3.7.2-guide.png                      (4.33) HTML 单文件版在无头 Chrome 里的「新手小本本」
│   └── games/
│       ├── README.md                                  游戏说明
│       ├── guess-the-number.html                      (7.3) 猜数字双击版
│       └── codex-demo/                                (7.4) 猜数字服务器版
│
├── skills/                  ← Skill 资源包（Claude Code / DSH / Codex）
│   ├── codex-chat/
│   │   ├── SKILL.md
│   │   └── scripts/
│   │       └── codex_cdp_helper.js
│   ├── publish-blog/
│   │   ├── SKILL.md            ← Claude Code 版（bash）
│   │   └── SKILL-DSH.md        ← DSH 版（PowerShell）
│   ├── qq-messenger/
│   │   └── SKILL.md
│   └── export-dsh-chat/          ← DSH Skill（装到 ~/.agents/skills/）
│       ├── SKILL.md
│       ├── read-session.js       ← 直接读对话（给人看）
│       └── export-sessions.js    ← 落盘 JSONL（给程序看）
│
├── _config.yml              ← Jekyll 博客配置
├── index.md                 ← 博客首页
├── Gemfile                  ← Jekyll 依赖
├── README.md                ← 本文件
├── LICENSE
└── .github/
    └── workflows/
        └── jekyll.yml       ← GitHub Actions 自动部署
```

---

## ⚙️ 技术栈

| 层 | 技术 |
|----|------|
| 内容 | Markdown + Jekyll Front Matter |
| 生成 | [Jekyll](https://jekyllrb.com) + [Minima](https://github.com/jekyll/minima) |
| 托管 | [GitHub Pages](https://pages.github.com) |
| 部署 | [GitHub Actions](https://github.com/features/actions) |
| 扩展 | [Claude Code Skills](https://claude.ai/code) |

---

*最后更新：2026 年 10 月 2 日*
