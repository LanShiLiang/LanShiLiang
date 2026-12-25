# 兰世良 · 高级前端工程师

深圳 · 6 年前端开发经验 · React / TypeScript

我在飞书电子表格项目做 Web 和移动端研发，独立负责移动端大表分页缓存，负责 Sheet 国际化改造，并独立设计和落地跨仓库 AI Agent 功能开关治理流程。个人项目涵盖浏览器扩展、AI 研究工具和实时多人游戏。

[工作经历与作品](https://lslzqco.cn/resume/) · [飞书工程实践](https://lslzqco.cn/resume/feishu.html) · [邮件联系](mailto:ab118@vip.qq.com)

## K Line Analyzer · Chrome 扩展

为同花顺和 Binance 行情页开发中英文分析侧栏，在浏览器本地处理行情。图表和分析结论使用同一份数据快照，切换标的后会校验页面版本和请求序号，避免旧结果覆盖新页面。

- **异步任务**　按标签页隔离任务。新分析会取消旧任务，旧任务结束时只清理与自身 ID 匹配的记录。[任务注册表](https://github.com/LanShiLiang/Chrome_K_line_analyzer/blob/master/src/background/analysis-tasks.ts) · [回归测试](https://github.com/LanShiLiang/Chrome_K_line_analyzer/blob/master/tests/analysis-tasks.test.ts)
- **发布验证**　用 Vitest 检查核心逻辑，用 Playwright 验证侧栏交互和图表渲染。构建时检查扩展权限与生产配置。

[Chrome 应用商店](https://chromewebstore.google.com/detail/k-line-analyzer/gjihlpjpeficifemdpenbmamkfgnkkeo) · [扩展源码](https://github.com/LanShiLiang/Chrome_K_line_analyzer)

## 持论 · AI 辅助研究工具

我用 Next.js、React 和 Python 独立完成产品设计、前后端开发与部署。用户按公司整理公开资料，AI 提炼候选观点，用户确认后才保存判断及引用资料的快照。每次修改都会生成新版本，方便沿时间轴回看当时的判断和依据。

[在线体验](https://lslzqco.cn/)

## AI Game Lab · 浏览器游戏平台

轨道闪避、运输船 FPS 和逐浪竞速通过统一协议接入大厅。各游戏在独立仓库开发，部署时按指定版本组装、校验和回滚。网关会在新服务预热前后检查房间占用，发现活跃对局就推迟版本切换。

[游戏大厅](https://lslzqco.cn/ai-game-lab/) · [平台源码](https://github.com/LanShiLiang/ai-game-lab) · [版本切换逻辑](https://github.com/LanShiLiang/ai-game-lab/blob/main/services/gateway/gateway.mjs)

- **逐浪竞速 / APEX Racing**　Three.js 3D 赛车，两条赛道、漂移与氮气、个人和队伍竞速。人机模式直接在浏览器运行，在线房间最多 16 人。Node.js / WebSocket 服务采用权威模拟与快照插值。
  [在线试玩](https://lslzqco.cn/ai-game-lab/games/apex-rush/) · [在线房间](https://lslzqco.cn/ai-game-lab/games/apex-rush/?online=1) · [公开源码](https://github.com/LanShiLiang/apex-rush)
- **运输船 / Freight Fire**　Three.js 网页 FPS，支持 4v4 / 8v8 人机对战。实践骨骼动画、枪械反馈、物理布娃娃和可恢复的资源加载。浏览器与本地 LAN 服务复用战斗模拟。
  [在线人机试玩](https://lslzqco.cn/ai-game-lab/games/freight-fire/) · [公开源码与本地开服说明](https://github.com/LanShiLiang/freight-fire)

运输船公网入口提供人机模式，局域网对战需自行运行源码中的本地服务。游戏代码与第三方素材的权利说明见各仓库。
