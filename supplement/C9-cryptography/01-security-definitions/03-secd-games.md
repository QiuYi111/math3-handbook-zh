---
title: 安全博弈与优势
---

> 本节为节选，部分内容未收录。

让敌手选择两条消息 ATTACKATDAWN 和 RETREATSOUTH。我们用代换密码和一个均匀分布的密钥加密其中一条，被加密的是哪一条由一枚均匀硬币决定。敌手看到密文，然后说出它是哪条消息。第一条消息中字母 A 出现四次，而第二条消息中没有任何字母出现超过三次。代换会保持这些次数不变。因此，敌手寻找出现四次的字母符号，每次都能猜对。盲目猜测则有一半的时间能猜对。

这场竞赛规定了敌手可以做什么、能看到什么，以及何时获胜。

::: definition def:secd-game (安全游戏)
**安全游戏**是一个由两名玩家交换消息的随机实验。挑战者$\mathcal{C}$遵循固定的公开规则，并在私下进行随机选择。敌手$\mathcal{A}$是任意概率算法，或某个指定类别中的任意一个。它知道规则，并且只看到$\mathcal{C}$发来的消息，别的什么也看不到。最后，规则根据$\mathcal{C}$的选择和$\mathcal{A}$的输出，判定$\mathcal{A}$是否获胜。

在猜比特游戏中，$\mathcal{C}$在开始时抽取一个隐藏比特$b \leftarrow \{0, 1\}$，而$\mathcal{A}$的输出是一个比特$b'$。如果$b' = b$，则敌手获胜。
:::

::: definition def:secd-advantage (优势)
敌手$\mathcal{A}$在猜比特游戏中的**优势**为
$$ \mathrm{Adv}(\mathcal{A}) = \lvert \Pr[b' = b] - \tfrac12 \rvert . $$ {#eq:secd-advantage}
在$\mathcal{A}$必须找出一个串（例如密钥）的游戏中，优势为$\Pr[\mathcal{A} \text{ wins}]$。这些概率是在两名玩家的所有随机选择上取的。
:::

一个以概率$0.9$出错的敌手，和一个以概率$0.9$答对的敌手一样危险，因为它可以把答案反过来。绝对值把两者同等看待。

::: definition def:secd-one-message (单消息游戏)
设一个密码的消息长度固定。单消息游戏按如下方式进行。

1. $\mathcal{A}$发送两条由其选择的消息$m_0, m_1 \in \mathcal{M}$。
2. $\mathcal{C}$抽取$b \leftarrow \{0, 1\}$和$k \leftarrow \mathrm{Gen}$，并发送$c = \mathrm{Enc}(k, m_b)$。
3. $\mathcal{A}$发送一个比特$b'$，如果$b' = b$则获胜。
:::

@fig:secd-game展示了游戏的两个世界。敌手看到一条密文。它不能要求第二条密文，而第 3 章会赋予它这一权利。两条消息长度相同，因为密码不隐藏消息的长度。

::: figure fig:secd-game {fig=c9-secd-game width=0.95}
单消息游戏的两个世界。敌手在两个世界中发送同样的两条消息，并看到一条密文。在世界$b = 0$中，密文包含$m_0$；在世界$b = 1$中，密文包含$m_1$。敌手必须说出自己处于哪个世界。
:::









::: proposition prop:secd-two-forms (猜测与两个世界)
在猜比特游戏中，设$p_0 = \Pr[b' = 1 \mid b = 0]$和$p_1 = \Pr[b' = 1 \mid b = 1]$。则
$$ \Pr[b' = b] - \tfrac12 = \tfrac12 (p_1 - p_0), \qquad \mathrm{Adv}(\mathcal{A}) = \tfrac12 \lvert p_1 - p_0 \rvert . $$ {#eq:secd-two-forms}
:::

这个证明用全概率公式一步就能得到，结果是@exr:secd-two-forms。在例子中，第一个敌手有$p_0 = 0$和$p_1 = 1$。两者之差为 1，优势为$1/2$。其他书可能使用另一种形式。

这个游戏给出了完美保密的一种新形式，用敌手取代了消息分布。

::: proposition prop:secd-perfect-game (以游戏形式表述完美保密)
一个密码是完美保密的，当且仅当每个敌手（对其时间不作限制）在单消息游戏中的优势为 0。
:::

::: proof
设该密码是完美保密的。固定$\mathcal{A}$的随机选择。于是$m_0$和$m_1$固定，且$b'$是$c$的函数。由@prop:secd-perfect-forms的形式 3，$c$在两个世界中具有相同的分布，因此对这些选择有$p_1 = p_0$。对$\mathcal{A}$的选择取平均得到$p_1 = p_0$，而优势为 0。

现在设该密码不是完美保密的。由形式 3，存在消息$m, m'$和密文$c_0$，满足$\Pr[\mathrm{Enc}(K, m) = c_0] \ne \Pr[\mathrm{Enc}(K, m') = c_0]$。敌手发送$m_0 = m$和$m_1 = m'$，如果$c = c_0$则回答 1，否则回答 0。于是$p_0$和$p_1$就是这两个概率，并且$\mathrm{Adv}(\mathcal{A}) = \lvert p_1 - p_0 \rvert / 2 > 0$。
:::

这种形式可以减弱。@sec:secd-efficient限制$\mathcal{A}$的时间，并允许用小的优势代替 0。我们还可以让$\mathcal{A}$看到更多内容，例如其他密文。之后每一章都选择自己的游戏。

::: check chk:secd-games
1. 一个敌手忽略$c$，总是回答$b' = 1$。求$p_0$、$p_1$、$\Pr[b' = b]$和优势。
2. 一个敌手有$p_0 = 0.7$和$p_1 = 0.3$。它的答案有多常是正确的，它的优势是多少，它又如何以概率$0.7$变成正确的？

:::
