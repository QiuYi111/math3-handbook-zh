---
title: 公倍数
---

回到开头的公交车。公交A每4分钟发一班，公交B每6分钟发一班。公交A的发车时间是4的倍数，公交B的发车时间是6的倍数。@fig:gcl-buses在一条分钟轴上同时画出了两者的发车时间。两个列表中都有的时间是12、24、36，等等。这些是4和6的公倍数，其中最小的是12。

::: figure fig:gcl-buses {fig=s10-gcl-buses width=0.85}
数轴上方每4一格跳一次，下方每6一格跳一次。它们在12、24、36相遇，这些是4和6的公倍数。
:::

::: definition def:gcl-lcm (最小公倍数) {lean="none: the school definition as the smallest common multiple; Mathlib defines Nat.lcm a b as a * b / Nat.gcd a b and proves Nat.lcm_dvd"}
两个数的公倍数，是能被这两个数同时整除的数。两个数$a$和$b$的**最小公倍数**，是它们所有大于0的公倍数中最小的一个。我们把它记作$\operatorname{lcm}(a, b)$。
:::

所以 $\operatorname{lcm}(4, 6) = 12$。乘积$a \times b$总是公倍数，因此最小公倍数不会大于$a \times b$。但它可以更小：$4 \times 6 = 24$，并且$\operatorname{lcm}(4, 6) = 12$。

在@fig:gcl-buses中，所有的公倍数12、24和36都是12的倍数。这并非偶然。

::: proposition prop:gcl-multiples-of-lcm (每个公倍数都是最小公倍数的倍数)
设$L = \operatorname{lcm}(a, b)$。$a$和$b$的每个公倍数都是$L$的倍数。
:::

::: proof
设$m$是$a$和$b$的公倍数。把$m$除以$L$，余数设为$m = q \times L + r$，其中余数$r$小于$L$。$m$和$q \times L$都是$a$的倍数，所以它们的差$r$也是$a$的倍数。同样地，$r$是$b$的倍数。如果$r$大于0，它就是比$L$更小的公倍数。这是不可能的。所以$r = 0$，并且$m = q \times L$是$L$的倍数。
:::

::: example ex:gcl-lcm (最小公倍数)
1. $\operatorname{lcm}(4, 6) = 12$.
2. $\operatorname{lcm}(12, 18) = 36$：18的倍数是18、36、54、……，其中36是第一个能被12整除的。
3. $\operatorname{lcm}(5, 7) = 35$。两个数互质时，最小公倍数就是它们的乘积。
4. $\operatorname{lcm}(6, 18) = 18$，因为6整除18。
5. $\operatorname{lcm}(8, 12) = 24$.
:::

::: example ex:gcl-lcm-non (一个反例)
Mia说12和18的最小公倍数是$12 \times 18 = 216$。216确实是公倍数。但36是更小的公倍数，所以216不是最小的。只有当两个数互质时，它们的乘积才等于最小公倍数。
:::

## 公分母

要把$\tfrac{1}{4} + \tfrac{1}{6}$相加，先把两个分数写成同分母。4和6的任意公倍数都可以，但用最小的12，数会小一些：$\tfrac{1}{4} + \tfrac{1}{6} = \tfrac{3}{12} + \tfrac{2}{12} = \tfrac{5}{12}$。

::: example ex:gcl-method-denominator (用最小公分母相加)
求 $\tfrac{5}{12} + \tfrac{7}{18}$。

第1步：求$\operatorname{lcm}(12, 18)$。18的倍数是18、36、……，12能整除36。所以公分母是36。

第2步：把每个分数的分母都写成36：$\tfrac{5}{12} = \tfrac{15}{36}$，因为$36 \div 12 = 3$。还有$\tfrac{7}{18} = \tfrac{14}{36}$，因为$36 \div 18 = 2$。

第3步：相加分子：$\tfrac{15}{36} + \tfrac{14}{36} = \tfrac{29}{36}$。

第4步：检查是不是最简分数：29是质数，不能整除36，所以$\tfrac{29}{36}$已经是最简分数。
:::

::: pitfall pit:gcl-mix-up (公约数还是公倍数？)
最大公约数不会大于两个数中较小的数。最小公倍数不会小于两个数中较大的数。对于12和18，$\gcd = 6$，$\operatorname{lcm} = 36$。如果答案违反了这些规则，说明你把这两个概念弄混了。铺砖时，两边都要铺满，需要找公约数。两次发车的时间重合，需要找公倍数。
:::

::: check chk:gcl-common-multiples
1. 列出 6 和 8 的前三个公倍数，并求 $\operatorname{lcm}(6, 8)$。
2. 求 $\operatorname{lcm}(9, 12)$ 和 $\operatorname{lcm}(7, 9)$。
3. 用最小公倍数作公分母，计算$\tfrac{3}{8} + \tfrac{5}{12}$。
4. 一盏灯每10秒闪一次，另一盏灯每15秒闪一次。它们现在同时闪了一次。它们下一次同时闪是什么时候？
:::
