# unvibe

**给 vibe coding 失控的项目“醒酒”——一次高密度的全局减法重构与实证审计 Skill。**

> 改编并凝缩自 [@gabriel1](https://x.com/gabriel1/status/2130749150522114306) 的 *the master prompt (fix any vibecoded project)*，针对 Coding Agent 做了高信噪比压缩与工程落地适配。

---

## 为什么需要 `unvibe`？

用 AI 做项目时最常见的退化路径：

```
加一个功能 → 出了 bug → 叠一个补丁 → 再加一层抽象 → 从不拉远视角 → 没人再看得懂核心结构
```

`unvibe` 不是常驻规则（常驻会干扰日常小改动），而是一次**仅由你手动触发的重构仪式**：当你感觉代码、文档、研究或工作流已经堆满过度抽象和 AI 味补丁，需要做一次干净的 v2 时，用它一次性完成诊断、做减法、再实证。

---

## 核心原则

| 阶段 | 它会逼着 Agent 做什么 |
|---|---|
| **1. 校准真实意图** | 读原始对话 / 文档 / `git log`（而非摘要），强近因偏好，滤掉 90% 噪音抓出 10% 北极星 |
| **2. 拉远视角破局** | 第一性原理 + 5–10 个高差异方案穷举，找能让大部分工作直接消失的极简解法 |
| **3. 无情做减法** | **举证责任在“保留”不在“删除”**：砍掉未证明必需的缓存/重试/双轨实现/假通用框架，目标降 2–4x 复杂度 |
| **4. 体验与去 AI 味** | 默认保持现有外观不变（除修 bug）；仅当你明确要求改 UI/文档时，按 2 秒看懂标准重塑 |
| **5. 实证而非假设** | 测谎仪级基础校验、看完整输出/轨迹、随机抽检与冷启动复测，严格标注【已证实 / 猜测】 |
| **6. 7 项首次交付** | 先交 7 项结构化诊断报告 + 打包编号问题，其余不阻塞项直接推进 |

---

## 快速安装

### 方式一：一键安装（推荐，跨 Agent 通用）

支持 Claude Code、Antigravity、omp、Codex、Cursor 等兼容 [Agent Skills](https://skills.sh) 标准的工具：

```bash
npx skills add Autumn1337/unvibe
```

### 方式二：零依赖 `curl` 安装（无需 Node / npx）

```bash
# 1. 下载到通用 skills 目录（Antigravity / omp 直接生效）
mkdir -p ~/.agents/skills/unvibe
curl -fsSL https://raw.githubusercontent.com/Autumn1337/unvibe/main/skills/unvibe/SKILL.md \
  -o ~/.agents/skills/unvibe/SKILL.md

# 2. Claude Code 用户顺手建一条软链接
mkdir -p ~/.claude/skills
ln -sfn ../../.agents/skills/unvibe ~/.claude/skills/unvibe
```

### 方式三：网页端 AI 直接使用

如果你在用网页版 ChatGPT / Claude / Gemini，直接打开 [`skills/unvibe/SKILL.md`](skills/unvibe/SKILL.md)，复制 YAML 分隔线 `---` 下方的正文发送即可。

---

## 怎么用

在需要大扫除的项目目录里显式触发（平时写代码不会误激活）：

```text
/unvibe
```

或者直接带约束说明：

```text
用 unvibe 对这个项目做一次全局重构审计，先把诊断报告给我看。
```

```text
用 unvibe 帮我做 v2 简化，顺便把前端页面也按极简标准重设计一下。
```

> **提示**：Skill 默认不会改动现有 UI/输出外观（仅修 bug）；如果希望同时重塑界面或文档排版，在指令里明说即可。

---

## 首次输出示例（你将先拿到这 7 项）

1. **真实意图**：用几句大白话还原你的核心目标
2. **Top 5 宏观质疑**：按重要性排序，挑战现有设计前提
3. **差距清单**：缺失项 / 以为有其实没有 / 本该好但很烂 / 盲区
4. **5 个高差异方向选项** + 推荐方案与理由
5. **简化方案**：附改前 vs 改后的量化对比（文件数、分支数、代码量等）
6. **基础校验结果**：逐项标明【已证实】还是【猜测】
7. **一次性打包的问题清单**（统一编号，回复 `1. 好 2. 砍掉 3. 展开说说` 即可）

---

## 仓库结构

```text
unvibe/
├── README.md
├── LICENSE
└── skills/
    └── unvibe/
        └── SKILL.md
```

## Credit & License

- 原文灵感与核心方法论来自 [@gabriel1 — the master prompt (fix any vibecoded project)](https://x.com/gabriel1/status/2130749150522114306)。
- 本仓库的中文凝缩版与 Skill 封装基于 [MIT License](LICENSE) 开源。
