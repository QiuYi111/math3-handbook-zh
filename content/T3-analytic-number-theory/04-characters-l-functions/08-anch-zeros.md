---
title: L-函数的零点
---

本节中，$\chi$是模$q > 1$的本原特征，奇偶性为$a$。

## 平凡零点与非平凡零点

::: proposition prop:anch-zeros (零点的位置在哪里)
1. $\xi(s, \chi)$的所有零点都位于临界带$0 \le \sigma \le 1$内。它们就是$L(s, \chi)$在$0 \le \sigma \le 1$中的零点，阶数相同；只有$a = 0$时例外，此时在$s = 0$处的阶数少一。
2. $L(s, \chi)$的其他零点都是单零点，位于$-a - 2k$，其中整数$k \ge 0$满足$a + 2k > 0$。
3. 如果$\rho$是$\xi(s, \chi)$的零点，那么$1 - \bar\rho$也是零点，并且$\bar\rho$和$1 - \rho$是$\xi(s, \bar\chi)$的零点，阶数相同。
:::

::: proof
对于$\sigma > 1$，@eq:anch-xi中的所有因式都不为$0$。由@eq:anch-functional-equation可知，对$\sigma < 0$也有$\xi(s, \chi) \neq 0$。伽马因子没有零点，它在点$-a - 2k$（其中$k \ge 0$）处有简单极点。在满足$a + 2k > 0$的极点处，函数$\xi(s, \chi)$有限且不为$0$，所以$L(s, \chi)$有一个简单零点。当$a = 0$时，在$s = 0$处还有一个极点，它使$L$的零点阶数减少一。在其他所有点处，阶数相等。第3部分是@eq:anch-xi-reflection和$\overline{\xi(\bar s, \chi)} = \xi(s, \bar\chi)$。
:::

$\chi$为偶特征时的零点$0, -2, -4, \dots$，以及$\chi$为奇特征时的零点$-1, -3, -5, \dots$，是平凡零点。$\xi(s, \chi)$的零点是非平凡零点，记为$L(s, \chi)$。我们将其记作$\rho = \beta_\rho + i \gamma_\rho$，并按阶数重复计数。对于复特征，只剩下对称性$\rho \mapsto 1 - \bar\rho$，即关于直线$\sigma = \frac12$的反射。

::: example ex:anch-complex-zeros (没有关于实轴的对称性)
对于模$5$且满足$\chi(2) = i$的特征，满足$|\gamma_\rho| \le 10$的零点都在临界线上，其高度为$-9.4429$、$-4.1329$、$6.1836$和$8.4572$。对$\bar\chi$，所有符号都改变。对于实特征$\chi_{-4}$，零点成对出现$\frac12 \pm i\gamma$（@fig:anch-strip）。
:::

::: figure fig:anch-strip {fig=t3-anch-strip width=0.95}
$L(s, \chi_{-4})$在$\sigma > -8$和$|t| \le 30$条件下的零点。这里$t$向右延伸，$\sigma$向上延伸。$20$个非平凡零点（点）位于临界线上（虚线）。平凡零点（圆圈）是$-1, -3, -5, -7$。该条带用阴影表示。
:::

第五章在没有本节的情况下证明了对每一个$\chi \neq \chi_0$，$L(1, \chi) \neq 0$。所以我们可以在这里使用它。

::: remark rem:anch-imprimitive (非本原特征的零点)
设模$f > 1$的本原特征$\chi^*$诱导出模$q$的特征$\chi$。由@eq:anch-l-induced可知，$L(s, \chi)$的零点包括$L(s, \chi^*)$的零点，以及$1 - \chi^*(p) p^{-s}$对满足$p \mid q$和$p \nmid f$的素数给出的零点。若$\chi^*(p) = e(\alpha)$，则新零点是满足$k \in \mathbb{Z}$的点$\frac{2\pi i (\alpha + k)}{\log p}$，位于直线$\sigma = 0$上。对于由$\chi_{-4}$诱导出的模$12$的特征，有$\chi^*(3) = -1$，新零点的高度为$\pm 2.8596, \pm 8.5788, \dots$。
:::

## 乘积

::: theorem thm:anch-product (零点的乘积)
设$\chi$是模$q > 1$且满足$L(1, \chi) \neq 0$的本原特征，$\rho$取遍$L(s, \chi)$的非平凡零点，并按阶数重复计数。那么对每个$\varepsilon > 0$有$\sum_\rho |\rho|^{-1 - \varepsilon} < \infty$，并且$\rho$有无穷多个，且
$$ \xi(s, \chi) = \xi(0, \chi) \, e^{B(\chi) s} \prod_\rho \Big( 1 - \frac s\rho \Big) e^{s/\rho} , $$ {#eq:anch-product}
其中乘积绝对且局部一致收敛。常数为$B(\chi) = \frac{\xi'}{\xi}(0, \chi)$，且
$$ B(\bar\chi) = \overline{B(\chi)} , \qquad \operatorname{Re} B(\chi) = - \sum_\rho \operatorname{Re} \frac1\rho . $$ {#eq:anch-b-sum}
最后一个求和式的各项是 $\ge 0$，且它收敛。
:::

::: proof
*第一步：增长。* 对于$\sigma \ge \frac12$，@eq:anch-l-tail中的第二个界是$|L(s, \chi)| \le 2q|s|$。由@thm:anzf-stirling可知，当$\sigma \ge \frac12$且$|s| \ge 2$时，$\log |\Gamma(\frac{s + a}{2})| \le C |s| \log |s|$成立。所以那里有$|\xi(s, \chi)| \le \exp(C' |s| \log |s|)$，其中常数$C'$依赖于$q$。函数方程对$\sigma < \frac12$给出同样的结果，因为$|W(\chi)| = 1$。对于实数$\sigma \ge 2$，有$|L(\sigma, \chi)| \ge 2 - \zeta(2) > 0.35$，而斯特林公式给出$\frac1\sigma \log |\xi(\sigma, \chi)| \to \infty$。因此$\xi(s, \chi)$的阶为$1$，并且它不形如$P(s) e^{Bs}$，其中$P$是多项式。

*第二步：乘积。* 因为$L(1, \chi) \neq 0$，也因为$L(1, \bar\chi) = \overline{L(1, \chi)} \neq 0$，以及$\xi(0, \chi) = W(\chi) \xi(1, \bar\chi) \neq 0$。@prop:ent-zero-count给出了$\sum |\rho|^{-1 - \varepsilon}$的收敛性，而@thm:ent-hadamard与$p = 1$结合得到@eq:anch-product。若仅有有限个$\rho$，右边将为$P(s) e^{Bs}$，这与第一步矛盾。

*第3步：常数。* 由@eq:ent-log-derivative知，在零点附近之外，
$$ \frac{\xi'}{\xi}(s, \chi) = B(\chi) + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anch-xi-log-derivative}
并且级数绝对收敛。在$s = 0$处，左边是$B(\chi)$。$\xi(\bar s, \chi)$的共轭是$\xi(s, \bar\chi)$，所以$B(\bar\chi) = \overline{B(\chi)}$。由函数方程得$\frac{\xi'}{\xi}(0, \chi) = - \frac{\xi'}{\xi}(1, \bar\chi)$。$\bar\chi$的零点是$\bar\rho$。所以$B(\chi) = - B(\bar\chi) - \sum_\rho \big( \frac{1}{1 - \bar\rho} + \frac{1}{\bar\rho} \big)$。取实部。因为$0 \le \beta_\rho \le 1$且$\sum |\rho|^{-2} < \infty$，项$\operatorname{Re} \frac{1}{\bar\rho} = \frac{\beta_\rho}{|\rho|^2}$和$\operatorname{Re} \frac{1}{1 - \bar\rho}$都满足$\ge 0$，且它们的和收敛。这两个和相等，因为$\rho \mapsto 1 - \bar\rho$置换零点。因此$2 \operatorname{Re} B(\chi) = -2 \sum_\rho \operatorname{Re} \frac1\rho$。
:::

::: corollary cor:anch-log-derivative (对数导数)
设$\chi$是模$q > 1$的本原特征。对每个$s$，若它不是$L(s, \chi)$的零点，也不是伽马因子的极点，
$$ \frac{L'}{L}(s, \chi) = B(\chi) - \frac12 \log \frac q\pi - \frac12 \, \frac{\Gamma'}{\Gamma}\Big( \frac{s + a}{2} \Big) + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anch-log-derivative}
$$ \operatorname{Re} \frac{L'}{L}(s, \chi) = - \frac12 \log \frac q\pi - \frac12 \operatorname{Re} \frac{\Gamma'}{\Gamma}\Big( \frac{s + a}{2} \Big) + \sum_\rho \operatorname{Re} \frac{1}{s - \rho} . $$ {#eq:anch-log-derivative-real}
:::

::: proof
@thm:anch-product的假设由第五章成立。对@eq:anch-xi取对数导数，并使用@eq:anch-xi-log-derivative。对第二个公式取实部。各项$\operatorname{Re} \frac1\rho$之和通过@eq:anch-b-sum抵消$\operatorname{Re} B(\chi)$。
:::

第六章需要第二个公式。对于$\sigma > 1$，每一个项$\operatorname{Re} \frac{1}{s - \rho} = \frac{\sigma - \beta_\rho}{|s - \rho|^2}$都是正数。

## 条带的尺寸

::: proposition prop:anch-convexity (凸性上界)
设$\varepsilon > 0$。对于每个模$q > 1$的本原特征$\chi$，当$0 \le \sigma \le 1$且$t$为任意实数时，
$$ L(\sigma + it, \chi) = O_\varepsilon\Big( \big( q (|t| + 2) \big)^{\frac{1 - \sigma}{2} + \varepsilon} \Big) . $$ {#eq:anch-convexity}
该常数仅依赖于$\varepsilon$。
:::

::: proof
我们对$L$在两条线上进行估计，并使用@thm:anzf-phragmen-lindelof。我们可以假设$\varepsilon \le 1$。在直线$\sigma = 1 + \varepsilon$上，有$|L(s, \chi)| \le \zeta(1 + \varepsilon)$。在直线$\sigma = -\varepsilon$上，函数方程@eq:anch-l-asymmetric给出
$$ |L(-\varepsilon + it, \chi)| = O_\varepsilon\Big( \big( q (|t| + 2) \big)^{\frac12 + \varepsilon} \Big) . $$ {#eq:anch-left-line}
对于$|t| \ge 2$这是@eq:anch-factor-size。对于$|t| \le 2$伽马函数的商以$\varepsilon$为界，因为它在$t$上是连续的。

现在固定一个实数$t_0$，代入$Q = q (|t_0| + 2)$，并对$z = x + iy$设
$$ G(z) = L(z + it_0, \chi) \, Q^{\frac{z - 1 - \varepsilon}{2}} \, e^{z^2} \qquad (-\varepsilon \le x \le 1 + \varepsilon) . $$
这里 $|e^{z^2}| \le e^4 e^{-y^2}$。由 @eq:anch-l-polynomial可知，函数 $G$在此条带内有界，因此满足 @eq:anzf-pl-growth。在右边界 $|G(z)| \le e^4 \zeta(1 + \varepsilon)$。在左边界 $|t_0 + y| + 2 \le (|t_0| + 2)(1 + |y|)$，所以由 @eq:anch-left-line得 $|G(z)| = O_\varepsilon\big( (1 + |y|)^{\frac12 + \varepsilon} e^{-y^2} \big) = O_\varepsilon(1)$。因此 $|G(z)| = O_\varepsilon(1)$在整个条带内成立。在 $z = \sigma$处，这表示 $|L(\sigma + it_0, \chi)| = O_\varepsilon\big( Q^{\frac{1 + \varepsilon - \sigma}{2}} \big)$。
:::

对于非本原特征，@eq:anch-l-induced中的有限乘积最多增加一个因子$2^{\omega(q)}$。

::: check chk:anch-zeros
1. 设$\chi$是偶的、本原的复特征。$L(s, \bar\chi)$的平凡零点是什么？
2. 如果$L(s, \chi)$有零点$\rho = 0.6 + 7i$，那么还会产生三个点，在这些点上$L(s, \chi)$或$L(s, \bar\chi)$的值为$0$。这些点分别属于哪个函数？
:::
