---
title: 熵
---

看到字母$x$出现时，你有多惊讶？确定出现的字母不会让人惊讶。概率为$\frac12$的字母带来的惊讶，就像抛一次硬币；概率为$\frac1{64}$的字母带来的惊讶，就像猜六次硬币全都猜对。数值$\log(1/p(x))$描述了每种概率对应的惊讶程度。熵就是它的平均值。

::: definition def:entr-entropy (熵) {lean="none: Mathlib has the summand as Real.negMulLog, with the natural logarithm, and no name for the sum"}
设随机变量$X$取值于有限或可数字母表，分布律为$p$。$X$的**香农熵**，也就是$p$的香农熵，是
$$ H(X) = H(p) = \sum_{x : p(x) > 0} p(x) \log \frac1{p(x)} . $$
:::

每一项都至少为0，因为$p(x) \le 1$。所以无论按什么顺序，和的值都在$[0, \infty]$中。对有限字母表它是有限的。支撑集外的字母不增加任何项，我们把这个规则记为$0 \log 0 = 0$。这条规则与函数$t \log(1/t)$相符。因为对$s > 0$有$\ln s \le s - 1 < s$（@prop:log-rules），所以对$0 < t \le 1$，令$s = 1/\sqrt t$，有
$$ 0 \le t \ln \frac1t = 2 t \ln \frac1{\sqrt t} \le 2 \sqrt t . $$ {#eq:entr-small}
所以$t \log(1/t)$在$t \to 0$时趋于0，它在0处取值为0，因而是$[0, 1]$上的连续函数。

熵是一个均值：$H(X) = \mathbb{E}\big[\log(1/p(X))\big]$，其中$p(X)$是实际出现的字母的概率。它只取决于概率。给字母换个名字，熵不变。

单位是**信息比特**：抛一次均匀硬币的熵是$\frac12 \log 2 + \frac12 \log 2 = 1$。计算机中的0或1也叫比特。只有当两个取值等可能时，它的熵才是一比特。换用其他底数只改变单位，因为$\log t = \log e \cdot \ln t$。

@fig:entr-surprise展示了求和的各项。

::: figure fig:entr-surprise {fig=p5-entr-surprise width=0.9}
概率为$p$的字母的惊讶程度$\log(1/p)$。每个字母把它矩形的面积加到熵中。对$p = \frac18$，面积是$\frac38$；对$p = \frac12$，面积是$\frac12$；对$p = 0.9$，面积只有0.137。
:::

在程序中，定义是一个循环。

```go file=examples/P5/entropy/entropy.go region=entropy
// H is the entropy of the law p in bits. A letter with chance 0 adds nothing.
func H(p []float64) float64 {
    sum := 0.0
    for _, px := range p {
        if px > 0 {
            sum += px * math.Log2(1/px)
        }
    }
    return sum
}
```

## 例子

对于概率为$p$和$1 - p$的两个字母，熵是数$p$的函数。它就是二元熵函数
$$ h(p) = p \log \frac1p + (1 - p) \log \frac1{1 - p} , \qquad 0 \le p \le 1 . $$
于是$h(0) = h(1) = 0$，$h(\frac12) = 1$，且$h(1 - p) = h(p)$。@fig:entr-binary给出了图像。一枚十次抛掷中正面出现一次的硬币，熵为$h(0.1) = 0.469$。在0附近图像很陡。故障概率为0.01的灯，熵为0.081，是概率本身的八倍。

::: figure fig:entr-binary {fig=p5-entr-binary width=0.8}
二元熵函数。标出的值是$h(0.1) = 0.469$、$h(0.2) = 0.722$和$h(0.5) = 1$。图像关于$\frac12$对称，两端切线竖直。
:::

::: example ex:entr-dice (两个骰子)
掷两个公平的骰子，设$S$为点数之和。它取值范围为2到12，对应的概率为$\frac1{36}, \frac2{36}, \ldots, \frac6{36}, \ldots, \frac1{36}$。其熵为$H(S) = 3.274$比特。若十一种和值等可能，则熵为$\log 11 = 3.459$比特。两个骰子本身是一个在36种组合上的均匀变量，其熵为$\log 36 = 5.170$。和值会忘记每个骰子的具体点数，这损失了1.896比特。
:::

::: example ex:entr-first-success (第一个头)
翻一枚公平硬币，直到出现第一次正面为止，设$T$为翻硬币的次数。则$\mathbb{P}(T = k) = 2^{-k}$对于$k = 1, 2, \ldots$，服从参数为$\frac12$的几何分布，即几何律@def:geometric。所以
$$ H(T) = \sum_{k=1}^{\infty} 2^{-k} \log 2^k = \sum_{k=1}^{\infty} k \, 2^{-k} = \mathbb{E}[T] = 2 . $$
字母表是无限的，熵为2比特。你可以通过提问“是1吗？”、“是2吗？”等问题来得知$T$的值。这需要$T$个问题，因此平均需要2个问题。
:::

::: example ex:entr-copies (独立副本)
设$H(X)$为有限值，设$X_1, \ldots, X_n$是$X$的独立副本。则$p(X^n) = p(X_1) \cdots p(X_n)$，因此$\log(1/p(X^n))$是各$\log(1/p(X_i))$之和。取期望，由线性性（@thm:linearity-expectation）得：$H(X^n) = n H(X)$。一枚硬币每面出现概率为0.1，抛掷1000次，组成的词熵为469比特。
:::

## 吉布斯不等式

你认为字母出现的概率是$q(x)$，但真正的概率是$p(x)$。因此你对$x$感到的惊讶程度是$\log(1/q(x))$，其期望值是$\sum p(x) \log(1/q(x))$。错误的信念会使惊讶程度的期望值变大。本书中的许多不等式都基于这一事实。

::: lemma lem:entr-gibbs (吉布斯不等式) {lean="none: planned, from Real.log_le_sub_one_of_pos"}
设$p$是有限或可数字母表$\mathcal{X}$上的分布，设$q : \mathcal{X} \to [0, \infty)$是满足$\sum_x q(x) \le 1$的函数。则
$$ \sum_{x} p(x) \log \frac1{p(x)} \le \sum_{x} p(x) \log \frac1{q(x)} , $$
其中两个求和均在$p$的支撑集上进行，且包含一项$q(x) = 0$的项为$\infty$。若左边有限，则当且仅当$q(x) = p(x)$对每个$x$在$\mathcal{X}$中成立时，等式成立。
:::

这是**吉布斯不等式**。两边的各项都至少为0，因为$q(x) \le 1$，所以两个求和都有意义。证明用到@prop:log-rules的第4部分：$\ln t \le t - 1$对$t > 0$成立，仅当$t = 1$时取等。

::: proof
设$S$为$p$的支撑集。若对某个$x \in S$有$q(x) = 0$，则右边为$\infty$，不等式成立。此时$q \ne p$；当左边有限时，取不到等号。

现在对每个$q(x) > 0$取$x \in S$。在$\ln t \le t - 1$中取$t = q(x)/p(x)$，并乘以$p(x) \log e$。得到$p(x) \log \frac{q(x)}{p(x)} \le (\log e)\big(q(x) - p(x)\big)$，即
$$ p(x) \log \frac1{p(x)} + (\log e) \, p(x) \le p(x) \log \frac1{q(x)} + (\log e) \, q(x) . $$ {#eq:entr-gibbs-term}
等号成立当且仅当 $q(x) = p(x)$。四个项均非负，因此当 $S$为无穷大时，也可对 $S$求和。设 $A$和 $B$分别为引理的左右两边，设 $q(S)$为 $q$在 $S$上的和。则
$$ A + \log e \le B + (\log e) \, q(S) \le B + \log e . $$
减去有限数$\log e$：$A \le B$。这同样适用于$A = \infty$，然后是$B = \infty$。

设$A$为有限且$A = B$。则所有上述求和均为有限，且两个不等式均为等式。@eq:entr-gibbs-term两边之差至少为0，且其和为0，因此每一项均为0，故$q(x) = p(x)$在$S$上成立。所以$q(S) = 1$。由于$q$的总和至多为1，因此在$S$之外它为0，其中$p$也为0。所以$q = p$。反之，对于$q = p$，两边是相同的求和。
:::

该引理允许在 1 以下总共$q$。这立即很有用。

::: example ex:entr-no-fewer (没有一种方法会提出更少的问题。)
yes-no 问题法可找出胜者 $X$，若胜者为 $x$，则需提出 $d(x)$ 个问题。我们断言 $\mathbb{E}[d(X)] \ge H(X)$。

下一个问题的解答仅依赖于到目前为止的答复，停止的决定也是如此。让一枚公平硬币代替你的朋友给出答复。前$d(x)$次抛掷对应马匹$x$的$d(x)$个真实答案，其概率为$q(x) = 2^{-d(x)}$。对于两匹马而言，这些事件互斥：相同的答复会导致相同的问题，该方法最终会确定一匹马。（抛掷结果也可能与任何一匹马都不相符。）因此$\sum_x q(x) \le 1$，且吉布斯不等式给出
$$ H(X) \le \sum_x p(x) \log \frac1{q(x)} = \sum_x p(x) \, d(x) = \mathbb{E}[d(X)] . $$
当且仅当$d(x) = \log(1/p(x))$对每匹满足$p(x) > 0$的马成立时，等式成立。对于@sec:entr-opening的比赛，该上界为2，且方法B达到了这个上界。
:::

## 最大熵与最小熵

::: theorem thm:entr-bounds (熵的界限) {lean="none: planned; for two letters Mathlib has it as Real.binEntropy_le_log_two"}
设$X$的值属于有限字母表$\mathcal{X}$。则
$$ 0 \le H(X) \le \log |\mathcal{X}| . $$
左边是等式当且仅当某个字母有概率为1。右边是等式当且仅当$X$定律是均匀的。
:::

::: proof
每一项 $p(x) \log(1/p(x))$ 与 $p(x) > 0$ 的乘积至少为 0，且仅当 $p(x) = 1$ 时等于 0。因此 $H(X) \ge 0$。若 $H(X) = 0$，支持集中的每一个字母都有概率 1，因此存在一个这样的字母。其逆命题是 $1 \cdot \log 1 = 0$。

对于上界，取$q(x) = 1/|\mathcal{X}|$代入@lem:entr-gibbs：
$$ H(X) \le \sum_x p(x) \log |\mathcal{X}| = \log |\mathcal{X}| . $$
左边是有限值，因此当且仅当 $p = q$ 时成立等式。
:::

下界及其等号成立情况对可数字母表成立，证明相同。无限字母表没有上界。

@fig:entr-simplex展示了包含三个字母的定律。一个定律$(p_1, p_2, p_3)$是三角形的一个点，三角形的三个顶点处有确定的定律。熵在顶点处为0，逐渐增长到$\log 3 = 1.585$中心处。在边上，其中一个字母的概率为0，熵等于其余两个字母的二元熵。

::: figure fig:entr-simplex {fig=p5-entr-simplex width=0.75}
熵的等值线在三个字母的法则中。等值线为 0.5、0.8、1、1.2、1.4 和 1.5 比特。水平 1 的线触及每条边的中点。中心的点代表均匀法则，其熵为 $\log 3 = 1.585$ 比特。
:::

::: example ex:entr-infinite (熵无限的分布)
设 $p(k) = \dfrac{c}{k (\log k)^2}$ 对于 $k = 2, 3, \ldots$ 的项 $\frac1{k (\log k)^2}$ 递减，因此由 @prop:ser-condensation 可知其和与之收敛。
$$ \sum_{j \ge 1} 2^j \cdot \frac1{2^j j^2} = \sum_{j \ge 1} \frac1{j^2} . $$
所以存在一个数$c > 0$，使得$p$成为一条法则。现在$\log \frac1{p(k)} = \log k + 2 \log \log k + \log \frac1c$，且$\log \log k \ge 0$适用于$k \ge 2$。因此
$$ H(p) \ge \sum_{k \ge 2} \frac{c}{k \log k} + \log \frac1c , $$
级数发散，因为它的压缩形式是$\sum c/j$。所以$H(p) = \infty$。
:::

::: check chk:entr-entropy
1. 不用计算机，计算分布$(\frac12, \frac14, \frac18, \frac18)$的熵。
2. 在@lem:entr-gibbs中，让$p$在四个字母中的两个上均匀分布，让$q$在四个字母上均匀分布。两边分别是什么？
3. 一个变量有100个取值，且熵为0。你知道关于它的什么信息？
4. 一个仅有两个取值的变量，其熵可以大于一个有千个取值的变量吗？
:::
