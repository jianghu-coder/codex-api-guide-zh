# Codex 安装配置全流程（Windows / macOS / Linux）

Codex 是 OpenAI 的编码智能体，终端里就能读代码、改文件、跑命令。国内使用有两条路：ChatGPT 账号登录，或自定义 API Key。本文走第二条——不用订阅，按量计费，模型用 `gpt-6.3-astra`。

## 1. 安装

```bash
npm install -g @openai/codex
codex --version
```

需要 Node.js 18+。`codex: command not found` 多半是 npm 全局目录不在 PATH 里：`npm config get prefix` 看路径，把其下的 `bin`（Windows 为该目录本身）加进 PATH 后重开终端。

## 2. 准备 Key

在 [来啦API](https://llai.pro) 注册（赠测试额度），在控制台创建 API Key 并保存。Key 只显示一次，丢了就新建一个并删旧的。

## 3. 写配置

配置文件：macOS/Linux `~/.codex/config.toml`，Windows `%USERPROFILE%\.codex\config.toml`。没有就新建：

```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "来啦API"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

## 4. 设置环境变量

```bash
export LLAI_API_KEY="sk-你的Key"   # macOS/Linux，写入 ~/.zshrc 后 source
```

```powershell
$env:LLAI_API_KEY="sk-你的Key"     # Windows PowerShell 当前窗口
```

Windows 想长期生效：系统设置 → 环境变量 → 新建用户变量 `LLAI_API_KEY`，然后重开终端——旧窗口读不到新变量，这是最常见的“配了不生效”。

## 5. 第一次运行与验证

```bash
cd 你的项目目录
codex
```

能进入对话、发一句“介绍一下这个项目结构”并得到回复，即配置成功。首次运行会询问目录信任与审批模式，新手保持默认审批，不要直接开全自动。

## 常见卡点

| 现象 | 先查 |
|---|---|
| 401 / invalid api key | 环境变量没生效或 Key 复制带了空格 |
| 429 | 见 [04 429 报错排查](04-codex-429-error.md) |
| model_not_found | 见 [05 model_not_found 排查](05-model-not-found.md) |
| 改配置不生效 | 改错文件（项目目录 vs 用户目录），或没重启 Codex |

下一步：[02 config.toml 详解](02-config-toml-guide.md) · [03 自定义 API 接入](03-codex-custom-api.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
