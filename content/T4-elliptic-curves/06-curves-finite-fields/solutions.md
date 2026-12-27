---
title: 答案与解法
---

## 自我检测答案

::: answer chk:ecff-counting
1. $x = 0, 1, 2, 3, 4$模5的立方为$0, 1, 3, 2, 4$，所以$x^3 + 2$取值$2, 3, 0, 4, 1$。模5的平方为1和4，所以各符号为$-1, -1, 0, 1, 1$，和为0。因此$\#E(\mathbb{F}_5) = 6$。2. 这个证明在配方时除以2，而在$\mathbb{F}_2$中2=0。此外，$\mathbb{F}_2$中每个元素都恰有一个平方根，所以计数$1 + \left(\frac{f(x)}{p}\right)$没有意义。3. $\#E(\mathbb{F}_5) = 8$，所以$a_5 = 6 - 8 = -2$，且$|-2| \le 2\sqrt{5} \approx 4.47$。
:::

::: answer chk:ecff-frobenius
1. 对$m \ge 1$，由@prop:ecff-frobenius-hom的(b)部分及归纳法得$\varphi(mP) = \varphi((m - 1)P) + \varphi(P) = m\varphi(P)$。又$\varphi(O) = O$，且$\varphi(-P) = -\varphi(P)$，因为$\varphi$是同态。所以对每个整数$m$都有$\varphi[m] = [m]\varphi$。2. 不在。点$(2, 1)$在曲线上，因为$8 + 2 + 1 = 11 \equiv 1$。它的像$(4, 1)$不在曲线上，因为$64 + 4 + 1 = 69 \equiv 4 \ne 1$。3. $a = 7 + 1 - 8 = 0$。
:::

::: answer chk:ecff-hasse
1. $|8 - N| \le 2\sqrt{7} \approx 5.29$，所以$N \in \{3, 4, \dots, 13\}$。2. 由@lem:ecff-char-poly取$r = s = 1$，得$\deg(1 + \varphi) = 1 + a + q$。这是$\#E(\mathbb{F}_q) + 2a$，所以仅当$a = 0$时才等于计数。3. 这里$a = 0$，所以$\varphi^2 + 7 = 0$。
:::

::: answer chk:ecff-structure
1. 在$\mathbb{F}_5$上：不是，因为$n_1 = 3$必须整除$5 - 1 = 4$。在$\mathbb{F}_7$上：是，$y^2 = x^3 + 2$给出了它。2. $2\sqrt{10007} \approx 200.07$，所以$W = 200$且$2W + 1 = 401$。由于$20^2 = 400 < 401 \le 441 = 21^2$，$m = 21$。3. 设$N = n_1n_2$且$n_1 \mid n_2$，则平方数$n_1^2$整除$N$。由于$N$无平方因子，必有$n_1 = 1$。
:::

::: answer chk:ecff-supersingular
1. 在$\mathbb{F}_{11}$上：是，因为由@prop:ecff-x3-plus-1得$11 \equiv 2 \pmod 3$，共12个点。在$\mathbb{F}_{13}$上：不是，表中给出12个点，所以$a_{13} = 2$且$13 \nmid 2$。2. $\mathbb{F}_3$上的超奇异曲线满足$3 \mid a$和$|a| \le 2\sqrt{3} \approx 3.46$，所以$a \in \{-3, 0, 3\}$，点数为7、4或1。这三种都出现：$y^2 = x^3 + 2x + 1$、$y^2 = x^3 + x$和$y^2 = x^3 + 2x + 2$。3. $17 = 1^2 + 4^2$，其中$B = 4$为偶数且$A + B = 5 \equiv 1 \pmod 4$，所以$A = 1$和$a_{17} = 2$。表中给出16个点，且$18 - 16 = 2$。
:::

::: answer chk:ecff-zeta
1. $a = 6 - 8 = -2$，所以$t_3 = a^3 - 3qa = -8 + 30 = 22$且$\#E(\mathbb{F}_{125}) = 126 - 22 = 104$。2. $a = \alpha + \bar{\alpha} = 4$且$\alpha\bar{\alpha} = 5$，所以曲线在$\mathbb{F}_5$上有$5 + 1 - 4 = 2$个点。于是$t_2 = 16 - 10 = 6$且$\#E(\mathbb{F}_{25}) = 26 - 6 = 20$。3. $a = -3$，所以$Z(E/\mathbb{F}_5, T) = (1 + 3T + 5T^2)/((1 - T)(1 - 5T))$。
:::

## 习题

::: solution exr:ecff-x3-plus-1-f7
模7的立方为$0^3 = 0$、$1^3 = 2^3 = 4^3 = 1$和$3^3 = 5^3 = 6^3 = 6$。所以$x^3 + 1$在$x = 0$时为1，在$x = 1, 2, 4$时为2，在$x = 3, 5, 6$时为0。模7的平方为1、2和4，其中$1 = 1^2 = 6^2$、$2 = 3^2 = 4^2$。所以$x = 0$给出$(0, 1)$和$(0, 6)$。对$x = 1, 2, 4$中的每个值，得到$y = 3$和$y = 4$，共六个点。对$x = 3, 5, 6$中的每个值，得到$y = 0$，共三个点。加上$O$后共有$2 + 6 + 3 + 1 = 12$个点，且$a_7 = 8 - 12 = -4$。
:::

::: solution exr:ecff-a5
$x^3 + x + 1$在$x = 0, 1, 2, 3, 4$处的值为$1, 3, 1, 1, 4$。由于$1 = 1^2 = 4^2$和$4 = 2^2 = 3^2$，仿射点是$(0, 1)$、$(0, 4)$、$(2, 1)$、$(2, 4)$、$(3, 1)$、$(3, 4)$、$(4, 2)$、$(4, 3)$。3不是平方数，所以$x = 1$不给出点。加上$O$后共有9个点，且$a_5 = 6 - 9 = -3$。在@eq:ecff-legendre-count中，符号为$1, -1, 1, 1, 1$，和为3，且$6 + 3 = 9$。
:::

::: solution exr:ecff-x3-minus-x-f7
$x^3 - x$在$x = 0, \dots, 6$处的值为$0, 0, 6, 3, 4, 1, 0$（模7）。模7的平方数是1、2、4。因此$x = 0, 1, 6$给出$(0, 0)$、$(1, 0)$、$(6, 0)$。接着$x = 4$给出$(4, 2)$和$(4, 5)$，$x = 5$给出$(5, 1)$和$(5, 6)$。数值6和3不是平方数。有$O$时共有8个点，所以有$a_7 = 0$和$7 \mid a_7$：曲线是超奇异的，这与@prop:ecff-x3-minus-x对$7 \equiv 3 \pmod 4$的预测相符。
:::

::: solution exr:ecff-lean-nine
有限类型`ZMod 5 × ZMod 5`有25个元素，且`ZMod 5`中的相等性是可判定的，因此`decide`检查了这25对元素。

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Data.Fintype.Prod

example : (Finset.univ.filter
    (fun p : ZMod 5 × ZMod 5 => p.2 ^ 2 = p.1 ^ 3 + p.1 + 1)).card = 8 := by
  decide
```

8个点对是@exr:ecff-a5的仿射点。
:::

::: solution exr:ecff-no-twenty
由@thm:ecff-hasse，$|12 - N| \le 2\sqrt{11} \approx 6.63$，可知$|12 - N| \le 6$和$6 \le N \le 18$。计数20位于外部，因此没有曲线在$\mathbb{F}_{11}$上具有20个点。允许的计数是$6, 7, \dots, 18$。
:::

::: solution exr:ecff-char-two
在$x = 0$处，方程是$y^2 + y = 0$，解为$y = 0$和$y = 1$。在$x = 1$处，方程是$y^2 + y = 1$，但对两个$y \in \mathbb{F}_2$都有$y^2 + y = 0$。因此$E(\mathbb{F}_2) = \{O, (0, 0), (0, 1)\}$有3个点，且$a = 2 + 1 - 3 = 0$。由于$2 \mid 0$，曲线是超奇异的。于是$t_2 = a^2 - 2q = -4$和$\#E(\mathbb{F}_4) = 4 + 1 + 4 = 9$。
:::

::: solution exr:ecff-group-x3-plus-2
(a) 由@prop:glaw-formulas可知，过$P = (0, 3)$点的切线斜率为$3x^2/(2y) = 0$，因此该直线为$y = 3$。它与曲线的交点满足$x^3 + 2 = 9$，即$x^3 = 0$，是一个三重根，位于$x = 0$。所以切线上的第三个点就是$P$本身，且$2P = -P = (0, 4)$。故有$3P = O$。

(b) 在$Q = (3, 1)$处，斜率是$3 \cdot 9/2 = 27/2 \equiv 6 \cdot 4 = 24 \equiv 3$，所以切线是$y = 3x - 8 \equiv 3x + 6$。代入得$9x^2 + 36x + 36 = x^3 + 2$，这在模7下是$x^3 - 2x^2 + 6x + 1 = 0$。这是$(x - 3)^3$，因为$27 \equiv 6$且$-27 \equiv 1$。所以$Q$也是一个拐点，且$3Q = O$。$P$的倍数是$O$、$(0, 3)$和$(0, 4)$，其中不包含$Q$。

(c) 子群$\langle P \rangle$和$\langle Q \rangle$的阶都是3，且只交于$O$。所以这9个点$iP + jQ$（$0 \le i, j \le 2$）互不相同，它们就是$E(\mathbb{F}_7)$的全部点，有9个。因此$(i, j) \mapsto iP + jQ$是同构$\mathbb{Z}/3 \times \mathbb{Z}/3 \to E(\mathbb{F}_7)$。
:::

::: solution exr:ecff-extension-2x-plus-1
这里 $a = 5 + 1 - 7 = -1$。方程 $T^2 + T + 5$ 的根是 $\alpha, \bar{\alpha} = (-1 \pm i\sqrt{19})/2$，因为 $1 - 20 = -19$。那么 $t_2 = a^2 - 2q = 1 - 10 = -9$，所以 $\#E(\mathbb{F}_{25}) = 26 + 9 = 35$。而且 $t_3 = a^3 - 3qa = -1 + 15 = 14$，所以 $\#E(\mathbb{F}_{125}) = 126 - 14 = 112$。对 $\mathbb{F}_{25}$ 和 $\mathbb{F}_{125}$ 的直接计数得到相同的数值。
:::

::: solution exr:ecff-order-0-1
第一步得到$W = 20$、$L = 82$和$m = 7$。第二步将$jP$存入$j = 0, \dots, 6$。在$k = 0$处，点$Q = 82P = -2P$在表中具有$-Q = 2P$，因此$M = 82 + 0 + 2 = 84$。第7步遍历$84 = 2 \cdot 2 \cdot 3 \cdot 7$。首先$42P = 2 \cdot 21P = O$，所以$M = 42$。然后$21P = O$，所以$M = 21$。接着$7P = (28, 8) \ne O$和$3P = (72, 5) \ne O$，因此$M$保持为21。$P$的顺序是21。由于$21 < 4\sqrt{101}$，值84无需进行$\#E(\mathbb{F}_{101})$；事实上，计数为105。
:::

::: solution exr:ecff-all-f5
当$4a^3 + 27b^2 \equiv 4a^3 + 2b^2 \equiv 0 \pmod 5$时，曲线是奇异的。这种情况出现在5对$(0, 0)$、$(2, 2)$、$(2, 3)$、$(3, 1)$、$(3, 4)$上。对其余20对，@eq:ecff-legendre-count给出这些计数：

| $a \backslash b$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| 0 | 奇异 | 6 | 6 | 6 | 6 |
| 1 | 4 | 9 | 4 | 4 | 9 |
| 2 | 2 | 7 | 奇异 | 奇异 | 7 |
| 3 | 10 | 奇异 | 5 | 5 | 奇异 |
| 4 | 8 | 8 | 3 | 3 | 8 |

哈塞界允许 $|6 - N| \le 2\sqrt{5} \approx 4.47$，即 $2 \le N \le 10$。所有九个值均出现：2 出现一次，3 出现两次，4 出现三次，5 出现两次，6 出现四次，7 出现两次，8 出现三次，9 出现两次，10 出现一次。这与 @thm:ecff-deuring一致。
:::

::: solution exr:ecff-37a-compute
`TestHasse37a`在`examples/T4/ecfp/ecfp_test.go`中运行这一计算。除37外，共有9591个素数$p < 10^5$，且对每个素数都有$|a_p| \le 2\sqrt{p}$。$a_p/(2\sqrt{p})$的最大值约为$0.99756$，在$p = 26699$处取到，此时$a_p = 326$。最小值约为$-0.99750$，在$p = 49531$处取到，此时$a_p = -444$。恰好有31个素数满足$a_p = 0$，最前面的几个是17、19、257和311。从$-1$到$1$的十个区间内的计数为
$$ 496, \ 862, \ 1092, \ 1110, \ 1231, \ 1245, \ 1193, \ 1006, \ 847, \ 509 . $$
半圆预测约为 $499, 866, 1054, 1163, 1213, 1213, 1163, 1054, 866, 499$。两个列表在每个区间内的差异约为5%。
:::

::: solution exr:ecff-degree-form
（a）将@lem:ecff-char-poly应用于$-s + r\varphi$：次数是$(-s)^2 + a(-s)r + qr^2 = qr^2 - ars + s^2$。

（b）由（a），$Q(x, y) = qx^2 - axy + y^2$是次数，所以对整数$r$和$s$有$Q(r, s) \ge 0$。对有理数$x = r/d$和$y = s/d$，有$Q(x, y) = Q(r, s)/d^2 \ge 0$。有理数在实数中稠密，且$Q$连续，因此在$\mathbb{R}^2$上有$Q \ge 0$。

（c）对于$y = 1$，多项式$qx^2 - ax + 1$没有两个不同的实根，因为它永不取负值。因此它的判别式$a^2 - 4q$至多为0，这正是哈塞界。
:::

::: solution exr:ecff-families
(a) $x^3 + Ax$的判别式是$-4A^3 \ne 0$，所以对奇素数$p$，曲线是椭圆曲线。令$f(x) = x^3 + Ax$。则$f(-x) = -f(x)$，由@thm:qres-supplements知对$p \equiv 3 \pmod 4$有$\left(\frac{-1}{p}\right) = -1$。如同@prop:ecff-x3-minus-x的证明，$\left(\frac{f(x)}{p}\right)$的和$S$满足$S = -S$。所以$S = 0$，计数为$p + 1$。

（b）$x^3 + B$的判别式是$-27B^2 \ne 0$，其中$p \ge 5$。由于$\gcd(3, p - 1) = 1$，映射$x \mapsto x^3$是$\mathbb{F}_p$上的双射，正如同在@prop:ecff-x3-plus-1的证明中一样。因此$x^3 + B$恰好遍历$\mathbb{F}_p$一次。由@prop:qres-half，符号之和为0，计数为$p + 1$。
:::

::: solution exr:ecff-fp2-torsion
由@prop:ecff-x3-minus-x知迹为0，因此@eq:ecff-char-poly变为$\varphi^2 + p = 0$，即$\varphi^2 = -p$。由@prop:ecff-frobenius-hom(c)可知，$E(\mathbb{F}_{p^2})$是$\varphi^2 - 1 = -(p + 1)$的核。一个点被$-(p + 1)$杀死当且仅当它被$p + 1$杀死，所以$E(\mathbb{F}_{p^2}) = E[p + 1]$。由于$p \nmid p + 1$，由@prop:ecff-degree(d)得$E[p + 1] \cong \mathbb{Z}/(p + 1) \times \mathbb{Z}/(p + 1)$。对于$p = 7$，此预测有$64$个点。@thm:ecff-extension-count一致：$\alpha = i\sqrt{7}$，$t_2 = -14$和$49 + 1 + 14 = 64$。
:::

::: solution exr:ecff-fp-structure
由@prop:ecff-x3-minus-x，得$\#E(\mathbb{F}_p) = p + 1$。将$E(\mathbb{F}_p) \cong \mathbb{Z}/n_1 \times \mathbb{Z}/n_2$按@thm:ecff-structure的形式写出，其中包含$n_1 \mid n_2$、$n_1n_2 = p + 1$和$n_1 \mid p - 1$。点$O$、$(0, 0)$、$(1, 0)$、$(-1, 0)$满足$2P = O$。循环群至多有两个元素满足$2P = O$，因此$n_1 \ne 1$成立。$\mathbb{Z}/n_1 \times \mathbb{Z}/n_2$中每个被2消去的元素，其两个坐标均被2消去，且这样的元素仅有4个当且仅当$n_1$为偶数。接下来，$n_1^2$整除$n_1n_2 = p + 1$，所以$n_1$同时整除$p + 1$和$p - 1$，因而也整除它们的差2。故$n_1 = 2$和$n_2 = (p + 1)/2$。
:::

::: solution exr:ecff-supersingular-counts
对于$p \ge 5$，超奇异曲线具有$a_p = 0$，如@def:ecff-supersingular所示。因此，$T^2 + p$的根为$\alpha = i\sqrt{p}$和$\bar{\alpha} = -i\sqrt{p}$。当$n$为奇数时，$\bar{\alpha}^n = -\alpha^n$，所以$t_n = 0$和$\#E(\mathbb{F}_{p^n}) = p^n + 1$。当$n = 2k$为偶数时，$\alpha^n = \bar{\alpha}^n = (-p)^k$，所以
$$ \#E(\mathbb{F}_{p^n}) = p^n + 1 - 2(-p)^{n/2} . $$
$\mathbb{F}_{p^n}$的迹是$t_n$，其中的上界为$2p^{n/2}$。当$n$为奇数时，$|t_n| = 0 < 2p^{n/2}$。当$n$为偶数时，$|t_n| = 2p^{n/2}$，因此取等号。
:::

::: solution exr:ecff-hasse1936
（a）由@thm:ecff-extension-count，$\alpha^n + \beta^n = q^n + 1 - \#E(\mathbb{F}_{q^n})$，所以$|\alpha^n + \beta^n| \le Cq^{n/2}$。@thm:ecff-extension-count的证明仅使用$\alpha + \beta = a$和$\alpha\beta = q$，而不依赖哈塞界。因此级数的各项被$C(\sqrt{q}\,|T|)^n$所限制，且可与$|T| < q^{-1/2}$处的几何级数比较而收敛。

(b) 对于$|T| < \min(1/|\alpha|, 1/|\beta|)$，将两个几何级数相加：$\sum_n \alpha^n T^n = \alpha T/(1 - \alpha T)$，以及同样的处理$\beta$。因此，(a) 中的级数，在圆盘$|T| < q^{-1/2}$上是全纯的，它在0附近与有理函数$R(T) = \alpha T/(1 - \alpha T) + \beta T/(1 - \beta T)$一致。由恒等定理可知，$R$可全纯地延拓到整个圆盘。若$\alpha \ne \beta$，则$R$在$1/\alpha$处有一个极点，因为第二项在那里是有限的。若$\alpha = \beta$，则$R = 2\alpha T/(1 - \alpha T)$也在$1/\alpha$处有一个极点。所以$|1/\alpha| \ge q^{-1/2}$，即$|\alpha| \le \sqrt{q}$，同样适用于$\beta$。

（c）$|\alpha||\beta| = q$和两个因数都至多为$\sqrt{q}$，所以两者均等于$\sqrt{q}$。则$|a| = |\alpha + \beta| \le 2\sqrt{q}$，因此$a^2 \le 4q$。
:::

::: solution exr:ecff-deuring1941
（a）项$x = 0$在$k \ge 1$时为0。群$\mathbb{F}_p^\times$是阶为$p - 1$的循环群；设$g$生成该群。若$(p - 1) \mid k$，则对任意$x^k = 1$，其和为$p - 1 \equiv -1$。否则$g^k \ne 1$，且对$\mathbb{F}_p^\times$上的和$S$满足$g^kS = S$，因为$x \mapsto gx$置换$\mathbb{F}_p^\times$。所以$S = 0$。

(b) 代入 $m = (p - 1)/2$。由欧拉准则（@thm:qres-euler-criterion），$\left(\frac{f(x)}{p}\right) \equiv f(x)^m \pmod p$，当 $f(x) = 0$时也成立。写出 $f^m = \sum_k c_kx^k$，次数为 $3m < 2(p - 1)$。项 $k = 0$贡献 $pc_0 \equiv 0$。由（a）知，在 $k \ge 1$中仅 $k = p - 1$有贡献，其贡献为 $-c_{p-1} = -c$。因此 $\sum_x \left(\frac{f(x)}{p}\right) \equiv -c$，且 $a_p = -\sum_x \left(\frac{f(x)}{p}\right) \equiv c \pmod p$由 @eq:ecff-legendre-count得出。故 $p \mid a_p$当且仅当 $c = 0$。

（c）对于$f = x^3 - x$、$f^m = x^m(x^2 - 1)^m$和$c$，$x^{2m - m} = x^m$是$(x^2 - 1)^m$中【x^{2m-m}=x^m】的系数。这个多项式只有偶次幂项。对于$p \equiv 3 \pmod 4$，$m$是奇数，所以$c = 0$。于是$p \mid a_p$，且$|a_p| \le 2\sqrt{p} < p$迫使$a_p = 0$。对于$p = 13$，$m = 6$和$c = \binom{6}{3}(-1)^3 = -20 \equiv 6 \pmod{13}$。确实$a_{13} = 6$。
:::
