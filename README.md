# Codex 中文教程：安装配置、config.toml、自定义 API 与报错排查

> 单意图精品仓：只解决 Codex 在国内的安装、配置与长尾报错。主推模型 `gpt-6.3-astra`，通过 [来啦API](https://llai.pro) 接入，`base_url = "https://llai.pro/v1"`。

## 分类导航

| 分类 | 文章 | 解决的问题 |
|---|---|---|
| 入门 | [01 Codex 安装配置全流程](docs/01-codex-install-config.md) | 装不上、登录不了、第一次跑不起来 |
| 配置 | [02 config.toml 详解](docs/02-config-toml-guide.md) | 每个字段是什么意思、放哪个目录 |
| 接入 | [03 Codex 自定义 API 接入](docs/03-codex-custom-api.md) | 换 base_url、用第三方 Key、切模型 |
| 报错 | [04 Codex 429 报错排查](docs/04-codex-429-error.md) | rate limit、额度、并发与重试 |
| 报错 | [05 model_not_found 排查](docs/05-model-not-found.md) | 模型名写错、分组无权限、缓存旧配置 |
| 进阶 | [B12 Codex 任务提示词模板：目标/文件/约束/验收四段式](b-advanced/b12-codex.md) | 任务怎么写才不翻车 ✅已发布 |
| 报错 | [C7 Codex 401/403 排查：Key 与权限问题定位](c-troubleshooting/c7-codex-401-403-key.md) | 401/403 先查 Key 还是权限 ✅已发布 |

## 快速开始（30 秒版）

```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "来啦API"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

把上面写入 `~/.codex/config.toml`（Windows：`%USERPROFILE%\.codex\config.toml`），再设置环境变量 `LLAI_API_KEY` 为你在来啦API 创建的 Key，重启 Codex 即可。细节见第 02、03 篇。

## FAQ

**Q：Codex 一定要 ChatGPT 订阅吗？**
A：不用。走自定义 API（model_provider）时按量计费，有 Key 就能跑，见第 03 篇。

**Q：改了 config.toml 不生效？**
A：先确认改的是用户目录下的文件而非项目目录，再完全退出 Codex 重开；仍不行按第 02 篇末尾的检查清单逐项对。

**Q：429 是不是 Key 坏了？**
A：多半不是。429 是限流/额度类信号，按第 04 篇顺序排查，别一上来就换 Key。

**Q：model_not_found 是模型下线了吗？**
A：通常是模型名拼写或 Key 所属分组没有该模型权限，见第 05 篇。

## 相关仓库

- 主仓（ChatGPT / Codex / Claude Code 全集）：https://github.com/jianghu-coder/chatgpt-guide-zh
- 生图提示词：https://github.com/jianghu-coder/chatgpt-image-prompts-zh
- Claude Code 指南：https://github.com/jianghu-coder/claude-code-guide-zh

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619


## 学习路径提纲

- [OUTLINE.md：完整学习路径提纲与用户待写清单](OUTLINE.md)
