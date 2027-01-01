# codex-api-guide-zh 学习路径提纲（OUTLINE）

> 与主仓 [chatgpt-guide-zh](https://github.com/jianghu-coder/chatgpt-guide-zh/blob/main/OUTLINE.md) 02/05 专题对应：主仓讲总览，本仓深挖 Codex 单意图长尾，标题不重复。模型 `gpt-6.3-astra`，地址 `llai.pro/v1`。状态：✅已发布｜🔄待迁移-源编号（sub2_doc）｜✍️待新写｜📸待实操截图。共 **35 篇**：✅5｜🔄19｜✍️8｜📸3。

## A 入门与配置（入门→配置）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|A1|Codex 安装教程：Windows/macOS/Linux 三平台装法|✅已发布|已发布|
|A2|Codex config.toml 配置教程：字段逐个讲|✅已发布|已发布|
|A3|Codex 自定义 API 教程：base_url 填 llai.pro/v1|✅已发布|已发布|
|A4|[Codex 国内接入全流程：注册到跑通第一条指令](a-basics/a4-codex.md)|🔄待迁移-csdn01|深挖版全流程；待补：终端截图|
|A5|[Codex 配置文件模板合集：复制改 Key 就能用](a-basics/a5-codex-key.md)|🔄待迁移-csdn03|多场景模板；待补：模板文件|
|A6|[Codex 桌面版和 CLI 版区别：新手装哪个](a-basics/a6-codex-cli.md)|🔄待迁移-csdn04|选型；待补：界面对比|
|A7|[Codex 换供应商不改代码：provider 切换写法](a-basics/a7-codex-provider.md)|🔄待迁移-csdn08|多 provider 配置；待补：配置片段|
|A8|[Codex CLI 接入 llai.pro/v1 实操（终端截图版）](a-basics/a8-codex-cli-llai-pro-v1.md)|📸待实操截图-接入01|待补：安装/配置/验证三图|
|A9|[Codex 桌面版接入 llai.pro/v1 实操（图形截图版）](a-basics/a9-codex-llai-pro-v1.md)|📸待实操截图-接入02|待补：设置页/模型列表截图|
|A10|[Codex++ 接入 gpt-6.3-astra 配置教程](a-basics/a10-codex-gpt-6-3-astra.md)|📸待实操截图-接入04|待补：Codex++ 设置截图|

## B 进阶用法
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|B1|[Codex 斜杠命令大全：每个命令什么时候用](b-advanced/b1-codex.md)|🔄待迁移-csdn09|命令场景表；待补：执行截图|
|B2|[AGENTS.md 模板库：前端/后端/全栈三套](b-advanced/b2-agents-md.md)|🔄待迁移-csdn11|模板迁移；待补：示例仓库|
|B3|[Codex 权限模式详解：只读/工作区/完全访问怎么选](b-advanced/b3-codex.md)|🔄待迁移-csdn12|安全分级；待补：弹窗截图|
|B4|[Codex 长会话不变笨：上下文压缩与拆任务](b-advanced/b4-codex.md)|🔄待迁移-csdn13|上下文策略；待补：占用截图|
|B5|[Codex 选模型指南：不同任务用不同档位省额度](b-advanced/b5-codex.md)|🔄待迁移-csdn16|选型表；待补：模型列表截图|
|B6|[Codex 子代理并行实战：三路同时改代码](b-advanced/b6-codex.md)|🔄待迁移-csdn17|并行拆分；待补：运行截图|
|B7|[Codex 代码审查流水线：提交前自动 review](b-advanced/b7-codex-review.md)|🔄待迁移-csdn18|review 流程；待补：报告截图|
|B8|[老项目接入 Codex：先摸底再动手的安全顺序](b-advanced/b8-codex.md)|🔄待迁移-csdn21|摸底清单；待补：分析截图|
|B9|[Codex 修 Bug 方法论：复现→定位→修复→回归](b-advanced/b9-codex-bug.md)|🔄待迁移-csdn22|方法论迁移；待补：绿灯截图|
|B10|[Codex 额度账本：Token 消耗与省钱设置](b-advanced/b10-codex-token.md)|🔄待迁移-csdn28|计费解读；待补：用量截图|
|B11|[gpt-6.3-astra 在 Codex 里实测：速度与效果记录](b-advanced/b11-gpt-6-3-astra-codex.md)|🔄待迁移-csdn06|实测数据；待补：最新实测图|
|B12|[Codex 任务提示词模板：目标/文件/约束/验收四段式](b-advanced/b12-codex.md)|✍️待新写|模板原创；待补：对照例|
|B13|[Codex + Git：让 AI 开分支、写 commit、提 PR](b-advanced/b13-codex-git-ai-commit-pr.md)|✍️待新写|协作流程；待补：PR 截图|
|B14|[Codex MCP/Skills/Plugins 在 Codex 里怎么装](b-advanced/b14-codex-mcp-skills-plugins-codex.md)|✍️待新写|扩展入口总览，链主仓 08-10；待补：配置截图|
|B15|[Codex 自动化：非交互模式与脚本调用](b-advanced/b15-codex.md)|✍️待新写|exec 模式示例；待补：脚本运行截图|

## C 报错排查
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|C1|Codex 429 报错怎么办：限流/额度/并发排查|✅已发布|已发布|
|C2|Codex model_not_found 怎么办：模型名与供应商排查|✅已发布|已发布|
|C3|[Codex 模型不存在深度排查：列表里有却调不通](c-troubleshooting/c3-codex.md)|🔄待迁移-csdn05|深挖版；待补：报错截图|
|C4|[Codex 频繁 429 的五种原因与解决顺序](c-troubleshooting/c4-codex-429.md)|🔄待迁移-csdn07|深挖版；待补：429 截图|
|C5|[Codex 连不上 API：网络/代理/SSL 分层排查](c-troubleshooting/c5-codex-api-ssl.md)|🔄待迁移-csdn10|诊断命令；待补：curl 截图|
|C6|[Codex 变笨了？降智自测与模型核验方法](c-troubleshooting/c6-codex.md)|🔄待迁移-csdn47|检测题；待补：结果截图|
|C7|[Codex 401/403 排查：Key 与权限问题定位](c-troubleshooting/c7-codex-401-403-key.md)|✍️待新写|排查清单；待补：报错截图|
|C8|[Codex 启动失败/闪退排查：配置损坏修复](c-troubleshooting/c8-codex.md)|✍️待新写|修复步骤；待补：日志截图|
|C9|[Codex 改乱代码怎么恢复：Git 回滚与备份策略](c-troubleshooting/c9-codex-git.md)|✍️待新写|恢复流程；待补：回滚截图|
|C10|[Codex 升级后配置失效：版本迁移检查表](c-troubleshooting/c10-codex.md)|✍️待新写|迁移清单；待补：版本号截图|

## 用户待写 / 待实操汇总
> ✍️待新写 8 篇：B12、B13、B14、B15、C7、C8、C9、C10。📸待实操截图 3 篇：A8、A9、A10（每篇补安装/设置/验证三图，Key 打码）。🔄待迁移 19 篇按源编号取稿，统一 gpt-6.3-astra 与 llai.pro/v1。
