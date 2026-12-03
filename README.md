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

既然已经成功登录了 Antigravity，强烈推荐搭配我开源的 **Antigravity 全能增强套件（19 项真模块化组件）** 一起使用，一站式拉满 Windows 桌面端体验！

👉 **项目仓库地址**：**[https://github.com/Chenxuan-Xie/antigravity-enhancement-suite](https://github.com/Chenxuan-Xie/antigravity-enhancement-suite)**

### ✨ 核心亮点（零改写官方 `app.asar` · 19 模块按需单选 · 关闭即零残留）

**Antigravity Enhancement Suite** 是专为 **Google Antigravity 2.0 桌面端（Windows，全面兼容 v2.22 – v2.33+）** 打造的开源模块化全能增强套件。提供 **`minimal`（3 项轻量）/ `recommended`（17 项默认推荐）/ `full`（18 项极客全开）** 3 套预设与图形化复选框按需单选——未勾选组件零复制、零捆绑，已装模块可在控制中心实时热启停：

1. 🎨 **Claude 书卷双色皮肤 + 2,890+ 简体中文全量汉化 (`skin` / `i18n`)**
   - 复刻 Claude **羊皮纸暖白 (`#FAF9F5`)** 与 **暖炭黑 (`#1F1E1D`)** 双色护眼画布 + 离线 `Source Serif 4` 衬线混排与三档阅读宽度；2,890+ 自动同步中文词库完整覆盖主界面、插件市场、设置页与原生菜单，严格保护代码块与终端，关闭即无损还原英文。
2. 🐾 **粉金异瞳动漫「Gemini 娘」桌面伴侣 v4.0 (`geminiPet`)**
   - **106 款原生 `1280×720 @ 24fps` VP9-Alpha 透明真动画**（仓库内置核心 18 款即装即用 + 一键扩展全量 106 动作高清包），涵盖 6 态实时工作联动、6 档配额感知、21 项中国传统与四季时节、默认全量自动随机池、右缘零裁切贴边与虚化启动页自动隐身。
3. 👥 **Google 多账号秒级热切换 v2 & 🔌 第三方 API 中转测速赛马 (`accounts` / `api`)**
   - 凭据双写 + 读回校验 + `language_server` 重生确认，**保留当前对话无感热切 Google 账号**并实时显示 Gemini 优先配额胶囊与最优余量推荐；内置 6 大中转站预设共享密钥、批量导入、每模型思考强度调节、**全模型并发测速赛马**与官方/中转同会话无缝衔接。
4. 📊 **精确 Token 用量统计中心 (`Alt+T`) & 🧠 上下文健康 / KV Cache 透视 (`Alt+H`)**
   - 本地只读解析 Antigravity 会话库（`conversations/*.db` SQLite/Protobuf + `transcript.jsonl`）精确提取官方 API 实测 Usage（输入 / 缓存读 / 缓存写 / 输出 / 思考，零重复计数），与中转/反代实测合并展示趋势图、模型排行并支持导出 BOM CSV/JSON；同步提供实时 `tok/s` 测速胶囊、上下文水位与 **KV Prompt Cache 断崖告警**。
5. 🧭 **全能效率与安全诊断全家桶**
   - **`Alt+K` 全能命令面板** · **`Alt+F` 跨会话全文/正则历史检索 & Brain 回收站安全清理** · **`Alt+O` 对话目录 / 代码 Diff / Mermaid 保色缩放灯箱 / 书卷导出** · **`Alt+P` 参数化提示词与草稿时光机** · **`Alt+B` 跨会话暂存匣** · **侧边栏万能文件预览（PDF/Office/ZIP/SQLite/ipynb）** · **发送前密钥防泄露护盾** · **失焦防打扰智能通知** · **6 维网络/代理体检医生**，另提供**默认不安装、默认关闭**的独立可选本地 API 反代网关（`reverseProxy`）。

### ⚡ 一行命令快速体验

在 PowerShell 中运行以下命令即可呼出 **19 模块可视化安装向导**（也可追加 `-Preset minimal -NoUi` 仅装皮肤 + 汉化 + 命令面板）：

```powershell
& { $installer = Join-Path $env:TEMP 'agy-suite-install.ps1'; Invoke-WebRequest 'https://raw.githubusercontent.com/Chenxuan-Xie/antigravity-enhancement-suite/main/install-online.ps1' -OutFile $installer; powershell -NoProfile -ExecutionPolicy Bypass -File $installer }
```

🔗 **仓库直达**：[https://github.com/Chenxuan-Xie/antigravity-enhancement-suite](https://github.com/Chenxuan-Xie/antigravity-enhancement-suite) （如果觉得这个跳过扫码的方法或增强套件对你有帮助，欢迎点个 ⭐ **Star** 支持一下！）
