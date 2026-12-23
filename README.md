# Codex 桌面端下载安装以及 API 配置全流程

## 一、所需环境与工具：

**操作系统：** Windows需10版本 2004（build 19041）及以上。

**Linux：** 桌面端暂未提供，只能用 CLI 或 IDE 插件。

**账号：** ChatGPT 账号（Plus / Pro / Business / Edu / Enterprise 含 Codex 额度），或 OpenAI API Key以及第三方中转API Key（按量付费）。

**网络：** 安装包下载、登录授权与模型请求都需访问 openai 域名，国内环境需要**科学上网**（科学上网方法可以评论区留言）

**官方入口：**

- <https://developers.openai.com/codex/app>（官方下载入口）
- <https://chatgpt.com/codex>

**工具：** [**CC Switch—统一管理你的 AI 编程工具工作流**](https://ccswitch.io/zh/)

下载安装CC Switch工具，该工具可一键配置官方或第三方API Key，方便一键切换模型。

## 二、下载与安装：（前两种方式都需要科学上网）

1. **方式一：Microsoft Store（推荐）** 在商店搜索 Codex，确认发行者为 OpenAI 后点击安装。
2. **方式二：官方网页安装器** 在官方页面下载安装包（文件名通常为 ChatGPT Installer.exe，仅 1 MB 多，属于引导安装器，运行时联网拉取主程序）。
3. **方式三：国内直接下载安装包**[**codex安装包（windows、macOS、Linux都有）**](https://pan.quark.cn/s/6b915c17a3d6#/list/share)进入链接后选择历史版本，尽量选择最新的版本下载安装。
4. 安装完成后从开始菜单搜索**chatgpt**，然后点击启动。

## 三、首次登录：

### 1. 用 ChatGPT 账号登录

1. 点击登录，选择「Sign in with ChatGPT」，会打开浏览器完成授权，授权后自动回到 App。
2. 登录凭证会写入本机 ~/.codex/auth.json，后续切换第三方模型时不要删它。

### 2. 用 API Key 登录

1. 在登录界面选择「Provide your own API key」，粘贴 sk- 开头的密钥。
2. 密钥在 OpenAI 开发者平台创建：[OpenAI API Keys官方网址](https://platform.openai.com/api-keys)

> 🔔 以上都是官方渠道，需要官方账户以及科学上网

## 四、API 配置（第三方中转）：

> 🔔 **推荐一个作者自己在用的第三方中转站：** <https://a6api.ai/?auth=register&aff=yD6j>
>
> 该中转站每天都有**ChatGPT 6.2 sol**限时免费活动，每天限免100次，活动时间一直持续到2027年3月31日，适合先小额尝试。（PS：不是打广告，是真的自己在用！！！）

### 1. 在中转站创建自己的API密钥

![创建 API 密钥](images/01-create-api-key.png)

创建后点击**导出**，选择**Codex**和**主模型**后，可以一键导出到**CC Switch**

![导出到 CC Switch](images/02-export-to-ccswitch.png)

> 🔔 如果要使用免费模型的API Key，是没有一键导出的功能，需要去**CC Switch**手动添加配置

### 2. 手动配置**CC Switch流程：**

1. 点击上方**添加供应商**

![添加供应商](images/03-add-provider.png)

2. 选择**自定义配置**

![自定义配置](images/04-custom-config.png)

3. 主要填写图中所示的字段（以之前的中转站为例）

![填写字段](images/05-fill-fields.png)

> 🔔
>
> 名称：自定义命名即可
>
> API Key：在中转站自行查找
>
> API请求地址：在中转站自行查找，一定是 `/v1` 结尾的，然后点击获取模型列表，选择对应的模型即可
>
> 默认模型：选择为获取模型列表中的模型即可

### 3. 启动Codex

![启动 Codex](images/06-launch-codex.png)

使用**CC Switch**一键配置后可以直接启动Codex，Codex会直接使用api登录。

## 五、常见问题：

- **打开后找不到 Codex 入口：** 新版把 ChatGPT 与 Codex 合并在同一客户端里，用输入框的模式切换（ChatGPT / Codex）而非找两个应用。
- **401 / Unauthorized：** 密钥没被读到。先确认环境变量在图形环境下可见，再用测试命令验证密钥可用。
- **404 Not Found：** base_url 路径错，按文档删掉或补上 /v1。
- **提示模型不存在：** model 写的名字与网关模型列表不一致，复制控制台里的原始 ID。
- **改完配置仍走官方模型：** 没完全退出重启，或 model_provider 与 [model_providers.xxx] 名字不一致。
- **请求一直转圈：** 代理只作用在浏览器，桌面应用流量没走代理，改用全局 / TUN 模式。
- **配置改坏起不来：** 删掉 config.toml 重开 App，会回退到官方默认配置。
