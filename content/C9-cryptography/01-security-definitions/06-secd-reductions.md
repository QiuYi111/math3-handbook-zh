---
title: 归约证明
---

对于短密钥的密码，没有人知道从零出发的安全性证明。这样的证明会表明$\mathrm{P} \ne \mathrm{NP}$，本章最后一节会解释这一点。我们能证明的是一句带“如果”的话：谁能攻破这个方案，谁就能解决另一个问题。这个证明是一个程序，它把第一个求解器变成第二个。

::: definition def:secd-reduction (安全性归约)
设$\mathsf{G}$和$\mathsf{G}'$是安全性游戏。从$\mathsf{G}'$到$\mathsf{G}$的**安全性归约**是一个算法$\mathcal{B}$，它在$\mathsf{G}'$中扮演敌手。它可以运行任意一个在$\mathsf{G}$中运行时间为$\mathcal{A}$的敌手作为子程序，并对它扮演$\mathsf{G}$的挑战者。如果以下条件对所有$t$和$\varepsilon$都成立，则它的代价为$s$，损失为$L \ge 1$：当$\mathcal{A}$在$\mathsf{G}$中以时间$t$运行、优势为$\varepsilon$时，$\mathcal{B}$和$\mathcal{A}$合起来运行的时间至多为$t + s$，并且$\mathcal{B}$在$\mathsf{G}'$中的优势至少为$\varepsilon / L$。
:::

在归约中，$\mathcal{B}$看到$\mathsf{G}'$向它展示的内容以及$\mathcal{A}$的消息。$\mathcal{A}$只看到$\mathcal{B}$的消息。首先要证明的是，这些消息具有$\mathcal{A}$期望从$\mathsf{G}$中得到的分布律。否则，就无法知道它的优势。

从结尾开始读这个定义。假设在$\mathsf{G}'$中，每个运行时间为$t + s$的敌手，其优势至多为$\varepsilon'$。那么在$\mathsf{G}$中，每个运行时间为$t$的敌手，其优势至多为$L\varepsilon'$。给定参数$\lambda$，设$s$和$L$至多是多项式。如果每个高效对手在$\mathsf{G}'$中的优势都是可忽略的，那么根据@prop:secd-negligible-rules的规则 2，每个高效对手在$\mathsf{G}$中的优势也是可忽略的。

在@cor:secd-many-samples中，$\mathcal{B}$把一个针对$k$份拷贝的区分器变成一个针对单份拷贝的区分器。它的损失是$k$，它的代价是$k - 1$个样本。损失要按比特计算代价：在有$k = 2^{20}$份拷贝时，单份拷贝的界$2^{-88}$变成所有拷贝的界$2^{-68}$。

现在我们把这种方法用在一个@sec:secd-games尚未解决的问题上。单消息游戏中的敌手要区分它自己选择的两个消息。实际的敌手可能想得到消息的第一个字母，而且它可能知道会遇到哪类消息。这个游戏涵盖这种情况吗？先看一个失败的密码。设$\mathrm{Enc}'(k, m)$把$m$的第一个比特原样放在最前面，后面跟着对其余比特做的一次性密码本加密。那个比特可能就决定了全部。

我们想说的是，密文不会给出任何不借助它就能算出的信息。信源是一个二元组$(M, f)$。这里$M$是一个高效算法，它在输入$1^\lambda$时返回一个消息$m \in \{0, 1\}^{\ell(\lambda)}$；$f$是一个可在多项式时间内计算的函数。敌手想知道字$f(m)$。

::: definition def:secd-semantic (语义安全性)
一个密码具有**语义安全性**，如果对每个高效算法$\mathcal{A}$，存在一个高效算法$\mathcal{A}'$，使得对每个源$(M, f)$，函数
$$ \Bigl\lvert \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k, m)) = f(m)] - \Pr[\mathcal{A}'(1^\lambda) = f(m)] \Bigr\rvert $$ {#eq:secd-semantic}
是可忽略的。这里，$m \leftarrow M(1^\lambda)$和$k \leftarrow \mathrm{Gen}(1^\lambda)$相互独立。
:::

敌手$\mathcal{A}$看到一个密文，返回$f(m)$时获胜。算法$\mathcal{A}'$看不到密文。它称为模拟器，必须在可忽略误差内与$\mathcal{A}$表现一样好。定义并不要求$\mathcal{A}$失败：如果所有消息开头都是同一个比特，那个人人都能说出这个比特。密码$\mathrm{Enc}'$没有语义安全性。取均匀分布的消息，令$f(m)$为第一个比特。那么$\mathcal{A}$总是正确，$\mathcal{A}'$只有一半的时候正确。

这个定义可追溯到 Goldwasser 和 Micali [@goldwassermicali1984]。它说明了用户想要什么，但涉及所有信源和所有函数。下一个定理用一个小游戏代替它。

::: theorem thm:secd-semantic (不可区分加密蕴含语义安全性)
对单条消息安全的密码具有语义安全性。

精确地说：设$\mathcal{A}$是运行时间为$t_{\mathcal{A}}$的算法。让$\mathcal{A}'(1^\lambda)$抽取$k' \leftarrow \mathrm{Gen}(1^\lambda)$并返回$\mathcal{A}(1^\lambda, \mathrm{Enc}(k', 0^{\ell(\lambda)}))$。对每个信源$(M, f)$（其计算时间为$t_M$和$t_f$），都存在单消息游戏中的一个敌手$\mathcal{B}$，运行时间为$t_{\mathcal{A}} + t_M + t_f + O(\ell(\lambda) + t_f)$，使得@eq:secd-semantic等于$2\,\mathrm{Adv}(\mathcal{B})$。
:::

这个证明的计划分为三步。

1. 模拟器给$\mathcal{A}$返回一个全零的密文。
2. $\mathcal{B}$向挑战者询问加密全零串还是信源中的一条消息$m$，并检验$\mathcal{A}$是否能找出$f(m)$。
3. 一个世界中，$\mathcal{B}$运行真实实验；另一个世界中，运行模拟器的实验。双世界形式给出这个等式。

::: proof
步骤1. 若$\mathcal{A}$高效，则$\mathcal{A}'$也高效，因为$\mathrm{Gen}$和$\mathrm{Enc}$都是高效的。它不依赖信源，符合定义的要求。

步骤2. $\mathcal{B}$抽取$m \leftarrow M(1^\lambda)$，发送$m_0 = 0^{\ell(\lambda)}$和$m_1 = m$。它得到$c = \mathrm{Enc}(k, m_b)$，运行$y = \mathcal{A}(1^\lambda, c)$，计算$f(m)$。若$y = f(m)$成立，回答$b' = 1$；否则回答$b' = 0$。除了$M$、$f$和$\mathcal{A}$的运行以外，它写出两条消息，并比较$y$与$f(m)$，需要$O(\ell(\lambda) + t_f)$步。

步骤3. 在世界$b = 1$中，$\mathcal{A}$得到用新密钥加密的$m$。因此$p_1 = \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k, m)) = f(m)]$，即@eq:secd-semantic的第一项。在世界$b = 0$中，$\mathcal{A}$得到用新密钥加密的全零串，且该密钥与$m$独立。因此$y$服从$\mathcal{A}'(1^\lambda)$的分布，且与$m$独立，正如第二项那样。于是$p_0 = \Pr[\mathcal{A}'(1^\lambda) = f(m)]$。由@prop:secd-two-forms可得$\lvert p_1 - p_0 \rvert = 2\,\mathrm{Adv}(\mathcal{B})$。

如果该密码对一条消息是安全的，并且$\mathcal{A}$是高效的，那么$\mathcal{B}$是高效的。因此$\mathrm{Adv}(\mathcal{B})$是可忽略的，@eq:secd-semantic也是可忽略的。
:::

损失为2，代价是取信源的一个样本并计算一次$f$。在更强的形式中，信源还给$\mathcal{A}$和$\mathcal{A}'$关于$m$的提示。该定理对这一形式成立，证明相同，而且这一形式下逆命题也成立（@exr:secd-semantic-sampler）。

这样的证明对真实系统说明了什么？它说明，模型内的攻击可以转化为对假设的攻击，损失如所述。它留下四个未决问题。

- 假设。没有人证明整数分解是困难的，也没有人证明任何短密钥密码是安全的。
- 模型。单消息博弈中的敌手只看到一条密文，并且不做任何改动。第3章和第4章讨论做更多事情的真实攻击者。
- 损失。当密钥按128比特选取时，损失为$2^{40}$，只能得到一个88比特的已证明界。
- 侧信道。计算的耗时、芯片消耗的功率以及糟糕的随机比特来源都不在博弈中。证明对它们没有任何说明。

::: check chk:secd-reductions
1. 一个归约的代价为$s$，损失为$L = 100$。每个运行时间为$t + s$的敌手在$\mathsf{G}'$中的优势至多为$2^{-60}$。那么关于$\mathsf{G}$能得出什么结论？
2. 在@thm:secd-semantic的证明中，为什么$\mathcal{B}$可以计算$f(m)$，尽管$\mathcal{A}$可能看不到$m$？
3. 一名学生证明：如果整数分解是容易的，那么该方案就被攻破。这是安全性证明吗？
:::
