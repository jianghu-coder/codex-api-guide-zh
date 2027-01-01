# Codex config.toml 详解：每个字段到底管什么

`config.toml` 是 Codex 的总开关。位置：macOS/Linux `~/.codex/config.toml`，Windows `%USERPROFILE%\.codex\config.toml`。项目里也可以放 `.codex/config.toml` 做项目级覆盖，但涉及 Key 的 provider 配置只放用户级，别提交进 Git。

## 一份可直接用的完整配置

```toml
model = "gpt-6.3-astra"
model_provider = "llai"
model_reasoning_effort = "medium"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[model_providers.llai]
name = "来啦API"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

## 字段逐个讲

| 字段 | 作用 | 常见坑 |
|---|---|---|
| `model` | 默认模型名 | 写错一个字符就是 model_not_found，见 [05 篇](05-model-not-found.md) |
| `model_provider` | 用哪个 provider，要和下面 `[model_providers.xxx]` 的 xxx 一致 | 两处名字对不上，Codex 直接报错或回退默认 |
| `model_reasoning_effort` | 推理强度 low/medium/high | high 更聪明但更慢更贵，日常 medium |
| `approval_policy` | 何时要你批准执行命令 | 新手用 on-request；never 适合可信的自动化场景 |
| `sandbox_mode` | 文件/网络沙箱范围 | workspace-write 是平衡点；danger-full-access 只在隔离环境用 |
| `base_url` | API 地址，必须带 `/v1` | 少了 `/v1` 是 404 的头号原因 |
| `env_key` | 存 Key 的环境变量名（不是 Key 本身） | 把 Key 直接写进 env_key 是经典错误 |
| `wire_api` | 协议类型，Codex 走 `responses` | 写成 chat 可能请求格式不匹配 |

## 改完不生效检查清单

1. 改的是用户目录那份，还是项目目录那份？两者都有时项目级覆盖用户级。
2. 完全退出 Codex 再重开（配置在启动时读取）。
3. TOML 语法：字符串用英文双引号，`[model_providers.llai]` 的方括号别漏，中文标点会让整份配置解析失败。
4. 环境变量在当前终端里真的存在：`echo $LLAI_API_KEY`（PowerShell：`$env:LLAI_API_KEY`），只看前几位确认非空即可，别把完整 Key 发给任何人。

## 多 provider 切换

再加一段 `[model_providers.备用]`，把顶部的 `model_provider` 改成备用名即可切换；模型名要与该 provider 提供的名称一致。切换后重启 Codex 生效。

相关：[01 安装配置](01-codex-install-config.md) · [03 自定义 API 接入](03-codex-custom-api.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
