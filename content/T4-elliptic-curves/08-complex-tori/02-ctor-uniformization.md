---
title: 复数域上的每条曲线都是环面
---

N5证明了每一对满足$g_2^3 - 27g_3^2 \neq 0$的$g_2, g_3$都来自一个格（@thm:ell-uniformization）。本节把它应用到任意魏尔斯特拉斯方程。

## 椭圆曲线的韦伊方程的晶格形式

设$E$是$\mathbb{C}$上的椭圆曲线，魏尔斯特拉斯系数为$[a_1, a_2, a_3, a_4, a_6]$（@def:glaw-elliptic-curve）。用$\eta = 2y + a_1x + a_3$配方，得$\eta^2 = 4x^3 + b_2x^2 + 2b_4x + b_6$（@eq:glaw-square）。令$x = X - b_2/12$。在$X$的幂级数中，$X^2$的系数是$-b_2 + b_2 = 0$，$X$的系数是$b_2^2/12 - b_2^2/6 + 2b_4 = -c_4/12$，常数项是
$$ -\frac{4b_2^3}{1728} + \frac{b_2^3}{144} - \frac{b_2b_4}{6} + b_6 = \frac{b_2^3 - 36b_2b_4 + 216b_6}{216} = -\frac{c_6}{216} . $$
所以这个代换
$$ X = x + \frac{b_2}{12} , \qquad Y = 2y + a_1x + a_3 $$ {#eq:ctor-to-lattice}
把$E$化为格形式
$$ Y^2 = 4X^3 - g_2X - g_3 , \qquad g_2 = \frac{c_4}{12} , \quad g_3 = \frac{c_6}{216} . $$ {#eq:ctor-g2-g3}
由$27 \cdot 1728 = 46656 = 216^2$，@eq:glaw-identities给出$g_2^3 - 27g_3^2 = (c_4^3 - c_6^2)/1728 = \Delta \neq 0$。对$y^2 + y = x^3 - x$，系数为$[0, 0, 1, -1, 0]$时，我们得到$b_2 = 0$、$b_4 = -2$、$b_6 = 1$、$c_4 = 48$和$c_6 = -216$。于是$X = x$、$Y = 2y + 1$，以及
$$ Y^2 = 4X^3 - 4X + 1 , \qquad g_2 = 4 , \quad g_3 = -1 , \quad \Delta = 64 - 27 = 37 . $$ {#eq:ctor-37a}

## 相似格与两个j-不变量

::: definition def:ctor-homothetic (相似格)
若对某个$c \in \mathbb{C}^\times$有$\Lambda' = c\Lambda$，则两个格$\Lambda$和$\Lambda'$称为**相似格**。
:::

N5把这样的格称为*相似的*，而$\Lambda_\tau = \mathbb{Z} + \mathbb{Z}\tau$和$\Lambda_{\tau'}$相似，当且仅当存在$g \in \mathrm{SL}_2(\mathbb{Z})$使$\tau' = g\tau$成立（@prop:ell-similar-lattices）。乘以$c$使格旋转$\arg c$，并拉伸为$|c|$倍（@fig:ctor-homothety）。由@eq:ell-scaling，$g_2(c\Lambda) = c^{-4}g_2(\Lambda)$和$g_3(c\Lambda) = c^{-6}g_3(\Lambda)$，可得$j(c\Lambda) = j(\Lambda)$。

::: figure fig:ctor-homothety {fig=t4-ctor-homothety width=0.9}
正方形格$\Lambda = \varpi(\mathbb{Z} + \mathbb{Z}i)$，其中$\varpi = \pi/M(\sqrt2, 1) \approx 2.622058$，空心点表示$y^2 = x^3 - x$，实心点表示$u\Lambda$，其中$u = (1 + i)/2$，这是$y^2 = x^3 + 4x$的格。映射$z \mapsto uz$把阴影正方形$\Lambda$旋转$45$度，并缩小到原来的$|u| = 1/\sqrt2$。
:::

::: theorem thm:ctor-j-agree (两个j-不变量相等)
设$E$是$\mathbb{C}$上具有魏尔斯特拉斯方程的椭圆曲线。恰有一个格$\Lambda$满足$g_2(\Lambda) = c_4/12$和$g_3(\Lambda) = c_6/216$。映射
$$ \psi(z) = \Big( x, \ \frac{\wp'(z) - a_1x - a_3}{2} \Big) , \quad x = \wp(z) - \frac{b_2}{12} , \qquad \psi(0) = O , $$
是从$\mathbb{C}/\Lambda$到$E(\mathbb{C})$的双射，也是群同构。此外$j(\Lambda) = j(E)$。
:::

::: proof
@thm:ell-uniformization给出了一个具有这些不变量的格，因为$\Delta \neq 0$。由@prop:ell-torus-curve和@eq:ell-group-law，$\Phi(z) = (\wp(z), \wp'(z))$是从$\mathbb{C}/\Lambda$到@eq:ctor-g2-g3的双射与同构，而$\psi$是先作$\Phi$再作@eq:ctor-to-lattice的逆。这个代换是射影变换，固定$O = [0 : 1 : 0]$并把直线映为直线，所以它保持@def:glaw-group的群法则。由@eq:ell-j，$j(\Lambda) = 1728g_2^3/\Delta = c_4^3/\Delta$，而由@eq:glaw-j可知这等于$j(E)$。

唯一性。设$\Lambda'$有相同的$g_2$和$g_3$。记$\Lambda = \omega_1\Lambda_\tau$和$\Lambda' = \omega_1'\Lambda_{\tau'}$，得$j(\tau) = j(\tau')$。于是由@thm:ell-uniformization得$\tau' = g\tau$，其中$g \in \mathrm{SL}_2(\mathbb{Z})$，且由@prop:ell-similar-lattices得$\Lambda' = c\Lambda$。从而$g_2 = c^{-4}g_2$且$g_3 = c^{-6}g_3$。若$g_2g_3 \neq 0$，则$c^2 = 1$，由$-\Lambda = \Lambda$得$\Lambda' = \Lambda$。若$g_3 = 0$，则$c^4 = 1$。这里由$i\Lambda_i = \Lambda_i$得$g_3(\Lambda_i) = -g_3(\Lambda_i) = 0$，所以$j(\Lambda_i) = 1728 = j(\Lambda)$。同上，$\Lambda$与$\Lambda_i$位似，故$i\Lambda = \Lambda$且$c\Lambda = \Lambda$。若$g_2 = 0$，则$c^6 = 1$。利用$\rho = e^{2\pi i/3}$，有$\rho\Lambda_\rho = \Lambda_\rho$，所以$g_2(\Lambda_\rho) = 0$，且$\Lambda$与$\Lambda_\rho$位似。单位六次根是$-\rho$的幂，故再次得$c\Lambda = \Lambda$。
:::

我们称$\Lambda$为$E$的格，并在$P \in E(\mathbb{C})$与$z$之间按$\psi(z) = P$自由转换。对$y^2 + y = x^3 - x$，有$\psi(z) = (\wp(z), (\wp'(z) - 1)/2)$。

## 同构的曲线

::: proposition prop:ctor-homothetic-iso (同构的曲线来自位似的格)
设$E$和$E'$是$\mathbb{C}$上的椭圆曲线，其格分别为$\Lambda$和$\Lambda'$。下列条件等价：

1. $E$和$E'$可通过可容许的变量替换同构；
2. $j(E) = j(E')$;
3. $\Lambda$和$\Lambda'$位似。

若变换$[u, r, s, t]$把$E$变为$E'$，则$\Lambda' = u\Lambda$。
:::

::: proof
由@thm:glaw-j-classifies，命题1与命题2等价，因为$\mathbb{C}$是特征0的代数闭域。由@thm:ctor-j-agree得$j(E) = j(\Lambda)$和$j(E') = j(\Lambda')$。位似的格有相同的$j$，上面的唯一性步骤表明其逆命题成立。对最后的命题，由@prop:glaw-delta-scale得$c_4' = u^{-4}c_4$和$c_6' = u^{-6}c_6$，由@eq:ell-scaling它们正是$u\Lambda$的不变量。由唯一性得$\Lambda' = u\Lambda$。
:::

例如，$y^2 = x^3 - x$和$y^2 = x^3 + 4x$都有$j = 1728$。变换$x = u^2x'$、$y = u^3y'$把$y^2 = x^3 + ax$变为$y'^2 = x'^3 + (a/u^4)x'$。从$a = -1$到$4$需要$u^4 = -1/4$，而$u = (1 + i)/2$可行。因此这些曲线在$\mathbb{Q}(i)$上同构，其格相差一个$u$（@fig:ctor-homothety）。它们在$\mathbb{R}$上不同构，因为没有实数$u$满足$u^4 < 0$。

## 计算不变量

@sec:ctor-periods求出曲线的格。反过来则用一个和。艾森斯坦级数收敛很慢，但它们在$q = e^{2\pi i\tau}$中的展开收敛很快[@serre1973，第VII章]。对于格$\omega_1\Lambda_\tau$，它们是
$$ g_2 = \frac{(2\pi/\omega_1)^4}{12}\Big(1 + 240\sum_{n \geq 1}\sigma_3(n)q^n\Big) , \qquad g_3 = \frac{(2\pi/\omega_1)^6}{216}\Big(1 - 504\sum_{n \geq 1}\sigma_5(n)q^n\Big) , $$ {#eq:ctor-q-series}
其中$\sigma_k(n)$是$n$的所有因数的$k$次幂之和。

::: algorithm alg:ctor-invariants (曲线与格的不变量)
输入：魏尔斯特拉斯方程$[a_1, a_2, a_3, a_4, a_6]$，或格的一个基$\omega_1, \omega_2$。
1. 从方程：$b_2, b_4, b_6 \gets a_1^2 + 4a_2, \ 2a_4 + a_1a_3, \ a_3^2 + 4a_6$
2. | $c_4 \gets b_2^2 - 24b_4$; $c_6 \gets -b_2^3 + 36b_2b_4 - 216b_6$; 返回$c_4/12$,$c_6/216$
3. 从格出发：约化基，直至$|\tau| \geq 1$且$|\operatorname{Re}\tau| \leq \tfrac12$，于是$|q| \leq e^{-\pi\sqrt3} < 0.005$
4. | 对@eq:ctor-q-series的级数求和，直至$n^6|q|^n < 10^{-18}$
:::

约十二项即可达到双精度。在程序包`torus`中，`Invariants`和`LatticeInvariants`分别完成这两部分。测试将级数与N5的直接求和比较，检验$g_3 = 0$对$\mathbb{Z} + \mathbb{Z}i$成立，并由@sec:ctor-periods的基对五条曲线在$10^{-11}$以内恢复$g_2$和$g_3$。

::: check chk:ctor-uniformization
1. 由$y^2 = x^3 - 2$的$c_4$和$c_6$求出$g_2$、$g_3$、$\Delta$和$j$。
2. $y^2 = x^3 + 1$和$y^2 = x^3 - 2$的格是否位似？这些曲线在哪个域上同构？
3. 若$\Lambda' = 2i\Lambda$，将$g_2(\Lambda')$和$g_3(\Lambda')$用$g_2(\Lambda)$与$g_3(\Lambda)$表示。
:::
