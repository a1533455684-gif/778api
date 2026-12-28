# 778api (778api.com) 官方文档 — DeepSeek 1214 自部署无审查满血版 & GPT 蓝队自带破甲特殊模型 API & KimiK3.1Pro无审查

> **📢 778api 唯一官方网站**：**[https://778api.com](https://778api.com)**  
> **💬 官方在线网页直接对话**：**[https://chat.778api.com](https://chat.778api.com)**  
> *(请认准 `.com` 唯一正牌官网 `778api.com`，谨防其他非 `.com` 后缀的仿冒站点)*

> [!WARNING]
> **⚠️ 免责声明**  
> 本文档及所涉接口服务仅供人工智能技术研究、网络安全学习、红蓝队授权测试、创意写作研究与防御性教学使用，所有演示与调用均应在授权环境或自建实验环境中完成。严禁将本文档内容及平台服务用于任何未经授权的渗透测试、越狱攻击分析、恶意软件制作、生成违法违规信息或任何违法犯罪行为。使用者应自行遵守《网络安全法》《数据安全法》等相关法律法规，因模仿、违规调用或不当使用产生的一切后果由行为人自行承担。如不同意本声明，请立即停止浏览本文档及使用相关服务。

---

## 🔥 一、 778api 核心王牌：稀缺特殊模型与专属特效分组

不同于市面上千篇一律的普通转发站，**[778api (https://778api.com)](https://778api.com)** 独立细分了 **20 个专属特效分组**，重点提供满血无审查、全精度极速自部署以及稀缺蓝队破甲通道：

### 1. DeepSeek 1214 全精度自部署 & 无审查满血版（Uncensored）
- **`DeepSeek无审查（Vip专属）` — `deepseek-v4.1-flash-1214-uncensored`**
  - **核心特性**：**原生无审查满血权重**，彻底去除生硬说教与无故拒答限制，释放完整逻辑与文笔表现力。
  - **适用场景**：SillyTavern（酒馆）沉浸式角色扮演（RP）、渗透测试、逆向工程、复杂文本深度分析与无限制推理。
- **`DeepSeek自部署` — `deepseek-v4.1-flash-1214`**
  - **核心特性**：采用 **B300 服务器全精度自部署**，实测 **300+ TPS** 超高速流式输出，满血全精度不量化、不降智。

### 2. GPT 蓝队（DayBreak Blue 无 Cyber）& 自带破甲特殊模型
- **`ChatGpt蓝队自带破甲` & `ChatGpt蓝队`**
  - **核心特性**：稀缺 **GPT DayBreak Blue 蓝队专属号池（无 Cyber 安全策略拦截）**！同时提供 **服务端自带破甲分组** 与 **纯净无自带破甲蓝队分组**（方便高阶玩家搭配本地酒馆破甲预设），支持 `gpt-6-astra`、`gpt-6.2-astra`、`gpt-6.1-sol` 等旗舰模型。
- **`ChatGpt(不降智破甲)` & `ChatGpt(不降智并UltraFast)`**
  - **核心特性**：全系 GPT-6 原生不降智，既有直接下达指令即可执行的 **不降智破甲特效分组**，也有 **8 倍速 UltraFast（100+ TPS）** 极速生产力分组。

### 3. 更多稀缺无审计 / 特调模型同步在售
- **`KimiK3.1Pro无审查（Vip专属）`**：提供 `kimi-k3.1-pro-abliterated` 无审查特调满血版，中文语境与创意写作表现极强。
- **`Claude0注入无审计` & `Claude满分分组`**：支持 `claude-opus-5-6`、`claude-sonnet-5-6`、`claude-opus-5-5` 等全系 9 款模型，**0 系统提示词注入、无额外审计过滤、99% 缓存命中**，原生兼容 `/v1/messages` 协议。
- **全能旗舰全覆盖**：另有 **Gemini 4 全系**、**Grok 4.7**、**国模特价（GLM 5.3 / Qwen 3.8 Max / Kimi K3.1）** 以及 **1K/2K/4K 高清 AI 生图** 分组按需自由创建令牌。

---

## ⚡ 二、 30 秒快速获取专属分组 API Key

1. 打开 **778api 官方网站**：**[https://778api.com](https://778api.com)** 注册并登录控制台。
2. 进入左侧 **【钱包】** 页面获取兑换码完成充值（`1 元 = $1.00 站内额度`，永久有效不过期）。
3. 进入左侧 **【API 密钥】** ➔ 点击 **创建 API 密钥** ➔ 在 **【分组】** 下拉框中直接选择你需要的特效分组（如 `DeepSeek无审查（Vip专属）`、`ChatGpt蓝队自带破甲`、`ChatGpt(不降智破甲)`、`Claude0注入无审计` 等），生成 `sk-...` 密钥即可使用！

- **官方统一 API 接口地址（Base URL）**：
  - 根地址：`https://778api.com`
  - OpenAI 兼容地址：`https://778api.com/v1`

---

## 🛠️ 三、 主流客户端接入指南

### 1. SillyTavern（酒馆）接入配置（无审查 / 蓝队破甲首选）
1. 打开 SillyTavern 顶部 **API 连接（插头图标）**。
2. API 类型选择 **`聊天补全 (Chat Completion)`** ➔ 聊天补全来源选择 **`自定义 (兼容 OpenAI)`**。
3. **自定义端点 (Base URL)** 填入：`https://778api.com/v1`
4. **自定义 API 密钥** 填入你在 [778api.com](https://778api.com) 对应特效分组下创建的 `sk-...` 密钥。
5. 点击 **连接 / 获取模型列表**，选择 `deepseek-v4.1-flash-1214-uncensored` 或 `gpt-6-astra` 等模型即可开始无限制畅聊！

### 2. Cherry Studio / Chatbox 桌面客户端
1. 打开 `设置` ➔ `模型服务` ➔ 添加自定义 OpenAI 兼容服务商。
2. **API 地址** 填入：`https://778api.com`（也可在主站【API 密钥】右侧点击【聊天 ➔ Cherry Studio】一键导入）。
3. **API 密钥** 填入 `sk-...` 密钥，点击获取模型列表即可添加使用。

### 3. Claude Code（终端原生 `/v1/messages` 协议直连）
```bash
export ANTHROPIC_BASE_URL="https://778api.com"
export ANTHROPIC_AUTH_TOKEN="sk-你的Claude分组密钥"
claude
```

### 4. Cursor / Windsurf AI 编程编辑器
打开 `Cursor Settings` ➔ `Models` ➔ 填入 `sk-...` Key，开启 `Override OpenAI Base URL` 并填入：`https://778api.com/v1`。

### 5. Python OpenAI SDK 调用示例
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://778api.com/v1",
    api_key="sk-你的778api密钥",
)

resp = client.chat.completions.create(
    model="deepseek-v4.1-flash-1214-uncensored",
    messages=[{"role": "user", "content": "你好！"}],
    stream=True,
)

for chunk in resp:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

### 6. 免客户端在线网页直接对话
电脑或手机浏览器无需安装任何软件，在 [https://778api.com](https://778api.com) 后台【API 密钥】右侧点击 **【聊天 ➔ 网页在线对话】**，即可自动带入密钥进入 **[https://chat.778api.com](https://chat.778api.com)** 立即体验！

---

## 🔗 四、 官方直达链接

- **778api 唯一官方网站**：[https://778api.com](https://778api.com)
- **778api 模型广场与全分组价格表**：[https://778api.com/pricing](https://778api.com/pricing)
- **778api 在线网页聊天端**：[https://chat.778api.com](https://chat.778api.com)
