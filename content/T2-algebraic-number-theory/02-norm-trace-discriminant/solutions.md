---
title: 答案与解法
---

## 自我检测

::: answer chk:nrmd-opening
1. 对于$z = r + s\sqrt5$，其迹为$\operatorname{Tr}(z) = 2r$和$\operatorname{Tr}(z\sqrt5) = 10s$。所以$r$既是$\tfrac12$的倍数，也是$s$的倍数，又是$\tfrac1{10}$的倍数，剩下了$2 \cdot 10 = 20$个数。其中整数是$0$和$\frac{1 + \sqrt5}{2}$，因为$\mathcal{O}_K = \mathbb{Z}\bigl[\frac{1 + \sqrt5}{2}\bigr]$（A7，@prop:intx-quadratic）。
2. 依定义$3b = 1 + \theta + \theta^2$。减去$b$。
3. 数$283$是质数，所以它没有大于$1$的平方因子。如果列表漏掉了一个整数，就会有某个平方数$m^2$（其中$m > 1$）整除$283$。所以这段文字表明该列表是$\mathcal{O}_K$的一组基。证明见@cor:nrmd-squarefree。
:::

::: answer chk:nrmd-norm
1. 在$\mathbb{Q}(\sqrt7)$中，范数是$4 - 7 = -3$，迹是$4$。域$\mathbb{Q}(\sqrt7, i)$相对于$\mathbb{Q}(\sqrt7)$的次数为2，所以范数是$(-3)^2 = 9$，迹是$2 \cdot 4 = 8$。
2. 是的，范数是 $25 - 24 = 1$，逆是 $5 - 2\sqrt6$。
3. 范数具有乘性，并且满足$\operatorname{N}(6) = 6^3$。因此$\operatorname{N}(6/\alpha) = 216/6 = 36$。由@prop:nrmd-units可知，$6/\alpha$是$K$中的整数。
4. 由@eq:nrmd-cubic-form，由$\operatorname{N}(1 + \theta) = 1 + 2 = 3$，所以$1 + \theta$不是单位。由$\operatorname{N}(1 + \theta + \theta^2) = 1 + 2 + 4 - 6 = 1$，所以这是单位。由$\operatorname{N}(1 - \theta^2) = 1 - 4 = -3$，所以$1 - \theta^2$不是单位。
:::

::: answer chk:nrmd-basis
1. 迹分别为$\operatorname{Tr}(1) = 2$、$\operatorname{Tr}(\sqrt{-5}) = 0$和$\operatorname{Tr}(-5) = -10$，行列式为$2 \cdot (-10) - 0 = -20$。嵌入矩阵的两行为$(1, \sqrt{-5})$和$(1, -\sqrt{-5})$。其行列式为$-2\sqrt{-5}$，平方为$-20$。
2. 基变换的行列式是 $1 \cdot 1 \cdot 2 = 2$。因此判别式是 $4 \cdot (-23) = -92$。
3. 面积是 $\sqrt{\operatorname{disc}(1, \sqrt3)} = \sqrt{12} = 2\sqrt3$。
4. 不是。由@eq:nrmd-change，判别式为$5m^2$，其中$m = \lvert\det P\rvert$，这里$P$是把基$1, \omega$表示为整系数矩阵的矩阵。而$15 = 5m^2$在$\mathbb{Z}$中无解。
:::

::: answer chk:nrmd-polynomial
1. 取$n = 3$、$a = 0$和$b = -10$，代入公式得$(-1)^3 \cdot 27 \cdot 100 = -2700$。
2. 由@eq:nrmd-norm-linear得$\operatorname{N}(2 - a) = f(2) = 5$，所以$\operatorname{N}(a - 2) = (-1)^3 \cdot 5 = -5$。同理，$\operatorname{N}(-1 - a) = f(-1) = -1$且$\operatorname{N}(a + 1) = 1$。所以由@prop:nrmd-units，$a + 1$是单位。
3. $a$的幂与$a + 5$的幂张成同一个群。另一个原因是根的差不变。
:::

::: answer chk:nrmd-index
1. $\mathbb{Z}[2\sqrt2] = \mathbb{Z} + \mathbb{Z} \cdot 2\sqrt2$在$\mathbb{Z}[\sqrt2]$中的指数为$2$，其判别式为$4 \cdot 8 = 32$。
2. $1125 = 3^2 \cdot 5^3$的平方因数为$1$、$9$、$25$和$225$。所以$d_K$是$1125$、$125$、$45$和$5$之一。
3. 当$b$为偶数时，它是环$\mathbb{Z}[2i]$，其指数为$2$。若$a$取偶数，这样的集合不是模$1$的环，因为$1$不在其中。
4. 基$1, 2a, 4a^2$由基$1, a, a^2$经行列式为$8$的矩阵变换得到。所以判别式变为$64$倍，且$2a$的指数是$a$的指数的$8$倍。
:::

::: answer chk:nrmd-finding
1. $1 + 3 + 9 + 27 = 40$.
2. $81 = 3^4$，所以只有$3$能整除指数。数$a + 1$是$(x - 1)^3 - 3(x - 1) + 1 = x^3 - 3x^2 + 3$的一个根，且在$3$处是艾森斯坦的。由@lem:nrmd-eisenstein可知，$3$不整除$\mathbb{Z}[a + 1] = \mathbb{Z}[a]$的指数。
3. $17 \equiv -1 \pmod 9$，其中$h = 17$且$k = 1$。基为$1, \theta, (1 - \theta + \theta^2)/3$，且$d_K = -3 \cdot 17^2 = -867$。
4. 对于无平方因子的$m$，有$m \not\equiv \pm1 \pmod 9$。情形1中$\theta$的指数为$k$，情形2中为$3k$。
:::

::: answer chk:nrmd-stickelberger
1. 多项式$x^5 - 2$只有一个实根，所以$r_1 = 1$且$r_2 = 2$。符号为正。
2. $r_2$是奇数且$2r_2 \le 4$，所以$r_2 = 1$和$r_1 = 2$。有两个实嵌入。
3. $152 = 2^3 \cdot 19$，所以指数是$1$或$2$。由于$-38 \equiv 2 \pmod 4$，指数是奇数。所以它是$1$。
4. 以$a_1, a_2, a_3$为根时，和$P + N$为$(a_1 + a_2 + a_3)(a_1a_2 + a_1a_3 + a_2a_3) - 3a_1a_2a_3$。第一个因子是$0$，根的积是$-c$。所以$P + N = 3c$。
:::

::: answer chk:nrmd-composite
1. 判别式$5$和$13$互素；因为$\sqrt{13} \notin \mathbb{Q}(\sqrt5)$，次数为$4$。取$\omega = \frac{1 + \sqrt5}{2}$和$\omega' = \frac{1 + \sqrt{13}}{2}$，整数基为$1, \omega, \omega', \omega\omega'$。判别式为$5^2 \cdot 13^2 = 4225$。
2. 次数$3$和$2$互素，所以次数为$6$（A5，@prop:fext-compositum-degree）。判别式$-108$和$5$互素。所以$d = (-108)^2 \cdot 5^3 = 1458000$。
3. 判别式$-4$和$12$有公因子$4$。该域还包含$\sqrt{-3}$，且$\mathbb{Q}(\sqrt{-3})$的判别式为$-3$。子域$\mathbb{Q}(i)$和$\mathbb{Q}(\sqrt{-3})$满足假设，判别式为$(-4)^2 \cdot (-3)^2 = 144$。
:::

## 练习题

::: solution exr:nrmd-one-plus
取$a = b = 1$和$c = 0$代入@eq:nrmd-cubic-form，得$\operatorname{N}(1 + \theta) = 1 + 2 = 3$。迹为$\operatorname{Tr}(1) + \operatorname{Tr}(\theta) = 3 + 0 = 3$。

数$y = 1 + \theta$满足$(y - 1)^3 = 2$，即$y^3 - 3y^2 + 3y - 3 = 0$。这是最小多项式，因为$y$生成$K$，且次数为3。根的和为$3$，根的积为$3$。
:::

::: solution exr:nrmd-not-defined
1. 该域的次数为2，所以基有两个元素，而这个定义只对基给出。这三个数线性相关：$5 = 5 \cdot 1$。
2. 迹矩阵是对角矩阵，对角元为$\operatorname{Tr}(1) = 2$和$\operatorname{Tr}(75) = 150$，因为$\operatorname{Tr}(5\sqrt3) = 0$。所以判别式为$300$。这里$d_K = 12$，因为$3 \equiv 3 \pmod 4$。所以$300 = 5^2 \cdot 12$，指数为$5$。
:::

::: solution exr:nrmd-cubic-formula
对于$n = 3$，符号为$(-1)^3$，且$\operatorname{disc}(x^3 + ax + b) = -(27b^2 + 4a^3) = -4a^3 - 27b^2$。在A5的公式中，对$x^3 + a'x^2 + b'x + c'$代入$a' = 0$、$b' = a$、$c' = b$。含$a'$的项消失，剩下$-4a^3 - 27b^2$。

对于$x^3 - 3x + b$，判别式为$108 - 27b^2 = 27(4 - b^2)$。当$b = -1$、$0$或$1$时，它为正。对于$b = \pm 2$，它为$0$。
:::

::: solution exr:nrmd-unit-test
$2 + \sqrt3$的范数为$4 - 3 = 1$，所以它是单位，逆元为$2 - \sqrt3$。$1 + \sqrt3$的范数为$1 - 3 = -2$，所以它不是单位。它的逆元$\frac{\sqrt3 - 1}{2}$的范数为$-\tfrac12$，所以它不是该域中的整数。
:::

::: solution exr:nrmd-units
1. 设$\sigma_1, \dots, \sigma_n$是$K$的嵌入，其中$\sigma_1$是包含映射$K \subset \mathbb{C}$。由@eq:nrmd-absolute得$\operatorname{N}(\alpha)/\alpha = \sigma_2(\alpha) \cdots \sigma_n(\alpha)$。每个$\sigma_i(\alpha)$都是$\alpha$的某个首一整系数多项式的根，所以它们的乘积是代数整数。当$n = 1$时，乘积为空，等于$1$。左边属于$K$，因为$\operatorname{N}(\alpha) \in \mathbb{Q}$，而$\alpha \in K$不是$0$。所以$\operatorname{N}(\alpha)/\alpha \in \mathcal{O}_K$。
2. 设$\alpha\beta = 1$，$\alpha, \beta \in \mathcal{O}_K$。则$\operatorname{N}(\alpha)\operatorname{N}(\beta) = \operatorname{N}(1) = 1$，且两个因子都在$\mathbb{Z}$中。所以$\operatorname{N}(\alpha)$是$1$或$-1$。
3. 设$\operatorname{N}(\alpha) = e$满足$e = 1$或$e = -1$。由第 1 部分可知，$e/\alpha$属于$\mathcal{O}_K$，$1/\alpha = e \cdot (e/\alpha)$也是如此。
:::

::: solution exr:nrmd-biquadratic
1. 固定$\sqrt2$且使$\sqrt3$变号的自同构，也使$\sqrt6$变号。所以$\alpha$到$\mathbb{Q}(\sqrt2)$的迹为$2a + 2b\sqrt2$。同理，到$\mathbb{Q}(\sqrt3)$和$\mathbb{Q}(\sqrt6)$的迹分别为$2a + 2c\sqrt3$和$2a + 2d\sqrt6$。由@prop:nrmd-embeddings，它们是这些域中的整数，整数环分别为$\mathbb{Z}[\sqrt2]$、$\mathbb{Z}[\sqrt3]$和$\mathbb{Z}[\sqrt6]$。所以$2a, 2b, 2c, 2d \in \mathbb{Z}$。
2. 写 $A = 2a$、$B = 2b$、$C = 2c$、$D = 2d$。$\mathbb{Q}(\sqrt2)$的范数是
$$ (a + b\sqrt2)^2 - 3(c + d\sqrt2)^2 = \tfrac14\bigl( A^2 + 2B^2 - 3C^2 - 6D^2 \bigr) + \tfrac12\bigl( AB - 3CD \bigr)\sqrt2 , $$
且它在$\mathbb{Z}[\sqrt2]$中。所以$A^2 + 2B^2 - 3C^2 - 6D^2 \equiv 0 \pmod 4$且$AB \equiv CD \pmod 2$。第一个条件模$2$给出$A \equiv C$。假设两者都是奇数。那么由第二个条件得$B \equiv D \pmod 2$，所以$2B^2 - 6D^2 \equiv 2(B^2 + D^2) \equiv 0 \pmod 4$。但$A^2 - 3C^2 \equiv 1 - 3 \equiv 2 \pmod 4$，矛盾。所以$A$和$C$是偶数，且$a, c \in \mathbb{Z}$。于是第一个条件给出$2B^2 - 6D^2 \equiv 0 \pmod 4$，所以$B \equiv D \pmod 2$。
3. 设 $\beta = \frac{\sqrt2 + \sqrt6}{2}$。由第2部分可知我们可以写出
$$ \alpha = a + c\sqrt3 + \frac{B\sqrt2 + D\sqrt6}{2} = a + \frac{B - D}{2}\sqrt2 + c\sqrt3 + D\beta $$
整数系数。这四个数$1, \sqrt2, \sqrt3, \beta$是该域中的整数，因为$\beta$是$x^4 - 4x^2 + 1$的根。它们在$\mathbb{Q}$上线性无关。所以它们构成整数基。
:::

::: solution exr:nrmd-minus-283
模$2$时，该多项式为$x^4 + x + 1$。它在$\mathbb{F}_2$中没有根。在$\mathbb{F}_2$上唯一的不可约二次多项式是$x^2 + x + 1$，其平方为$x^4 + x^2 + 1$。所以$x^4 + x + 1$不可约，且$x^4 - x - 1$在$\mathbb{Q}$上不可约（A4，@thm:irrt-mod-p）。

由@eq:nrmd-trinomial，取$n = 4$和$a = b = -1$，判别式为$(-1)^6(256 \cdot (-1) - 27) = -283$。数$283$是质数，因为$2, 3, 5, 7, 11, 13$都不整除它，且$17^2 = 289$。所以判别式无平方因子，由@cor:nrmd-squarefree得$\mathcal{O}_K = \mathbb{Z}[a]$和$d_K = -283$。

符号为负，所以由@prop:nrmd-sign可知$r_2$是奇数。由于$r_1 + 2r_2 = 4$，我们有$r_2 = 1$和$r_1 = 2$。该多项式有两个实根。
:::

::: solution exr:nrmd-sign
将嵌入按顺序排列，使得$\sigma_1, \dots, \sigma_{r_1}$为实数，其余的形成$r_2$对复共轭嵌入。$\overline{S}$的元素是$\overline{\sigma_i(w_j)}$。因此，当我们将每一对中的两行互换时，$\overline{S}$来自$S$。每次交换都会改变行列式的符号，且$\overline{\det S} = \det\overline{S} = (-1)^{r_2}\det S$。

数$\det S$不是$0$，因为它的平方是某一组基的判别式。如果$r_2$是偶数，则$\det S$为实数，且其平方为正。如果$r_2$是奇数，则$\overline{\det S} = -\det S$，因此$\det S = iy$有实数$y \neq 0$，且其平方$-y^2$为负。由@prop:nrmd-square知，该平方为$\operatorname{disc}(w_1, \dots, w_n)$。整数基给出了关于$d_K$的陈述。
:::

::: solution exr:nrmd-one-minus-zeta
1. $\zeta$的最小多项式是$\Phi_5(x) = x^4 + x^3 + x^2 + x + 1$。由@eq:nrmd-norm-linear知，$\operatorname{N}(1 - \zeta) = \Phi_5(1) = 5$。
2. 商是$1 + \zeta$，是一个$K$整数。由@eq:nrmd-norm-linear知$\operatorname{N}(-1 - \zeta) = \Phi_5(-1) = 1$，且次数为偶数，所以$\operatorname{N}(1 + \zeta) = 1$。由@prop:nrmd-units知它是单位。由$\Phi_5(\zeta) = 0$得
$$ (1 + \zeta)(\zeta + \zeta^3) = \zeta + \zeta^2 + \zeta^3 + \zeta^4 = -1 , $$
所以逆元是$-\zeta - \zeta^3$。
3. 由第1部分可知，$5 = (1 - \zeta)(1 - \zeta^2)(1 - \zeta^3)(1 - \zeta^4)$。每个商$(1 - \zeta^j)/(1 - \zeta) = 1 + \zeta + \dots + \zeta^{j-1}$与$1 \le j \le 4$是$K$的整数。其范数为$5/5 = 1$，因为$1 - \zeta^j$是$1 - \zeta$的共轭。因此它是一个单位，且$5 = (1 - \zeta)^4u$等于一个单位$u$。
:::

::: solution exr:nrmd-cube-root-12
数$\theta' = \theta^2/2$满足$\theta'^3 = 144/8 = 18$，所以它是$K$的整数。设$\Lambda = \mathbb{Z} + \mathbb{Z}\theta + \mathbb{Z}\theta'$。由@eq:nrmd-trinomial得$1, \theta, \theta^2$的判别式为$-27 \cdot 144$，$1, \theta, \theta'$的判别式为$-27 \cdot 144/4 = -972 = -2^2 \cdot 3^5$。只有$2$和$3$能整除$\Lambda$的指数。

多项式$x^3 - 12$在$3$处是艾森斯坦多项式，因此$3$不能整除$\mathbb{Z}[\theta]$的指数。由于$\theta^2 = 2\theta'$，环$\mathbb{Z}[\theta]$包含于$\Lambda$，且$3$不能整除$\Lambda$的指数。多项式$x^3 - 18$在$2$处是艾森斯坦多项式，因此$2$不能整除$\mathbb{Z}[\theta']$的指数。由于$\theta'^2 = \theta^4/4 = 3\theta$，环$\mathbb{Z}[\theta']$也包含于$\Lambda$，且$2$不能整除$\Lambda$的指数。所以指数是$1$。一个整数基是$1, \sqrt[3]{12}, \sqrt[3]{18}$，且$d_K = -972$。
:::

::: solution exr:nrmd-trinomial
由@prop:nrmd-power-basis的证明可知，$\operatorname{disc} f = (-1)^{n(n-1)/2}\prod_i f'(a_i)$。这一步仅使用了$f(x)$在$\mathbb{C}$上的因式分解，因此$f(x)$不必是不可约的。我们必须证明
$$ \prod_{i=1}^n f'(a_i) = n^nb^{n-1} + (-1)^{n-1}(n - 1)^{n-1}a^n . $$

1. 若$b \neq 0$，则$0$不是根。由$a_i^n = -a\,a_i - b$得
$$ a_if'(a_i) = na_i^n + a\,a_i = -na\,a_i - nb + a\,a_i = -(n - 1)a\,a_i - nb . $$
2. 设$a \neq 0$和$b \neq 0$，并令$c = (n - 1)a$。则
$$ \prod_i a_if'(a_i) = \prod_i c\Bigl( -\frac{nb}{c} - a_i \Bigr) = c^n f\Bigl( -\frac{nb}{c} \Bigr) = (-1)^nn^nb^n - \frac{ac^n nb}{c} + c^nb . $$
由于$a/c = 1/(n - 1)$，后两项为$c^nb\bigl(1 - \frac{n}{n-1}\bigr) = -\frac{c^nb}{n-1} = -(n - 1)^{n-1}a^nb$。根的乘积是$(-1)^nb$。我们除以它，得到$n^nb^{n-1} - (-1)^n(n - 1)^{n-1}a^n$，这正是所求。对于$a = 0$，数$-nb$的乘积是$(-1)^nn^nb^n$，相除得到$n^nb^{n-1}$。
3. 设$b = 0$，则$f(x) = x(x^{n-1} + a)$。一个根是$0$，且有$f'(0) = a$。这对$n = 2$也成立。其余$n - 1$个根满足$a_i^{n-1} = -a$，因此$f'(a_i) = na_i^{n-1} + a = -(n - 1)a$。乘积为$a \cdot (-1)^{n-1}(n - 1)^{n-1}a^{n-1}$，这就是取$b = 0$时的公式。
:::

::: solution exr:nrmd-pure-cubic
我们有$\theta'^2 = \theta^4/k^2 = m\theta/k^2 = h\theta$和$\theta\theta' = m/k = hk$和$\theta^2 = k\theta'$。这三个数$1, \theta, \theta'$都是$K$的整数，因为$\theta'^3 = h\theta\theta' = h^2k$。它们是线性无关的。

1. $\theta$与$\theta'$的迹为$0$。因此，迹的乘积构成的矩阵是
$$ \begin{pmatrix} 3 & 0 & 0 \\ 0 & 0 & 3hk \\ 0 & 3hk & 0 \end{pmatrix} , \qquad \text{with determinant } -27h^2k^2 . $$
2. 上述公式表明$\Lambda$是一个环，因此它包含$\mathbb{Z}[\theta]$和$\mathbb{Z}[\theta']$。设$p \mid h$。则$p \nmid k$，且$p$恰好整除$hk^2$一次。所以$x^3 - hk^2$在$p$处是艾森斯坦多项式。由@lem:nrmd-eisenstein知，$p$不整除$[\mathcal{O}_K : \mathbb{Z}[\theta]]$。$\Lambda$的指数是这个指数的因数。若$p \mid k$，同样的论证也适用于$\theta'$和$x^3 - h^2k$。
3. 我们有$(x + m)^3 - m = x^3 + 3mx^2 + 3m^2x + (m^3 - m)$。素数$3$整除三个较低次项的系数，因为$m^3 \equiv m \pmod 3$。若$3 \nmid m$，则$m^3 \equiv 1$或$-1 \pmod 9$，取决于$m \equiv 1$还是$-1 \pmod 3$。所以$9 \mid m^3 - m$当且仅当$m \equiv \pm1 \pmod 9$。在所有其他情况下，该多项式在$3$处是艾森斯坦多项式。

   *情况1.* 设$m \not\equiv \pm1 \pmod 9$。能整除$\Lambda$的指数的素数是$3$和$hk$的素因子。若$3 \mid m$，则第2部分排除了所有这些素数。若$3 \nmid m$，则多项式$\theta - m$在$3$处是艾森斯坦多项式，因此$3$不整除$\mathbb{Z}[\theta - m] = \mathbb{Z}[\theta]$的指数。所以指数为$1$，且$d_K = -27h^2k^2$。
4. *情况2.* 设$m \equiv \varepsilon \pmod 9$。则$\eta^3 = \varepsilon m \equiv 1 \pmod 9$，且$t$为整数。令$u = \eta - 1$，于是$(1 + u)^3 = 1 + 9t$，即$u^3 + 3u^2 + 3u = 9t$。由$u^2 = 3\nu$可得$3\nu u + 9\nu + 3u = 9t$，或$u(\nu + 1) = 3(t - \nu)$。将此方程平方，得$3\nu(\nu + 1)^2 = 9(t - \nu)^2$。我们除以$3$并整理得：
$$ \nu^3 + 2\nu^2 + \nu = 3t^2 - 6t\nu + 3\nu^2 , \qquad \nu^3 - \nu^2 + (1 + 6t)\nu - 3t^2 = 0 . $$
所以$\nu$是$K$的整数，并且
$$ k(\nu + \eta) = \frac{k(1 + \eta + \eta^2)}{3} = \frac{k + \varepsilon k\theta + k^2\theta'}{3} , $$
因为$\eta^2 = \theta^2 = k\theta'$。现在$3 \nmid k$，所以$k^2 - 1$能被$3$整除。我们减去$\frac{k^2 - 1}{3}\theta'$，得到整数
$$ \beta = \frac{k + \varepsilon k\theta + \theta'}{3} . $$
以$1, \theta, \beta$为基的格$\Lambda'$包含$\theta' = 3\beta - k - \varepsilon k\theta$，因此也包含$\Lambda$。从$1, \theta, \theta'$到$1, \theta, \beta$的变换行列式为$\tfrac13$，所以$\operatorname{disc}(1, \theta, \beta) = -27h^2k^2/9 = -3h^2k^2$。$hk$的素因子不整除$\Lambda'$的指数，因为它整除$\Lambda$的指数。素数$3$不整除它，因为$3 \nmid hk$，因而$9 \nmid 3h^2k^2$。所以指数是$1$。这是命题的第2部分，因为$\theta' = \theta^2/k$。
:::

::: solution exr:nrmd-no-sum
1. 写出$a = p + yi$和$b = q + z\omega$，其中$p, y, q, z$是有理数。则$\alpha = (p + q) + yi + z\omega$。它在整数基$1, i, \omega, i\omega$中的坐标是$p + q$、$y$、$z$和$0$。因此它们都是整数。
2. $\alpha$的共轭来自$i$和$\sqrt5$的正负号变化。它们的六个差，忽略符号，为：$2yi$两次，$z\sqrt5$两次，$z\sqrt5 + 2yi$和$z\sqrt5 - 2yi$各一次。最后两个的乘积是$5z^2 + 4y^2$。因此，判别式是
$$ (2yi)^4 (z\sqrt5)^4 (4y^2 + 5z^2)^2 = 16y^4 \cdot 25z^4 \cdot (4y^2 + 5z^2)^2 = 400\,\bigl(y^2z^2(4y^2 + 5z^2)\bigr)^2 . $$
若$y = 0$或$z = 0$，则它为$0$，且$\alpha$不生成$M$。否则$y^2 \ge 1$和$z^2 \ge 1$，由@thm:nrmd-index可知$\alpha$的指数为$y^2z^2(4y^2 + 5z^2) \ge 9$。在两种情况下都有$\mathcal{O}_M \neq \mathbb{Z}[\alpha]$。
3. 对于$\gamma = i\omega$，我们有$\gamma^2 = -\omega^2 = -\omega - 1$。数$\omega + 1$是$x^2 - 3x + 1$的根，所以$\gamma$是$x^4 + 3x^2 + 1$的根。这些幂为$1$、$\gamma = i\omega$、$\gamma^2 = -1 - \omega$和$\gamma^3 = -i\omega^3 = -i(2\omega + 1) = -i - 2i\omega$。它们给出$\omega = -1 - \gamma^2$和$i = -\gamma^3 - 2\gamma$。因此整数基$1, i, \omega, i\omega$在$\mathbb{Z}[\gamma]$中，且$\mathcal{O}_M = \mathbb{Z}[\gamma]$。
:::

::: solution exr:nrmd-81
1. 这些数$1$和$-1$不是根，因此$f(x)$不可约。由@eq:nrmd-trinomial可知，它的判别式为$-(27 - 108) = 81 = 3^4$。数$a + 1$是$f(x - 1) = x^3 - 3x^2 + 3$在$3$处满足艾森斯坦判别法。由@lem:nrmd-eisenstein可知，素数$3$不整除$\mathbb{Z}[a + 1] = \mathbb{Z}[a]$的指数，且没有其他素数能整除它。因此$\mathcal{O}_K = \mathbb{Z}[a]$且$d_K = 81$.
2. 设$c = a^2 - 2$。由$a^3 = 3a - 1$得$a^4 = 3a^2 - a$。所以
$$ c^2 = a^4 - 4a^2 + 4 = -a^2 - a + 4 , \qquad c^3 = c \cdot c^2 = -a^4 - a^3 + 6a^2 + 2a - 8 = 3a^2 - 7 . $$
因此$c^3 - 3c + 1 = 3a^2 - 7 - 3a^2 + 6 + 1 = 0$。数$a$和$c$不同，因为$1, a, a^2$线性无关。根的和为$0$，所以第三个根是$-a - c = 2 - a - a^2$。三个根都在$K$中。所以$K$是$f(x)$的分裂域，且它是$\mathbb{Q}$的伽罗瓦扩张（A5，@thm:ftgt-galois-equiv）。
3. 若$K$是度为$3$的伽罗瓦扩张，则该群是阶为$3$的循环群。设$w_1, w_2, w_3$为整数基，且$D = \det(\sigma_i(w_j))$，其中$\sigma_i$是该群的元素。群中的每个$\tau$置换$\sigma_i$，所给的置换阶为$1$或$3$，是偶置换。因此对所有$\tau$有$\tau(D) = D$，且$D \in \mathbb{Q}$。它也是代数整数，所以$D \in \mathbb{Z}$，且$d_K = D^2$。
:::

::: solution exr:nrmd-zeta-9
次数是$6$，我们对$(x^3 - 1)\Phi_9(x) = x^9 - 1$求导并代入$x = \zeta$。得到$(\zeta^3 - 1)\Phi_9'(\zeta) = 9\zeta^8$。现在取范数。$\operatorname{N}(9) = 9^6 = 3^{12}$。$\operatorname{N}(\zeta) = \Phi_9(0) = 1$，因为次数是偶数。数$\zeta^3$是一个本原三次单位根。其域$\mathbb{Q}(\zeta^3)$的次数是$2$，且在其中$\zeta^3 - 1$的范数是$\Phi_3(1) = 3$。因此由@prop:nrmd-embeddings的塔公式，其从$\mathbb{Q}(\zeta)$的范数是$3^3$。故
$$ \operatorname{N}\bigl(\Phi_9'(\zeta)\bigr) = \frac{3^{12}}{3^3} = 3^9 = 19683 . $$
@eq:nrmd-power-basis中的符号是$(-1)^{6 \cdot 5/2} = -1$。所以判别式是$-19683$。

只有$3$能整除指数。多项式为
$$ \Phi_9(x + 1) = (x + 1)^6 + (x + 1)^3 + 1 = x^6 + 6x^5 + 15x^4 + 21x^3 + 18x^2 + 9x + 3 $$
该多项式在$3$处满足艾森斯坦判别法，且$\zeta - 1$是一个根。由@lem:nrmd-eisenstein可知指数为$1$。
:::

::: solution exr:nrmd-many-monogenic
1. 设$q_1, \dots, q_s$为整除$n$和$Q = q_1^2 \cdots q_s^2$的素数。由中国剩余定理，条件$m \equiv 1 + q_i \pmod{q_i^2}$等价于一个条件$m \equiv c \pmod Q$。取满足$1 \le j \le T$的数$c + jQ$。它们都不被任何$q_i$整除。如果其中某个数不是无平方因子的，那么它就被$p^2$整除，其中$p \nmid Q$是满足$p^2 \le c + TQ$的素数。对每个$p$，这样的$j$至多有$T/p^2 + 1$个。因此，满足$c + jQ$且不是无平方因子的值$j$的个数至多为
$$ T\sum_p \frac{1}{p^2} + \sqrt{c + TQ} . $$
对奇数$p = 2i + 1$，我们有$\frac{1}{p^2} < \frac{1}{4i(i + 1)}$，以及$\sum_{i \ge 1}\frac{1}{i(i + 1)} = 1$。因此所有素数的（倒数平方）和小于$\tfrac14 + \tfrac14 = \tfrac12$。至少有$\tfrac12T - \sqrt{c + TQ}$个数是无平方因子的，而且这个数随$T$的增大而无限增大。
2. 设$\theta = \sqrt[n]{m}$，$L = \mathbb{Q}(\theta)$。对素数$p \mid m$，多项式$x^n - m$在$p$处满足艾森斯坦判别法，因为$m$是无平方因子的。所以它不可约，$[L : \mathbb{Q}] = n$，且$p$不整除$\theta$的指数。由@eq:nrmd-trinomial取$a = 0$和$b = -m$，$\mathbb{Z}[\theta]$的判别式为$\pm n^nm^{n-1}$。因此只剩下素数$q \mid n$。
3. 令 $n = q^el$ 具有 $e \ge 1$ 和 $q \nmid l$。置 $y = \theta^l$ 和 $E = \mathbb{Q}(y)$。于是 $y$ 是 $x^{q^e} - m$ 的一个根，由第 2 部分可知它是不可约的，其中用 $q^e$ 代替 $n$。所以 $[E : \mathbb{Q}] = q^e$ 和 $[L : E] = l$。

   *在素数$q$处，$\mathbb{Z}[y]$。* 数$y - m$是$(x + m)^{q^e} - m$的一个根。$x^j$中$0 < j < q^e$的系数都能被$q$整除。最后一项系数是$m^{q^e} - m$。由$m \equiv 1 \pmod q$得到$m^q \equiv 1 \pmod{q^2}$，所以$m^{q^e} \equiv 1$，$m^{q^e} - m \equiv -q \pmod{q^2}$。因此该多项式在$q$处满足艾森斯坦判别法，且$q$不整除$[\mathcal{O}_E : \mathbb{Z}[y]]$。

   *迈向$L$的一步。* 假设$q$整除$\theta$的指数。由@prop:nrmd-test，存在$L$中的整数$z = \frac1q\sum_{i=0}^{n-1} c_i\theta^i$，满足$0 \le c_i < q$，且系数不全为$0$。我们把$y = \theta^l$的幂合并，写成
$$ z = \sum_{j=0}^{l-1} e_j\theta^j , \qquad e_j \in E , \quad qe_j \in \mathbb{Z}[y] . $$
$\theta$在$E$上的最小多项式是$x^l - y$。固定$E$不变的$L$的嵌入，把$\theta$乘以$l$次单位根。所以当$l \nmid i$时，$\operatorname{Tr}_{L/E}(\theta^i) = 0$。这给出$\operatorname{Tr}_{L/E}(z) = le_0$，以及对$1 \le j < l$，$\operatorname{Tr}_{L/E}(z\theta^{l-j}) = lye_j$。由@prop:nrmd-embeddings，这些迹属于$\mathcal{O}_E$。我们按需要乘以$y$或$y^{q^e - 1}$，并利用$y^{q^e} = m$。所以对所有$j$，$lme_j \in \mathcal{O}_E$。由于$q \nmid lm$，存在整数$u, v$满足$ulm + vq = 1$，且$e_j = u(lme_j) + v(qe_j)$属于$\mathcal{O}_E$。但$e_j$是$\frac1q$乘以$y$的幂之和，系数取自列表$c_0, \dots, c_{n-1}$。由@prop:nrmd-test和第一步，这些系数都是$0$。这对所有$j$都成立，矛盾。

所以$\mathcal{O}_L = \mathbb{Z}[\theta]$，$\lvert d_L\rvert = n^nm^{n-1}$。不同的$m$给出不同的判别式，因为$n \ge 2$。所以这些数域互不相同，且有无穷多个。
:::

::: solution exr:nrmd-all-cubics
共有$121$个多项式，其中$33$个在$\mathbb{Z}$中有根。对其余$88$个，程序在$74$种情形下找到指数$1$，在$12$种情形下找到指数$2$，在$2$种情形下找到指数$3$。从$x$到$-x$的变换把$b$换成$-b$，不改变数域。满足$b > 0$且指数大于$1$的情形列在表中。每一行的整基都是$1, a, z$，其中$a$是一个根。

| 多项式 | $\operatorname{disc}\mathbb{Z}[a]$ | 指数 | $z$ | $d_K$ |
| --- | --- | --- | --- | --- |
| $x^3 - 4x + 4$ | $-176$ | $2$ | $a^2/2$ | $-44$ |
| $x^3 - x + 4$ | $-428$ | $2$ | $(a + a^2)/2$ | $-107$ |
| $x^3 + 4$ | $-432$ | $2$ | $a^2/2$ | $-108$ |
| $x^3 + 2x + 4$ | $-464$ | $2$ | $a^2/2$ | $-116$ |
| $x^3 + 3x + 5$ | $-783$ | $3$ | $(1 + a + a^2)/3$ | $-87$ |
| $x^3 + 4x + 4$ | $-688$ | $2$ | $a^2/2$ | $-172$ |
| $x^3 + 5x + 2$ | $-608$ | $2$ | $(a + a^2)/2$ | $-152$ |

共有$42$个不同的判别式，从$-1175$到$473$。正的判别式为$81$、$148$、$229$、$257$和$473$，这些数域有三个实嵌入。所有$42$个数模$4$都为$0$或$1$。它们是@fig:nrmd-stickelberger中的点。示例程序中的测试`TestCubics`得到相同的计数。
:::

::: solution exr:nrmd-lean
矩阵的元素属于一种有等式判定过程的类型，且命题中没有变量。所以核能计算两边。

```lean
import Mathlib

example :
    (Matrix.of fun i j : Fin 3 =>
      Matrix.trace ((!![0, 0, 2; 1, 0, 0; 0, 1, 0] :
        Matrix (Fin 3) (Fin 3) ℤ) ^ (i.val + j.val))).det = -108 := by
  decide
```

对应指数$0$到$4$的迹分别为$3$、$0$、$0$、$6$和$0$。所以矩阵在第一个角上的元素是$3$；当计数从$0$开始时，在位置$(1, 2)$和$(2, 1)$的元素都是$6$。
:::
