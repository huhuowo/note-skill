# 《苦涩的教训》（*The Bitter Lesson*）原汁原文 · 翻译 · 逐段深度解析

- **作者**：Rich Sutton（理查德·萨顿，强化学习之父、2024 年图灵奖得主）
- **原文发布**：2019 年 3 月 13 日
- **一手出处**：[incompleteideas.net/IncIdeas/BitterLesson.html](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)（2026-12-01 实抓核验，共 8 个自然段）
- **关联主条目**：[45. 《苦涩的教训》（The Bitter Lesson，Rich Sutton 2019）](AI.md#45-苦涩的教训the-bitter-lessonrich-sutton-2019) · [23. 交易成本（Transaction Cost）与科斯企业边界](Econ.md#23-交易成本transaction-cost与科斯企业边界) · [35. AI 时代「生产成本趋零 × 交易成本暴涨」：适配器、保险丝与三重交集](Thinking.md#35-ai-时代生产成本趋零--交易成本暴涨适配器保险丝与三重交集)

---

## 第 1 段：70 年 AI 史的最大铁律——摩尔定律与短视陷阱

> **原文**
> The biggest lesson that can be read from 70 years of AI research is that general methods that leverage computation are ultimately the most effective, and by a large margin. The ultimate reason for this is Moore's law, or rather its generalization of continued exponentially falling cost per unit of computation. Most AI research has been conducted as if the computation available to the agent were constant (in which case leveraging human knowledge would be one of the only ways to improve performance) but, over a slightly longer time than a typical research project, massively more computation inevitably becomes available. Seeking an improvement that makes a difference in the shorter term, researchers seek to leverage their human knowledge of the domain, but the only thing that matters in the long run is the leveraging of computation. These two need not run counter to each other, but in practice they tend to. Time spent on one is time not spent on the other. There are psychological commitments to investment in one approach or the other. And the human-knowledge approach tends to complicate methods in ways that make them less suited to taking advantage of general methods leveraging computation. There were many examples of AI researchers' belated learning of this bitter lesson, and it is instructive to review some of the most prominent.

**翻译**
从 70 年人工智能研究史中能读出的最大教训是：**能够利用算力的通用方法，最终总是最有效的，而且优势大得悬殊。** 背后的终极原因是摩尔定律——或者说它更广义的版本：单位算力的成本在持续呈指数级下降。绝大多数 AI 研究在做的时候，都暗中假设智能体能用的算力是恒定不变的（在这种假设下，把人类知识塞进去几乎是提升性能的唯一办法）；但只要时间拉得比一个普通科研项目稍微长一点，海量的额外算力就必然会到来。为了在短期内做出立竿见影的改进，研究者们总是忍不住利用自己对某个领域的人类知识；然而从长远来看，**唯一真正起决定作用的是对算力的利用**。这两条路在理论上未必互相冲突，但在现实中往往水火不容：你花在一条路上的时间，就是没花在另一条路上的时间；一旦投入心血，人就会产生心理执念；而且“人类知识路线”往往会把方法搞得极其复杂，反而让它更难吃上通用算力方法的红利。历史上，AI 研究者们一次又一次迟钝地吞下这个苦涩的教训，回顾其中最著名的几个例子极具启发意义。

**AI 助手解析**
开篇第一段就把全篇的**经济学底座**交代清了：本质是**“算力成本指数级下跌”**与**“人类科研/商业周期短（1–2 年要出成果）”**之间的时间尺度错配。最扎心的一句是：手搓的人类经验不仅白费，还会变成硬编码枷锁，挡住通用方法吃算力红利的路。

---

## 第 2 段：战场一 · 国际象棋（1997 深蓝与“输不起的学者”）

> **原文**
> In computer chess, the methods that defeated the world champion, Kasparov, in 1997, were based on massive, deep search. At the time, this was looked upon with dismay by the majority of computer-chess researchers who had pursued methods that leveraged human understanding of the special structure of chess. When a simpler, search-based approach with special hardware and software proved vastly more effective, these human-knowledge-based chess researchers were not good losers. They said that "brute force" search may have won this time, but it was not a general strategy, and anyway it was not how people played chess. These researchers wanted methods based on human input to win and were disappointed when they did not.

**翻译**
在计算机国际象棋领域，1997 年击败世界冠军卡斯帕罗夫的方法，靠的是大规模深度搜索。当时，绝大多数一直在研究“如何利用人类对国际象棋特殊结构的理解”的计算机象棋学者，对此大失所望。当一套更简单、靠专用软硬件撑起来的搜索方法被证明有效得多时，这些迷信人类知识路线的象棋研究者们**显得很输不起**（not good losers）。他们嘴硬地说：“暴力搜索（brute force）这次也许赢了，但它不是通用策略，而且无论如何，人类下棋根本不是这么下的。”这些研究者打心底里希望基于人类输入的方法获胜，没赢就满心失落。

**AI 助手解析**
`not good losers` 是全篇极罕见的辛辣吐槽。今天每当大模型靠概率统计碾压某领域，人们依然在重复同一句“它不是真的像人一样思考”——而工程与自然界只在乎谁能随算力持续扩展。

---

## 第 3 段：战场二 · 围棋（迟到 20 年的同一场屠杀）

> **原文**
> A similar pattern of research progress was seen in computer Go, only delayed by a further 20 years. Enormous initial efforts went into avoiding search by taking advantage of human knowledge, or of the special features of the game, but all those efforts proved irrelevant, or worse, once search was applied effectively at scale. Also important was the use of learning by self play to learn a value function (as it was in many other games and even in chess, although learning did not play a big role in the 1997 program that first beat a world champion). Learning by self play, and learning in general, is like search in that it enables massive computation to be brought to bear. Search and learning are the two most important classes of techniques for utilizing massive amounts of computation in AI research. In computer Go, as in computer chess, researchers' initial effort was directed towards utilizing human understanding (so that less search was needed) and only much later was much greater success had by embracing search and learning.

**翻译**
计算机围棋领域上演了完全一模一样的剧本，只是推迟了整整 20 年。早期人们投入了海量心血，试图通过利用人类棋理或围棋的特殊规律来“避免暴力搜索”；但一旦搜索被大规模有效地用起来，所有那些早期心血全被证明毫无用处，甚至适得其反。同样关键的是通过**自我对弈（self-play）来学习价值函数**（这在许多其他博弈乃至国际象棋里同样重要，尽管在 1997 年首次击败世界冠军的深蓝里，学习还没扮演主角）。自我对弈学习——以及广义上的机器学习——和搜索一样，都能把海量算力直接转化为能力。**搜索（Search）与学习（Learning）是 AI 研究中利用海量算力的两大核心技术门类。** 在计算机围棋里，就像当年的国际象棋一样，研究者一开始全在琢磨怎么塞进人类理解（好少做点搜索），直到很久以后拥抱了搜索与学习，才迎来真正巨大的成功。

**AI 助手解析**
全篇最硬核的技术提纯：**Search（搜索）+ Learning（学习）**。直到 2025–2026 年，预训练（Learning）+ 推理时搜索/RL 自我博弈（Search + Learning）依然是整个前沿 AI 的唯二引擎。

---

## 第 4 段：战场三 · 语音识别与自然语言处理（NLP）

> **原文**
> In speech recognition, there was an early competition, sponsored by DARPA, in the 1970s. Entrants included a host of special methods that took advantage of human knowledge---knowledge of words, of phonemes, of the human vocal tract, etc. On the other side were newer methods that were more statistical in nature and did much more computation, based on hidden Markov models (HMMs). Again, the statistical methods won out over the human-knowledge-based methods. This led to a major change in all of natural language processing, gradually over decades, where statistics and computation came to dominate the field. The recent rise of deep learning in speech recognition is the most recent step in this consistent direction. Deep learning methods rely even less on human knowledge, and use even more computation, together with learning on huge training sets, to produce dramatically better speech recognition systems. As in the games, researchers always tried to make systems that worked the way the researchers thought their own minds worked---they tried to put that knowledge in their systems---but it proved ultimately counterproductive, and a colossal waste of researcher's time, when, through Moore's law, massive computation became available and a means was found to put it to good use.

**翻译**
在语音识别领域，1970 年代有一场由 DARPA 赞助的早期竞赛。参赛选手里有一大堆充分利用人类知识的精巧方案——关于词汇、音素、人类声道结构的知识等等。另一边则是更偏统计学、算力消耗大得多的新方法，基于隐马尔可夫模型（HMM）。结果，统计学方法再次干掉了人类知识路线。这引发了整个自然语言处理（NLP）领域长达数十年的范式巨变：统计学与算力逐渐统治了这片领地。近年来深度学习在语音识别中的崛起，不过是沿着同一条轨迹迈出的最新一步——深度学习对人类知识的依赖更少，用的算力更多，配合超大规模训练集进行学习，造出了好得多的语音识别系统。就像在棋类游戏里一样，**研究者总想按“他们自以为自己大脑运作的方式”去造系统**——拼命把那种理解塞进系统里——但一旦摩尔定律带来海量算力、且人们找到驾驭算力的方法，这些努力最终全被证明是适得其反，是对研究者生命的巨大浪费（a colossal waste of researcher's time）。

**AI 助手解析**
2019 年 3 月写下这段话时 GPT-2 刚出一个月；随后几年整个传统 NLP（句法树、词性标注、知识图谱）被 Transformer + 海量语料一波清场的史诗级续集，直接封神了这段预言。

---

## 第 5 段：战场四 · 计算机视觉（CV）

> **原文**
> In computer vision, there has been a similar pattern. Early methods conceived of vision as searching for edges, or generalized cylinders, or in terms of SIFT features. But today all this is discarded. Modern deep-learning neural networks use only the notions of convolution and certain kinds of invariances, and perform much better.

**翻译**
计算机视觉领域同样如此。早期方法把“看”理解为寻找边缘、广义圆柱体，或者提取 SIFT 特征。但如今这些全被扔进了垃圾桶。现代深度神经网络只保留了卷积和某些不变性的概念，表现却好得多。

**AI 助手解析**
更绝的是，2019 年之后连 CNN 的卷积归纳偏置都逐步被归纳偏置更少的 ViT（Vision Transformer）吃掉，《苦涩的教训》连自己的例子都在继续自我兑现。

---

## 第 6 段：四阶段循环——为什么人类总是“记吃不记打”

> **原文**
> This is a big lesson. As a field, we still have not thoroughly learned it, as we are continuing to make the same kind of mistakes. To see this, and to effectively resist it, we have to understand the appeal of these mistakes. We have to learn the bitter lesson that building in how we think we think does not work in the long run. The bitter lesson is based on the historical observations that 1) AI researchers have often tried to build knowledge into their agents, 2) this always helps in the short term, and is personally satisfying to the researcher, but 3) in the long run it plateaus and even inhibits further progress, and 4) breakthrough progress eventually arrives by an opposing approach based on scaling computation by search and learning. The eventual success is tinged with bitterness, and often incompletely digested, because it is success over a favored, human-centric approach.

**翻译**
这是一个沉重的教训。作为一个学科，我们至今仍未彻底吸取它，仍在不断重复同类错误。为了看清并有效抵制这种冲动，我们必须理解这些错误为什么如此诱人。我们必须吞下这颗苦果：**把“我们自以为自己是怎么思考的”硬编码进机器，从长远来看根本行不通。** 这个苦涩的教训建立在四条历史观察之上：1) AI 研究者总是忍不住把人类知识硬塞进智能体；2) 这在短期内确实永远有效，而且能给研究者带来极大的个人成就感；3) 但从长远来看，它会撞上天花板，甚至阻碍进一步突破；4) 真正的跨越式突破，最终总是由一条相反的路线带来的——**靠搜索和学习去把算力规模化**。最终的胜利之所以带着苦涩、且常常让人难以消化，是因为它战胜的恰恰是我们最偏爱、以人类为中心的那条路。

**AI 助手解析**
点破了人性弱点：路线 A 带来即时的掌控感与个人成就感（`personally satisfying`）；承认自己的精巧设计迟早过时、只去搭通用底座，需要反人性的克制。

---

## 第 7–8 段：两条终极遗产——造「发现知识的机器」，而不是「知识仓库」

> **原文（第 7 段）**
> One thing that should be learned from the bitter lesson is the great power of general purpose methods, of methods that continue to scale with increased computation even as the available computation becomes very great. The two methods that seem to scale arbitrarily in this way are search and learning.

> **原文（第 8 段）**
> The second general point to be learned from the bitter lesson is that the actual contents of minds are tremendously, irredeemably complex; we should stop trying to find simple ways to think about the contents of minds, such as simple ways to think about space, objects, multiple agents, or symmetries. All these are part of the arbitrary, intrinsically-complex, outside world. They are not what should be built in, as their complexity is endless; instead we should build in only the meta-methods that can find and capture this arbitrary complexity. Essential to these methods is that they can find good approximations, but the search for them should be by our methods, not by us. We want AI agents that can discover like we can, not which contain what we have discovered. Building in our discoveries only makes it harder to see how the discovering process can be done.

**翻译（第 7–8 段）**
从这个苦涩的教训里，第一件必须学会的事，是**通用方法的巨大威力**——哪怕可用算力已经大到惊人，它们依然能随着算力增加持续扩展（scale）。目前看来能够这样近乎无限扩展的方法只有两种：**搜索（search）与学习（learning）**。

第二件必须学会的事是：**心智内部的真实内容极其庞杂、复杂到无可救药**；我们应该停止幻想用什么简洁明了的人类概念去概括它们——比如企图用简单方式去定义空间、物体、多智能体或对称性。所有这些都属于那个任性、内在复杂度无穷无尽的外部世界。它们不该被手工硬编码进系统，因为它们的复杂度没有尽头；相反，**我们只应该内置那些能够去发现、去捕获这种任意复杂性的“元方法（meta-methods）”**。这些方法的核心在于它们能自己找到足够好的近似解——但寻找近似解的活该由我们造的方法去干，而不是由我们亲自去干。**我们要的是能像我们一样去“发现”的 AI 智能体，而不是装满了“我们已发现之物”的容器。** 把我们现成的发现硬塞进去，只会让我们更难看清“发现本身究竟是怎么发生的”。

---

## 实战筛子：射程之内 vs. 射程之外

- **射程之内（高危、迟早被下一代算力吞掉）**：任何靠**手搓复杂规则、套壳提示词、固定状态机工作流、封闭可低成本海量试错**撑起来的产品或技能。
- **射程之外（长期护城河）**：**活人动态对抗（网安攻防）+ 高交易成本的现实摩擦接口（信任、内网权限、合规）+ 可被追责的肉身担责（Skin in the Game）**——没有封闭刷分池，算力无法独自闭环。
