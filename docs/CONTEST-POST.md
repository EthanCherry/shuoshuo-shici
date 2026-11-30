# 【2026 Qoder 高校创造力大赛 · StudyHack】敢说蹩脚，就改地道：说说拾词把中英夹杂 / 粤语口语还原成自然口语

| 项目 | 内容 |
| --- | --- |
| 参赛赛道 | StudyHack（学习科研） |
| 作品名称 | 说说拾词（说说英语 × 拾词 融合） |
| 作品链接 | https://shuoshuo-shici-vvz7h1hk1z1.qoder.zone （免登录、免密钥） |
| 参赛方式 | 团队 |
| Qoder 账号 | aliyun-1786535750867988（ID：1786535750867988） |
| 天池账号 | aliyun-1786535750867988 |
| 团队名称 / ID | 1401476 |
| 开发工具 | Qoder CN |
| 部署平台 | Qoder Sites |
| 源码 | https://github.com/EthanCherry/shuoshuo-shici （public） |

## 一、自我介绍

Ethan Zhang & Cherry Jane，南方大学电子信息和教育技术硕士生。做过两个原型：AI 英语对话「说说英语」、查词攒词「拾词」。这次用 Qoder 把它们合成一个产品。
团队参赛、全程 vibe coding：成员负责 idea、产品决策与验收，后期粤语把关，Qoder 负责调研、实现、测试与部署。

## 二、作品是什么

一句话：把你不敢开口的话，整理成地道英语 / 粤语；边聊边攒词；记得你们聊过什么；把你的蹩脚原句变成复习考题。

- **整理表达**：容忍中英夹杂、粤语口语，整理成自然口语（粤语带粤拼），你确认后才发送。
- **分层记忆**：今天对话全量 / 跨天压缩 / 提到"昨天、上次"自动回溯 / 谈吐画像逐步更新。
- **错句闭环**：蹩脚原句自动入册，聚成"中式习惯"档案；复习里"错句回放"用你自己的原句出题，答错提前重考。
- 配套：查词（本地 40 万词库）、生活语料库、词卡复习，攒下的词都复习得到。

## 三、为什么做

三个痛点：

1. 中英夹杂、粤语口语——现有工具不认。
2. AI 聊完就忘——练习接不上。
3. 好词散在聊天记录里——攒不下、复习不到；同一个中式错误反复犯。

做法：融合两个原型，加一层会记忆的对话，再加错句闭环——改一次，记住习惯，反复考。
粤语靠 prompt 工程，不训练、不录音。发音评分不造假：跟读只给文字匹配度，音素级评分留占位。
公网版为离线预置语料演示（免密钥，评委点示例即可体验完整流程）；局域网版接 DeepSeek 实时生成，密钥只留服务端。

## 四、怎么用（评委照着 5 步即可体验）

1. 打开作品链接。免登录、免密钥；首屏即对话。
2. 点示例（含"蹩脚英语""普通话→粤语"），或长按说话 / 打字（中英夹杂也行）。
3. 「整理表达」→ 核对（粤语带粤拼、附习惯标签）→ 勾选发送。
4. 看回复，点「＋」攒词；复习页切"错句回放"，用你自己的原句做二选一。
5. 设置 → 记忆面板：今天聊了什么、前几天聊了什么、你的画像；足迹页看"近 7 天中式习惯"。

## 五、用 Qoder 做出来的过程

1. **调研**：粤语 prompt 可行性、赛制、各赛道已发布作品；只借"痛点→机制"思路，不抄代码界面文案。
2. **后端**：Node 原生 http + DeepSeek 代理，限流、输入校验、输出白名单；密钥仅服务端 `.env`，不入库。
3. **界面**：简约风 →「灰石」→ 按我的色卡换沙色；首屏=对话，两个长按按钮（粤语 / 中英夹杂英语）。
4. **记忆**：MemGPT 思路落地四层——今日全量 / 跨天压缩 / 过去回溯 / 画像；跨天压缩与画像也由 DeepSeek 生成（局域网版）；界面明示"记忆用了哪层"。
5. **错句闭环**：整理时产出习惯标签（英：逐字直译/搭配/语序/语气；粤：普通话句式/语气词/字母代字），原句入册、习惯 Top3、二选一测验 + 间隔重排；纯逻辑独立模块便于测试。
6. **测试**：node:test **54 项全过**（接口安全 / 记忆 / 演示引擎 / 错句闭环），日志见仓库 `docs/evidence/tests-54-pass.txt`。
7. **部署**：无 key 演示引擎 + Qoder Sites 公开发布；公网与局域网双链路实测、控制台 0 报错。
8. **开源**：public 仓库 + README + 备份导出/导入；密钥不入库。

我们做了什么（成员）：定首屏与两个长按按钮；定审美与色卡；评分不造假留占位；提记忆四层要求并验收；选赛道、授权公开、把关文案与后期粤语；选定错句闭环方向。

## 六、截图与凭证

作品 8 张（图链指向 public 仓库，发帖可直接显示）：

1. 首屏 + 演示横幅 + 示例
   ![首屏](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/01-home-demo.png)
2. 英语整理确认 + 习惯标签
   ![英语整理确认](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/02-confirm-en.png)
3. 英语回复 + 生词一键攒
   ![英语回复与生词](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/03-reply-vocab-en.png)
4. 粤语确认 + 粤拼 + 习惯标签
   ![粤语确认与粤拼](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/04-confirm-yue-jyutping.png)
5. 英粤连续对话
   ![英粤连续对话](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/05-bilingual-conversation.png)
6. 记忆面板 + 用户画像
   ![记忆面板与画像](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/06-memory-profile.png)
7. 足迹 · 近 7 天中式习惯 Top3
   ![中式习惯档案](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/07-habit-top3.png)
8. 复习 · 错句回放用自己的原句出题
   ![错句回放出题](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/08-review-pair-quiz.png)

过程凭证：

- 测试日志（54 项全过）：https://github.com/EthanCherry/shuoshuo-shici/blob/main/docs/evidence/tests-54-pass.txt
- 提交历史：https://github.com/EthanCherry/shuoshuo-shici/commits/main
- 错句回放答后揭示（习惯 + 解释 + 你的原句 + 重考间隔）：
  ![错句回放揭示](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/09-process-pair-reveal.png)
- GitHub 仓库页（public、README、提交记录）：
  ![GitHub 仓库页](https://raw.githubusercontent.com/EthanCherry/shuoshuo-shici/main/docs/screenshots/10-process-github-repo.png)