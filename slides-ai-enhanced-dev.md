---
theme: seriph
title: 用 AI 提效：程序员的日常工作流
info: |
  ## AI 与 LLM 系列分享 · 第 1 讲

  认知建立：提示词、上下文、RAG、Agent

  方法掌握：写代码、查 bug、写文档、梳理方案
class: text-center
transition: slide-left
duration: 50min
layout: cover
---

# 用 AI 提效

## 程序员的日常工作流

<div class="abs-br m-6 text-sm opacity-60">
  AI 与 LLM 系列分享 · 第 1 讲
</div>

<!--
开场 1 分钟。不要念标题，直接抛问题。
-->

---

# 先问三个问题

<div class="mt-8 grid gap-6 text-lg">

<div>
<b>1. 你今天写的第一行代码，有多少是"想"出来的，有多少是"敲"出来的？</b>
<div class="text-sm opacity-70 mt-2">敲键盘这件事，价值密度最低。</div>
</div>

<div v-click>
<b>2. 你花在"读代码、看日志、翻文档"的时间，占一天多少？</b>
<div class="text-sm opacity-70 mt-2">很多人是 40% 以上——这恰恰是 AI 最擅长的地方。</div>
</div>

<div v-click>
<b>3. 你上一次用 AI 帮忙，是因为真的省了时间，还是因为"试一下"？</b>
<div class="text-sm opacity-70 mt-2">省时间需要方法，不是需要运气。</div>
</div>

</div>

<!--
互动环节，举手示意即可，不用点名回答。目的：让大家意识到时间分布，为后面的场景排序铺垫。
-->

---

# 今天讲什么，不讲什么

<div grid="~ cols-2 gap-8">

<div>

### 讲

- 四个基础概念，建立**能解释得通**的认知
- 四个日常场景，给出**能照抄**的做法
- 哪些地方提效明显，哪些地方别指望
- 团队从哪个环节开始最稳

</div>

<div>

### 不讲

- 模型内部结构、训练方法、数学推导
- 特定产品种草与对比评测
- 「一句话提示词让效率翻十倍」这类技巧
- 完全自动写完整系统（目前还不现实）

</div>

</div>

<!--
强调"能解释得通"：听完你应该能给别人解释为什么它会编、为什么会失忆。
-->

---

# 议程

<div class="grid gap-3 mt-6 text-lg">

<div class="flex items-baseline gap-4">
<span class="opacity-40">01</span>
<div><b>认知建立</b>：提示词、上下文、RAG、Agent<div class="text-sm opacity-70">为什么它有时候很聪明，有时候很离谱</div></div>
</div>

<div class="flex items-baseline gap-4">
<span class="opacity-40">02</span>
<div><b>方法掌握</b>：写代码、查 bug、写文档、梳理方案<div class="text-sm opacity-70">每个场景的具体做法与提示词模板</div></div>
</div>

<div class="flex items-baseline gap-4">
<span class="opacity-40">03</span>
<div><b>落地要点</b>：验证闭环、安全边界、常见坑<div class="text-sm opacity-70">怎么让提效真实发生，而不是感觉发生了</div></div>
</div>

</div>

<!--
报时：认知部分 20 分钟，方法部分 25 分钟，最后 10 分钟落地与问答。
-->

---
layout: section
---

# 01 认知建立

## 四个词，解释清楚它的行为

<!--
这一部分的目标不是让你会用，而是让你能预测它会怎么错。
-->

---

# 先建立一个比喻

<div class="text-lg mt-4">

给它一个身份：**一个读过互联网上几乎所有公开代码的实习生**。

</div>

<div class="grid gap-4 mt-6">

<div class="p-4 border border-white/15 rounded">
<b>知识面广</b>　见过大量写法、框架、报错与解决方案。
</div>

<div v-click class="p-4 border border-white/15 rounded">
<b>不了解你的项目</b>　它不知道你们的约定、历史包袱、为什么这么写。
</div>

<div v-click class="p-4 border border-white/15 rounded">
<b>很快，但会自信地说错</b>　不会说「我不确定」，而是给你一段看起来对的代码。
</div>

</div>

<div v-click class="mt-6 text-sm opacity-70">
所以：需求要说清（因为它不了解背景），产出要验证（因为它不承担后果）。
</div>

<!--
这个比喻是全场的地基。后面每个场景的"为什么这么做"都能回到这三条。
-->

---

# 它到底在做什么

<div grid="~ cols-2 gap-10">

<div class="text-lg">

本质只有一件事：

> 根据前面的文字，预测下一个最可能出现的**片段**。

「回答问题」「写代码」「翻译」都是这件事的不同表现。

</div>

<div class="text-sm">

**由此推出的三个结论：**

1. 它在**续写**，不是在**查询**——所以没有"检索一下有没有这回事"这一步。
2. 续写得像，不代表内容真。流畅与正确是两件事。
3. 它不知道"自己不知道"，除非你要求它说明把握程度，或用外部结果兜底。

</div>

</div>

<!--
不要展开 transformer。只强调"续写"这个词，后面讲幻觉时直接复用。
-->

---

# token：模型眼里的世界是切片

<div class="mt-4 text-lg">
它不读字符，读的是 <b>token</b>——把文本切成的小片段。
</div>

<div grid="~ cols-2 gap-8 mt-6">

<div>

```text
"useEffect"   ->  use + Effect        (2)
"用户登录接口"  ->  用户 + 登录 + 接口   (约 3-6)
"Authentication" -> Auth + ent + ication (?)
```

<div class="text-sm opacity-70 mt-3">
切片规则由模型自带，你无法精确控制，不同模型也不一样。
</div>

</div>

<div class="text-sm">

**这件事影响你三件事：**

| 现象 | 原因 |
| --- | --- |
| 一次能处理的代码有限 | 上限按 token 算，不按行算 |
| 长文件被截断、结尾被忽略 | 超出窗口的部分压根没进去 |
| 中文比英文"更占地方" | 同样意思，中文常占更多 token |

</div>

</div>

<!--
不必给精确换算比例，说"数量级"即可：几百行代码就是几千 token。
-->

---

# 上下文窗口：它只有"这一屏"

<div class="text-lg mt-2">

模型**没有记忆**。每次生成，它能看到的只有这次对话里被放进去的全部内容——这个容量叫**上下文窗口**。

</div>

<div class="mt-6 p-5 border border-white/15 rounded">

**类比：一张桌子。**

- 桌上摊开的资料，它全都能看——但只看得到桌上这些。
- 桌子大小固定。资料放满了，最早的会被挤下去。
- 你昨天跟它聊的内容不在桌上。**新开一次对话，等于换一张空桌子。**

</div>

<div class="mt-6 text-sm opacity-70">
所谓"聊久了它就忘了"，不是它记性差，是你早先的话被挤出了这张桌子。
</div>

<!--
现场可演示：同一个问题，先给 5 个文件再问，和直接问，结果差别。
-->

---

# 上下文是稀缺资源

<div class="text-lg mt-2">既然只有一屏，放什么就决定了回答质量。</div>

| 该放 | 可以放 | 别放 |
| --- | --- | --- |
| 直接相关的文件 | 相邻模块的接口签名 | 整个仓库全量丢进去 |
| 报错的完整堆栈 | 相关日志片段 | 与问题无关的聊天记录 |
| 团队的约定（目录结构、命名、技术栈） | 类似实现的历史代码 | 大段用不上的配置文件 |
| 你的验收标准 | 参考资料链接 | 密钥、用户数据、未公开信息 |

<div class="mt-4 text-sm opacity-70">
判断标准只有一句：<b>这段内容如果我不给它，它会不会答错？</b>不会，就别放。
</div>

<!--
这页是"上下文"从概念变成操作的关键。后面写代码/查 bug 都会回来引用这一页。
-->

---

# 提示词：不是咒语，是需求说明

<div class="text-lg mt-2">
提示词就是你交给这个实习生的<b>任务单</b>。任务单写得含糊，返工就是必然。
</div>

<div grid="~ cols-2 gap-8 mt-6 text-sm">

<div>

**一张合格的任务单有四块：**

- **背景**：项目是什么、技术栈、已经试过什么
- **目标**：要达成什么，可衡量的结果
- **约束**：不能改什么、必须遵守什么
- **验收**：怎样算完成，怎么验证

</div>

<div class="p-4 border border-white/15 rounded">

写之前自检一句：

> 如果这段需求交给一个新来的同事，他能不能不问问题就动手？

不能，就补信息。

</div>

</div>

<!--
打破"提示词是玄学"的印象：它就是需求表达能力的迁移。
-->

---

# 同一个需求，两种写法

<div grid="~ cols-2 gap-6 text-sm">

<div>

<div class="opacity-60 mb-2">含糊版</div>

```text
帮我优化一下这个接口的性能
```

<div class="mt-4 text-xs opacity-70">
它只能猜：优化什么？能改结构吗？能加缓存吗？要多少才算好？——于是给你一段泛泛的建议。
</div>

</div>

<div>

<div class="opacity-60 mb-2">可执行版</div>

```text
目标：这个接口 P99 从 800ms 降到 200ms 以内
现状：handler 和它调用的两个 service 如下（附代码）
约束：
- 对外 API 签名不能变
- 可以加缓存，但必须主动失效
- 技术栈 TS + Fastify，不引入新框架
验收：给出改动后代码 + 性能假设 + 如何验证
```

</div>

</div>

<div class="mt-4 text-sm opacity-70">
差别不在"话术"，在于<b>你把多少不确定性留给了它</b>。
</div>

<!--
重点：可执行版的每一行都消掉一个可能的误解。这可以直接作为团队模板。
-->

---

# 三个立刻能用的小技巧

<div class="grid gap-4 mt-6">

<div class="p-4 border border-white/15 rounded">
<b>1. 给例子，而不只是给描述</b>
<div class="text-sm opacity-70 mt-2">
「按这个文件的风格写」比「按团队规范写」有效得多。一个输入输出示例，胜过三段形容词。
</div>
</div>

<div class="p-4 border border-white/15 rounded">
<b>2. 让它先提问，再动手</b>
<div class="text-sm opacity-70 mt-2">
「在开始之前，列出你需要我补充的信息」。一句就能换掉十次返工。
</div>
</div>

<div class="p-4 border border-white/15 rounded">
<b>3. 指定输出形态</b>
<div class="text-sm opacity-70 mt-2">
要表格、要分点、要只给 diff、要带文件路径和行号——说清楚，省掉你二次整理的时间。
</div>
</div>

</div>

<!--
第 2 条是全场性价比最高的一句，务必让大家记下来。
-->

---

# RAG：把资料递到它眼前

<div class="text-lg mt-2">

它不知道你们公司的内部规范、私有代码库、上周的会议结论——**因为这些没在训练数据里，也不在这张桌子上**。

</div>

<div class="mt-6 p-5 border border-white/15 rounded">

**RAG（检索增强生成）做的就是三步：**

1. **检索**：先去你的资料库里找出最相关的几段
2. **拼接**：把这些片段塞进上下文窗口
3. **生成**：基于「问题 + 检索到的资料」来回答，并尽量标明出处

</div>

<div class="mt-4 text-sm opacity-70">
本质是把「靠记忆答」换成「查资料答」。它不是新模型，是给模型配了一个书架。
</div>

<!--
讲完这页要补一句：你日常用的编码助手，打开项目时其实已经在做代码检索了。
-->

---

# RAG 在你日常里的样子

<div class="grid gap-3 mt-4 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>代码库检索</b>　你问「这个参数在哪里被改过」，它先去搜代码，再回答——所以能给出文件和行号。
</div>

<div class="p-4 border border-white/15 rounded">
<b>文档问答</b>　把内部规范、设计文档接入后，「我们错误码怎么定义」这类问题不用再问人。
</div>

<div class="p-4 border border-white/15 rounded">
<b>相似问题召回</b>　接入历史 issue 与工单，同一个坑第二次出现时，它能直接给出当时的结论。
</div>

</div>

<div class="mt-4 text-sm opacity-70">
判断有没有用上检索，看一个信号：<b>它有没有引用具体文件、链接或片段</b>。没有引用却答得很具体的，要警惕。
</div>

<!--
这页把抽象概念落到"你手上工具已经在做的事"，降低理解成本。
-->

---

# Agent：从"回答"到"完成任务"

<div class="text-lg mt-2">

普通对话是**一问一答**。Agent 多了一件事：**能调用工具，并根据结果决定下一步**。

</div>

```mermaid {scale: 0.85}
graph LR
  G["目标"] --> T["思考：下一步做什么"]
  T -->|选择工具| A["执行：读文件 / 跑测试 / 搜代码 / 改代码"]
  A -->|返回结果| T
  T -->|判断完成| O["输出结果"]
```

<div class="mt-2 text-sm opacity-70">
关键差别：结果会回到上下文里，成为下一轮的输入。所以它能自己发现"测试挂了"，然后接着修。
</div>

<!--
强调"循环"这个词：一次能做完的事才是 Agent，做不完就不是。
-->

---

# 自主性的四个档位

<div class="text-sm mt-2">风险与收益都随档位上升。理解档位，才知道什么时候该收紧。</div>

| 档位 | 它能做什么 | 典型风险 | 你的角色 |
| --- | --- | --- | --- |
| 补全 | 按你正在写的代码续写几行 | 几乎无 | 直接采纳或忽略 |
| 问答 | 解释代码、给方案、给片段 | 答案对但上下文不匹配 | 判断、复制、调整 |
| 单步工具 | 读文件、跑命令、按指令改一处 | 改错位置、跑错命令 | 下达明确任务 |
| 多步自主 | 自己规划、连续执行、自我检查 | 方向跑偏、越改越乱 | 定目标、设边界、验结果 |

<div class="mt-4 text-sm opacity-70">
档位越高，<b>任务描述的要求越高，验收的要求也越高</b>。不要用低档位的随意去开高档位的任务。
</div>

<!--
可以问一句：大家平时用的是哪一档？多数人停在"问答"，那是收益最低的用法之一。
-->

---

# 四个概念如何串起来

```mermaid {scale: 0.8}
graph LR
  P["提示词<br/>你怎么表达"] --> C["上下文窗口<br/>它能看见什么"]
  R["RAG<br/>外部资料补给"] --> C
  C --> M["模型生成"]
  M --> AG["Agent 工具调用<br/>能动手"]
  AG -->|结果回填| C
```

<div class="mt-2 text-sm">

- **提示词**决定表达，**上下文**决定视野，**RAG** 负责补给，**Agent** 负责动手。
- 效果不好时，按这个顺序查：说清楚了吗 → 该给的资料给了吗 → 任务需要它动手吗。

</div>

<!--
这页是认知部分的收束，也是一张排障顺序表。之后每次"它不好用"，都回到这三个问题。
-->

---

# 能力边界：别指望它做这些

<div grid="~ cols-2 gap-8 text-sm">

<div>

**它很强**

- 见过的写法、常见报错、标准库用法
- 把一段代码讲成人话，或反过来说
- 在明确约束下做机械式改造
- 生成结构化的清单、表格、测试用例

</div>

<div>

**它不可靠**

- 你们系统的隐性知识（为什么这里要 sleep）
- 需要真实环境验证的结论（性能、并发、线上行为）
- 模糊需求的最终决策
- 从未公开过的新 API（会一本正经地编）

</div>

</div>

<div class="mt-6 text-sm opacity-70">
一个判断口诀：<b>能靠公开知识解决的，放心交给它；依赖你们内部事实的，先给事实。</b>
</div>

<!--
"编造没见过的 API"这一条，让有经验的同学点头，给新手预警。
-->

---

# 幻觉：它不知道"不知道"

<div class="text-lg mt-2">
回到那句话：它在<b>续写</b>。续写得通顺和内容正确，是两条独立的曲线。
</div>

<div grid="~ cols-2 gap-8 mt-6 text-sm">

<div>

**常见表现形式**

- 编造不存在的函数、参数、配置项
- 引用一个看起来很像、但打不开的文档
- 把你的代码「补全」成它熟悉的写法
- 版本差异说反：新版本特性当成旧版本

</div>

<div>

**四个压低风险的做法**

1. 要求给出来源：文件路径、行号、链接
2. 要求标注不确定：「不确定的地方明确说」
3. 用外部结果兜底：编译、测试、运行
4. 关键结论自己复核一遍

</div>

</div>

<!--
不要只说"AI 会幻觉"，要给出可操作的四个动作。
-->

---
layout: section
---

# 02 方法掌握

## 四个场景，四种用法

<!--
进入方法部分。提醒：接下来每页都可以直接照抄。
-->

---

# 总原则：把它当同事，不是当搜索引擎

<div class="grid gap-4 mt-6">

<div class="p-4 border border-white/15 rounded">
<b>搜索引擎</b>：你给关键词，它给链接，你自己判断。
</div>

<div class="p-4 border border-white/15 rounded">
<b>同事</b>：你给背景和目标，他给方案和产出，<b>你 review 并对结果负责</b>。
</div>

</div>

<div class="mt-6 text-sm">

这条原则推出三个习惯：

- **交代背景**：不给背景，它只能按"互联网平均水平"作答
- **小步走**：一次一件事，做完验证再继续
- **自己收尾**：它给你的永远是草稿，署名的是你

</div>

<!--
全场的方法论就这一页。后面四个场景都是这条原则的展开。
-->

---

# 场景一：写代码

<div class="text-lg mt-2">
写代码不是"让它写"，而是<b>把任务拆到它能一次做对的粒度</b>。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>1. 先让它读懂</b>　把相关文件、接口定义、目录约定给它，让它先复述一遍现状。复述错了，说明你给得不够。
</div>

<div class="p-4 border border-white/15 rounded">
<b>2. 先要方案，再要代码</b>　「先给实现思路和函数签名，不要写完整代码」。改方案比改代码便宜得多。
</div>

<div class="p-4 border border-white/15 rounded">
<b>3. 一次一个函数 / 一个文件</b>　粒度越大，它越容易自由发挥；粒度越小，你越容易 review。
</div>

<div class="p-4 border border-white/15 rounded">
<b>4. 顺着现有代码写</b>　指定「参照 xxx.ts 的写法」，比描述规范更有效。
</div>

</div>

<!--
第 2 条是最容易被跳过、也最省钱的一条。
-->

---

# 写代码：把需求说成可验收的样子

<div grid="~ cols-2 gap-6 text-sm">

<div>

<div class="opacity-60 mb-2">不知道从哪下手</div>

```text
帮我把用户模块改成支持多租户
```

</div>

<div>

<div class="opacity-60 mb-2">有明确边界</div>

```text
在现有 user 模块上加多租户支持。
现状：user 表无 tenant 字段，查询都走
      db.user.find*，中间件在 src/mw/auth.ts
要求：
- 只改 user 模块与 auth 中间件，其他模块不动
- tenant 从 JWT 取，缺失时直接 401
- 查询层统一加过滤，不允许各调用点自己写
先给我：改动点清单 + 涉及文件 + 迁移 SQL，
不要直接改代码
```

</div>

</div>

<div class="mt-3 text-sm opacity-70">
输出「改动点清单」这一步，是让它和你对齐认知，也是你自己发现遗漏的机会。
</div>

<!--
对比两版：右边每一行都在缩小它瞎猜的空间。
-->

---

# 写代码：测试先行

<div class="text-lg mt-2">
最划算的用法，是让它<b>先写测试</b>。
</div>

<div grid="~ cols-2 gap-8 mt-6 text-sm">

<div>

**为什么测试先行更有效**

- 测试是**可执行的验收标准**，对错由运行结果决定
- 逼你把边界条件说清楚，需求自然变清晰
- 实现改错了，测试会当场报出来
- 回归保护：后续重构敢动手

</div>

<div>

**怎么说**

```text
这是函数的签名和业务规则（附代码）。
先写单元测试，覆盖：
- 正常路径 2 个
- 边界值：空数组、单元素、超长输入
- 异常路径：参数非法、依赖超时
测试要能跑起来，用现有 vitest 配置。
先不要写实现。
```

</div>

</div>

<!--
如果团队测试覆盖差，这是最容易看到效果的一步。
-->

---

# 写代码：读懂陌生代码

<div class="text-lg mt-2">
接手别人的代码，比写新代码更费时间——这件事它可以做得很好。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>要调用链</b>　「从这个接口入口开始，列出调用链路，标注每个函数在哪个文件第几行」
</div>

<div class="p-4 border border-white/15 rounded">
<b>要数据流</b>　「这个字段从哪来、经过哪些转换、最终存到哪张表」
</div>

<div class="p-4 border border-white/15 rounded">
<b>要改动影响面</b>　「如果我改这个函数的返回结构，哪些地方会受影响」
</div>

<div class="p-4 border border-white/15 rounded">
<b>要"为什么"</b>　注意：它不知道历史决策，这一问要标注「根据代码推测，可能存在历史原因」
</div>

</div>

<!--
强调第 4 条的限制：能推测，不能替代问人。这是准确性的分界线。
-->

---

# 写代码：让 review 变成两道关

<div grid="~ cols-2 gap-8 text-sm">

<div>

**第一道：它自查**

```text
以严格的 code review 视角检查这个 diff：
1. 边界条件是否有遗漏
2. 错误处理是否覆盖失败路径
3. 是否有并发/事务问题
4. 命名与现有代码是否一致
只列出问题，不要改代码。
```

</div>

<div>

**第二道：你 review**

- 它说没问题 ≠ 没问题，但能帮你抓低级错误
- 重点看：错误处理、边界、与现有约定的一致性
- 关注它「没提」的地方，往往是盲区

</div>

</div>

<div class="mt-4 text-sm opacity-70">
自查的价值不在于它一定对，而在于<b>它不知道累</b>——第 20 个文件也愿意认真看一遍。
</div>

<!--
提醒：diff 太大就别让它 review，先拆小。上下文放不下会给出假结论。
-->

---

# 场景二：查 bug

<div class="text-lg mt-2">
查 bug 是 AI 提效最明显的场景之一，前提是<b>你给的信息够它推理</b>。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>它需要什么</b>　完整堆栈（不是最后一行）、复现步骤与频率、相关代码、环境与版本、你已经排除了什么
</div>

<div class="p-4 border border-white/15 rounded">
<b>它不擅长什么</b>　只能靠线上环境验证的问题、依赖时序的偶发问题、需要看监控面板的判断
</div>

</div>

<div class="mt-4 text-sm opacity-70">
一个反直觉的点：<b>告诉它你试过什么、排除了什么</b>，比多贴一百行代码有用。
</div>

<!--
"已排除什么"这条很多人不给，导致 AI 反复建议你已经试过的方案。
-->

---

# 查 bug：要假设，不要答案

<div class="text-lg mt-2">
直接问「为什么报错」，它容易给出一个听起来合理的错误结论。<b>要假设清单</b>更可靠。
</div>

```text
现象：线上偶发 500，日志如下（完整堆栈）
复现：约 200 次请求出现 1 次，本地压测 5 分钟可复现 1 次
环境：Node 20 / Postgres 16 / K8s 双副本
已排除：数据库连接池耗尽、超时配置、单副本特有问题
相关代码：<贴 handler 与 db 封装>

要求：
1. 给出 3 个最可能的根因假设，按可能性排序，并说明各自的判断依据
2. 每个假设给出 5 分钟内可完成的验证方法
3. 现在不要改代码
```

<div class="mt-3 text-sm opacity-70">
「先不要改代码」很关键：一旦它开始写修复，就会倾向于为自己的假设辩护。
</div>

<!--
这页是查 bug 的核心方法：把"求答案"改成"求可验证的假设"。
-->

---

# 查 bug：缩小范围比猜原因更快

<div grid="~ cols-2 gap-8 text-sm">

<div>

**让它设计实验**

```text
不要猜原因。请设计一组排查实验：
每一步只验证一个变量，
并说明：预期结果 / 若不符合说明什么。
从最可能出问题的那一层开始。
```

</div>

<div>

**你自己补充的两件事**

- **最小复现**：能稳定复现的问题，才有确定的修复
- **二分**：把变量一半一半地砍掉，比逐行读代码快

</div>

</div>

<div class="mt-4 text-sm opacity-70">
偶发问题的关键是把它变成必现问题。AI 擅长帮你列举"可能影响结果的变量"，但验证还得靠跑。
</div>

<!--
可以举一个真实例子：日志级别、并发顺序、时钟——列出来往往能提醒你漏了哪一类。
-->

---

# 查 bug：不要直接接受修复

<div class="text-lg mt-2">
它给你一段修复代码，看起来对，其实可能只是<b>把报错藏起来了</b>。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>问它</b>　「这个修复针对的是哪个根因？如果根因是 X，这个改动为什么有效？」
</div>

<div class="p-4 border border-white/15 rounded">
<b>问它</b>　「这个改动可能引入什么新问题？哪些场景会受影响？」
</div>

<div class="p-4 border border-white/15 rounded">
<b>自己验</b>　原来能复现的用例还复现吗？加个回归测试。异常被吞掉了吗？
</div>

</div>

<div class="mt-4 text-sm opacity-70">
一个高频陷阱：把异常捕获后什么都不做——报错消失了，问题还在。
</div>

<!--
这页专门防"看起来修好了"。可以现场问：谁遇到过改完不报错但问题还在的情况？
-->

---

# 场景三：写文档

<div class="text-lg mt-2">
写文档的痛点是"动手"，而 AI 最不缺的就是动手。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>从代码生成</b>　「为这个模块生成 README：职责、对外接口、配置项、本地启动方式」
</div>

<div class="p-4 border border-white/15 rounded">
<b>从 diff 生成</b>　「根据这个 diff 写 PR 描述：做了什么、为什么、影响范围、如何回滚、如何验证」
</div>

<div class="p-4 border border-white/15 rounded">
<b>把口头结论落成文字</b>　「把刚才讨论的取舍整理成 ADR：背景、候选方案、决策、后果」
</div>

</div>

<div class="mt-4 text-sm opacity-70">
原则：<b>它负责生成，你负责校正</b>。文档里的事实性描述必须你过一遍，尤其是行为与边界。
</div>

<!--
ADR（架构决策记录）对团队价值很高，但没人愿意写——这正好是它的强项。
-->

---

# 写文档：让它写出"有人愿意读"的版本

<div grid="~ cols-2 gap-6 text-sm">

<div>

<div class="opacity-60 mb-2">没人看</div>

```text
本文档介绍了用户服务模块。
用户服务模块提供了用户相关的
一系列接口，包括增删改查……
```

</div>

<div>

<div class="opacity-60 mb-2">能用</div>

```text
# 用户服务

## 这个模块解决什么问题
统一处理多租户下的用户数据隔离。

## 什么时候需要改它
新增用户属性、调整权限粒度时。

## 对外接口
| 方法 | 路径 | 权限 |
|------|------|------|
| ...  | ...  | ...  |

## 容易踩的坑
- tenant 缺失时抛 401 而非 403
```

</div>

</div>

<div class="mt-3 text-sm opacity-70">
给它读者和目的：「给三个月后要接手的同事看」，比「写个文档」有效得多。
</div>

<!--
文档质量取决于你给的读者设定，这条可以迁移到所有写作类任务。
-->

---

# 场景四：梳理方案

<div class="text-lg mt-2">
这是被低估最严重的场景。写代码之前的那一步，往往省钱最多。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>第一步永远是：让它先提问</b>　「根据我的描述，列出你需要澄清的问题，先不要给方案」
</div>

<div class="p-4 border border-white/15 rounded">
<b>第二步：要对比，不要推荐</b>　「给对比表，不要直接推荐一个」
</div>

<div class="p-4 border border-white/15 rounded">
<b>第三步：要失败路径</b>　「这个方案在什么情况下会崩？怎么发现、怎么兜底」
</div>

</div>

<div class="mt-4 text-sm opacity-70">
它的价值不在"给出正确答案"，而在<b>帮你把没想到的问题列全</b>。
</div>

<!--
强调：你才是决策者。它负责穷举，你负责取舍。
-->

---

# 梳理方案：一次完整的对话

```text
背景：现有单体服务要加异步任务能力，日均 20 万任务，
      延迟要求 1 分钟内，团队 4 人，运维 1 人。
候选：DB 轮询 / Redis Stream / 引入消息队列
要求：
1. 先向我提 5 个你最需要澄清的问题
2. 再给对比表，维度：复杂度、运维成本、可靠性、
   扩展性、迁移成本、团队上手难度
3. 指出每个方案最可能失败的位置
4. 不要给最终推荐
```

<div class="mt-3 text-sm opacity-70">
注意最后一句：<b>不要给推荐</b>。它一旦推荐，后面的分析会向自己的推荐倾斜。
</div>

<!--
这套模板可以直接复用到技术选型评审的前期准备。
-->

---

# 梳理方案：让方案变成可执行的任务

<div class="text-lg mt-2">
方案对了，下一步是拆。拆得越细，执行时越不需要反复沟通。
</div>

<div grid="~ cols-2 gap-8 text-sm mt-5">

<div>

**要求它这样拆**

- 每个任务能独立验证
- 标注依赖关系与顺序
- 标注风险点与回滚方式
- 标注哪些任务可以并行

</div>

<div>

**一个反面例子**

「改造用户模块」——这不是任务，这是项目。

**一个正面例子**

「加 tenant 字段 + 迁移脚本 + 查询层加过滤 + 缺失 tenant 返回 401 + 补 3 个单测」，每步都能独立合并。

</div>

</div>

<!--
拆任务的能力，是新手和老手用 AI 效果差异最大的地方。
-->

---
layout: section
---

# 03 落地要点

## 让提效真实发生

<!--
最后一部分，10 分钟。重点讲验证、安全、坑。
-->

---

# 没有验证，就没有提效

<div class="text-lg mt-2">
这是全场最重要的一条：<b>它产出的是草稿，不是结果</b>。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>能编译</b>　类型检查、lint、构建通过。这几步最便宜，先跑。
</div>

<div class="p-4 border border-white/15 rounded">
<b>能通过测试</b>　已有测试全绿；新逻辑补测试。测试是它给你的承诺的兑现方式。
</div>

<div class="p-4 border border-white/15 rounded">
<b>能跑起来</b>　启动、手动点一遍主流程。配置和依赖问题只有跑起来才暴露。
</div>

<div class="p-4 border border-white/15 rounded">
<b>经得起 review</b>　你自己能不能解释每一行为什么这么写？解释不了，就别提交。
</div>

</div>

<!--
"解释不了就别提交"——这句可以作为团队约定。
-->

---

# 安全与合规：有些东西不能贴

<div class="text-lg mt-2">
用外部服务时，你贴进去的内容可能离开公司边界。
</div>

<div grid="~ cols-2 gap-8 text-sm mt-5">

<div>

**不要贴**

- 密钥、token、连接串、证书
- 真实用户数据与个人信息
- 未公开的业务逻辑与商业数据
- 内部系统地址、账号

</div>

<div>

**可以这样处理**

- 用占位符替换：`<TOKEN>`、`user_123`
- 只贴最小必要片段，不贴整文件
- 优先使用公司批准的工具与账号
- 不确定的，先问安全或合规

</div>

</div>

<div class="mt-5 text-sm opacity-70">
一句话：<b>能贴到公开 issue 里的内容，才能贴给外部 AI。</b>
</div>

<!--
这页不要一带而过。合规问题出一次就够麻烦。
-->

---

# 效率真相：哪里提升最大

<div class="text-sm mt-2">按"节省的时间比例"排序，而不是按"看起来酷"排序。</div>

| 场景 | 提升幅度 | 原因 |
| --- | --- | --- |
| 读陌生代码 / 补文档 | 高 | 输入明确，输出可校对 |
| 写测试 / 样板代码 | 高 | 规则清晰，验收标准客观 |
| 查常见报错 | 较高 | 大量公开先例可直接复用 |
| 写新业务逻辑 | 中 | 依赖内部知识，需要来回对齐 |
| 架构决策 / 疑难排查 | 低 | 需要真实环境与经验判断 |

<div class="mt-4 text-sm opacity-70">
先用在高提升区，把省下的时间投到低提升区——这才是"提效"的完整闭环。
</div>

<!--
避免"AI 万能"或"AI 无用"两个极端，用这张表给出可讨论的排序。
-->

---

# 四个最常见的坑

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>1. 盲目接受</b>　看着对就提交。代价是把 review 成本推给了下一个读代码的人。
</div>

<div class="p-4 border border-white/15 rounded">
<b>2. 上下文污染</b>　一个对话里塞了五件事，它开始答非所问。该做的动作：新开对话，重讲背景。
</div>

<div class="p-4 border border-white/15 rounded">
<b>3. 过度委托</b>　把需要判断的事整包丢出去，最后自己也不懂这段代码。技术债以"看不懂"的形式积累。
</div>

<div class="p-4 border border-white/15 rounded">
<b>4. 只问不学</b>　每次都问「怎么写」，从不问「为什么这么写」。半年后能力原地踏步。
</div>

</div>

<!--
第 4 条对新人最重要：把它当老师，而不只是当工具。
-->

---

# 团队怎么开始

<div class="text-lg mt-2">
不要一上来就改流程，从<b>低风险、高频、可验证</b>的环节切入。
</div>

<div class="grid gap-3 mt-5 text-sm">

<div class="p-4 border border-white/15 rounded">
<b>第一步：个人先跑起来</b>　从读陌生代码、写 commit 描述、补单测开始。不改变任何团队约定。
</div>

<div class="p-4 border border-white/15 rounded">
<b>第二步：沉淀可复用的模板</b>　把好用的提示词存成团队片段：需求描述、bug 排查、PR 描述、方案对比。
</div>

<div class="p-4 border border-white/15 rounded">
<b>第三步：写进约定</b>　review 清单加一条「AI 生成的代码需说明验证方式」；明确哪些数据不许外发。
</div>

</div>

<div class="mt-4 text-sm opacity-70">
判断是否真的落地，看一个指标：<b>同样的任务，返工次数有没有下降</b>。
</div>

<!--
给团队一个渐进路径，避免"一刀切要求全员用"带来的抵触。
-->

---

# 三句话总结

<div class="grid gap-5 mt-8 text-lg">

<div class="p-5 border border-white/15 rounded">
<b>1. 它的行为可以解释</b>
<div class="text-sm opacity-70 mt-2">
续写、有限上下文、无记忆——所以它会编、会忘、需要你把资料递到眼前。
</div>
</div>

<div class="p-5 border border-white/15 rounded">
<b>2. 提效来自方法，不来自工具</b>
<div class="text-sm opacity-70 mt-2">
说清背景、小步推进、要假设不要答案、验证后再采纳。
</div>
</div>

<div class="p-5 border border-white/15 rounded">
<b>3. 责任仍然在你</b>
<div class="text-sm opacity-70 mt-2">
它负责草稿，你负责正确性。解释不了的代码不要提交。
</div>
</div>

</div>

<!--
收尾。留 30 秒静默，让大家消化，再进 Q&A。
-->

---
layout: center
class: text-center
---

# 谢谢

## Q&A

<div class="mt-8 text-sm opacity-70">

下一讲预告：从"会用"到"用好"——把 AI 接进你的日常工作流

</div>

<!--
如果没人提问，可以主动抛：你们现在最想自动化的是哪个环节？
-->
