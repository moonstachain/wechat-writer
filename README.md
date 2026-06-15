# wechat-writer

公众号长文写作 Skill（Claude Code / Claude Agent Skill 格式）。

把散乱素材（产品 brief、新闻链接、语音转文字、零散想法）写成一篇「像活人在认真聊一件打动他的事」的公众号长文。核心不是堆词藻，而是一套**可执行的工序 + 机器可扫描的 Anti-AI 硬约束**。

## 特性

- **Style DNA 可插拔**：风格内核是独立文件，可替换适配不同作者。内置两套：
  - `style-dna-khazix.md` —— 数字生命卡兹克风格（AI / 科技类，默认）
  - `style-dna-yuqiu.md` —— 星球研究所风格（地理科普 / 史诗感）
- **五种文章原型**：调查实验 / 产品体验 / 现象解读 / 工具分享 / 方法论分享，各有写法重心
- **20 条写作技巧**：节奏感、知识随手掏、人物画像法、回环呼应、升番逻辑……
- **双语 Anti-AI 词库**：中英文禁用词 / 禁用标点 / 否定框架（Fatal Pattern）自动扫描
- **HKR 选题质检**：动笔前过 Happy / Knowledge / Resonance 三连闸门
- **质检闭环**：写完调用 `content-quality-gate` 跑 L1–L4 四层质检（可选）

## 结构

```
SKILL.md                          主工序（七步）+ 风格内核 + 绝对禁区 + Profile 模式
references/
  anti-ai-patterns.md             双语 Anti-AI 词库（L1 自动扫描表）
  content-methodology.md          选题交集模型 / 内容节奏 / 创意案例工作法
  style-dna-khazix.md             Style DNA：数字生命卡兹克（默认）
  style-dna-yuqiu.md              Style DNA：星球研究所（可挂载）
  style-examples.md               好 / 坏对比示例库（few-shot 锚）
```

## 安装

放进 Claude Code 的 skills 目录即可：

```bash
git clone https://github.com/moonstachain/wechat-writer.git ~/.claude/skills/wechat-writer
```

然后在对话里说「写文章 / 帮我写 / 按我的风格写 / 出稿」即可触发。

## 用法

```
# 默认（公众号长文，卡兹克风格）
帮我写一篇关于 XXX 的公众号文章

# 指定 Profile
--profile report    研究报告 / 白皮书（标点放松、允许小标题）
--profile tutorial  教程 / 方法论（数字编号）
--profile short     短文 / 快评（1000-2000 字）

# 换风格
用 style-dna-yuqiu 的风格写
```

## 致谢与来源

本 skill 蒸馏整合自两个上游：

- **内容方法论深度** —— [KKKKhazix/khazix-skills](https://github.com/KKKKhazix/khazix-skills) 的 `khazix-writer`（20+ 写作技巧、五种原型、示例驱动方法论、中文 Anti-AI 词库）
- **可插拔架构** —— yuanli-os 的 `wechat-draft-writer`（Style DNA 体系、模块化工作流、英文 Anti-AI 词库）

两套 Style DNA（卡兹克 / 星球研究所）是对相应作者**公开发表内容**的分析性风格画像（distilled style profile），不含其原文，仅编码可执行的文体模式。

## License

[MIT](LICENSE)
