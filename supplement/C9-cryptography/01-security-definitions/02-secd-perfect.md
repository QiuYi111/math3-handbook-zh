---
title: 完美保密性
---

> 本节为节选，部分内容未收录。

用均匀分布的密钥，通过代换密码加密 NO、OK 和 MM 中的一个词。含两个相同字母的密文说明消息是 MM。含两个不同字母的密文说明消息不是 MM。敌手没有密钥，也完全不做计算，就已经得知了一些信息。那么，说密文什么也没有透露，是什么意思？

::: definition def:secd-perfect-secrecy (完美保密性)
设$M$是$\mathcal{M}$中随机取的消息，可以服从任何分布律。设$K$是由$\mathrm{Gen}$抽取的密钥，与$M$独立；并设$C = \mathrm{Enc}(K, M)$，其中$\mathrm{Enc}$的随机选择与$K$和$M$独立。如果对$M$的每个分布律，随机变量$M$和$C$都独立，那么该密码具有**完美保密性**：
$$ \Pr[M = m, C = c] = \Pr[M = m] \Pr[C = c] \quad \text{for all } m \in \mathcal{M},\ c \in \mathcal{Y} . $$ {#eq:secd-perfect}
:::

此定义的敌手知道密码和$M$的分布律，能看到一个密文$C$，并且计算能力不受限制。当$C$改变了某个消息的概率时，敌手获胜。NO、OK 和 MM 这三个词表明，双字母替换密码不是完美保密的。

::: proposition prop:secd-perfect-forms (等价形式)
对一个密码，以下各项等价。

1. 这个密码是完全保密的。
2. 对$M$的每个分布律、每个$m$，以及每个满足$\Pr[C = c] > 0$的$c$，密文不改变消息的概率：$\Pr[M = m \mid C = c] = \Pr[M = m]$。
3. 对所有$m, m' \in \mathcal{M}$以及每个$c \in \mathcal{Y}$，$\Pr[\mathrm{Enc}(K, m) = c] = \Pr[\mathrm{Enc}(K, m') = c]$。
:::

::: proof
1 和 2 等价。如果$\Pr[C = c] > 0$，就用$\Pr[C = c]$去除@eq:secd-perfect。如果$\Pr[C = c] = 0$，则@eq:secd-perfect的两边都是 0。

1 蕴含 3。设$M$在$\mathcal{M}$上均匀分布。因为$K$以及$\mathrm{Enc}$的选取都独立于$M$，所以由$M$和$C$的独立性可得$\Pr[\mathrm{Enc}(K, m) = c] = \Pr[C = c \mid M = m] = \Pr[C = c]$。右边不依赖于$m$。

3 蕴含 2。设$q_c$为$\Pr[\mathrm{Enc}(K, m) = c]$对每个$m$取到的共同值。令$\Pr[C = c] > 0$和$\Pr[M = m] > 0$。对满足$\Pr[M = m'] > 0$的所有$m'$求和。贝叶斯法则（@thm:bayes）给出
$$ \Pr[M = m \mid C = c] = \frac{q_c \Pr[M = m]}{\sum_{m'} q_c \Pr[M = m']} = \Pr[M = m] . $$
如果$\Pr[M = m] = 0$，则 2 的两边都是 0。
:::

形式 3 中没有消息的分布律。它说的是，任意两条消息的密文分布律相同。

1926 年，Vernam 描述了一种电报：它把一条密钥字母带加到消息上 [@vernam1926]。如果密钥带与消息等长，随机生成，并且只使用一次，这就是**一次性密码本**。我们针对任意有限群来陈述这一构造。对于由$n$个比特组成的字，群是$\{0, 1\}^n$，其中的运算是$\oplus$，即逐位模 2 相加，并且每个元素都是自己的逆元。

::: theorem thm:secd-one-time-pad (一次性密码本)
设$G$是一个有限群，用乘法记号书写，并设$\mathcal{K} = \mathcal{M} = \mathcal{Y} = G$。令$\mathrm{Gen}$均匀地抽取$k \leftarrow G$，并令$\mathrm{Enc}(k, m) = mk$和$\mathrm{Dec}(k, c) = ck^{-1}$。这个密码具有完美保密性，并且密文在$G$上是均匀分布的。
:::

::: proof
这个密码是正确的，因为$(mk)k^{-1} = m$。固定$m$和$c$。方程$mk = c$恰好有一个解，即$k = m^{-1}c$。所以$\Pr[\mathrm{Enc}(K, m) = c] = \Pr[K = m^{-1}c] = 1/\lvert G \rvert$。这不依赖于$m$，因此由@prop:secd-perfect-forms可得完美保密性。对$M$的任意分布律，只要与$K$独立，关于$M$取平均后结果仍是$1/\lvert G \rvert$。
:::

::: example ex:secd-pad-table (Z/4 上的一次性密码本)
取$G = \mathbb{Z}/4$，其运算为加法，并令$M$在$0, 1, 2, 3$上具有分布律$0.4, 0.3, 0.2, 0.1$。@fig:secd-pad-table的 (a) 图展示了均匀密钥下$M$和$C = M + K$的联合分布律。每一行都是常数：在$m$的那一行上，$\Pr[M = m]/4$出现四次。每一列的和都是$1/4$。已知$C = 0$时，消息 0 的概率和之前一样，是$0.1/0.25 = 0.4$。

在 (b) 图中，密钥具有分布律$0.4, 0.2, 0.2, 0.2$。此时$\Pr[C = 0] = 0.16 + 0.06 + 0.04 + 0.02 = 0.28$。已知$C = 0$时，消息 0 的概率是$0.16/0.28 = 0.571429$。密文使它从$0.4$提高了。
:::

::: figure fig:secd-pad-table {fig=c9-secd-pad-table width=0.94}
$\mathbb{Z}/4$上消息$m$（行）与密文$c = m + k$（列）的联合分布律。(a) 密钥均匀分布，每一行都是常数。(b) 密钥 0 的概率为$0.4$，其余密钥的概率各为$0.2$，图中用对角线显示了这一点。
:::

这种一次性密码本有两个代价。密钥与消息等长，而且只能用一次：同一个密钥下的两个密文会泄露$m_1 m_2^{-1}$（@exr:secd-two-time）。有没有更好的密码？Shannon 在 1949 年证明，只要要求的是完美保密，就没有更好的密码 [@shannon1949c]。

::: theorem thm:secd-shannon (Shannon 定理)
设密码是完全保密的。

1. 它的密钥数量至少与消息数量一样多：$\lvert \mathcal{K} \rvert \ge \lvert \mathcal{M} \rvert$。

现在设$(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$是任意满足$\lvert \mathcal{K} \rvert = \lvert \mathcal{M} \rvert = \lvert \mathcal{Y} \rvert$的密码。

2. 它完全保密，当且仅当密钥均匀分布，并且对每个$m \in \mathcal{M}$和$c \in \mathcal{Y}$，恰有一个密钥$k$满足$\mathrm{Enc}(k, m) = c$。
:::

在第 2 部分中，加密不使用随机选择。对固定密钥，由正确性可知，这$\lvert \mathcal{M} \rvert$条消息各自可能得到的密文集合两两不相交，且都不是空集。它们都是一个有$\lvert \mathcal{M} \rvert$个元素的集合的子集，因此每个集合都只有一个元素。

::: proof
第 1 部分。固定一条消息$m_0$和一个满足$\Pr[\mathrm{Enc}(K, m_0) = c] > 0$的密文$c$。由@prop:secd-perfect-forms的形式 3，对每条消息$m$都有$\Pr[\mathrm{Enc}(K, m) = c] > 0$。因此对每条消息$m$，都存在一个密钥$k_m$，使得消息$m$在该密钥下可以变为$c$，再由正确性可得$\mathrm{Dec}(k_m, c) = m$。如果$k_m = k_{m'}$，那么$m = \mathrm{Dec}(k_m, c) = \mathrm{Dec}(k_{m'}, c) = m'$。因此，不同消息对应的密钥$k_m$各不相同，从而$\lvert \mathcal{K} \rvert \ge \lvert \mathcal{M} \rvert$。

第 2 部分是@exr:secd-shannon-second，附有完整解答。
:::



::: pitfall pit:secd-perfect (完全保密只覆盖一个密文)
@def:secd-perfect-secrecy说的是一个密文，以及一个只听不动的敌手。在比特上的一次性密码本中，谁翻转了$c$的一个比特，谁也就翻转了消息中对应的同一个比特。第 4 章讨论这种攻击。
:::

::: check chk:secd-perfect
1. 设$\mathcal{M}$是所有双字母字的集合。对代换密码，哪一对消息和哪个密文违反了@prop:secd-perfect-forms的形式 3？
2. 某用户从$\{0, 1\}^8$上的一次性密码本中删除了密钥 0，因为它会让消息保持不变。新密码具有完美保密性吗？
3. 某个密码发送一周中的某一天。要达到完全保密，它至少需要多少个密钥？哪个密码具有这个数量？
:::
