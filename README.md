# unvibe

**给 vibe coding 失控的项目“醒酒”——一次高密度的全局减法重构与实证审计 Skill。**

> 改编并凝缩自 [@gabriel1](https://x.com/gabriel1/status/2130749150522114306) 的 *the master prompt (fix any vibecoded project)*，结合自己的真实使用体验做了精简与优化，封装成开箱即用的 Agent Skill。

---

## 为什么需要 `unvibe`？

用 AI 做项目最容易掉进一个坑：**屎山越叠越高**——每加一个功能、修一个 bug，AI 都是在原地往上打补丁、叠抽象，从不回头看全局。改着改着，没人（包括 AI 自己）还看得懂核心结构，项目越来越臃肿，越改越慢、越改越容易坏。

`unvibe` 就是专门用来“清屎山”的：它不是常驻规则（平时写代码不会打扰你），等你觉得项目已经越堆越乱、准备好好做一次 v2 减法时，手动叫它出来拉远视角，把没用的东西全砍掉，再用实测证明改完确实更简单、更好用。

---

## 核心设计

主文件 [`skills/unvibe/SKILL.md`](skills/unvibe/SKILL.md) 保持精炼（约 1,700 字），把 UI / 演示文稿走查细则单独拆到 [`references/ui-polish.md`](skills/unvibe/references/ui-polish.md) 按需加载——做后端或算法重构时不被界面规则干扰，改前端或 PPT 时细节也都在。

| 阶段 | 它会逼着 Agent 做什么 |
|---|---|
| **1. 校准真实意图** | 读原始对话 / 文档 / `git log`（而非摘要），强近因偏好，滤掉 90% 噪音抓出 10% 北极星 |
| **2. 拉远视角破局** | 第一性原理 + 5–10 个高差异方案穷举，用破框反问寻找能让大部分工作直接消失的极简解法 |
| **3. 质疑前提并做减法** | 追问过拟合/真伪需求/零上下文可复现性；**举证责任在保留方**，拿不准就开分支删掉实测对比，目标降 2–4x 复杂度 |
| **4. 体验与去 AI 味** | 默认保持现有外观不变（除修 bug）；仅当明确要求改 UI/文档时按需加载 `references/ui-polish.md` |
| **5. 实证而非假设** | 测谎仪级校验、看完整输出/轨迹、随机抽检与盲测，严格标注【已证实 / 猜测】，禁用无证据的“总是/从不” |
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
mkdir -p ~/.agents/skills/unvibe/references
curl -fsSL https://raw.githubusercontent.com/Autumn1337/unvibe/main/skills/unvibe/SKILL.md \
  -o ~/.agents/skills/unvibe/SKILL.md
curl -fsSL https://raw.githubusercontent.com/Autumn1337/unvibe/main/skills/unvibe/references/ui-polish.md \
  -o ~/.agents/skills/unvibe/references/ui-polish.md

# 2. Claude Code 用户顺手建一条软链接
mkdir -p ~/.claude/skills
ln -sfn ../../.agents/skills/unvibe ~/.claude/skills/unvibe
```

### 方式三：网页端 AI 直接使用

如果你在用网页版 ChatGPT / Claude / Gemini，直接打开 [`skills/unvibe/SKILL.md`](skills/unvibe/SKILL.md)，复制 YAML 分隔线 `---` 下方的正文发送即可；如需同时改 UI，附带 [`references/ui-polish.md`](skills/unvibe/references/ui-polish.md)。

---

## 怎么用

在需要大扫除的项目目录里显式触发（平时写代码不会误激活）：

```text
/unvibe
```

或者带明确范围说明：

```text
用 unvibe 对这个项目做一次全局重构审计，先把诊断报告给我看。
```

```text
用 unvibe 帮我做 v2 简化，顺便把前端页面也按极简标准重设计一下。
```

> **提示**：默认不会改动现有 UI/输出外观（仅修 bug）；如果希望同时重塑界面或文档排版，在指令里明说即可自动加载 `ui-polish.md`。

---

## 首次输出结构（你将先拿到这 7 项）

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
        ├── SKILL.md
        └── references/
            └── ui-polish.md
```

## Credit & License

- 原文灵感与核心方法论来自 [@gabriel1 — the master prompt (fix any vibecoded project)](https://x.com/gabriel1/status/2130749150522114306)。
- 本仓库的中文凝缩版与 Skill 封装基于 [MIT License](LICENSE) 开源。
