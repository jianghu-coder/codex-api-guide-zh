# Codex 自定义 API 接入：不用订阅，换 base_url 就能跑

Codex 默认走 ChatGPT 账号；想按量计费、或在国内稳定直连，就给它配一个自定义 provider。本文以 [来啦API](https://llai.pro) 为例，模型 `gpt-6.3-astra`，三步完成。

## 第一步：拿 Key

来啦API 注册赠测试额度，在控制台新建 API Key 并保存好。建议给 Codex 单独建一个 Key，方便单独看用量、随时停用。

## 第二步：写 config.toml

`~/.codex/config.toml`（Windows：`%USERPROFILE%\.codex\config.toml`）：

```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "来啦API"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

三个最容易写错的点：`base_url` 必须带 `/v1` 且不要在末尾多加斜杠路径；`env_key` 写的是环境变量名，不是 Key 本身；`model_provider` 的值要和 `[model_providers.llai]` 里的名字一致。

## 第三步：设环境变量并验证

```bash
export LLAI_API_KEY="sk-你的Key"
codex
```

进入对话后随便问一句，能正常回复即接入成功。想确认走的是不是自定义接口：把环境变量临时改错再启动，应当报 401——说明请求确实发到了你的 provider（验证完记得改回来）。

## 换模型 / 换 provider

- 换模型：改顶部 `model`，名称必须与 provider 模型列表里的一字不差，否则 [model_not_found](05-model-not-found.md)。
- 多 provider：各写一段 `[model_providers.名字]`，切换时改 `model_provider` 并重启 Codex。
- 临时覆盖：命令行参数和项目级 `.codex/config.toml` 可覆盖用户级配置，排查“为什么没走我的配置”时先查这两处。

## 报错速查

| 报错 | 含义 | 处理 |
|---|---|---|
| 401 | Key 无效/没读到 | 查环境变量与 Key 是否复制完整 |
| 404 | base_url 写错 | 确认是 `https://llai.pro/v1` |
| 429 | 限流/额度 | 见 [04 篇](04-codex-429-error.md) |
| model_not_found | 模型名/权限 | 见 [05 篇](05-model-not-found.md) |

相关：[01 安装配置](01-codex-install-config.md) · [02 config.toml 详解](02-config-toml-guide.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
