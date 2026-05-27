# Trae + Claude Code + cc-switch + uiux-pro-max 安装配置指南

> 整理日期: 2026-05-27 | 适用系统: macOS | 网络环境: 中国内地

---

## 1. Trae (国内AI编辑器) - 下载与安装

### 官方信息
- **官网**: https://www.trae.com.cn (国内版)
- **国际版**: https://www.trae.ai
- **官方文档**: https://docs.trae.cn
- **社区**: https://forum.trae.cn
- **更新日志**: https://www.trae.com.cn/changelog

**TRAE** 是字节跳动推出的国内首款 AI 原生集成开发环境，深度集成 **Doubao-1.5-pro** 与 **DeepSeek** 模型，支持中文自然语言一键生成代码框架、实时预览前端效果。

### macOS 安装步骤
1. 打开官网 https://www.trae.com.cn ，点击首页的"下载中心"或"下载 SOLO 桌面端"按钮
2. 下载 macOS 版本的 .dmg 安装包
3. 打开下载的 .dmg 文件，将 Trae 拖入 Applications 文件夹
4. 首次打开可能需要右键 → 打开（绕过 Gatekeeper 验证）
5. 注册/登录账号（支持手机号、邮箱、飞书等登录方式）

> **注意**: Trae 目前有两个产品形态：
> - **TRAE IDE**（传统 IDE 模式，类似 VS Code 体验）
> - **TRAE SOLO**（独立端，围绕真实工作流程升级，提出任务交给 AI 执行）

---

## 2. Claude Code 插件在 Trae 中的安装

### 背景说明
Trae 国内版基于 VS Code 架构（类似 Cursor），默认**不支持直接安装 Claude Code 插件**。Claude Code 是 Anthropic 推出的 CLI 编程智能体工具，而不是传统 VS Code 插件。

### 实际可行的方案

**方案一：在 Trae 中使用 Claude Code（通过终端）**
1. 在 Trae 中打开内置终端（Terminal）
2. 安装 Node.js（若未安装）：`brew install node`
3. 全局安装 Claude Code：`npm install -g @anthropic-ai/claude-code`
4. 在终端中运行 `claude` 即可启动 CLI 对话

**方案二：在 VS Code 中安装 Claude Code 插件（仅对使用 VS Code 的用户）**
1. VS Code 扩展商店搜索 "Claude Code" 安装
2. 安装后点击右侧边栏 Claude Code 图标即可使用

### ⚠️ 重要说明
- Trae 官方**没有提供 Claude Code 插件市场功能**，Claude Code 在 Trae 中主要以 CLI 形式使用
- **cc-switch** 的作用正是在底层接管 Claude Code 的环境变量配置，让你可以在任何终端环境中使用 Claude Code

---

## 3. cc-switch - 模型路由切换工具

### 什么是 cc-switch？

**cc-switch** 是一个跨平台桌面端 All-in-One 管理工具，用于统一管理 Claude Code、Codex、Gemini CLI、OpenCode、OpenClaw、Hermes Agent 等 AI CLI 工具。

- **GitHub**: https://github.com/farion1231/cc-switch
- **官方中文文档**: https://github.com/farion1231/cc-switch/blob/main/README_ZH.md
- **唯一官方网站**: https://ccswitch.io
- **技术栈**: 基于 Tauri 2 构建，原生桌面应用

### 核心功能
- **一键切换供应商**：内置 50+ 预设（硅基流动、火山引擎、MiniMax 等）
- **统一 MCP & Skills 管理**：一个面板管理所有应用的 MCP/Skills
- **本地代理热切换**：自动故障转移、格式转换
- **用量与成本追踪**：跨供应商追踪支出和 Token

### macOS 安装 cc-switch

**方法一：Homebrew（推荐）**
```bash
brew install --cask cc-switch
```
更新：
```bash
brew upgrade --cask cc-switch
```

**方法二：手动下载**
1. 访问 GitHub Releases: https://github.com/farion1231/cc-switch/releases
2. 下载最新版本的 .dmg 安装包
3. 双击安装（已通过 Apple 公证，可直接运行）

### 配置切换 Qwen 模型（以硅基流动 SiliconFlow 为例）

cc-switch 切换第三方模型的核心机制：**在底层覆盖 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_API_KEY` 环境变量**，将 Claude Code 的请求重定向到第三方模型接口。

**配置步骤：**

1. **获取 API 凭证**
   - 登录 [硅基流动官网](https://siliconflow.cn) 创建 API Key
   - Base URL: `https://api.siliconflow.cn/`
   - 在模型广场选择目标模型（如 Qwen2.5-Coder-32B、DeepSeek-V3 等）

2. **在 cc-switch 中添加供应商**
   - 打开 cc-switch 桌面应用
   - 点击"添加供应商"（Add Provider）
   - 选择 Claude Code 预设
   - 填写 API Key、Base URL、模型名称
   - 保存并启用

3. **切换生效**
   - 启用后，重新打开终端中的 Claude Code
   - 如果无需登录即直接进入对话，说明配置成功
   - 对于 Claude Code，cc-switch 支持热切换，无需重启终端

> **其他支持的国内中转服务商**（适合中国内地用户）：
> - 硅基流动 SiliconFlow - https://siliconflow.cn
> - 火山引擎 (BytePlus) - https://www.volcengine.com
> - PackyCode - 使用优惠码 `cc-switch`
> - AIGoCode - 国内直连，无需VPN
> - 多家其他中转平台（详见 cc-switch README）

---

## 4. uiux-pro-max Skill 的获取方式

### 项目信息
- **官方站点**: https://ui-ux-pro-max-skill.nextlevelbuilder.io/
- **GitHub 仓库**: https://github.com/yuanfu8899/uiuxskillProMax
- **描述**: Claude Code 的 UI/UX 设计智能库，包含 58 种 UI 风格、96+ 配色方案、字体搭配、图表类型和 UX 指南

### 获取方式

**方式一：通过 cc-switch 一键安装（推荐）**
1. 打开 cc-switch → 点击 "Skills" 标签
2. 点击 "Install from GitHub" → 输入 `yuanfu8899/uiuxskillProMax`
3. 一键安装到所有已管理的 AI CLI 工具

**方式二：手动克隆安装**
```bash
git clone https://github.com/yuanfu8899/uiuxskillProMax.git
cd uiuxskillProMax
```
然后参考项目文档将其配置为 Claude Code 的 Skill。

**方式三：直接使用在线资源**
项目提供了静态页面可直接访问：
- 风格库: https://yuanfu8899.github.io/uiuxskillProMax/uiuxpro_styles.html
- 配色库: https://yuanfu8899.github.io/uiuxskillProMax/uiuxpro_colors.html
- 图标库: https://yuanfu8899.github.io/uiuxskillProMax/uiuxpro_icons.html

---

## 5. 配置完成后验证整套链路可用

### 分步验证流程

#### Step 1: 验证 Trae 基础功能
- [ ] Trae 能正常启动、打开项目
- [ ] 内置 AI 对话（CUE）能正常回复
- [ ] 能正常使用内置的 Doubao / DeepSeek 模型

#### Step 2: 验证 cc-switch 及 Claude Code
- [ ] cc-switch 已正确安装并启动
- [ ] 已添加第三方 API 供应商并启用
- [ ] 在终端执行以下命令验证 Claude Code 可用：
  ```bash
  claude --version
  ```
  或进入 Claude Code CLI 对话模式：
  ```bash
  claude
  ```

#### Step 3: 验证模型切换生效
在 Claude Code 对话中提问，确认以下特征：
- [ ] 对话能正常返回结果（说明 API 连接成功）
- [ ] 使用的是配置的第三方模型（如 Qwen），而非官方 Claude 模型
- [ ] 无"需要登录"或"API Key 无效"的提示

可以在 cc-switch 的 "Usage Dashboard" 查看请求、Token 用量验证是否走通。

#### Step 4: 验证 uiux-pro-max Skill
- [ ] 确认 Skill 已正确安装到 Claude Code（通过 cc-switch Skills 面板查看）
- [ ] 在 Claude Code 中发送 UI/UX 相关的设计请求，确认 Skill 被正常加载
- [ ] 测试生成一个 UI 组件，检查输出是否符合 uiux-pro-max 的风格模板

#### Step 5: 端到端全链路验证
完整的验证场景示例：
1. 打开 Trae，创建一个新项目
2. 在终端中启动 `claude`，加载 uiux-pro-max skill
3. 提出设计需求（如"用毛玻璃风格做个登录页面"）
4. 确认 Claude Code 正确理解并调用 skill 中的风格参考
5. 生成的代码回写到项目中
6. 在 Trae 中预览生成效果

---

## 常见问题

**Q: Trae 能完全替代 VS Code 吗？**
A: Trae 基于 VS Code 架构，功能上基本覆盖。但对于 Claude Code 生态的支持需要通过 CLI + cc-switch 实现。

**Q: cc-switch 切换模型后如何恢复官方 Claude 账号？**
A: 在 cc-switch 中添加 "Official Login" 预设，切换启用后重启 CLI 工具，按提示登录即可。

**Q: 国内网络环境是否有影响？**
A: 以上所有工具（Trae、cc-switch、硅基流动等）均为国内可用。Trae 使用国内服务器，cc-switch 推荐的中转服务商也都支持国内直连。

**Q: uiux-pro-max 必须安装吗？**
A: 可选。它是一个设计知识库 Skill，安装后可以让 Claude Code 在设计生成时参考更多 UI/UX 最佳实践和风格模板。

---

## 参考资料

| 工具 | 地址 |
|------|------|
| Trae 官网 | https://www.trae.com.cn |
| Trae 官方文档 | https://docs.trae.cn |
| cc-switch GitHub | https://github.com/farion1231/cc-switch |
| cc-switch 官网 | https://ccswitch.io |
| cc-switch 中文教程 | https://github.com/Golden-Promise/vscode-cc-switch |
| uiux-pro-max 官网 | https://ui-ux-pro-max-skill.nextlevelbuilder.io/ |
| uiux-pro-max GitHub | https://github.com/yuanfu8899/uiuxskillProMax |
| 硅基流动 | https://siliconflow.cn |
| VS Code cc-switch 教程 | https://github.com/Golden-Promise/vscode-cc-switch |
