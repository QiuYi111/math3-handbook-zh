---
title: 随机树
---

## 家族树的规模 {#sec:lgi-random-trees-link link=P1}

本节将本章与P1中的分支过程相联系。（@def:branching-process）每个家庭成员有$\xi$个子女，其中$\xi$的后代分布为$p_k = \mathbb{P}(\xi = k)$，且与其他成员相互独立。P1用$G$表示后代分布的生成函数，我们用$\phi(w) = \sum_k p_k w^k$表示相同的级数，以符合本章其余部分的表述。P1曾问家庭是否会灭绝。这里我们问：当家庭确实灭绝时，其规模有多大。

将这个家族画成一棵树，以第一个成员为根，每个成员的子女按出生顺序排列。这是一棵随机平面树，即具有后代分布$(p_k)$的**高尔顿-沃森树**。图@fig:lgi-galton-watson展示了一棵符合平均值为1的泊松分布的此类树。有限平面树$t$出现的概率为
$$ \mathbb{P}(\text{the tree is } t) = \prod_{v} p_{c(v)} , $$ {#eq:lgi-gw-probability}
其中$v$遍历$t$的节点，$c(v)$是$v$的子节点数量，因为各成员的子节点数量相互独立。

::: figure fig:lgi-galton-watson {fig=d2-lgi-galton-watson width=1.0}
一棵具有平均值为1的泊松子代分布的Galton-Watson树，从顶部的根节点开始按世代绘制。各世代交替使用两种颜色，其规模$Z_0, \dots, Z_6$标注在左侧。这个家族共有24名成员，分布在7个世代中，最后一代的成员没有子女。
:::

总后代数$N = Z_0 + Z_1 + Z_2 + \dots$是树中节点的总数，可能为$\infty$。其概率生成函数，在有限树上求和为
$$ \mathbb{E}\bigl[x^N ; N < \infty\bigr] = \sum_t \Bigl( \prod_v p_{c(v)} \Bigr) x^{\lvert t \rvert} . $$
这就是@sec:lgi-plane-trees中用树作证明得到的级数$S$，权重取$\phi_k = p_k$，所以它是$T = x \, \phi(T)$的解$T$。

::: theorem thm:lgi-dwass (Dwass 公式) {lean="none: needs random walks; rests on Lagrange inversion"}
设$\xi_1, \xi_2, \dots$独立，且都服从这个后代分布，并令$S_n = \xi_1 + \dots + \xi_n$。若家族一开始有$k \ge 1$个成员，那么对$n \ge 1$，
$$ \mathbb{P}(N = n) = \frac{k}{n} \, \mathbb{P}(S_n = n - k) . $$ {#eq:lgi-dwass}
:::

::: proof
若一开始有$k$个成员，这个家族就是$k$棵独立的树，所以$\mathbb{P}(N = n) = [x^n] \, T^k$。由@thm:lgi-lagrange-powers，这等于$\frac{k}{n} [w^{n-k}] \, \phi(w)^n$。独立随机变量之和的母函数是各自母函数的乘积（@thm:pgf-sum-independent），所以$\phi(w)^n$是$S_n$的母函数，其中$w^{n-k}$项的系数是$\mathbb{P}(S_n = n - k)$。
:::

这个公式可以直接用循环引理来理解。按先序顺序列出各成员的子女数。得到的列表就是这片森林的 Łukasiewicz 词；根据@prop:lgi-lukasiewicz，对一个总和为$n - k$的词，它的$n$个循环移位中，恰好有$k$个是森林词。所有循环移位的概率都相同，所以因子$k/n$就是森林词所占的比例。

::: example ex:lgi-borel (泊松分布)
设$\xi$服从参数为$\lambda$的泊松分布。则$S_n$服从参数为$n\lambda$的泊松分布，且对$k = 1$
$$ \mathbb{P}(N = n) = \frac{1}{n} \, e^{-n\lambda} \frac{(n\lambda)^{n-1}}{(n - 1)!} = e^{-n\lambda} \frac{(n\lambda)^{n-1}}{n!} . $$
这就是 [Borel 分布]{.idx}。当$\lambda = 1$时，它等于$n^{n-1} e^{-n}/n!$，而$n^{n-1}$是有根带标号树的棵数。这并非巧合。由@eq:lgi-gw-probability，有$n$个节点的平面树出现的概率为$e^{-n} \prod_v 1/c(v)!$。给各节点以均匀随机的顺序标上$1, \dots, n$，再忘掉子女的次序。于是，$[n]$上的每棵有根带标号树都有相同的概率。
:::

## 临界情形

设$p_1 < 1$。P1 证明：当均值$\mu$不超过 1 时，家族以概率 1 消亡。在临界情形$\mu = 1$下，树是有限的，但其规模具有重尾。对于参数为$\lambda = 1$的泊松分布，第11章的斯特林公式给出
$$ \mathbb{P}(N = n) = \frac{n^{n-1} e^{-n}}{n!} \sim \frac{n^{n-1} e^{-n}}{\sqrt{2\pi n} \, (n/e)^n} = \frac{1}{\sqrt{2\pi}} \, n^{-3/2} . $$
@fig:lgi-progeny给出了精确值和这一形式。对每个具有有限方差$\sigma^2 > 0$、且不集中在格点$d\mathbb{Z}$（$d > 1$）上的临界分布，都会出现同样的$n^{-3/2}$。由局部极限定理，$\mathbb{P}(S_n = n - 1)$接近它在均值$1/(\sigma \sqrt{2\pi n})$处的正态密度，于是@eq:lgi-dwass把它除以$n$：
$$ \mathbb{P}(N = n) \sim \frac{1}{\sigma \sqrt{2\pi}} \, n^{-3/2} . $$ {#eq:lgi-critical}
由于$\sum_n n \cdot n^{-3/2}$发散，均值$\mathbb{E}[N]$是无穷大，尽管$N$以概率 1 是有限的。这与 P1 中关于每一代的$\mathbb{E}[Z_n] = 1$一致。

::: figure fig:lgi-progeny {fig=d2-lgi-progeny width=0.9}
平均值为1的泊松后代分布的总后代数分布：在对数尺度上画出数值$\mathbb{P}(N = n) = n^{n-1} e^{-n}/n!$，其中$n = 1, \dots, 10$以及大约30个更大的$n$，最大到200。虚线是$n^{-3/2}/\sqrt{2\pi}$。数据点趋近这条直线：在$n = 1$时比值为$0.92$，在$n = 200$时比值超过$0.999$。
:::

## 均匀随机树

几何分布$p_k = 2^{-k-1}$的均值为1，方差为2。由@eq:lgi-gw-probability，有$n$个节点的平面树出现的概率为$\prod_v 2^{-c(v) - 1} = 2^{-(n-1) - n}$，对所有$C_{n-1}$棵这样的树都相同。所以以这个分布为后代分布、在条件$N = n$下的高尔顿-沃森树，就是有$n$个节点的均匀随机平面树。于是$\mathbb{P}(N = n) = C_{n-1} \, 2^{1 - 2n} \sim n^{-3/2}/(2\sqrt\pi)$；由@eq:lgi-critical并取$\sigma = \sqrt2$得此式。

循环引理为任意后代分布下、条件为$N = n$的高尔顿-沃森树给出了一种抽样方法。独立抽取$\xi_1, \dots, \xi_n$，它们服从该后代分布，并以其和为$n - 1$为条件，然后在这串数的循环移位中找出树词。条件分布下的这串数在循环移位下分布不变，而每一类循环移位中恰有一个树词。对几何分布，条件后的这串数在所有和为$n - 1$的串中均匀分布，抽样方法就是@alg:lgi-random-tree。

`RandomPlaneTree`检验把$200{,}000$棵八节点随机树的叶子数与精确分布作比较。有八个节点的平面树有七条边，所以由@def:smb-narayana，有$j$个叶子的这种树的棵数是 N 数$N(7, j)$。观测频率与$N(7, j)/C_7$的差距在$0.005$以内。

::: check chk:lgi-random-trees-link
1. 对于后代分布$p_0 = p_2 = \frac12$，用@eq:lgi-dwass求$\mathbb{P}(N = n)$。为什么$n$为偶数时它等于0？
2. 求泊松分布在$\lambda = 1$时的$\mathbb{P}(N = 3)$，并与$n^{-3/2}/\sqrt{2\pi}$比较。
3. 为什么当$\mu < 1$时$\mathbb{E}[N] = 1/(1 - \mu)$？
:::
