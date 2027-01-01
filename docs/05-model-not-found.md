# Codex model_not_found 排查：模型不存在 / 无权限 / 旧配置缓存

`model_not_found`（或 `The model xxx does not exist or you do not have access to it`）九成不是模型下线，而是名字对不上或 Key 没这个模型的权限。按下面顺序查，基本 3 分钟定位。

## 1. 模型名逐字核对

打开 `~/.codex/config.toml`，确认是：

```toml
model = "gpt-6.3-astra"
```

常见写错：把连字符写成下划线、多加空格、用了网页端显示名而不是 API 模型 ID、从别处复制带了不可见字符。最稳的做法：去 [来啦API](https://llai.pro) 控制台的模型列表里复制模型 ID，整行替换，不要手改。

## 2. Key 的分组/权限

有些 Key 创建时选了分组，分组里没有该模型就会报 model_not_found，报错看起来像模型不存在。去控制台看这个 Key 所属分组包含哪些模型；没有就新建一个包含 `gpt-6.3-astra` 的 Key，更新环境变量后重开终端。

## 3. 是不是走错了 provider

配置里 `model_provider` 若没指向你的自定义 provider，请求会发到默认接口，那边当然没有这个模型名。对照 [03 自定义 API 接入](03-codex-custom-api.md) 检查三件套：`model_provider`、`[model_providers.xxx]` 段名、`base_url = "https://llai.pro/v1"`。

## 4. 旧配置缓存

- 改完 config.toml 必须完全退出 Codex 再重开，运行中的会话用的是旧配置。
- 项目目录里若有 `.codex/config.toml`，它会覆盖用户级配置——查一下里面是不是写了旧模型名。
- 命令行启动时带了 `-m/--model` 参数也会覆盖配置，先去掉参数裸启动验证。

## 5. 快速验证法

新建一个临时目录，只用最小配置启动 Codex 问一句话：能答说明主配置有覆盖项；仍报 model_not_found，问题在 Key 分组或模型名本身，带着报错原文和模型名去 QQ 群 13909619 问（别发完整 Key）。

相关：[02 config.toml 详解](02-config-toml-guide.md) · [04 429 报错排查](04-codex-429-error.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
