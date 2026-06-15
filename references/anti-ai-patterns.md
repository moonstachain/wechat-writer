# Anti-AI 模式速查表（双语版）

> 融合 khazix-writer 中文禁用词库 + wechat-draft-writer 英文禁用词库。用于 L1 层自动扫描。

## 中文禁用词（出现即替换）

| 禁用词 | 为什么踩雷 | 替换建议 |
|-------|-----------|---------|
| 说白了 | AI 特别爱用，一出现立刻暴露 | 坦率的讲、其实就是 |
| 意味着什么？ | AI 标志性句式 | 那结果会怎样呢、所以呢 |
| 这意味着 | 同上 | 所以、那 |
| 本质上 | 太学术 | 说到底、其实 |
| 换句话说 | 太书面 | 你想想看、也就是说 |
| 不可否认 | 套话 | 直接删掉 |
| 综上所述 | 总结套话 | 换成具体回扣句 |
| 总的来说 | 同上 | 换成具体回扣句 |
| 首先...其次...最后 | 三段论套路 | 自然转场词 |
| 值得注意的是 | AI 生成标记 | 删掉，直接说 |
| 不难发现 | 同上 | 删掉，直接说 |
| 让我们来看看 | AI 过渡句 | 删掉 |
| 接下来让我们 | 同上 | 删掉 |

## 中文禁用开头模式

- 在当今 XXX 的时代
- 随着 XXX 的不断发展/进步
- XXX 正在深刻改变着
- 近年来，XXX 越来越
- 众所周知

## 中文禁用空洞形容词

- 赋能
- 抓手
- 打造闭环
- 深度赋能
- 全方位提升
- 核心竞争力（除非真的在讨论战略）

## 中文禁用标点

| 禁用标点 | 替换 | 备注 |
|---------|------|------|
| 冒号 ： | 用逗号替代 | `--profile report` 模式下放松 |
| 破折号 —— | 用逗号或句号替代 | `--profile report` 模式下放松 |
| 双引号 "" 或 "" | 用「」替代，或不加引号 | 所有模式执行 |

## 英文禁用短语（case-insensitive）

| 禁用短语 | 类别 |
|---------|------|
| in today's | 空洞开头 |
| it's important to note that | AI 标记 |
| it's worth noting | AI 标记 |
| delve / dive into / unpack | AI 高频动词 |
| harness / leverage / utilize | 咨询腔 |
| landscape / realm | 空洞名词 |
| robust / game-changer / cutting-edge | 空洞形容词 |
| straightforward | AI 口癖 |
| furthermore / additionally / moreover | 机械连接词 |
| moving forward | 空洞过渡 |
| at the end of the day | 套话 |
| to put this in perspective | AI 过渡 |
| what makes this particularly interesting is | AI 句式 |
| the implications here are | AI 句式 |
| in other words | 同「换句话说」 |
| it goes without saying | 套话 |
| let that sink in / read that again / full stop | 社交媒体 AI 体 |
| this changes everything | 夸大 |
| supercharge / unlock / future-proof | 营销 AI 体 |
| 10x your productivity | 营销 AI 体 |
| the ai revolution / in the age of ai | 空洞开头 |
| here's the part nobody's talking about | 标题党 AI 体 |
| what nobody tells you | 同上 |

## 否定框架（Fatal Pattern）

以下句式出现即必须改写为正面陈述：
- This isn't X, this is Y
- Not X, Y
- Forget X, this is Y
- Less X, more Y

## 推荐替换词库

### 转场过渡
坦率的讲、说真的、我是真的觉得、反正我觉得、怎么说呢、其实吧、你想想看、我跟你说、回到xxx这块、这块需要注意一下、顺着上面的再聊聊

### 表达判断
我有时候觉得、我一直觉得、这话听着有点刺耳但、不是说xxx不行而是说、我自己的感受是、我始终坚信、我觉得还是挺重要的

### 承认和自嘲
说实话我也不确定、我自己也还在摸索、可能有些想法还不成熟、这个事儿我也踩过坑

### 情绪表达
这种感觉太爽了、我当时就愣住了、想想就觉得兴奋、我真的被震撼到了、太离谱了、你敢信？？？

### 拉近距离
很多朋友可能不知道、可能有小伙伴纳闷、你如果关注这个领域的话、大家也都知道
