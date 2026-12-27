---
title: 雅可比三重积
---

五边形数定理有一个带第二个变量的推广。C. G. J. 雅可比于1829年在研究椭圆函数时发现了它，其中的和$\sum_k x^k q^{k^2}$是θ函数。我们用E. M. 赖特的双射@wright1965来证明它，该双射用矩形而不是正方形来切割费雷斯图。然后我们由此推出五边形定理和高斯的两个恒等式。

## 该陈述

本节的乘积含有因子$1 + x q^j$和$1 + x^{-1} q^j$。我们考虑关于$q$的形式幂级数，其系数是关于$x$的洛朗多项式，即有限和$\sum_k c_k x^k$，其中$k \in \mathbb{Z}$。这样的级数可以像通常一样相加和相乘，因为乘积的每个系数都是有限和。

::: theorem thm:ptid-triple-product (雅可比三重积) {lean="none: rests on Wright's bijection"}
作为关于$q$的形式幂级数，其系数是关于$x$的洛朗多项式，
$$ \prod_{n \ge 1} (1 - q^n)(1 + x q^n)(1 + x^{-1} q^{n-1}) = \sum_{k = -\infty}^{\infty} x^k q^{k(k+1)/2} , $$ {#eq:ptid-triple-wright}
等价地，
$$ \prod_{n \ge 1} (1 - q^{2n})(1 + x q^{2n-1})(1 + x^{-1} q^{2n-1}) = \sum_{k = -\infty}^{\infty} x^k q^{k^2} . $$ {#eq:ptid-triple-product}
:::

恒等式@eq:ptid-triple-product是**雅可比三重积**。在右边，项$x^k q^{k^2}$在$q^m$固定时具有$|k| \le \sqrt{m}$，因此$q^m$的每一系数都是关于$x$的洛朗多项式。在左边同样成立：$q^m$的系数仅涉及$2n - 1 \le m$的因子。第一种形式@eq:ptid-triple-wright是怀特双射所证明的形式。我们将在证明末尾从它推导出第二种形式。

## 赖特的对应

将@eq:ptid-triple-wright除以$(q; q)_\infty$。该命题变为
$$ \prod_{n \ge 1} (1 + x q^n)(1 + x^{-1} q^{n-1}) = \frac{1}{(q; q)_\infty} \sum_{k = -\infty}^{\infty} x^k q^{k(k+1)/2} . $$ {#eq:ptid-triple-divided}
像@eq:ptid-signed-distinct那样展开左边。每一项从因子$1 + x q^n$中选出正整数的有限集$A$，从因子$1 + x^{-1} q^{n-1}$中选出整数$\ge 0$的有限集$B$。该项为$x^{|A| - |B|} q^{\Sigma A + \Sigma B}$，其中$\Sigma A$是$A$中各元素之和。因此，左边$x^k$的系数，是对满足$|A| - |B| = k$的所有$(A, B)$求和，各项为$q^{\Sigma A + \Sigma B}$。右边则是全部分拆的生成函数乘以$q^{k(k+1)/2}$。对每个$k$，用一个对应证明两者的相等。

设 $|A| = a$ 和 $|B| = b$，因此得 $k = a - b$，并按降序列出元素，$A_1 > \dots > A_a \ge 1$ 和 $B_1 > \dots > B_b \ge 0$。从每个集合中减去一个阶梯形结构：
$$ \alpha_i = A_i - (a - i + 1) , \qquad \beta_i = B_i - (b - i) . $$ {#eq:ptid-wright-staircases}
由于$A_i$每步至少减少1，因此$\alpha_1 \ge \dots \ge \alpha_a \ge 0$，所以$\alpha$是一个至多有$a$个部分的划分，而$\beta$是一个至多有$b$个部分的划分。现在将$\lambda$从三部分构造出来，如@fig:ptid-triple-product所示：

- 左上角的一个$b$行$a$列的矩形；
- $\beta$的各部分中位于矩形右侧的部分，使第$i \le b$行有$a + \beta_i$个格子；
- 共轭$\alpha'$位于矩形下方。它至多有$a$个部分，因为$\alpha$至多有$a$个部分。

::: figure fig:ptid-triple-product {fig=d2-ptid-triple-product width=0.95}
赖特对应作用于数对$A = \{7, 5, 4, 1\}$、$B = \{3, 0\}$，其中$k = 4 - 2 = 2$。去掉阶梯$4, 3, 2, 1$和$1, 0$后，得到$\alpha = 3 + 2 + 2$和$\beta = 2$。分拆$\lambda = 6 + 4 + 3 + 3 + 1$是一个2行4列的彩色矩形，右侧是$\beta$，下方是$\alpha$的共轭$3 + 3 + 1$。它的大小是$20 - 3 = 17$。
:::

楼梯有 $a(a + 1)/2$ 和 $b(b - 1)/2$ 个格子。所以 $\Sigma A + \Sigma B = |\alpha| + |\beta| + a(a + 1)/2 + b(b - 1)/2$，而 $|\lambda| = ab + |\alpha| + |\beta|$。差值是
$$ \frac{a(a + 1)}{2} + \frac{b(b - 1)}{2} - ab = \frac{(a - b)^2 + (a - b)}{2} = \frac{k(k + 1)}{2} . $$ {#eq:ptid-wright-weight}

::: lemma lem:ptid-wright (赖特的对应) {lean="none: a long bijection"}
对每个整数$k$，映射$(A, B) \mapsto \lambda$是从满足$|A| - |B| = k$的数对到全部分拆的双射，并且$\Sigma A + \Sigma B = |\lambda| + k(k + 1)/2$。
:::

::: proof
权是@eq:ptid-wright-weight。我们来求逆映射。设$\lambda$是一个分拆，对其部分数以外的$r$，令$\lambda_r = 0$。数列$f(r) = \lambda_r - r$随$r$严格递减，且$f(r) \to -\infty$。设$b$是最小的满足$f(r + 1) < k$的$r \ge 0$。若数对$(A, B)$存在，这个数就是它的$b$：矩形的第$b$行有$\lambda_b \ge a = b + k$个格子，第$b + 1$行有$\lambda_{b+1} = \alpha'_1 \le a$个格子，因此$f(b) \ge k > f(b + 1)$。

反之，令$a = b + k$。若$k < 0$，则对$r < -k$，有$f(r + 1) \ge -r - 1 \ge k$，因此$b \ge -k$且$a \ge 0$。由$b$的选取，当$b \ge 1$时有$\lambda_b \ge b + k = a$，并且$\lambda_{b+1} \le a$。所以前$b$行包含该矩形，下面各行至多有$a$个格子。对$i \le b$，令$\beta_i = \lambda_i - a$，并令$\alpha$为$(\lambda_{b+1}, \lambda_{b+2}, \dots)$的共轭，它至多有$a$个部分。于是@eq:ptid-wright-staircases还原出$A$和$B$，这两个映射互为逆映射。
:::

::: proof (三重积的证明)
由@lem:ptid-wright和@eq:ptid-euler-product，满足$|A| - |B| = k$的数对的生成函数是$q^{k(k+1)/2} / (q; q)_\infty$。乘以$x^k$，再对$k$求和。这证明了@eq:ptid-triple-divided，@eq:ptid-triple-wright则由乘以$(q; q)_\infty$得到。

对于@eq:ptid-triple-product，将$q$替换为$q^2$，并将$x$替换为$x q^{-1}$，代入@eq:ptid-triple-wright。因式变为$1 - q^{2n}$、$1 + x q^{2n-1}$和$1 + x^{-1} q^{2n-1}$，且$x^k q^{k(k+1)}$变为$x^k q^{k^2}$。该代换将项$x^k q^m$映射为$x^k q^{2m - k}$。左边某一项含有$k \le |A| \le \Sigma A \le m$，因此$2m - k \ge m$。故结果中的每一系数都是有限和，该代换保持和与积。
:::

证明给出的内容比定理更多。对于固定的$k \ge 0$，矩形的大小给分拆排了序，各部分对应@prop:ptid-at-most-k-parts的级数。所以
$$ \sum_{b \ge 0} \frac{q^{b(b + k)}}{(q)_b \, (q)_{b+k}} = \frac{1}{(q; q)_\infty} , $$ {#eq:ptid-durfee-rectangle}
这就是$k = 0$时的@eq:ptid-durfee。@exr:ptid-durfee-rectangle直接用一个$b \times (b + k)$个格子的最大矩形证明了它。

## 特殊情况

每一个使两边都有意义的$x$的取值都构成一个恒等式。五边形定理再次出现。

::: proof (五边形数定理的第二种证明)
将$q$替换为$q^3$，将$x$替换为$-q^{-1}$，代入@eq:ptid-triple-wright。因式变为$1 - q^{3n}$、$1 - q^{3n-1}$和$1 - q^{3n-2}$，合起来得到$(q; q)_\infty$。项$x^k q^{3k(k+1)/2}$变为$(-1)^k q^{k(3k+1)/2}$。将$k$替换为$-k$得到@eq:ptid-pentagonal。和前面一样，项$x^k q^m$变为$\pm q^{3m - k}$，且$3m - k \ge 2m$，所以这个代换是允许的。
:::

两个恒等式来自$x = \pm 1$。它们为高斯所知。

::: corollary cor:ptid-gauss-identities (高斯恒等式) {lean="none: rests on the triple product"}
作为$q$的形式幂级数，
$$ \sum_{k = -\infty}^{\infty} (-1)^k q^{k^2} = \frac{(q; q)_\infty}{(-q; q)_\infty} \qquad \text{and} \qquad \sum_{k \ge 0} q^{k(k+1)/2} = \frac{(q^2; q^2)_\infty}{(q; q^2)_\infty} . $$ {#eq:ptid-gauss}
:::

::: proof
$q^m$在@eq:ptid-triple-product和@eq:ptid-triple-wright中的每个系数都是$x$的洛朗多项式，因此可以令$x = \pm 1$。在@eq:ptid-triple-product中取$x = -1$，左边是$\prod (1 - q^{2n})(1 - q^{2n-1})^2 = (q; q)_\infty \, (q; q^2)_\infty$，由@eq:ptid-odd-distinct得$(q; q^2)_\infty = 1/(-q; q)_\infty$。在@eq:ptid-triple-wright中取$x = 1$，左边是$2 (q; q)_\infty (-q; q)_\infty^2$，因为因子$1 + x^{-1} q^0$等于2。右边，$k$和$-1 - k$给出相同的指数，所以这个和是$k \ge 0$上求和的两倍。除以2，并再次使用$(q; q)_\infty (-q; q)_\infty = (q^2; q^2)_\infty$和@eq:ptid-odd-distinct。
:::

第一个恒等式展开为$1 - 2q + 2q^4 - 2q^9 + 2q^{16} - \dots$，第二个恒等式对三角数$n = 0, 1, 3, 6, 10, \dots$求和$q^n$。每个恒等式说明，一个乘积对分拆进行带符号的计数，且带符号的计数只在平方数或三角数处非零。@exr:ptid-gauss正是这样解读它们的。在@eq:ptid-triple-wright中取$x = -1$得到$0 = 0$，因为因子$1 + x^{-1}$为零，且项$k$和$-1 - k$相消。

::: check chk:ptid-triple-product
1. 将 Wright 的映射应用于 $A = \{3, 1\}$ 和 $B = \{0\}$，并检验权重。
2. 找出满足$k = -1$且被 Wright 映射送到$\lambda = 3 + 1$的配对$(A, B)$。
3. 将$(q; q)_\infty / (-q; q)_\infty$展开至$q^4$，并与@eq:ptid-gauss比较。
:::
