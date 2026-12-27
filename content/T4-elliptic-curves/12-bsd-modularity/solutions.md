---
title: 答案与解法
---

## 自我检测

::: answer chk:bsdm-heuristic
1. $N_{13} = 13 + 1 - (-2) = 16$，所以因式是 $16/13 \approx 1.231$。2. Hasse 的界限给出 $|N_2 - 3| \le 2\sqrt{2} \approx 2.83$，且 $N_2 \ge 1$ 因为 $O$。所以 $N_2 \in \{1, 2, 3, 4, 5\}$，因式是 $1/2$，$1$，$3/2$，$2$ 或 $5/2$。3. 从 $10^3$ 到 $10^6$，数值 $\log X$ 翻倍，因此 $(\log X)^2$ 以因子 4 增长。预测涉及 $5 \cdot 4 = 20$。
:::

::: answer chk:bsdm-l-function
1. 在良好的素数 5 处，$a_{25} = a_5a_5 - 5a_1 = 4 - 5 = -1$。在 3 处，$a_{27} = a_3a_9 - 3a_3 = (-3)(6) - 3(-3) = -18 + 9 = -9$。2. 曲线 11a3 有 $\Delta = -11$ 和 $c_4 = 16$。由于 $11 \nmid 16$，在 11 处的约化是乘法的，因此 $N = 11$，曲线是半稳定性的。曲线 $y^2 = x^3 - x$ 在 2 处有加法约化，所以它不是。3. 第一项是 $a_1e^{-2\pi t/\sqrt{N}}$，带有 $a_1 = 1$。其余部分是 $e^{-2\pi t/\sqrt{N}}\sum_{n \ge 2} a_n e^{-2\pi(n - 1)t/\sqrt{N}}$，由于 $|a_n| \le n^2$，这个和当 $t \to \infty$ 时趋于 0。
:::

::: answer chk:bsdm-conjecture
1. 这里 $r_{\mathrm{an}} = 0$，因此弱形式预测秩为 0：$E(\mathbb{Q})$是有限的。2. $6.3460465214/25 = 0.2538418609$，表中$L(E, 1)$的值保留十位有效数字。3. 每一项都带有因子 $e^{-2\pi n/\sqrt{N}}$，当 $N$较小时，相邻因子的比值 $e^{-2\pi/\sqrt{N}}$很小。对于 $N = 11$，其值为 $0.15$。
:::

::: answer chk:bsdm-modular
1. 是的：它的行列式是 $12 - 11 = 1$，且 $11 \mid 11$。对于 $\begin{pmatrix} 2 & 1 \\ 3 & 2 \end{pmatrix}$，底行给出 $(3 : 2) = (1 : 2 \cdot 3^{-1}) = (1 : 8) = (1 : -3)$在 $\mathbb{P}^1(\mathbb{F}_{11})$中，因为 $3^{-1} = 4$。所以代表元是 $ST^{-3}$。2. $37 + 1 = 38$。3. $b_2^2 - 2 = 4 - 2 = 2 = b_4$，且 $b_2b_3 = (-2)(-1) = 2 = b_6$。
:::

::: answer chk:bsdm-fermat
1. $\Delta = 16(3 \cdot 5 \cdot 8)^2 = 16 \cdot 14400 = 230400$和$c_4 = 16(9 + 15 + 25) = 784$。2. 这三个数两两互质，因此至多有一个是偶数。如果三个数都是奇数，那么$a^p + b^p$将是偶数，而$c^p$是奇数。3. 这种矛盾将消失。要排除这种情况，需要更多关于费尔马最后定理中系数形式的信息，例如其系数的具体内容。
:::

::: answer chk:bsdm-known
1. @thm:bsdm-gross-zagier-kolyvagin。根数为$-1$，且$L'(E, 1) = 0.306 \ne 0$，误差界见@prop:bsdm-37-check，所以$r_{\mathrm{an}} = 1$。2. 其解析秩为偶数且非零，所以至少是2。定理对此没有说明。3. 强形式假设 Ш$(E)$有限，而对任何满足$r_{\mathrm{an}} \ge 2$的曲线，这都未知。所以$m$是否不存在尚不清楚，公式只是对此作出预测。
:::

## 练习题

::: solution exr:bsdm-traces-37
模 2 时，$x^3 - x$在$x = 0$和$x = 1$处为 0，$y^2 + y = 0$有两个根$0$和$1$。有$O$时共有 5 个点，且$a_2 = 3 - 5 = -2$。模 3 时，$x^3 - x = 0$对每一个$x$都成立（由费马小定理），且$y^2 + y = 0$的根为$0$和$2$。这样共有 6 个点和$O$，所以$a_3 = 4 - 7 = -3$。模 5 时，$x^3 - x$在$x = 0, \dots, 4$处取值为$0, 0, 1, 4, 0$。方程$y^2 + y = 0$的根为$0$和$4$。方程$y^2 + y = 1$的判别式为$5 \equiv 0$，有一个根$y = 2$。方程$y^2 + y = 4$的判别式为$17 \equiv 2$，不是平方数，因此无根。这样得到$3 \cdot 2 + 1 = 7$个点和$O$，所以$a_5 = 6 - 8 = -2$。这些是第六章的值。因式$N_p/p$为$5/2$、$7/3$和$8/5$。
:::

::: solution exr:bsdm-conductor-32
(a) 对于$y^2 = x^3 + ax + b$、$\Delta = -16(4a^3 + 27b^2)$和$c_4 = -48a$，结合$a = -1$、$b = 0$可得$\Delta = 64 = 2^6$和$c_4 = 48$。$\Delta$的唯一素因子是 2。(b) 以$u = 2$作变量替换，会得到一个判别式为$2^{-12}\Delta = 1/64$的积分方程，而该判别式不是整数，所以该方程在 2 处极小。(c) 第 12.2 节发现，模 2 时曲线变为$(y + X)^2 = X^3$，且$x = X + 1$，它具有尖点，因此约化是加性的，且$E$不是半稳定的。(d) 在$p = 2$处为加性约化，其中$f_2$来自 Tate 算法，此处$f_2 = 5$。
:::

::: solution exr:bsdm-frey-odd
$\Delta = 16(3 \cdot 5 \cdot 8)^2 = 230400 = 2^{10} \cdot 3^2 \cdot 5^2$和$c_4 = 16(3^2 + 3 \cdot 5 + 5^2) = 16 \cdot 49 = 784$。奇数坏素数是3和5。它们都不整除$784 = 2^4 \cdot 7^2$。因此该方程在3和5处是最简的，且在这些地方的约化是乘法的。这与（b）部分一致：$3 \mid A$给出$A^2 + AB + B^2 \equiv B^2 = 25 \equiv 1 \pmod 3$，$5 \mid B$给出$\equiv A^2 = 9 \equiv 4 \pmod 5$。
:::

::: solution exr:bsdm-lean-flt-four
`fermatLastTheoremFour`的类型是`FermatLastTheoremFor 4`，它展开为非零自然数的命题。应用于$a$、$b$、$c$以及三个前提时，得到第一个结论。引理`fermatLastTheoremFor_iff_int`将命题$\mathbb{N}$转化为命题$\mathbb{Z}$。这涵盖了@thm:bsdm-flt证明中的指数4，因此所有能被4整除的指数均被处理。

```lean
import Mathlib.NumberTheory.FLT.Four

example (a b c : ℕ) (ha : a ≠ 0) (hb : b ≠ 0) (hc : c ≠ 0) :
    a ^ 4 + b ^ 4 ≠ c ^ 4 :=
  fermatLastTheoremFour a b c ha hb hc

example (a b c : ℤ) (ha : a ≠ 0) (hb : b ≠ 0) (hc : c ≠ 0) :
    a ^ 4 + b ^ 4 ≠ c ^ 4 :=
  fermatLastTheoremFor_iff_int.mp fermatLastTheoremFour a b c ha hb hc
```
:::

::: solution exr:bsdm-gamma0-cosets
(a) 按 12.4 节的论证，取$p = 2$，陪集与$\mathbb{P}^1(\mathbb{F}_2)$中的三个点$(0 : 1)$、$(1 : 0)$、$(1 : 1)$一一对应。矩阵$I$、$S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$、$ST = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix}$的底行分别是$(0, 1)$、$(1, 0)$、$(1, 1)$。(b) 底行$(4, 1)$给出$(4 : 1) = (1 : 4^{-1}) = (1 : 3)$，因为$4 \cdot 3 = 12 \equiv 1 \pmod{11}$。所以代表元是$ST^3$。作为检验，$\begin{pmatrix} 1 & 0 \\ 4 & 1 \end{pmatrix}(ST^3)^{-1} = \begin{pmatrix} 1 & 0 \\ 4 & 1 \end{pmatrix}\begin{pmatrix} 3 & 1 \\ -1 & 0 \end{pmatrix} = \begin{pmatrix} 3 & 1 \\ 11 & 4 \end{pmatrix}$，它属于$\Gamma_0(11)$。
:::

::: solution exr:bsdm-parity
在$s = 1$处，函数方程变为$\Lambda(E, 1) = -\Lambda(E, 1)$，因此$\Lambda(E, 1) = 0$。由于$\Lambda(E, 1) = (\sqrt{N}/2\pi)\Gamma(1)L(E, 1)$和$\Gamma(1) = 1$，得$L(E, 1) = 0$。所以$r_{\mathrm{an}} \ge 1$，弱形式预测秩至少为1。则$E(\mathbb{Q})$是无穷的。
:::

::: solution exr:bsdm-local-37
(a) 素数 37 是由@eq:bsdm-bad-ap判定为坏约化的，且$a_{37} = -1$成立，所以该因子为$1/(1 - a_{37}37^{-s}) = 1/(1 + 37^{-s})$，且$a_{37^k} = a_{37}^k = (-1)^k$。(b) 由积性，有$a_{74} = a_2a_{37} = (-2)(-1) = 2$和$a_{111} = a_3a_{37} = (-3)(-1) = 3$。(c) 在非分裂情形下，非奇异点构成一个有$p + 1 = 38$个元素的群，其中包含$O$。加上节点共有 39 个点，确实有$37 + 1 - a_{37} = 39$。
:::

::: solution exr:bsdm-level-eleven-ten
（a）对$q^{10}$取模，并逐步相乘$\prod_{n \le 9}(1 - q^n)$：

- $(1 - q)(1 - q^2) = 1 - q - q^2 + q^3$.
- 次数$1 - q^3$：$1 - q - q^2 + q^4 + q^5 - q^6$。
- 次数$1 - q^4$：$1 - q - q^2 + 2q^5 - q^8 - q^9$。
- 乘以$1 - q^5$：$1 - q - q^2 + q^5 + q^6 + q^7 - q^8 - q^9$。
- 乘以$1 - q^6$：$1 - q - q^2 + q^5 + 2q^7 - q^9$。
- 乘以$1 - q^7$：$1 - q - q^2 + q^5 + q^7 + q^8$。
- 乘以$1 - q^8$：$1 - q - q^2 + q^5 + q^7 + q^9$。
- $1 - q^9$乘以$P = 1 - q - q^2 + q^5 + q^7$。

现在平方 $P$。$P^2$中$q^0, \dots, q^9$的系数是 $1$、$-2$、$1 - 2 = -1$、$2$、$1$、$2$、$-2$、$2 - 2 = 0$、$-2$、$-2$。乘以 $q$将它们移至 $b_1, \dots, b_{10}$，如所述。

(b) $a_4 = a_2^2 - 2 = 2$, $a_6 = a_2a_3 = 2$, $a_8 = a_2a_4 - 2a_2 = -4 + 4 = 0$, $a_9 = a_3^2 - 3 = -2$, $a_{10} = a_2a_5 = -2$。以$a_1 = 1$为基准，列表变为$1, -2, -1, 2, 1, 2, -2, 0, -2, -2$，与(a)相同。
:::

::: solution exr:bsdm-frey-disc
这里 $a_1 = a_3 = a_6 = 0$、$a_2 = B - A$ 和 $a_4 = -AB$。所以 $b_2 = 4a_2 = 4(B - A)$、$b_4 = 2a_4 = -2AB$、$b_6 = 4a_6 = 0$ 和 $b_8 = 4a_2a_6 - a_4^2 = -A^2B^2$。然后
$$ \Delta = 16(B - A)^2A^2B^2 + 64A^3B^3 = 16A^2B^2\bigl((B - A)^2 + 4AB\bigr) = 16A^2B^2(A + B)^2 . $$
利用$A + B = C$和$ABC = (abc)^p$，这就是$16(abc)^{2p}$。
:::

::: solution exr:bsdm-root-number-six
(a) $(-3)^3 - 36(-3) = -27 + 108 = 81 = 9^2$。切线斜率为$\lambda = (3 \cdot 9 - 36)/(2 \cdot 9) = -1/2$，所以$x(2P) = \lambda^2 - 2(-3) = 1/4 + 6 = 25/4$。由 Nagell-Lutz 定理（@thm:tors-nagell-lutz），有限阶点的坐标是整数。所以$2P$是无限阶点，$P$也是无限阶点。(b) 弱形式给出$r_{\mathrm{an}} = 1$，@eq:bsdm-parity给出$w = (-1)^1 = -1$。(c) 是。程序算出的$w = -1$与此相符，$L'(E_6, 1) \ne 0$表明$r_{\mathrm{an}} = 1$，即秩。又因为$6 \equiv 6 \pmod 8$，@thm:cnum-parity也给出根数$-1$。
:::

::: solution exr:bsdm-compute
兰兰每条曲线使用61个边界调用一次`Partial`，取对数，并使用斜率公式$\sum(u_i - \bar{u})(v_i - \bar{v})/\sum(u_i - \bar{u})^2$，结合$u_i = \log\log X_i$和$v_i = \log P_E(X_i)$。在$10^3 \le X \le 10^6$上，斜率为$-0.027$、$1.042$、$1.970$和$3.089$。在从10到$10^3$的9个边界上，当取@fig:bsdm-opening的值时，斜率为$0.093$、$1.129$、$2.440$和$3.839$。较大的范围使斜率更接近秩。对于较小的$X$，前几个因子占主导，常数$C_E$会模糊斜率。
:::

::: solution exr:bsdm-l-eleven
填入$x = 0.1504008$。对$n = 1, \dots, 7$，$2(a_n/n)x^n$各项依次是$0.3008016$、$-0.0452408$、$-0.0022681$、$0.0005117$、$0.0000308$、$0.0000077$和$-0.0000010$。部分和依次为$0.3008016$、$0.2555608$、$0.2532927$、$0.2538044$、$0.2538352$、$0.2538429$和$0.2538419$。最后一个与$\Omega_E/25 = 0.2538419$在小数点后六位一致，第六个则不一致，因此需要七项。第$n = 8$项是 0，因为$a_8 = 0$。
:::

::: solution exr:bsdm-convergence-product
(a) 只有有限多个$p$满足$|x_p| \ge 1/2$。当$|x| < 1/2$时，$\log(1 + x)$的级数给出$|\log(1 + x)| \le |x| + |x|^2 + \dots \le 2|x|$。因此，对满足$|x_p| < 1/2$的$p$，关于它们的$\sum_p \log(1 + x_p)$绝对收敛到某个$\ell$。这些$p$上的部分积是部分和的$\exp$，所以它们趋于$e^\ell \ne 0$。其余有限个因子都非零，因为$x_p \ne -1$。

(b) 局部因子是$\sum_{k \ge 0} a_{p^k}p^{-ks}$，所以$x_p(s) = \sum_{k \ge 1} a_{p^k}p^{-ks}$。令$u = p^{1/2 - \sigma}$，则$u < p^{-1} \le 1/2$。在好素数处，@prop:bsdm-local-factor给出的界给出
$$ |x_p(s)| \le \sum_{k \ge 1}(k + 1)u^k = \frac{1}{(1 - u)^2} - 1 = \frac{u(2 - u)}{(1 - u)^2} \le \frac{2u}{1/4} = 8u . $$
在坏素数处，$|x_p(s)| \le \sum_{k \ge 1}p^{-k\sigma} \le 2p^{-\sigma} \le 8u$。每个因子都非零，所以$x_p \ne -1$。由于$1/2 - \sigma < -1$，$\sum_p 8p^{1/2 - \sigma} < \infty$。由（a）知，乘积收敛。由@prop:bsdm-convergence，其极限为$L(E, s)$。

（c）由（a）可知，该极限不为 0。
:::

::: solution exr:bsdm-frey-two
(a) 代入$x = 4X$和$y = 8Y + 4X$，左边是$64Y^2 + 64XY + 16X^2$，右边是$64X^3 + 16(B - A)X^2 - 4ABX$。两边除以 64，并把$X^2/4$移到右边，就得到所给的方程。由于$A \equiv 3$且$B \equiv 0 \pmod 4$，所以$B - A - 1 \equiv 0 \pmod 4$。由于$32 \mid B$，所以$16 \mid AB$。因此系数都是整数。

(b) 该变换满足$u = 2$，所以由@prop:glaw-delta-scale以及对$c_4$的同一规则，$\Delta' = 2^{-12}\Delta = 2^{-12} \cdot 16(abc)^{2p} = (abc)^{2p}/2^8$且$c_4' = 2^{-4}c_4 = A^2 + AB + B^2$。这里$v_2(\Delta') = 2p\,v_2(b) - 8 \ge 10 - 8 = 2$，所以$\Delta'$是能被 4 整除的整数。

(c) $c_4' = A^2 + AB + B^2$是奇数，因为$A$是奇数，而$B$是偶数。新方程系数为整数，且$2 \mid \Delta'$，$2 \nmid c_4'$。所以它在 2 处是最小的，如命题的 (b) 部分所述，且在 2 处的约化是乘性的。由 (b) 知，每个坏素数都整除$abc$，且指数为 1；整除$abc$的每个素数都是坏的，因为$2 \mid b$。所以$N = \prod_{q \mid abc} q$。
:::

::: solution exr:bsdm-local-factor-roots
(a) 比较系数，得$\alpha + \beta = a_p$，$\alpha\beta = p$。它们是$z^2 - a_pz + p$的根，由哈塞界，其判别式$a_p^2 - 4p$为负，因为$4p$不是平方数。所以它们是共轭复数，且$|\alpha|^2 = \alpha\bar{\alpha} = \alpha\beta = p$。

(b) $\frac{1}{(1 - \alpha T)(1 - \beta T)} = \sum_i \alpha^iT^i \cdot \sum_j \beta^jT^j$。其中$T^k$的系数是$\sum_{i + j = k}\alpha^i\beta^j$，由@eq:bsdm-local-factor，它等于$a_{p^k}$。这个和共有$k + 1$项，每项的绝对值都是$p^{k/2}$。

(c) 由于$\alpha \ne \beta$，几何和给出$\sum_{i = 0}^{k}\alpha^i\beta^{k - i} = (\alpha^{k + 1} - \beta^{k + 1})/(\alpha - \beta)$。令$\alpha = \sqrt{p}e^{i\theta}$，$\beta = \sqrt{p}e^{-i\theta}$，其中$\cos\theta = a_p/(2\sqrt{p})$。则$a_{p^k} = p^{k/2}\sin((k + 1)\theta)/\sin\theta$，这正是@prop:bsdm-local-factor证明中的公式。
:::

::: solution exr:bsdm-deduce-flt
（a）设$g = \gcd(x, y, z)$。则$(x/g, y/g, z/g)$仍是解。若素数$q$整除其两项，则$q^p$整除第三项的$p$次方，因此$q$整除三项，这不可能。所以各项两两互素，且至多一项为偶数。若三者均为奇数，则$x^p + y^p$为偶数，$z^p$为奇数。因此恰有一项为偶数。

(b) 由于$p$是奇数，$(-z)^p = -z^p$，$x^p + y^p + (-z)^p = 0$。把$x$、$y$、$-z$按$u_1, u_2, u_3$排序，使$u_2$为偶数。则$u_1^p + u_2^p = (-u_3)^p$，所以$(a, b, c) = (u_1, u_2, -u_3)$是一个解，且$b$为偶数。若$a \equiv 1 \pmod 4$，把$(a, b, c)$换成$(-a, -b, -c)$；由于$p$是奇数，这仍是解。现在$a \equiv 3 \pmod 4$。于是$A = a^p \equiv a \equiv 3 \pmod 4$，因为$a^2 \equiv 1 \pmod 8$，且$2^5 \mid b^5 \mid B$。

(c) @prop:bsdm-frey-discriminant的证明只用到$A + B = C$、互素性、$A \equiv 3 \pmod 4$和$32 \mid B$。判别式是 16 乘以一个平方数，而整除性不受符号影响。

(d) 先有解，再由 (a) 和 (b) 得到归一化解。然后由@prop:bsdm-frey-discriminant，得到导数为$\prod_{q \mid abc} q$的弗雷曲线。由@thm:bsdm-modularity，该曲线是模的，属于 [@wiles1995] 和 [@taylorwiles1995] 中的半稳定情形。再由@thm:bsdm-ribet，存在水平为 2 的非零形式，它来自 [@ribet1990]。但由@eq:bsdm-small-levels，$S_2(\Gamma_0(2)) = 0$，它来自 [@diamond2005]。情形$n = 4$和$p = 3$来自@prop:dio-flt4和 [@euler1770]。
:::

::: solution exr:bsdm-birch1965
(a) 当$p \equiv 3 \pmod 4$时，$-1$不是模$p$的平方，所以$\left(\frac{-1}{p}\right) = -1$。令$f(x) = x^3 - Dx$；它是奇函数。点计数给出$N_p = 1 + \sum_x\bigl(1 + \bigl(\frac{f(x)}{p}\bigr)\bigr) = p + 1 + \sum_x\bigl(\frac{f(x)}{p}\bigr)$。对$x \ne 0$，有$\bigl(\frac{f(-x)}{p}\bigr) = \bigl(\frac{-1}{p}\bigr)\bigl(\frac{f(x)}{p}\bigr) = -\bigl(\frac{f(x)}{p}\bigr)$，所以$x$和$-x$的项相消。$x = 0$的项为 0。所以$N_p = p + 1$。(b) 于是$N_p/p = 1 + 1/p$，它不依赖于$D$。(c) $0.6555143886/5.2441151086 = 0.1250000$，所以$L(E, 1)/\Omega_E = 1/8$。这里$r = 0$，$R_E = 1$，$N = 32$，所以@eq:bsdm-strong给出$L(E, 1)/\Omega_E = m \cdot c_2/4^2 = m/8$。它预测$m = 1$：Ш 是平凡的。
:::

::: solution exr:bsdm-frey1986
(a) 这里$A \equiv 3 \pmod 4$且$32 \mid B$，所以@exr:bsdm-frey-two适用，其中用$ABC$代替$(abc)^p$。它给出$\Delta' = (3 \cdot 32 \cdot 35)^2/2^8 = 3360^2/256 = 210^2 = 44100$和$c_4' = 9 + 96 + 1024 = 1129$。由于$1129$是奇数，且模 3、5、7 的余数分别是 1、4、2，所以在 2、3、5 和 7 处的约化是乘性的。所以$N = 210$，以及$\log|\Delta'|/\log N = \log(210^2)/\log 210 = 2$。

(b) 取正的$x$、$y$、$z$，满足$x^p + y^p = z^p$。若$x = 1$，则$z > y \ge 1$且$z^p - y^p \ge z^p - (z - 1)^p \ge z^{p - 1} \ge 2$，矛盾。所以$x$，$y$，$z \ge 2$，它们两两互素，且$|abc| = xyz \ge 2 \cdot 3 \cdot 5 = 30$。令$\ell = \log|abc|$。则$\log|\Delta'| = 2p\ell - 8\log 2$且$\log N \le \ell$，因为$N = \prod_{q \mid abc} q \le |abc|$。所以$\log|\Delta'|/\log N \ge 2p - 8\log 2/\ell \ge 2p - 8\log 2/\log 6$。

(c) 取$\varepsilon = 1$。$8\log 2/\log 6$的界约为$3.1$，所以 (b) 给出$|\Delta'| \ge N^{2p - 3.1}$，而 Szpiro 的界给出$|\Delta'| \le C_1N^7$。因此$N^{2p - 10.1} \le C_1$。由于$x, y, z \ge 2$两两互素，$abc$至少有三个素因子，所以$N \ge 2 \cdot 3 \cdot 5 = 30$；当$p$足够大时，这就不成立。所以对无穷多个$p$都有解，将与猜想矛盾。
:::
