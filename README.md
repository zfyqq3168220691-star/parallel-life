# Parallel Life · 平行人生

> 看见另一种可能的自己

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-16-black.svg)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue.svg)](https://www.typescriptlang.org)

**AI 人生实验室。不预测未来，不决定命运，只探索不同选择带来的可能性。**

*An AI life-experiment lab — not a fortune teller, not a future predictor. It just unfolds the roads you never took.*

---

## 这是什么

Parallel Life 把「如果当初……」变成一场可以走完的推演。你输入自己的人生底稿（出生信息、学校、专业、职业、梦想，以及真实发生过的关键节点），AI 会生成一份 7 维心理画像，然后带你走过 14 个人生岔路口，每步三选一。选完之后，你会看到一段完整的人生回顾，以及那条**你没有走的路**。

它不是算命工具，不是职业规划，不是心理咨询。它是一面镜子。

### 核心原则

1. **不算命** — 不使用命理、占星、玄学术语
2. **不预测未来** — 只陈列可能性，不声称能预知走向
3. **不提供现实建议** — 所有内容均为假设推演，仅供探索与反思
4. **不评判选择** — 没有「更好的路」，只有不同的代价

---

## 两种模式

| 模式 | 入口 | 体验 |
|---|---|---|
| 🔄 重启人生 | `/onboarding` | 回到人生起点，在某个锚点处做出不同选择，重走一遍 |
| 🔮 未来推演 | `/future/onboarding` | 从当下的困惑出发，展开几条未来路线，挑一条走到底 |

### 重启人生

1. **信息录入** — 基础信息 + 真实起点描述 + 最多 3 个人生锚点
2. **选择分岔点** — 在哪一年、哪个事件上「重来一次」，并写下当时如果能重来会怎么选
3. **Life DNA** — 7 维深层画像：总结、核心特质、内在驱动、行为模式、成长边界、人格原型、人生母题
4. **人生推演** — 14 个事件；分岔点之前是纯叙事（忠实复现真实人生），分岔点之后每步三选一
5. **人生总结** — 路径 A / 路径 B 等权对比 + 纪录片旁白式回顾 + 数字统计

### 未来推演

1. **现状与困惑** — 你现在在纠结什么（≤100 字，这是整条推演的核心输入）
2. **AI 洞察** — 三路信号：经历信号 / 选择倾向信号 / 现实处境信号
3. **路线展开** — 2–3 条结构上真正不同的路线（不是一条路的三个阶段），每条可溯源到具体信号
4. **未来推演** — 14 个未来事件，沿着选定路线展开
5. **探索回顾** — 身份识别卡、关键节点、终局叙事、数字统计

---

## 设计上的几个硬约束

这些是项目里最花功夫的部分，写在 system prompt 与数据层里：

- **境遇 ≠ 本质** — 不从「学环境设计」推断「热爱美学」，不从「出生地」推断性格。AI 必须先分析用户与自身境遇（专业、职业、收入、出生地）之间的真实关系（和谐 / 冲突 / 中性），再落笔。
- **叙事状态追踪（CANON STATE）** — 每个事件产出 `narrativeState`（谁还在这个人生活里、什么矛盾还没解决），下一个事件必须延续，不允许凭空消失。
- **人物名字硬锁定** — 关键人物一旦命名，跨事件不可改名、不可替换，作为数据字段而非文本建议传入。
- **回响（Echo）** — 用户上次选择带来的直接后果，以【】段落出现在下一事件开头。
- **分岔点穿透** — 分岔点的选择是平行宇宙的原点，必须渗透进每一个后续事件，不能被后续选择轻易覆盖。
- **总结不煽情** — 回顾用观察者视角，禁止天气描写、死亡场景、具体场景细节与「你感到」式第一人称。

---

## 技术栈

| 层 | 选型 |
|---|---|
| 框架 | Next.js 16（App Router） |
| 语言 | TypeScript（strict） |
| 样式 | Tailwind CSS v4 + Base UI 版 shadcn/ui |
| 状态 | Zustand 5（persist） |
| 表单 | react-hook-form + zod |
| AI | DeepSeek（OpenAI 兼容协议，JSON mode） |
| 部署 | Netlify（`@netlify/plugin-nextjs`） |

数据全部存在浏览器 `localStorage`，**没有数据库、没有账号体系、没有埋点**。

---

## 快速开始

需要 Node.js 20+（开发环境使用 Node 24）。

```bash
git clone https://github.com/zfyqq3168220691-star/parallel-life.git
cd parallel-life

npm ci                      # 或 npm install

cp .env.example .env.local  # Windows: copy .env.example .env.local
# 填入你自己的 DEEPSEEK_API_KEY

npm run dev                 # http://localhost:3000
```

### 环境变量

| 变量 | 必填 | 说明 |
|---|---|---|
| `DEEPSEEK_API_KEY` | ✅ | DeepSeek API Key，在 [platform.deepseek.com](https://platform.deepseek.com/api_keys) 创建 |
| `DEEPSEEK_BASE_URL` | ⬜ | 默认 `https://api.deepseek.com`，使用兼容网关时可覆盖 |

> 缺少 Key 时应用不会崩溃，但所有 AI 生成请求会返回 401。

### 其他命令

```bash
npm run build   # 生产构建
npm run start   # 运行生产构建
npm run lint    # ESLint
```

---

## 目录结构

```
app/
├── page.tsx                 首页
├── mode-select/             模式选择
├── onboarding/              重启人生 · 信息录入（背景 / 锚点 / 分岔点）
├── modeling/                Life DNA 画像展示
├── simulation/              重启人生推演
│   ├── _shared/useSimulation.ts   两条产品线共用的推演引擎
│   └── restart-config.ts
├── summary/                 重启人生 · 人生总结
├── future/
│   ├── onboarding/          未来推演 · 现状与困惑
│   ├── insight/             AI 洞察
│   ├── branches/            未来路线
│   ├── simulation/          未来推演
│   └── summary/             探索回顾
├── about|privacy|disclaimer|version|settings|share/
└── api/                     6 条 AI 路由
components/                  ui / home / layout
lib/                         constants（文案）、deepseek（客户端）、utils
types/                       index.ts（核心）、future.ts（未来模块）
stores/                      future-lab-store.ts
```

### API 路由

| 路由 | 作用 |
|---|---|
| `POST /api/generate-life-dna` | 生成 7 维 Life DNA |
| `POST /api/generate-life-event` | 生成人生 / 未来事件（含年龄推算、回响、状态追踪） |
| `POST /api/generate-life-summary` | 重启人生总结 |
| `POST /api/generate-future-insight` | 三路洞察信号 |
| `POST /api/generate-future-branches` | 展开 2–3 条未来路线 |
| `POST /api/generate-future-summary` | 未来探索回顾 |

---

## 数据与隐私

- 所有输入与推演记录仅存放在浏览器 `localStorage`，不上传服务器（本次 AI 请求除外）。
- AI 请求经服务端转发至 DeepSeek，只携带当前生成所需的上下文。
- 无用户账号、无 Cookie 追踪、无第三方分析脚本。
- 首页加载时会清理旧会话数据，每次打开都是干净的起点。
- 清除浏览器数据即彻底删除。

---

## 已知限制 / Roadmap

- [ ] **ReFork 再分叉** — 未来推演中途「重新考虑方向」的交互（类型与 API 字段已预留，UI 未实现）
- [ ] **分享卡片** — 目前总结页仅支持复制文本
- [ ] **云端存储** — 迁移至 Supabase，支持跨设备
- [ ] **多语言** — 目前仅中文
- [ ] **鉴权与限流** — ⚠️ 当前 API 路由无鉴权、无限流、无内容审核

> ⚠️ **部署警告**：本项目当前形态适合本地运行或内网演示。若直接公开部署，任何人都可以调用 `/api/generate-*` 消耗你的 DeepSeek 额度。上线前请自行加上鉴权、限流与内容审核。

---

## 免责声明

本项目生成的全部文字均由 AI 实时生成，不构成任何形式的人生建议、心理咨询、职业规划或决策依据。所有推演结果均为假设性内容，与真实命运无关。使用本项目的任何实际决策由使用者自行负责。

---

## 贡献

欢迎 Issue 与 PR。提交前请确保：

```bash
npm run build   # 必须通过
```

代码中的产品文案集中在 `lib/constants.ts`，AI 人设与输出约束集中在各 `app/api/*/route.ts` 的 system prompt 中——修改 prompt 时请保持「不算命、不预测、不评判」的底线。

## 许可

[MIT](LICENSE) © 2026 Parallel Life
