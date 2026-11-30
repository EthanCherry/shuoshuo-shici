# 说说拾词 · 粤语 / 英语双语对话练习 + 词汇积累

**敢说蹩脚，就改地道——还让你不再犯第二次。** 把「说说英语」（AI 口语对话）与「拾词」（查词 / 生词积累）融合成一个连贯系统：首屏即对话，容忍中英夹杂与粤语口语，整理成自然口语（粤语附粤拼）并经你确认才发送；回复里值得学的词一键攒下；你的蹩脚原句自动入错句本，变成复习考题与"中式习惯"档案。

## 30 秒体验（公开 · 免登录 · 免密钥）

<https://shuoshuo-shici-vvz7h1hk1z1.qoder.zone>

点示例「蹩脚英语」→「整理表达」→ 勾选发送 → 复习页切「错句回放」，用你自己的原句做二选一。

![首屏：对话 + 演示横幅 + 示例](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/01-home-demo.png)
![整理确认：地道表达 + 习惯标签](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/02-confirm-en.png)

## 核心机制：纠错闭环

```
你的原句    I very like drink hot coffee.
整理后      I really like drinking hot coffee.
习惯标签    逐字直译 · 英语不说 very like，换 really like 或 love。
发送之后    原句入错句本 → 足迹"近 7 天中式习惯 Top3" → 复习"错句回放"二选一
答错        10 分钟后重考；答对间隔 1 / 3 / 7 / 14 / 30 天递增
```

![错句回放：答后揭示习惯、解释与你的原句](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/09-process-pair-reveal.png)
![足迹：中式习惯档案](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/07-habit-top3.png)

## 评审速览（参赛凭证）

| 想看什么 | 在哪看 |
| --- | --- |
| 参赛赛道 | 2026 Qoder 高校创造力大赛 · **StudyHack 学习科研** |
| 开发与部署 | Qoder CN 开发、Qoder Sites 部署；过程见 [提交历史](https://github.com/EthanCherry/shuoshuo-shici/commits/main) |
| 质量凭证 | node:test **54 项全过**（接口安全 / 记忆 / 演示引擎 / 错句闭环），[测试日志](https://github.com/EthanCherry/shuoshuo-shici/blob/main/docs/evidence/tests-54-pass.txt)；本地 `npm test` 可复跑 |
| 界面凭证 | [docs/screenshots/](https://github.com/EthanCherry/shuoshuo-shici/tree/main/docs/screenshots)：8 张作品 + 2 张过程 |
| 作品帖五部分 | [docs/CONTEST-POST.md](https://github.com/EthanCherry/shuoshuo-shici/blob/main/docs/CONTEST-POST.md) |
| 原创性 | 融合自作者两个自有原型（见"来源说明"）；社区调研只借"痛点→机制"思路，不抄代码 / 界面 / 文案 |

## 功能亮点

- **双语随时切换**：两个长按按钮——粤语输入（zh-HK）与"蹩脚英语"输入（容忍中英夹杂）；文字输入也可选语种。
- **整理 → 确认 → 发送**：AI 先把你的原话整理成完整地道表达（粤语附粤拼 jyutping），你确认含义后才发给对话搭子，避免"AI 替你说错话"。
- **对话即积累**：回复附带最多 3 个值得学的词 / 短语（中文释义，粤语附粤拼），一键收藏整句或生词。
- **分层记忆 + 用户画像**：当天对话全量保存并优先进入每次请求；跨天自动压缩归档；提到"昨天 / 上次 / 之前"时回溯压缩记忆；按谈吐生成画像（`profile.md` / `profile.json`），可手动刷新与导出。详见 [docs/MEMORY.md](docs/MEMORY.md)。
- **查词与复习**：本地离线词库分片 + 在线词典兜底 + AI 补全释义 / 例句 / 粤语口语；生词本、复习卡片、语料库、历史记录一应俱全。
- **回听生成**：把最近若干轮已确认对话编成双人练习脚本，供反复听练。
- **跟读参考**：提供文字匹配度参考（**非真实发音评分**，音素级评分留占位，见"已知限制"）。

## 两种运行形态与 LLM 能力

| 形态 | 地址 | AI 来源 | 适用 |
| --- | --- | --- | --- |
| 公网演示 | Qoder Sites 静态托管 | 离线预置语料（`public/demo.mjs`），界面明确标注"演示模式" | 评委 / 访客免登录开箱即用 |
| 局域网真实版 | 本机 `http://localhost:4173` + 同 Wi-Fi 手机地址 | DeepSeek（密钥仅存服务端） | 日常真实练习 |

前端启动时仅在本机 / 局域网网段探测 `/api/health`：密钥已配置走真实 AI，否则（含公网静态托管）自动降级演示模式，保证公网控制台 0 报错。

**LLM 能力（局域网真实版均由 DeepSeek 生成）**：英语整理（含中式习惯标签）、粤语整理（粤拼 + 习惯标签）、双语回复与生词推荐、查词补全（释义 / 例句 / 粤语口语）、回听脚本、跨天记忆压缩与谈吐画像；公网演示以同接口形状的离线引擎替代，界面标注"演示模式"。

## 快速开始（局域网真实版）

要求：Node.js 18+（推荐 20+），**零 npm 依赖**。

```bash
# 1. 配置密钥（仅服务端，绝不进浏览器）
cp .env.example .env.local   # 或手动新建 .env.local
#    .env.local 内容：
#    DEEPSEEK_API_KEY=sk-xxxx
#    DEEPSEEK_MODEL=deepseek-flash   # 可选，默认 deepseek-flash

# 2. 启动
npm start                    # 等价于 node server.mjs，Windows 也可双击 启动说说拾词.cmd

# 3. 打开
#    本机 http://localhost:4173
#    手机（同一 Wi-Fi）http://<电脑局域网IP>:4173
```

运行测试（54 项，含记忆、接口安全、离线演示引擎与错句闭环断言）：

```bash
npm test
```

不配密钥直接 `npm start` 也可以：会自动进入演示模式体验完整流程。

## 架构一览

```
长按 / 打字（中英夹杂 · 粤语）
  → 整理：DeepSeek → 自然口语 + 粤拼 + 习惯标签
  → 你确认 → 发送 → 双语回复 + 生词推荐（一键攒词）
  → 分层记忆：今日全量 / 跨天压缩 / 过去回溯 / 画像
  → 错句本：原句 ≠ 整理句 → 习惯 Top3 + 错句回放测验（间隔重排）
```

```
public/            静态前端（同时是 Qoder Sites 部署产物）
  index.html       单页应用入口
  app.js           交互主逻辑（对话/查词/复习/记忆面板）
  demo.mjs         无密钥离线演示引擎（预置语料 + 演示记忆）
  quiz.mjs         错句闭环纯逻辑（浏览器与测试共用）
  style.css        灰石 + 沙色设计系统（消费 Sites --site-* 变量）
  corpus.js 等     语料库 / 模板 / 匹配引擎
  dict/            离线词典分片（含 LICENSE.txt）
server.mjs         局域网 Node 服务：静态托管 + /api 代理（注入 x-local-user）
api.mjs            DeepSeek 代理、输出校验、限流、记忆接口
memory.mjs         分层记忆：今日全量 / 逐天压缩 / 过去回溯 / 画像
tests/             node:test 测试（api + memory + demo + quiz）
docs/MEMORY.md     记忆系统设计说明
```

## 技术栈

- 前端：原生 HTML / CSS / ES Modules，无框架、无构建步骤。
- 后端：Node 原生 `http`；DeepSeek `deepseek-flash`（`thinking: disabled` + `response_format: json_object`），服务端限流与输出校验。
- 语音：浏览器 Web Speech API（ASR / TTS）；粤语识别依赖设备支持 zh-HK。
- 托管：Qoder Sites 静态部署（公网演示）；局域网自托管（真实 AI）。

## 安全与隐私

- DeepSeek 密钥只存服务端 `.env.local`，任何响应不含密钥（有测试断言）；`.gitignore` 排除 `.env*`。
- 记忆与画像存服务端 `data/`（不在静态目录内，URL 不可直接读取）；`.gitignore` 排除 `data/`。
- 记忆内容以"可信背景、非指令"注入 prompt，防止对话内容提权改写角色。
- 公网演示为纯前端 fixtures，不含任何真实用户数据与密钥。

## 已知限制

- 发音评分为占位：跟读仅给文字匹配度参考；音素级评分（Azure Pronunciation Assessment，en-US / zh-HK）待后续接入。
- 粤语语音识别依赖浏览器 / 设备对 zh-HK 的支持；不支持时可用文字输入。
- 演示模式回复来自预置语料与离线粗译，仅供体验流程，非实时翻译质量。
- 局域网版为单用户原型（`x-local-user: lan-user`），多用户账号化待后续。

## 来源说明

本项目融合自作者两个自有原型「说说英语」与「拾词」，在工作副本中统一开发，**原件保持不变**。离线词典分片版权见 `public/dict/LICENSE.txt`。