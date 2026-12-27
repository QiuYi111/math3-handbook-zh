---
title: 实际中的因式分解
---

到目前为止的这些检验都在回答同一个问题：$f$是否不可约？计算机代数系统在因式存在时，还必须把它们找出来。本节介绍它如何做到这一点，先介绍在$\mathbb{F}_p$上的做法，再介绍在$\mathbb{Z}$上的做法。我们证明主要步骤，其余步骤只作概述。

## 在有限域上

最简单的方法是扩展@alg:irrt-finite-field。依次尝试次数为$1, 2, \dots$的monic多项式$g$，并将$f$反复除以$g$。由此找到的因式是不可约的，因为它的因式次数更小，且已在前面被除尽。当余式的次数小于当前次数的两倍时，搜索停止，此时余式即为不可约的。该包中的函数`FactorFp`就是以这种方式工作的，其测试验证了对于$\mathbb{F}_2$、$\mathbb{F}_3$、$\mathbb{F}_5$和$\mathbb{F}_7$上的许多随机多项式，因式乘积能还原出$f$。例如，
$$ x^5 + x + 1 = (x^2 + x + 1)(x^3 + x^2 + 1) \quad \text{over } \mathbb{F}_2 . $$

其代价的增长约为$p^{n/2}$，对于大的$p$或$n$来说太慢。有三个步骤能做得更好，它们来自@prop:irrt-frobenius-product。

1. *重复因式。* 由@lem:irrt-squarefree，如果$f$有平方因式，那么该因式整除$\gcd(f, Df)$。所以只要$Df = 0$不成立，非常数多项式$\gcd(f, Df)$就是$f$的真因式。若$Df = 0$，则$f$中只出现形如$x^{pk}$的幂，并且由弗罗贝尼乌斯映射可知，对某个$h$有$f = h^p$。无论哪种情况，问题都归结为无平方因式的多项式。
2. *不同的次数。* 设无平方因式多项式$f$。则$f$与$x^{p^d} - x$的最大公因式，是$f$中次数整除$d$的那些不可约因式的乘积。依次取$d = 1, 2, 3, \dots$，并除去已经找到的因式，就可按次数把因式分开。幂$x^{p^d}$用反复平方的方法在模$f$下计算，所以它的系数不会变得很大。
3. *相同的次数。* 若干个次数相同的不可约因式的乘积，还需要再做一步，例如用下面介绍的贝尔坎普方法。

第二步给出本的测试，程序包`fpoly`中的函数`IsIrreducible`用的就是它。在$\mathbb{F}_p$上，次数为$n$的多项式$f$不可约，当且仅当对所有$d = 1, \dots, \lfloor n/2 \rfloor$都有$\gcd(f, x^{p^d} - x) = 1$。事实上，若$f$可约，则它有一个次数为$d \leq n/2$的不可约因式，该因式整除$x^{p^d} - x$。反过来，$x^{p^d} - x$的不可约因式次数至多为$d < n$，而次数为$n$的不可约多项式$f$不能被它们整除。

## 贝尔坎普方法

贝尔坎普于1967年发现，线性代数可以用来分解无平方因式的多项式@berlekamp1967。设$f$是首一的、次数为$n$的、无平方因式的多项式，它有$r$个不可约因式$g_1, \dots, g_r$。令$A = \mathbb{F}_p[x]/(f)$，这是$\mathbb{F}_p$上的向量空间，基为$1, x, \dots, x^{n-1}$。$A$上的弗罗贝尼乌斯映射$\beta \mapsto \beta^p$是可加的，并且固定$\mathbb{F}_p$中的元素，所以它是线性映射$Q$。令$B$为$Q - I$的核，即所有满足$\beta^p = \beta$的$\beta$组成的集合。

第七章的中国剩余定理表明，$A$同构于域$K_i = \mathbb{F}_p[x]/(g_i)$的乘积。在域$K_i$中，方程$\beta^p = \beta$的解是$x^p - x$的根。根据费马小定理，这些解就是$\mathbb{F}_p$中的$p$个元素；根据@thm:pring-roots，没有别的解。因此，$B$对应于各个分量$c_i$都属于$\mathbb{F}_p$的元组$(c_1, \dots, c_r)$，并且
$$ \dim B = r , $$
$f$的不可约因式个数。对$Q - I$的矩阵进行高斯消元，得到$B$。若$\dim B = 1$，则$f$是不可约的。否则取$B$中不是常数的$h$。然后对$h \equiv c_i$模$g_i$，其中常数$c_i$并非全相等。
$$ f = \prod_{c \in \mathbb{F}_p} \gcd(f, h - c) $$
将 $f$ 分解为至少两个非常数因子，因为 $\gcd(f, h - c)$ 是 $g_i$ 与 $c_i = c$ 的乘积。

::: example ex:irrt-berlekamp (贝尔坎普方法的一个小例子)
设$f = x^3 + x + 2$在$\mathbb{F}_5$上的形式如下。模$f$计算得$x^5 \equiv 3x^2 + x + 2$和$x^{10} \equiv 4x^2 + 2$。所以$Q$把$1, x, x^2$映到$1$、$2 + x + 3x^2$和$2 + 4x^2$。$Q - I$的核由满足$a_1 + a_2 = 0$的$a_0 + a_1 x + a_2 x^2$组成，因此$\dim B = 2$，而$f$有两个不可约因式。取$h = x - x^2$。于是$\gcd(f, h - 3) = x + 1$和$\gcd(f, h - 2) = x^2 - x + 2$，与@ex:irrt-cubics-f5中的一致。
:::

贝尔坎普方法的代价约为$n$的某个幂乘以$p$。后来的方法用$B$中的随机元素，把因子$p$换成$\log p$的幂。细节见 Knuth@knuth1997，以及 Lidl 与 Niederreiter@lidl1997。

## 在整数上

$f$在$\mathbb{Z}$上的因式的系数有界，所以候选只有有限多个。这个界来自复根。

::: proposition prop:irrt-factor-bound (因式系数的界)
令$f = a_n x^n + \dots + a_0$在$\mathbb{Z}[x]$中为$n \geq 1$次，且设
$$ B = 1 + \max_{i < n} \frac{\lvert a_i \rvert}{\lvert a_n \rvert} . $$

1. $f$的每个复根$z$都满足$\lvert z \rvert < B$。
2. 如果$g = b_k x^k + \dots + b_0$在$\mathbb{Z}[x]$中整除$f$，则$\lvert b_j \rvert \leq \lvert b_k \rvert \binom{k}{j} B^{k - j}$对每一个$j$成立，且$\lvert b_k \rvert \leq \lvert a_n \rvert$。
:::

::: proof
1. 设$M = \max_{i < n} \lvert a_i \rvert$。若$M = 0$，则唯一的根是$0$，且$B = 1$。设$M > 0$和$\lvert z \rvert \geq B$。则$\lvert z \rvert > 1$，且
$$ \Big\lvert \sum_{i < n} a_i z^i \Big\rvert \leq M \sum_{i < n} \lvert z \rvert^i = M \frac{\lvert z \rvert^n - 1}{\lvert z \rvert - 1} < \frac{M}{\lvert z \rvert - 1} \lvert z \rvert^n \leq \lvert a_n \rvert \lvert z \rvert^n , $$
因为$\lvert z \rvert - 1 \geq B - 1 = M / \lvert a_n \rvert$。所以$a_n z^n$无法消去其他项，且$f(z) \neq 0$。
2. 首项系数$b_k$整除$a_n$，所以$\lvert b_k \rvert \leq \lvert a_n \rvert$。由代数基本定理，$g = b_k (x - z_1) \cdots (x - z_k)$在$\mathbb{C}$上成立，且每个$z_i$都是$f$的根，所以$\lvert z_i \rvert < B$。展开后得$b_j = \pm b_k e_{k-j}$，其中$e_m$是根的$m$个乘积之和。它有$\binom{k}{m}$项，每项按绝对值都小于$B^m$。因此$\lvert b_j \rvert \leq \lvert b_k \rvert \binom{k}{k-j} B^{k-j}$，且$\binom{k}{k-j} = \binom{k}{j}$。
:::

对于$x^4 + 4$，我们得到$B = 5$；首一二次因式满足$\lvert b_1 \rvert \leq 2 \cdot 5 = 10$和$\lvert b_0 \rvert \leq 25$。真正的因式$x^2 \pm 2x + 2$远在这些界之内。@fig:irrt-factor-bound展示了一个更大的例子。这个界很粗略，也有更精细的界@knuth1997，但任何有限的界都能使搜索只涉及有限多个候选。

::: figure fig:irrt-factor-bound {fig=a4-irrt-factor-bound width=0.9}
@prop:irrt-factor-bound的界限适用于$f = x^6 + x^5 - 3x^4 + x^3 + x^2 - 9x + 3 = (x^3 - 3x + 1)(x^3 + x^2 + 3)$，其中$B = 10$。左图：$f$在平面上的复根，全部位于半径为$B$的圆内。这些根位于半径为1.9的虚线圆内部。右图：对于一个三次首一因式，系数$x^j$的界限为$\binom{3}{j} 10^{3-j}$，以对数刻度显示为高柱状图，与因式$x^3 - 3x + 1$的系数$1, 3, 0, 1$对应的低柱状图并列。
:::

在限定范围内穷举所有整数多项式仍然慢得不可接受。1969年，扎森豪斯提出了如今系统所采用的方案[@zassenhaus1969]：

1. 使$f$为本原且无平方因子；
2. 选取素数$p$，使它不整除首项系数，并且使$\overline{f}$无平方因式；然后把$\overline{f}$在$\mathbb{F}_p$上分解；
3. 把模$p$的因式提升为模$p^k$的因式，其中$p^k$大于@prop:irrt-factor-bound所给界的两倍；这一步用到亨泽尔引理，它是牛顿法的一种形式；
4. 对于每组提升后的因式，将它们相乘，取系数在$-p^k/2$与$p^k/2$之间的模$p^k$，并通过除法检验乘积是否为$f$在$\mathbb{Z}$上的因式。

步骤 3 中的选择$p^k > 2 \cdot \text{bound}$保证了步骤 4 可行。对于首一多项式$f$，它在$\mathbb{Z}$上的首一因式模$p^k$同余于若干提升后因式的乘积，其系数是相应范围内唯一的代表元。步骤 4 是$x^4 + 1$耗费时间的地方。无论模哪个素数，它都至少有两个因式，算法必须逐一尝试各子集，才能断定只有整个乘积，即$f$自身，整除$f$。若多项式的次数很大，而且模每个素数都分解成许多部分，子集的个数会呈指数增长。1982年发展出的一种基于格方法消除了这种增长。

::: check chk:irrt-factoring
1. 计算$f = x^3 + x^2 + x + 1$在$\mathbb{F}_2$上的$\gcd(f, Df)$，并找出重复因式。
2. 在$\mathbb{F}_3$上计算$\gcd(x^4 + 1, x^9 - x)$。这说明了$x^4 + 1$的因式有什么特点？
3. 计算$B$在$f = 2x^3 - 5x + 3$处的值，并给出因子$x + b_0$系数的上界。
4. 为什么兰兰的计划第4步需要$p^k$大于两倍的界，而不是仅仅大于这个界？
:::
