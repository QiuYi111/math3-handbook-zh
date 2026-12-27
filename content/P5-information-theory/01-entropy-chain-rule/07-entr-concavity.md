---
title: 熵是凹函数
---

盒子里有两枚硬币。第一枚正面朝上的概率是 0.1，第二枚是 0.9。随机取出一枚，不看其正反面，翻转它。结果是一个公平的抛掷：正面朝上的概率为 $\frac12 \cdot 0.1 + \frac12 \cdot 0.9 = \frac12$。每枚硬币的熵为 0.469，但混合后的系统熵为 1。混合会使规律变得不那么确定。本节证明这总是成立，并对熵的增加量给出上界。

对于在$\mathcal{X}$上的两个法则$p$和$q$以及一个数$\lambda \in [0, 1]$，混合法则$\lambda p + (1 - \lambda) q$是具有概率$\lambda p(x) + (1 - \lambda) q(x)$的法则。你通过以下两步获得该法则的一个字母：先用一枚硬币$J$在$p$和$q$之间做选择，然后从所选的法则中抽取字母。

::: theorem thm:entr-concave (熵是凹函数) {lean="none: planned, from Real.concaveOn_negMulLog"}
设$p$和$q$为有限字母表上的法则，且设$0 \le \lambda \le 1$。则
$$ H(\lambda p + (1 - \lambda) q) \ge \lambda H(p) + (1 - \lambda) H(q) , $$
当且仅当$\lambda = 0$、$\lambda = 1$或$p = q$时取等。
:::

::: proof
当$\lambda = 0$或$\lambda = 1$时，两边相等。设$0 < \lambda < 1$。令$J$以概率$\lambda$取1，以概率$1 - \lambda$取2。给定$J = 1$，令$X$服从分布律$p$；给定$J = 2$，令其服从分布律$q$。则$X$服从分布律$\lambda p + (1 - \lambda) q$，且$H(X \mid J) = \lambda H(p) + (1 - \lambda) H(q)$。所以要证的是$H(X) \ge H(X \mid J)$，即@thm:entr-conditioning。等号成立当且仅当$X$与$J$独立。这意味着两个条件分布律$p$和$q$相等。
:::

同样的证明也适用于更多定律。若$J$取值$1, \ldots, k$的概率为$\lambda_1, \ldots, \lambda_k > 0$，则$H(\lambda_1 p_1 + \cdots + \lambda_k p_k) \ge \lambda_1 H(p_1) + \cdots + \lambda_k H(p_k)$，且当所有定律$p_j$相等时取等号。

混合物最多能增加多少？至多等于选择硬币的熵。

::: proposition prop:entr-mixing (混合物的上界) {lean="none: planned"}
设$p$和$q$为有限字母表上的法则，且设$0 \le \lambda \le 1$。则
$$ H(\lambda p + (1 - \lambda) q) \le \lambda H(p) + (1 - \lambda) H(q) + h(\lambda) , $$
当且仅当$\lambda = 0$、$\lambda = 1$，或$p$与$q$的支持集不相交时，等号成立。
:::

::: proof
对于$\lambda = 0$和$\lambda = 1$两边相等，因为$h(0) = h(1) = 0$。令$0 < \lambda < 1$、$\mu = 1 - \lambda$和$r = \lambda p + \mu q$。则$r(x) \ge \lambda p(x)$和$r(x) \ge \mu q(x)$。将$H(r)$分成两个和，一个在$p$的支撑集上，另一个在$q$的支撑集上：
$$ H(r) = \sum_x \lambda p(x) \log \frac1{r(x)} + \sum_x \mu q(x) \log \frac1{r(x)} \le \sum_x \lambda p(x) \log \frac1{\lambda p(x)} + \sum_x \mu q(x) \log \frac1{\mu q(x)} . $$
由于$\log \frac1{\lambda p(x)} = \log \frac1\lambda + \log \frac1{p(x)}$，右边的第一个和为$\lambda \log \frac1\lambda + \lambda H(p)$。同样地，第二个和为$\mu \log \frac1\mu + \mu H(q)$。总和为$\lambda H(p) + \mu H(q) + h(\lambda)$。当且仅当$r(x) = \lambda p(x)$在$p$的支撑集上成立，且$r(x) = \mu q(x)$在$q$的支撑集上成立时等式成立。这说明没有任何字母同时具有$p(x) > 0$和$q(x) > 0$。
:::

@fig:entr-concave展示了两个三字母定律的上下界。混合物的熵起始和结束时位于弦上。中间部分始终在弦上方，且最多超出$h(\lambda)$。

::: figure fig:entr-concave {fig=p5-entr-concave width=0.9}
$\lambda p + (1 - \lambda) q$的熵在$p = (0.8, 0.2, 0)$和$q = (0, 0.1, 0.9)$之间，处于其两个界限之内。对于$\lambda = \frac12$，三个值分别为0.595、1.458和1.595。上界未被达到，因为两套规则都给予第二字母一定的机会。
:::

## 让两次机会更加相等

从一个可能的字母中随机取出一个，赋予一个不太可能的字母。此时熵会增加。为了证明这一点，我们考察函数$\varphi(t) = t \log(1/t)$与$\varphi(0) = 0$，逐个字母进行分析。

::: proposition prop:entr-transfer (质量传递) {lean="none: planned, from Real.concaveOn_negMulLog"}
1. 对于$s, t \in [0, 1]$和$0 \le \lambda \le 1$，$\varphi(\lambda s + (1 - \lambda) t) \ge \lambda \varphi(s) + (1 - \lambda) \varphi(t)$。对于$0 < \lambda < 1$，只有当$s = t$时等号成立。
2. 设$p$是有限字母表上的一个法则，设$a$和$b$为字母，且满足$p(a) < p(b)$。设$0 < \delta < p(b) - p(a)$。将质量$\delta$从$b$移动到$a$。则熵变大。
:::

::: proof
*第一部分.* 设 $m = \lambda s + (1 - \lambda) t$。若 $m = 0$，则 $\lambda s = 0$ 和 $(1 - \lambda) t = 0$，且两边均为 0。对于 $0 < \lambda < 1$ 这种情况有 $s = t = 0$。设 $m > 0$。则
$$ \varphi(s) \le s \log \frac1m + (\log e)(m - s) , $$
仅当$s = m$时取等号。对$s > 0$，这就是在$u = m/s$处的$\ln u \le u - 1$，再乘以$s \log e$。对$s = 0$，它给出$0 \le (\log e) \, m$，且是严格不等式。$t$同理。分别乘以$\lambda$和$1 - \lambda$后相加。末项相消，右边是$m \log \frac1m = \varphi(m)$。若$0 < \lambda < 1$且取等号，则$s = m = t$。

*第二部分.* 设$s = p(a)$，$t = p(b)$，并用$0 < \lambda < 1$把$\delta = (1 - \lambda)(t - s)$写成该形式。新的概率是$s + \delta = \lambda s + (1 - \lambda) t$和$t - \delta = (1 - \lambda) s + \lambda t$。由第一部分，用两次，
$$ \varphi(s + \delta) + \varphi(t - \delta) > \varphi(s) + \varphi(t) . $$
其他字母保持它们的概率，因此熵增加。
:::

对于定律$(0.7, 0.2, 0.1)$，熵值为1.157。将0.1从第一个字母移动到最后一个字母：定律$(0.6, 0.2, 0.2)$的熵值为1.371。

转移是随机重命名的一个简单情形。设$M$为一个方阵，其元素为$M(x, y) \ge 0$，且各行各列之和均为1。这样的矩阵称为双随机矩阵。从$p$中抽取$x$，然后以概率$M(x, y)$将其替换为$y$。新的分布为$(pM)(y) = \sum_x p(x) M(x, y)$。对于转移过程，$M$以概率$1 - \lambda$交换$a$与$b$，其余情况不做任何操作。在@exr:entr-doubly-stochastic中你证明：对每个双随机矩阵$M$，都有$H(pM) \ge H(p)$成立。列上的条件很重要。若每个字母都被替换成一个固定的字母$y_0$，则各行之和为1，但新分布的熵为0。

::: check chk:entr-concavity
1. 用$\lambda = \frac14$把两个不同字母上的确定性分布混合起来。这两个界限是什么？混合的熵在何处？
2. 利用凹性再次证明$h(p) \le 1$。把分布$(p, 1 - p)$和$(1 - p, p)$混合起来。
3. 在@prop:entr-transfer的第2部分中，当$\delta = p(b) - p(a)$时会怎样？
:::
