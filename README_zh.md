# Harness Engineering：缰绳工程学完全指南

> AI编程时代的工程方法论——从CLAUDE.md到完整工程系统

> 📖 **在线网页版阅读（支持目录跳转、章节检索与移动端排版）**：[在 huasheng.ai 免费阅读全书 →](https://www.huasheng.ai/orange-books/harness/?utm_source=github&utm_medium=readme&utm_campaign=harness-engineering-orange-book)

![封面](screenshots/cover-en.png)

## 这本书讲什么

当AI能写代码之后，人的核心能力变成了什么？**设计缰绳的能力。**

Harness是让AI agent与真实世界交互的工具壳层。如果推理模型是大脑，harness就是手和脚。这本书是关于**缰绳工程学（Harness Engineering）**这一新兴工程学科的完整实战指南——如何设计约束、指令、反馈循环、记忆系统和编排层，让AI agent变得可靠。

## 内容结构

| 部分 | 章节 | 你将学到 |
|------|------|----------|
| **起源** | §01-§03 | Harness是什么、六十年简史、三次命名（Prompt → Context → Harness） |
| **框架** | §04-§05 | Harness的五个组件、反直觉的减法哲学 |
| **案例** | §06-§12 | 7个真实案例：OpenAI Codex、Mitchell Hashimoto、Anthropic、Stripe Minions、LangChain、Kent Beck、花叔 |
| **实操** | §13-§17 | 搭建你的第一个Harness：指令层、约束层、能力与记忆层、编排层 |
| **思考** | §18 | 谁来设计下一代缰绳 |

## 核心洞察

- **Agent = Model + Harness** —— LangChain的编码Agent在Terminal Bench 2.0上从Top 30跳到Top 5，模型完全没换
- **犯错就加规则** —— Mitchell Hashimoto的朴素方法：每次agent犯错就永久性防护
- **$9 vs $200** —— Anthropic证明单Agent（$9）产出不可用；三Agent协作（$200）产出完整可用
- **每周1300个PR** —— Stripe Minions的成功首因与AI模型无关，是十多年为人类工程师建设的基础设施
- **少即是多** —— 过度工程化的harness比没有harness更糟。100行CLAUDE.md > 1000行CLAUDE.md

## 下载

| 版本 | 语言 | 文件 |
|------|------|------|
| v260411 | English | [Harness-Engineering-The-Complete-Guide-v260411.pdf](Harness-Engineering-The-Complete-Guide-v260411.pdf) |
| v260411 | **中文** | [Harness-Engineering-v260411-zh.pdf](Harness-Engineering-v260411-zh.pdf) |

> 💡 PDF 文件建议下载后阅读，体验更佳。GitHub 在线预览可能无法完整渲染。

## 关于作者

**花叔** —— AI Native Coder，独立开发者，AI自媒体博主。

- 零代码经验开发**小猫补光灯**（AppStore付费榜Top1，百万用户）
- 《一本书玩转DeepSeek》作者（销量数万册）
- 全平台30万+粉丝
- AI编程橙皮书系列：已出版7本

### 找到我

- X/Twitter: [@AlchainHust](https://x.com/AlchainHust)
- YouTube: [@Alchain](https://www.youtube.com/@Alchain)
- B站: [花叔](https://space.bilibili.com/14097567/)
- 公众号: 花叔
- 小红书: [花叔](https://www.xiaohongshu.com/user/profile/5abc6f17e8ac2b109179dfdf)
- 官网: [huasheng.ai](https://www.huasheng.ai/)

## 橙皮书系列

本书是**AI编程橙皮书系列**第三本：

1. **Claude Code 从入门到精通** —— 实战入门手册
2. **Claude Code 源码解析** —— Anthropic架构设计拆解
3. **Harness Engineering** ← 你在这里
4. **Agent Skills** —— 扩展AI能力
5. **OpenClaw：养一只你自己的AI** —— AI养成指南
6. **Polymarket 指南** —— 预测市场
7. **Gemma 4** ——（写作中）

## 📚 在线阅读（WorkBuddy）

本书已同步到 WorkBuddy 资料库：每章一个网页，也可以直接把链接丢给你的 Agent 当上下文。

https://www.workbuddy.cn/space/d/XaAUeol6AD4lNQqk1NY00W

全部橙皮书入口：https://www.workbuddy.cn/space/d/YcllWXknAUoMk6lFSWdfbI
## 许可

本作品仅供学习交流使用。引用请注明出处。

---

*「不要指望AI自己变聪明，你得给它造缰绳。」*

**花叔的其他作品**：[Bird Album 鸟类图鉴](https://birdalbum.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=footer-harness-engineering-orange-book)，世界上每一种鸟一张插画 · [Sea Album 海洋生物图鉴](https://seaalbum.com/zh/?utm_source=github&utm_medium=readme&utm_campaign=footer-harness-engineering-orange-book)，按颜色和类别认海洋生物 · [全部作品](https://www.huasheng.ai/works/?utm_source=github&utm_medium=readme&utm_campaign=footer-harness-engineering-orange-book)
