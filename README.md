# Antigravity 反重力跳过手机扫码验证方法（改用短信验证码登录教程）

<p align="center">
  <strong>无需手机摄像头扫码 · 借道 Google Cloud Shell 触发短信验证码 · 一次性解决 Antigravity 登录扫码卡死问题</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/%E9%80%82%E7%94%A8%E8%BD%AF%E4%BB%B6-Google%20Antigravity-D97757?style=flat-square" alt="适用软件 Google Antigravity" />
  <img src="https://img.shields.io/badge/%E9%AA%8C%E8%AF%81%E6%96%B9%E5%BC%8F-%E6%89%8B%E6%9C%BA%E7%9F%AD%E4%BF%A1%E9%AA%8C%E8%AF%81%E7%A0%81-2E7D47?style=flat-square" alt="验证方式 手机短信验证码" />
  <a href="https://github.com/Chenxuan-Xie/antigravity-enhancement-suite"><img src="https://img.shields.io/badge/%E9%85%8D%E5%A5%97%E7%A5%9E%E5%99%A8-Antigravity%20%E5%85%A8%E8%83%BD%E5%A2%9E%E5%BC%BA%E5%A5%97%E4%BB%B6-0078D6?style=flat-square" alt="Antigravity 全能增强套件" /></a>
</p>

---

## 💡 背景说明

在登录 **Google Antigravity（反重力）** 时，许多账号会遇到强制要求 **「使用手机扫码验证」** 的情况（例如电脑端弹出二维码要求手机扫描，但手机端无法正常打开链接、处于不同网络环境或没有实体手机可扫码）。

通过下方这套 **Google Cloud 控制台 Cloud Shell 验证法**，可以将强制扫码验证转化为普通的**手机短信验证码验证**。完成一次验证后，重新登录 Antigravity 即可直接通过，不再弹出扫码拦截！

---

## 🛠️ 详细操作步骤（7 步搞定）

```mermaid
flowchart LR
    S1["1. 搜索打开 Google Cloud"] --> S2["2. 点击右上角『控制台』"]
    S2 --> S3["3. 点击左上角『☰ 导航菜单』"]
    S3 --> S4["4. 进入『IAM 和管理』"]
    S4 --> S5["5. 点击顶栏『>_ 终端图标』"]
    S5 --> S6["6. 弹窗一直点击『继续 Continue』"]
    S6 --> S7["7. 完成短信验证码 -> 重新登录 Antigravity"]
```

### 第 1 步：打开 Google Cloud
在浏览器上搜索 **Google Cloud**（或直接访问 [https://cloud.google.com/](https://cloud.google.com/)），并登录你需要用于 Antigravity 的 Google 账号。

### 第 2 步：进入控制台
在 Google Cloud 页面右上角，点击 **「控制台」(Console)** 按钮（也可直接访问 [https://console.cloud.google.com/](https://console.cloud.google.com/)）。

### 第 3 步：展开导航菜单
进入控制台里面后，看页面**左上角有一个三条杠图标 (`☰`)**，那个是导航菜单，点开它。

### 第 4 步：进入 IAM 和管理
在展开的左侧导航菜单里面，找到 **「IAM 和管理」(IAM & Admin)**，点一下它。

### 第 5 步：打开 Cloud Shell 终端
进入到 IAM 界面后，在页面上方顶栏找到一个**类似于终端窗口的图标 (`>_`)**（鼠标悬停会提示“激活 Cloud Shell”），点一下它。

### 第 6 步：在弹出的 Shell 中点击继续
在页面弹出或底部展开的 **SHELL** 窗口中，一直点击 **「继续」(Continue)**。

### 第 7 步：完成手机短信验证码验证
点完继续到后面，系统就会要求进行**手机验证**。
- ✅ **重点**：这里的验证是**发送手机短信验证码**的验证，**不需要进行手机扫码**！
- 完成短信验证码验证之后，回到 **Antigravity** 重新登录该账号，就不会再要求手机扫码验证了！

---

## 🔥 顺便安利：Antigravity 全能增强套件 (Antigravity Enhancement Suite)

既然已经成功登录了 Antigravity，强烈推荐搭配我开源的 **Antigravity 全能增强套件** 一起使用，彻底拉满桌面端使用体验！

👉 **项目仓库地址**：**[https://github.com/Chenxuan-Xie/antigravity-enhancement-suite](https://github.com/Chenxuan-Xie/antigravity-enhancement-suite)**

### ✨ 简短介绍
**Antigravity Enhancement Suite** 是专为 **Google Antigravity 2.0 桌面端 (Windows)** 打造的一站式无损开源增强工具包。它在**不修改、不破坏官方 `app.asar` 核心文件**的前提下，提供四大核心模块（支持在设置中心独立开关）：

1. 🎨 **Claude 羊皮纸书卷风换肤 (`antigravity-claude-skin`)**
   - 复刻 Claude 标志性的 **羊皮纸暖白 (`#FAF9F5`)** 与 **深色暖炭黑 (`#1F1E1D`)** 双模式护眼配色，内置离线人文衬线字体排版，告别刺眼冷白光。
2. 🇨🇳 **简体中文全量汉化 (`antigravity-claude-skin/i18n`)**
   - 内置 **2,126+ 条** 最新翻译词库，完整覆盖主界面、设置页、顶栏菜单、右键菜单与系统托盘，同时严格保护代码块与终端内容不被误翻。
3. 👥 **Google 多账号秒级热切换 (`antigravity-account-switcher`)**
   - 在原生「设置 → 账号」与聊天框旁内嵌多账号管理面板，**无需退出登录、2 秒无感切换 Google 账号**，并支持实时查看各账号的模型剩余配额百分比与低配额提醒。
4. 🔌 **第三方 API / 中转站模型同会话无缝切换 (`antigravity-model-switcher`)**
   - 支持将任意 **OpenAI 兼容接口** 或 **Anthropic (Claude Code) 接口** 的中转站直接接入原生聊天框左下角菜单，支持调节思考强度（低/中/高/最大），并可在**同一个对话中途随时在官方模型与第三方 API 模型之间无缝切换**，上下文自动衔接不断裂！

### ⚡ 一行命令快速体验

在 PowerShell 中运行以下命令即可呼出可视化安装器：

```powershell
& { $installer = Join-Path $env:TEMP 'agy-suite-install.ps1'; Invoke-WebRequest 'https://raw.githubusercontent.com/Chenxuan-Xie/antigravity-enhancement-suite/main/install-online.ps1' -OutFile $installer; powershell -NoProfile -ExecutionPolicy Bypass -File $installer }
```

🔗 **仓库直达**：[https://github.com/Chenxuan-Xie/antigravity-enhancement-suite](https://github.com/Chenxuan-Xie/antigravity-enhancement-suite) （如果觉得这个跳过扫码的方法或增强套件对你有帮助，欢迎点个 ⭐ **Star** 支持一下！）
