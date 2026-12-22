<h3 align="center">
  <a name="secmomo"></a><br><br>
  <a href="https://fangcunleap.com/secmomo/?utm_source=z2g56ee36j"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/brand-dark.webp"><img src="assets/brand.webp" width="294" alt="SecMOMO"></picture></a><br>
  你的智能体安全与效率伙伴<img src="assets/compact.svg" width="1" height="30" align="top" alt="">
</h3>

<p align="center">
  首款个人桌面端通用智能体安全产品，守护全平台各类智能体。<br>支持灵动岛桌宠统一管理运行任务、模型用量与配置。
</p>

<p align="center">
  <a href="https://fangcunleap.com/secmomo/?utm_source=z2g56ee36j" title="前往官网下载 macOS 版（Apple 芯片）"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/macos-dark.webp"><img src="assets/macos.webp" width="135" alt="下载 macOS 版"></picture></a>&ensp; <a href="https://fangcunleap.com/secmomo/?utm_source=z2g56ee36j" title="前往官网下载 Windows 版（x64）"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/windows-dark.webp"><img src="assets/windows.webp" width="135" alt="下载 Windows 版"></picture></a>
</p>

<p align="center">
  <a href="https://fangcunleap.com/secmomo/?utm_source=z2g56ee36j">🌐&thinsp;官网</a>&ensp; <a href="https://secmomo.com/#video">▶︎&thinsp;演示</a>&ensp; <a href="https://secmomo.com/docs/">📖&thinsp;文档</a>&ensp;│&ensp;简&#8288;体&#8288;中&#8288;文&nbsp;/&nbsp;<a href="https://github.com/Fangcun-AI/SecMOMO/tree/main/en#secmomo">English</a>
</p>

<p align="center">
  <a href="assets/overview.webp"><picture><source media="(max-width: 600px)" srcset="assets/workbench-mobile.webp"><img src="assets/workbench.webp" width="100%" alt="SecMOMO 工作台，左侧列出运行中的 Agent，右侧显示文件读写、命令执行和网络请求"></picture></a>
</p>

## 快速开始

SecMOMO 是一款桌面端智能体安全工具。你可以在同一个工作台里管理 Codex、Claude Code、Cursor、Qwen Code、Kimi Code、Qoder 等智能体，回看每次工具调用，设置访问权限并查看模型用量。

1. 下载并安装 [macOS 版](https://fangcunleap.com/secmomo/?utm_source=z2g56ee36j)（macOS 14 及以上，Apple 芯片）或 [Windows 版](https://fangcunleap.com/secmomo/?utm_source=z2g56ee36j)（x64）。
2. 打开 SecMOMO，确认工作台左侧已显示你使用的 Agent。
3. 像平时一样使用 Agent，或试试下面的问题。

```text
第一次看这个目录，建议从哪些文件读起？为什么？
```

回到 SecMOMO，在右侧时间线上展开工具调用，看看 Agent 读了哪些文件、执行了哪些命令。[查看任务回放示例](https://secmomo.com/#f-dialogue)

## 工作台导览

如果某次工具调用被拦截，打开**安全日志**，查看触发了哪条规则。

<p align="center">
  <a href="assets/security.webp"><picture>
    <source media="(max-width: 600px)" srcset="assets/tour-security-mobile.webp">
    <img src="assets/tour-security.webp" width="100%" alt="安全中心 — 设置文件访问权限，在安全日志中查看拦截原因。">
  </picture></a>
</p>

任务结束后，打开**用量统计**。对照每日费用图和用量日历，找出用量明显高于平时的日期。

<p align="center">
  <a href="assets/usage.webp"><picture>
    <source media="(max-width: 600px)" srcset="assets/tour-usage-mobile.webp">
    <img src="assets/tour-usage.webp" width="100%" alt="用量统计 — 查看每日 Token 用量和费用，对比各个 Agent 的剩余额度。">
  </picture></a>
</p>

接入新的 Skill 或 MCP 服务前，先在**资产管理**中核对它能否运行命令或访问网络。

<p align="center">
  <a href="assets/skills.webp"><picture>
    <source media="(max-width: 600px)" srcset="assets/tour-skills-mobile.webp">
    <img src="assets/tour-skills.webp" width="100%" alt="资产管理 — 按权限筛选 Skill 和 MCP 服务，找出能读文件或运行命令的工具。">
  </picture></a>
</p>

## 发送前检查模型请求

在 **安全中心** 的「防护配置」中开启个人隐私数据防护。以整理项目简报为例，普通请求会发给模型。如果请求包含 API 密钥并命中拦截规则，SecMOMO 会阻止发送，并在安全日志中记录原因。

<p align="center">
  <a href="https://secmomo.com/#security"><picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/requests-mobile-dark.webp">
    <source media="(max-width: 600px)" srcset="assets/requests-mobile.webp">
    <source media="(prefers-color-scheme: dark)" srcset="assets/requests-dark.webp">
    <img src="assets/requests.webp" width="708" alt="普通请求发送给模型，命中密钥拦截规则的请求被拦截">
  </picture></a>
</p>

## 桌面工具

[灵动岛](https://secmomo.com/#f-island)可以停靠在屏幕顶部或两侧。将鼠标移到灵动岛上，查看进行中的会话和最近的工具调用。切换到「用量」，可以查看今日费用和近七天的 Token 用量。

<p align="center">
  <a href="https://secmomo.com/#f-island"><picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: no-preference)" srcset="assets/island-mobile.svg">
    <source media="(max-width: 600px)" srcset="assets/island-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="assets/island.svg">
    <img src="assets/island.webp" width="100%" alt="灵动岛停靠在屏幕上沿，收起时显示运行中的 Agent，展开后可查看会话和用量">
  </picture></a>
</p>

点击[桌面小章鱼](https://secmomo.com/#f-pet)，快速打开会话、用量统计或安全中心。展开[悬浮球](https://secmomo.com/#f-ball)，查看今日用量、内存占用和防护状态。

<p align="center">
  <a href="https://secmomo.com/#f-pet"><img src="assets/pet.webp" width="400" alt="小章鱼和展开的会话、用量、安全快捷菜单"></a>
  &nbsp;
  <a href="https://secmomo.com/#f-ball"><img src="assets/ball.webp" width="400" alt="悬浮球展开后的今日用量、内存、在线 Agent 和安全状态"></a>
</p>

## 数据与隐私

任务记录和用量统计在本机处理。高危行为触发云端安全检测时，SecMOMO 会上传本次检测所需的内容，其中可能包含密钥等敏感信息。检测完成后，云端不保留检测内容和结果。

[数据说明](https://secmomo.com/docs/data-disclosure/) · [隐私政策](https://secmomo.com/docs/privacy/) · [积分规则](https://secmomo.com/docs/credits/)

## 反馈与支持

SecMOMO 由 [方寸跃迁](https://github.com/Fangcun-AI) 维护。欢迎加入 [微信群](https://secmomo.com/#wechat-qr-trigger) 或 [Discord](https://secmomo.com/#discord-qr-trigger)，也可以发邮件至 [info@fangcunleap.com](mailto:info@fangcunleap.com)。

反馈问题时，请附上操作系统版本、SecMOMO 版本和复现步骤。分享日志或截图前，请先移除密钥和个人信息。
