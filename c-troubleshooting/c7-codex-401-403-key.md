# Codex 报 401/403 怎么办？Key 与权限问题定位排查清单

> 401 多半是“没带对 Key”，403 多半是“Key 在但没权限”。按地址、变量、Key 状态、模型名四项顺序查，不要一上来就重装。模型口径：`gpt-6.3-astra`；接口地址：`https://llai.pro/v1`。

## 3 步结论

1. 先看报错原文：401 / Unauthorized 先查 Key 是否为空、是否复制完整；403 / Forbidden 先查 Key 状态、模型名和权限。
2. 再核对三处配置是否一致：`base_url = "https://llai.pro/v1"`、`env_key` 指向的环境变量里确实有值、`model = "gpt-6.3-astra"` 拼写无误。
3. 改完任何一处都要新开终端再启动 Codex；旧进程和旧终端不会自动读新配置，这是最常见的“明明改了还报错”。

## 实操步骤

### 第 1 步：保存报错原文

把完整报错复制下来，重点看三样：状态码（401 还是 403）、报错里提到的地址、提到的模型名。只看“失败了”无法定位；如果报错里出现的地址不是 `https://llai.pro/v1`，说明 Codex 根本没在用你以为的配置，先去查配置文件是不是写错位置了。

### 第 2 步：查环境变量里到底有没有 Key

Windows PowerShell：

```powershell
echo $env:LLAI_API_KEY.Length
```

macOS / Linux：

```bash
echo ${#LLAI_API_KEY}
```

长度为 0 就是没写进去：临时变量只在设置它的那个终端窗口有效，换了窗口就要重设，或把变量写进系统环境变量/shell 配置后新开终端。长度不为 0 也别急着放心：复制 Key 时多带了空格、引号或换行，也会让鉴权失败，重新复制一遍最稳。

### 第 3 步：查配置文件三行

打开 `~/.codex/config.toml`（Windows 为 `C:\Users\你的用户名\.codex\config.toml`），逐行核对：

```toml
model = "gpt-6.3-astra"
model_provider = "llai"

[model_providers.llai]
name = "llai"
base_url = "https://llai.pro/v1"
env_key = "LLAI_API_KEY"
wire_api = "responses"
```

易错点：`base_url` 多加了 `/chat/completions` 等后缀；`env_key` 里直接填了 Key 原文而不是变量名；`model` 拼写与 `gpt-6.3-astra` 差一个字符；项目目录里还有一份本地配置覆盖了用户级配置。不同版本字段名可能略有差异，启动时若报配置字段错误，按报错对照你当前版本的配置说明调整。

### 第 4 步：到来啦API控制台核对 Key 状态

打开 https://llai.pro 登录控制台，确认：这个 Key 还存在、没有被删除或禁用；账号状态正常；你复制的是这个 Key 的完整原文。如果 Key 已泄露或状态异常，直接新建一个 Key，更新环境变量后新开终端重试，旧 Key 及时停用。

### 第 5 步：用最小请求验证（可选）

配置改完后，先在终端用一条最小请求确认地址和 Key 能通，再启动 Codex。Windows PowerShell 示例（把 Key 换成环境变量引用，不要把原文发给别人）：

```powershell
curl.exe https://llai.pro/v1/models -H "Authorization: Bearer $env:LLAI_API_KEY"
```

macOS / Linux：

```bash
curl https://llai.pro/v1/models -H "Authorization: Bearer $LLAI_API_KEY"
```

能返回模型列表说明地址与 Key 本身没问题，问题在 Codex 配置或进程没刷新；仍报 401/403，就回到第 2、4 步查 Key 原文和状态。注意：不要把带 Key 的命令截图发到群里。

### 第 6 步：新开终端重新启动验证

```bash
cd 你的项目目录
codex # 新开终端后重新启动
```

发一条只读指令：“先不要修改文件，列出项目主要目录。”能正常回复即修复完成。

【待实操截图：401/403 报错原文画面（Key、账号信息打码）；环境变量长度检查输出；config.toml 三行配置；修复后 Codex 正常回复只读指令的画面。】

## 报错 / 翻车对照表

| 现象 | 优先怀疑 | 处理 |
|---|---|---|
| 401，变量长度为 0 | Key 没写进当前终端 | 在当前窗口重设变量，或写系统变量后新开终端 |
| 401，变量有值 | Key 复制不完整/带空格/已失效 | 重新复制；控制台确认状态，必要时新建 Key |
| 403 | Key 权限、账号状态、模型名 | 核对 `gpt-6.3-astra` 拼写与控制台 Key 状态 |
| 报错地址不是 llai.pro | 用了别的配置/旧配置 | 查 config.toml 位置与项目本地配置覆盖 |
| curl 通但 Codex 不通 | 旧进程没读新配置 | 关掉 Codex，新开终端重新启动 |
| 改了配置毫无变化 | 改错了文件 | 确认改的是当前用户目录下的 config.toml |

## 下一步

上一篇 B12 是 [Codex 任务提示词模板：目标/文件/约束/验收四段式](../b-advanced/b12-codex.md)，Key 通了之后用它发任务更稳。还没装好的先看主仓 [Codex 国内完整教程总纲](https://github.com/jianghu-coder/chatgpt-guide-zh/blob/main/02-codex/2-23-codex-codex-china-complete-guide.md)。更多报错见 [学习路径提纲](../OUTLINE.md) 的 C 区排障篇目。

---

> **来啦API**：https://llai.pro ｜ OpenAI 兼容 `base_url`：`https://llai.pro/v1` ｜ 模型示例：`gpt-6.3-astra`
> 注册赠测试额度，起充 1 元，邀请返佣 10%；加 QQ 群 13909619 送 3 刀。API Key 只放在本机环境变量里，不要提交到仓库、不要发到群里。
