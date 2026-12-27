---
title: 超奇异曲线与普通曲线
---

@sec:ecff-counting的表格显示，有一半的素数处有两条曲线恰好有$p + 1$个点。这正是一类在特征$p$下表现不同的曲线的最早例子。

## 定义

::: definition def:ecff-supersingular (超奇异曲线与普通曲线)
设$E$是定义在$\mathbb{F}_q$上的椭圆曲线，$q = p^k$，其弗罗贝尼乌斯迹为$a$。那么当$p \mid a$时，$E$是**超奇异椭圆曲线**；否则它是**普通椭圆曲线**。
:::

对于素数$q = p \ge 5$，哈塞不等式给出$|a_p| \le 2\sqrt{p} < p$，因为$p > 4$。所以只有当$a_p = 0$时才有$p \mid a_p$：曲线超奇异，当且仅当$\#E(\mathbb{F}_p) = p + 1$。对于$p = 2$和$p = 3$，$a_p = \pm p$也是允许的。曲线$y^2 + y = x^3 - x$有$a_3 = -3$，所以它在3处是超奇异的，尽管其点数$7$与$4$不同。

还有其他描述方式。写出$E[p]$中点的集合$P \in E(\overline{\mathbb{F}}_q)$满足$pP = O$。然后$E$是超奇异的，当且仅当$E[p] = \{O\}$，是普通曲线当且仅当$E[p] \cong \mathbb{Z}/p$[@silverman2009，定理V.3.1和练习5.10]。第九章表明，超奇异曲线的自同态可以构成一个非交换环。

## 两个家庭

::: proposition prop:ecff-x3-minus-x (曲线$y^2 = x^3 - x$，其中$p \equiv 3 \pmod 4$)
设$p$为素数，且$p \equiv 3 \pmod 4$成立，$E$是定义在$\mathbb{F}_p$上的曲线$y^2 = x^3 - x$。则$\#E(\mathbb{F}_p) = p + 1$，因此$a_p = 0$和$E$是超奇异的。
:::

::: proof
判别式为64，因此$E$是定义在$\mathbb{F}_p$上的椭圆曲线，其中$p$为奇数。代入$f(x) = x^3 - x$和$S = \sum_{x \in \mathbb{F}_p} \left(\frac{f(x)}{p}\right)$。当$x$遍历$\mathbb{F}_p$时，$-x$也遍历，因此$S = \sum_x \left(\frac{f(-x)}{p}\right)$成立。现在$f(-x) = -f(x)$，且由@thm:qres-supplements得$\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2} = -1$，因为$(p - 1)/2$是奇数。由@prop:qres-multiplicative，
$$ S = \sum_x \left(\frac{-1}{p}\right)\left(\frac{f(x)}{p}\right) = -S . $$
所以 $S = 0$，而 @prop:ecff-legendre-count得出 $\#E(\mathbb{F}_p) = p + 1$。
:::

::: proposition prop:ecff-x3-plus-1 (曲线$y^2 = x^3 + 1$，其中$p \equiv 2 \pmod 3$)
设$p$为一个素数，满足$p \equiv 2 \pmod 3$和$p \ge 5$，$E$是定义在$\mathbb{F}_p$上的曲线$y^2 = x^3 + 1$。则$\#E(\mathbb{F}_p) = p + 1$，因此$a_p = 0$且$E$是超奇异的。
:::

::: proof
判别式是 $-432 = -2^4 \cdot 3^3$，所以 $E$ 是定义在 $\mathbb{F}_p$ 上的椭圆曲线，对于 $p \ge 5$。由于 $p - 1 \equiv 1 \pmod 3$，数 3 和 $p - 1$ 互素。因此 $x \mapsto x^3$ 在循环群 $\mathbb{F}_p^\times$（阶为 $p - 1$）上是一一对应的，并且与 $0 \mapsto 0$ 一起构成了 $\mathbb{F}_p$ 的双射。因此当 $x$ 变化时，$u = x^3 + 1$ 恰好遍历一次 $\mathbb{F}_p$。
$$ \sum_x \left(\frac{x^3 + 1}{p}\right) = \sum_{u \in \mathbb{F}_p} \left(\frac{u}{p}\right) = \frac{p - 1}{2} - \frac{p - 1}{2} = 0 , $$
由@prop:qres-half即得。@prop:ecff-legendre-count给出$\#E(\mathbb{F}_p) = p + 1$。
:::

在其他素数处，两条曲线都是普通的。对于$y^2 = x^3 - x$，若$p \equiv 1 \pmod 4$，写成$p = A^2 + B^2$，其中$B$为偶数且$A + B \equiv 1 \pmod 4$。那么$a_p = 2A$，这是可追溯到高斯的公式[@irelandrosen1990，第18章]。因为$p$不是平方数，所以$A \ne 0$且$a_p \ne 0$。对$p = 13 = 3^2 + 2^2$可得$A = 3$和$a_{13} = 6$，与表中一致。@fig:ecff-supersingular展示了这两类素数。

::: figure fig:ecff-supersingular {fig=t4-ecff-supersingular width=0.9}
$y^2 = x^3 - x$在45个奇素数$p < 200$处的迹$a_p = p + 1 - \#E(\mathbb{F}_p)$。其中$p \equiv 3 \pmod 4$的24个素数给出$a_p = 0$，落在坐标轴上。$p \equiv 1 \pmod 4$的21个素数给出曲线$\pm 2\sqrt{p}$之间的非零值。
:::

## 每一个值都会出现

哈塞界为$\mathbb{F}_p$上的点数$2\lfloor 2\sqrt{p} \rfloor + 1$留出了范围。德林证明，这一界是唯一的限制。

::: theorem thm:ecff-deuring (德林定理)
设$p$为素数，$m$为整数，且满足$|m| \le 2\sqrt{p}$。则存在一条定义在$\mathbb{F}_p$上的椭圆曲线，其上恰好有$p + 1 - m$个点，即$a_p = m$。
:::

德林通过将曲线提升到特征为0的情形，并计数具有复乘的曲线来证明[@deuring1941]。此处不给出证明。当$p = 101$时，区间为$[82, 122]$，满足$a, b \in \mathbb{F}_{101}$的曲线$y^2 = x^3 + ax + b$给出了全部41个点数（@fig:ecff-hasse-interval）。两端的点数出现最少，各25次；中间的点数102出现最多。威廉·沃特豪斯在1969年确定了，对每个素数幂$q$，哪些迹在$\mathbb{F}_q$上出现。

在$\mathbb{F}_5$上，该界限允许九种点数$2, \dots, 10$。满足$4a^3 + 27b^2 \ne 0$的20对$(a, b) \in \mathbb{F}_5^2$覆盖了全部九种。

| $\#E(\mathbb{F}_5)$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| $a_5$ | 4 | 3 | 2 | 1 | 0 | $-1$ | $-2$ | $-3$ | $-4$ |
| 数对$(a, b)$ | 1 | 2 | 3 | 2 | 4 | 2 | 3 | 2 | 1 |
| 曲线$y^2 = f(x)$的$f(x)$ | $x^3 + 2x$ | $x^3 + 4x + 2$ | $x^3 + x$ | $x^3 + 3x + 2$ | $x^3 + 1$ | $x^3 + 2x + 1$ | $x^3 + 4x$ | $x^3 + x + 1$ | $x^3 + 3x$ |

点数$N$和$12 - N$出现的次数相同。这一理由对每个$p \ge 5$都成立，而且把满足$2p + 2 - N$的数对$N$两两配对。固定一个非平方数$d \in \mathbb{F}_p$，令$f(x) = x^3 + ax + b$，$f_d(x) = x^3 + d^2 a x + d^3 b$。则$f_d(dx) = d^3 f(x)$，且$d^3$是非平方数。所以$\left(\frac{f_d(dx)}{p}\right) = -\left(\frac{f(x)}{p}\right)$。当$x$遍历$\mathbb{F}_p$时，$dx$也遍历。而@eq:ecff-legendre-count把$y^2 = f(x)$的迹$a_p$变为$y^2 = f_d(x)$时$-a_p$的迹。由于$4(d^2a)^3 + 27(d^3b)^2 = d^6(4a^3 + 27b^2)$，映射$(a, b) \mapsto (d^2 a, d^3 b)$是满足$4a^3 + 27b^2 \neq 0$的数对上的双射。在$\mathbb{F}_5$上取$d = 2$，曲线$y^2 = x^3 + 2x$变为$y^2 = x^3 + 3x$。

::: figure fig:ecff-hasse-interval {fig=t4-ecff-hasse-interval width=0.9}
对素数$p = 101$的哈塞区间$[82, 122]$中的每个整数$N$，这里是满足$4a^3 + 27b^2 \ne 0$、且$y^2 = x^3 + ax + b$有$N$个点的数对$(a, b) \in \mathbb{F}_{101}^2$的个数。每根柱都为正。10 100个数对给出700条有102个点的曲线，即超奇异曲线。
:::

::: check chk:ecff-supersingular
1. $y^2 = x^3 + 1$在$\mathbb{F}_{11}$上是否为超奇异？在$\mathbb{F}_{13}$上是否为超奇异？
2. 哪些点数$\#E(\mathbb{F}_3)$对应于$\mathbb{F}_3$上的超奇异曲线？
3. 由$17 = A^2 + B^2$求$y^2 = x^3 - x$的$a_{17}$，并与表格比较。
:::
