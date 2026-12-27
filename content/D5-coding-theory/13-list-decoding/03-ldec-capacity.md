---
title: 列表解码容量
---

约翰逊界适用于所有具有给定距离的码，有些码表现要好得多。对于速率$R$的码，其短列表的最大比例$\rho$是多少？

::: theorem thm:ldec-capacity (随机码的列表很短) {lean="none: rests on thm:chan-ball-entropy"}
设$A$有$q \ge 2$个字母，设$0 < \rho < \theta$和$0 < \varepsilon < 1 - h_q(\rho)$。令$L = \lceil 1/\varepsilon \rceil$，$M = \lceil q^{(1 - h_q(\rho) - \varepsilon)n} \rceil$。独立选取单词$X_1, \dots, X_M \in A^n$，每个单词在$A^n$中均匀分布。以至少$1 - 2q^{-\varepsilon n}$的概率，每个半径为$\lfloor \rho n \rfloor$的球中，至多有$L$个下标$i$满足$X_i$。在这种情况下，$\{X_1, \dots, X_M\}$是一个$(\rho, L)$-列表可解码码，至少包含$M/L$个单词。
:::

::: proof
令$V = V_q(n, \lfloor \rho n \rfloor)$。由@thm:chan-ball-entropy，且因为$h_q$在$[0, \theta]$上递增，所以$V \le q^{h_q(\rho) n}$。如果第一个结论不成立，就存在中心$y$和一组$L + 1$个下标$i$，使得$X_i \in B(y, \lfloor \rho n \rfloor)$。对于固定的$y$和固定的下标，这个事件的概率是$(V/q^n)^{L+1}$，因为各单词相互独立。共有$q^n$个中心和$\binom{M}{L+1} \le M^{L+1}/(L + 1)!$组下标。式$M$中的指数为正，所以$M \le 2q^{(1 - h_q(\rho) - \varepsilon)n}$。这些事件中有一个发生的概率，至多是它们各自概率之和。所以这个概率至多是
$$ q^n \cdot \frac{2^{L+1}}{(L + 1)!} \, q^{(1 - h_q(\rho) - \varepsilon) n (L + 1)} \, q^{(h_q(\rho) - 1) n (L + 1)} = \frac{2^{L+1}}{(L + 1)!} \, q^{n - \varepsilon n (L + 1)} . $$ {#eq:ldec-union}
因为$L \ge 1$，该比值至多为2。因为$L \ge 1/\varepsilon$，我们有$\varepsilon (L + 1) \ge 1 + \varepsilon$，并且指数至多为$-\varepsilon n$。

现在设该结论成立。集合$C = \{X_1, \dots, X_M\}$在每个球中至多有$L$个元素。以$X_i$为中心的球包含$X_j$，只要$j$满足$X_j = X_i$。所以一个单词至多出现$L$次，且$|C| \ge M/L$。
:::

所以当$n$很大时，几乎每一种选择都给出速率至少为$1 - h_q(\rho) - \varepsilon - (\log_q L)/n$的码。我们得不到一个显式的码。下一个命题说明更高的速率是不可能的。

::: proposition prop:ldec-capacity-converse (在容量之上，某些列表较长。) {lean="none: rests on thm:chan-ball-entropy"}
设$0 < \rho < \theta$和$0 < \varepsilon \le h_q(\rho)$。存在$n_0$，使得以下结论对$n \ge n_0$成立。如果$C \subseteq A^n$至少有$q^{(1 - h_q(\rho) + \varepsilon)n}$个单词，那么某个半径为$\lfloor \rho n \rfloor$的球至少包含$q^{\varepsilon n/2}$个码字。
:::

::: proof
令$e = \lfloor \rho n \rfloor$。$|C \cap B(y, e)|$关于所有$y \in A^n$的平均值是$|C| \, V_q(n, e)/q^n$，正如@eq:ldec-average中那样。某个$y$至少达到平均值。由@thm:chan-ball-entropy，这个平均值至少为
$$ \frac{1}{n + 1} \, q^{(h_q(e/n) - h_q(\rho) + \varepsilon) n} . $$
现在$e/n \to \rho$，且$h_q$连续。当$n$很大时，我们有$h_q(e/n) \ge h_q(\rho) - \varepsilon/4$和$n + 1 \le q^{\varepsilon n/4}$，且平均值至少为$q^{\varepsilon n/2}$。
:::

两个结果在同一个数处相接。允许的误差比例为$\rho$时的**列表解码容量**是速率$1 - h_q(\rho)$。

::: example ex:ldec-capacity (五分之一的比特出错)
设$q = 2$和$\rho = 0.2$。列表解码容量为$1 - h(0.2) \approx 0.278$。要只用一种解码结果来纠正比例为$0.2$的错误，码的相对距离需要大于$0.4$。由@prop:ldec-elias-bassalygo，这样的码在极限情况下速率至多为$1 - h(J_2(0.4)) \approx 0.150$。所以使用列表时，速率可以接近两倍。
:::

当$q$很大时，熵函数近似于恒等函数。由@eq:cbd-large-q
$$ 1 - \rho - \frac{1}{\log_2 q} \le 1 - h_q(\rho) \le 1 - \rho . $$ {#eq:ldec-large-q}
所以对于速率$R$和很大的$q$，错误的比例可以接近$1 - R$。由Singleton界，唯一解码止于$(1 - R)/2$。@fig:ldec-tradeoff将容量与后面各节中的算法作了比较。

::: figure fig:ldec-tradeoff {fig=d5-ldec-tradeoff width=0.8}
误差比例与速率的关系，图中是长里德-所罗门码和大$q$时的容量。从地位最低的曲线到地位最高的曲线，依次是$R = 0.1$：唯一解码、苏丹算法的估计值、它的精确半径、古鲁斯瓦米-苏丹算法和容量。
:::

数$1 - h(\rho)$也是@thm:chan-shannon-bsc中的极限。在那里，错误是随机的，解码器给出一个答案。这里允许$\rho n$个错误的任意模式，而答案是短列表。P5（信息论）研究一般信道的容量。

::: check chk:ldec-capacity
1. 在@thm:ldec-capacity中，令$q = 2$、$\rho = 0.1$和$\varepsilon = 0.03$。求$L$。已知$h(0.1) \approx 0.469$。当$n$很大时，这个码的速率是多少？
2. 在@thm:ldec-capacity的证明中，为什么计的是下标，而不是单词？
3. 一个在大字母表上、速率为$0.6$的码，能否对固定的$L$和所有足够大的$n$都是$(0.5, L)$-列表可解码的？用@prop:ldec-capacity-converse，并取很小的$\varepsilon \le h_q(0.5)$。
:::
