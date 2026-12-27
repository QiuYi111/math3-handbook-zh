---
title: 零点的乘积
---

一个多项式可以从它的零点确定，至多相差一个常数。是否也能从它的零点确定$\zeta$？哈达玛定理将有限阶的整函数表示为其零点的乘积。我们首先去掉$\zeta$的极点及其平凡零点。

## 黎曼的ξ函数

**黎曼的ξ函数**是
$$ \xi(s) = \tfrac12 s (s - 1) \, \pi^{-s/2} \, \Gamma\Big( \frac s2 \Big) \zeta(s) = (s - 1) \, \pi^{-s/2} \, \Gamma\Big( \frac s2 + 1 \Big) \zeta(s) . $$ {#eq:anzf-xi}
由@thm:gz-functional-equation可知，$\pi^{-s/2} \Gamma(\frac s2) \zeta(s)$的两个极点都是单极点，分别位于$0$和$1$。因此$\xi$是整函数，且$\xi(s) = \xi(1 - s)$。第二种形式给出$\xi(0) = -\zeta(0) = \frac12$。该函数在实轴上取实值，在临界线上也取实值，其中$\overline{\xi(s)} = \xi(\bar s) = \xi(1 - s) = \xi(s)$。伽马因子没有零点，它抵消了平凡零点。因此$\xi$的零点就是$\zeta$的非平凡零点，阶数相同。

::: lemma lem:anzf-xi-order (xi 的阶)
存在常数$C$，使得对$|s| \ge 2$有$|\xi(s)| \le e^{C|s| \log|s|}$，并且当$\sigma \to \infty$时$\frac{\log \xi(\sigma)}{\sigma} \to \infty$。因此$\xi$的阶为$1$。
:::

::: proof
由于$\xi(s) = \xi(1 - s)$，设$\sigma \ge \frac12$。则@eq:anzf-zeta-first给出$|(s - 1) \zeta(s)| = O(|s|^3)$，且$|\pi^{-s/2}| \le 1$。由@thm:anzf-stirling得$\log|\Gamma(\frac s2 + 1)| = O(|s| \log|s|)$。这是第一个结论。对实数$\sigma \ge 2$，有$\zeta(\sigma) \ge 1$，所以$\log \xi(\sigma) \ge \log \Gamma(\frac\sigma2 + 1) - \frac\sigma2 \log \pi$。由斯特林公式，这等于$\frac\sigma2 \log \sigma + O(\sigma)$。因此@def:ent-order的阶不超过每个$\lambda > 1$，且不小于$1$。
:::

## 乘积

::: theorem thm:anzf-product (零点的乘积)
让$\rho$遍历$\zeta$的非平凡零点，按重数重复计数。则对每个$\varepsilon > 0$有$\sum_\rho |\rho|^{-1 - \varepsilon} < \infty$，并且
$$ \xi(s) = e^{A + Bs} \prod_\rho \Big( 1 - \frac s\rho \Big) e^{s/\rho} , $$ {#eq:anzf-product}
其中乘积绝对收敛且局部一致收敛。这里$e^A = \frac12$，并且$B$是实数。
$$ B = - \sum_\rho \operatorname{Re} \frac1\rho . $$ {#eq:anzf-b-sum}
所有项$\operatorname{Re} \frac1\rho = \frac{\beta_\rho}{|\rho|^2}$均为正数，且该级数绝对收敛。
:::

::: proof
$\xi$的阶是$1$，且$\xi(0) = \frac12$。第一个命题是@prop:ent-zero-count，而取$p = 1$的@thm:ent-hadamard给出该乘积，是一个次数至多为$1$的多项式$A + Bs$。在$s = 0$处得到$e^A = \frac12$。由于$\sum |\rho|^{-2} < \infty$和$0 < \beta_\rho < 1$，@eq:anzf-b-sum中的级数绝对收敛。

由@eq:ent-log-derivative可知，在零点之外，
$$ \frac{\xi'}{\xi}(s) = B + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anzf-xi-log-derivative}
这个级数绝对收敛。在$s = 0$处它给出$\frac{\xi'}{\xi}(0) = B$，它是实数，因为$\xi$在实轴上取实值。由$\xi(s) = \xi(1 - s)$可得$\frac{\xi'}{\xi}(1) = -B$。所以在$s = 1$处
$$ -2B = \sum_\rho \Big( \frac{1}{1 - \rho} + \frac1\rho \Big) = \sum_\rho \operatorname{Re} \frac{1}{1 - \rho} + \sum_\rho \operatorname{Re} \frac1\rho . $$
映射$\rho \mapsto 1 - \rho$置换零点，因此后两个和相等。
:::

::: pitfall pit:anzf-sum-inverse (1/ρ 的和)
级数$\sum_\rho \frac1\rho$不绝对收敛，由@exr:anzf-divergent可知。它只在固定顺序下才有值。对$|\gamma_\rho| \le T$的求和把$\rho$和$\bar\rho$配对计入，所以是实数，并且当$T \to \infty$时趋于$-B$。在这种顺序下，乘积中的因子$e^{s/\rho}$与$e^{Bs}$相消：
$$ \xi(s) = \tfrac12 \lim_{T \to \infty} \prod_{|\gamma_\rho| \le T} \Big( 1 - \frac s\rho \Big) . $$ {#eq:anzf-product-pairs}
:::

::: corollary cor:anzf-infinitely-many (无穷多个零点)
$\zeta$有无穷多个非平凡零点。
:::

::: proof
如果只有有限多个，@eq:anzf-product将是$e^{A + B's}$乘以常数$B'$。那么对$\sigma \ge 2$有$\log \xi(\sigma) = O(\sigma)$，这与@lem:anzf-xi-order矛盾。
:::

对于临界线上的零点$\frac12 + i\gamma_\rho$及其共轭，@eq:anzf-product-pairs中的两个因子在$s = \frac12 + it$处相乘得$\frac{\gamma_\rho^2 - t^2}{\gamma_\rho^2 + 1/4}$。@fig:anzf-product将这些乘积与$\xi$比较。取$100$对的乘积在$t = 10$处仍然太大：它给出$0.0519$，而$\xi(\frac12 + 10i) = 0.0380$。

::: figure fig:anzf-product {fig=t3-anzf-product width=0.85}
$\xi(\frac12 + it)$关于$0 \le t \le 16$（实线），以及关于前$5$对（点线）、$20$对（点划线）和$100$对（虚线）零点的乘积。在$t = 0$处，所有曲线都在$0.497$与$0.499$之间；在$t = 14.1347$处，所有曲线都为$0$。
:::

## 对数导数

第6章和第7章以下面的公式为基础。

::: corollary cor:anzf-log-derivative (zeta 的对数导数)
对于$s \neq 1$，若它不是$\zeta$的零点，则
$$ \frac{\zeta'}{\zeta}(s) = B - \frac{1}{s - 1} + \tfrac12 \log \pi - \frac12 \, \frac{\Gamma'}{\Gamma}\Big( \frac s2 + 1 \Big) + \sum_\rho \Big( \frac{1}{s - \rho} + \frac1\rho \Big) , $$ {#eq:anzf-log-derivative}
其中级数绝对收敛，并且
$$ B = \tfrac12 \log(4\pi) - 1 - \tfrac\gamma2 = -0.0230957\ldots $$ {#eq:anzf-b-value}
:::

::: proof
@eq:anzf-xi的第二种形式给出$\frac{\xi'}{\xi}(s) = \frac{1}{s - 1} - \frac12 \log \pi + \frac12 \frac{\Gamma'}{\Gamma}(\frac s2 + 1) + \frac{\zeta'}{\zeta}(s)$。将此式与@eq:anzf-xi-log-derivative结合。在$B$处代入$s = 0$，其中对零点的求和为$0$。这需要第2.8节中的值$\zeta'(0) = -\frac12 \log 2\pi$，其证明不依赖本节。计算过程见@exr:anzf-b-value。
:::

所以由@eq:anzf-b-sum得$\sum_\rho \operatorname{Re} \frac1\rho = 0.0230957\ldots$。

::: example ex:anzf-sum-pairs (和如何累加)
每一对$\frac12 \pm i\gamma_\rho$对和的贡献为$2 \operatorname{Re} \frac1\rho = \frac{1}{1/4 + \gamma_\rho^2}$。第2.9节中的零点给出以下部分和。

| 零点对 | $1$ | $10$ | $100$ | $200$ | 全部 |
|---|---|---|---|---|---|
| 和 | $0.0049990$ | $0.0135352$ | $0.0199849$ | $0.0210349$ | $0.0230957$ |

其余部分增加得很慢，因为$200$对零点只达到高度$396$。
:::

::: check chk:anzf-product
1. $\frac{\xi'}{\xi}(\frac12)$是什么？
2. $\zeta$的平凡零点在@eq:anzf-log-derivative中起什么作用？
3. 假设$\xi(\frac12 + 5i)$是由只取了太少零点对的乘积计算出来的。为什么结果偏大？
:::
