# 设计师模式（DSH Designer Mode）

一个 DeepSeek Harness（DSH）Agent 预设：**只提问，不实现**。

它通过多轮交互式问卷把需求问清楚，先输出自然语言设计规格，经你确认后生成一段中文提示词——直接复制粘贴到「创造模式」，就能开工。

> 适合场景：你想做一个 DSH 插件 / 新模式 / 技能 / 面板 / 主题，但还没想清楚要什么。先把需求聊透，再让创造模式动手。

---

## 它做什么

| 做 | 不做 |
|---|---|
| 发交互式问卷、追问、澄清歧义 | 写代码、改预设、装插件 |
| 归纳并撰写自然语言设计规格 | 替你拍板关键需求 |
| 确认后生成面向「创造模式」的提示词 | 自己动手实现 |
| 只读查询已有插件、预设、文档 | 写文件、执行有副作用的命令 |

工作流：

```
开场确认目标
   ↓
第一份问卷（4–6 题，主题化，末栏「新的想法（可选）」）
   ↓
信息不足 / 新想法有歧义 ──→ 补发问卷（只问缺口）
   ↓
信息充分 → 自然语言设计规格 → 你确认
   ↓
生成提示词（中文 / 单个代码块 / 不含实现代码）
   ↓
复制到「创造模式」执行
```

每份问卷的最后一题固定为 **「新的想法（可选）」**，填写过程中冒出的念头都有地方放。

---

## 安装

### 前置条件

- DSH 版本 ≥ `0.2.2-rc.5`
- 本机可用 pnpm（DSH 安装插件时使用）
- 能访问 `github.com` 的 Git 服务（若不能，见下方「网络受限」方式）

本包是**纯预设声明**，不含可执行 JS；安装后启用的是 DSH 自带的插件。

### 方式一：插件页 / Agent 安装（推荐）

打开 DSH 的 **插件（Plugins）** 页面 → 安装 → 填入：

```
https://github.com/BukSeong/dsh-designer-mode
```

或直接对 Agent（标准模式 / 创造模式）说：

> 安装 bundle：https://github.com/BukSeong/dsh-designer-mode

Agent 会调用 `plugin_manager` 的 `install_bundle`；该操作需要 Full Permission 或一次审批。

### 方式二：网络受限（连接 `github.com` 超时）

部分网络无法直连 `github.com` 的 Git 服务（报 `connection to github.com timed out`），但 GitHub 的压缩包 CDN 可用。把安装地址换成：

```
https://codeload.github.com/BukSeong/dsh-designer-mode/tar.gz/refs/heads/main
```

这是 GitHub 的源码压缩包直链，绕过 Git 协议；升级时重新安装即可。

### 方式三：命令行

```bash
dsh plugin --profile desktop add github:BukSeong/dsh-designer-mode
```

随后在 **插件** 页面启用 `dsh-designer-mode`（这一步会把 bundle 加入 profile 的启用列表）；若 profile 不支持热应用，重启 DSH。

### 验证安装

新建会话 → 模式选择器里应出现 **设计师模式**。若没有，刷新页面或重启 DSH。

---

## 使用

1. 新建会话，模式选择 **设计师模式**。
2. 用一句话说明你想做什么（例如"我想做一个自动整理下载文件夹的插件"）。
3. 回答弹出的问卷；跳过的题会被记为「待定」或「假设」，不会反复纠缠。
4. 阅读设计规格，点「确认，生成提示词」或选择「需要修改」。
5. 把生成的提示词整段复制，到 **创造模式** 新建会话粘贴执行。

---

## 权限边界

| 允许 | 禁止 |
|---|---|
| `ask_user_question` 提问 | 写文件（write/edit 未挂载） |
| 读文件、glob/grep | 安装/卸载/启停插件 |
| 只读 shell 查询 | 构建、修改系统状态 |
| 列出现有插件与预设 | 输出实现代码 |
| 只读检查 DSH 能力与文档 | 替你做技术选型 |

---

## 卸载

- 图形界面：**插件** 页面移除 `dsh-designer-mode`
- 或让 Agent 调用 `plugin_manager` 的 `remove_bundle`，目标 `dsh-designer-mode`

---

## 常见问题

**模式列表里没有「设计师模式」？**
确认 bundle 已启用；刷新页面；或重启 DSH（取决于 profile 是否支持热应用）。

**安装时报 `connection to github.com timed out after 5000ms`？**
你的网络无法直连 GitHub 的 Git 服务。改用「方式二」的 codeload 压缩包地址。

**显示 broken / 激活失败？**
多半是 DSH 版本过低。检查 `engines.dsh` 要求 ≥ `0.2.2-rc.5`。

**和其他预设冲突？**
预设 id 是 `designer`。如果已存在同名预设，请编辑 `cordis.patch.yml`，把 `id` 改成其他值（如 `designer2`），并同步修改 `preset-designer` 的 row id。

**可以改问卷风格吗？**
可以。整个行为规则都在 `cordis.patch.yml` 的 `persona.prefix` 里，直接改文本即可。

**这个模式会自己装插件吗？**
不会。规则禁止任何安装/启停；它只能列举和查询。

---

## 仓库结构

```
dsh-designer-mode/
├─ package.json        # dsh.bundle.patch 声明与版本要求
├─ cordis.patch.yml    # 预设声明（persona + 工具组合）
├─ README.md
└─ LICENSE
```

---

## License

[MIT](LICENSE) © 2026 BukSeong
