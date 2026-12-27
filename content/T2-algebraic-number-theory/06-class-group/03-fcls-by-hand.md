---
title: 用手计算类群
---

范数至多为$M_K$的理想代表所有理想类。我们不需要这么多理想，因为每个理想都是素理想的乘积，而素理想已携带全部信息。本节用纸和笔计算七个类群。

## 生成元与关系

::: proposition prop:fcls-generators (类群的生成元) {lean="none: the generators and the relations of the class group from the primes of small norm need the factorization of small ideals and a reduction of the lattice of relations, which Mathlib does not have"}
设$\mathfrak{p}_1, \dots, \mathfrak{p}_k$为$K$中范数不超过$M_K$的素数。

1. 这些类$[\mathfrak{p}_1], \dots, [\mathfrak{p}_k]$生成$\operatorname{Cl}(K)$。
2. 对于整数 $e_1, \dots, e_k$，我们有 $[\mathfrak{p}_1]^{e_1}\cdots[\mathfrak{p}_k]^{e_k} = 1$ 当且仅当 $\mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_k^{e_k} = (\alpha)$ 对某个 $\alpha \in K^\times$ 成立。
:::

@exr:fcls-generators要求证明。条件是对素理想的范数，而不是对它下面的素数。如果$p \leq M_K$但素理想$\mathfrak{p}$在$p$上的范数为$p^f > M_K$，那么我们可以省略$\mathfrak{p}$。@fig:fcls-bound列出了本节七个域中剩余的素理想。

::: figure fig:fcls-bound {fig=t2-fcls-bound width=0.8}
范数不超过$M_K$的七个域中的素数。每行中的竖线表示界限$M_K$，每个点代表一个位于其范数位置的素数。上下两个点表示一对共轭素数。对于$\mathbb{Q}(\zeta_7)$，没有素数位于界限以下。
:::

类群的计算分为两个部分。

- **上半部分。** 对满足@thm:ramk-kummer-dedekind的素数$p \leq M_K$分解$p\mathcal{O}_K$，并列出范数不超过$M_K$的素数。然后寻找范数只含小素因子的元素。每个这样的元素给出一个关系。这些关系从上方给出群的上界。
- **下半部分。** 证明某些素理想的乘积不是主理想。若$\mathfrak{a} = (\alpha)$，则$\operatorname{N}(\alpha) = \pm\operatorname{N}\mathfrak{a}$（@prop:idfn-norm-principal）。所以当这个范数方程在$\mathcal{O}_K$中无解时，$\mathfrak{a}$不是主理想。

两部分都是必需的。单独使用第一部分永远无法说明一个群是非平凡的。

## 二次虚数域

@ex:fcls-minus-5讨论了域$\mathbb{Q}(\sqrt{-5})$：有一个素数，关系$\mathfrak{p}_2^2 = (2)$，以及无解的方程$a^2 + 5b^2 = 2$。下一个域中有坐标为半整数的元素。

::: example ex:fcls-minus-23 (域$\mathbb{Q}(\sqrt{-23})$的类数为$3$。)
设$\omega = \frac12(1 + \sqrt{-23})$，则$\mathcal{O}_K = \mathbb{Z}[\omega]$，且$\omega^2 - \omega + 6 = 0$。范数为$\operatorname{N}(x + y\omega) = x^2 + xy + 6y^2$，且$M_K = \frac2\pi\sqrt{23} = 3.053\ldots$。多项式$t^2 - t + 6$模$2$和模$3$都等于$t(t - 1)$。所以$2$和$3$分裂，范数不超过$3$的素理想为
$$ \mathfrak{p}_2 = (2, \omega), \quad \mathfrak{p}_2' = (2, 1 - \omega), \quad \mathfrak{p}_3 = (3, \omega), \quad \mathfrak{p}_3' = (3, 1 - \omega) . $$

*关系。* 乘积$\mathfrak{p}_2\mathfrak{p}_2' = (2)$和$\mathfrak{p}_3\mathfrak{p}_3' = (3)$都是主理想。数$\omega$的范数为$6$，且它在$\mathfrak{p}_2$和$\mathfrak{p}_3$中，所以$(\omega) = \mathfrak{p}_2\mathfrak{p}_3$。由$c = [\mathfrak{p}_2]$可得$[\mathfrak{p}_2'] = [\mathfrak{p}_3] = c^{-1}$和$[\mathfrak{p}_3'] = c$。因此$c$生成这个群。数$1 + \omega$的范数为$8$。它不能被$2$整除，所以它的理想不是$\mathfrak{p}_2\mathfrak{p}_2'$的倍数，而是两个素理想中某一个的三次方。由于$1 + \omega = 2 - (1 - \omega)$属于$\mathfrak{p}_2'$，我们有$(1 + \omega) = \mathfrak{p}_2'^3$。所以$c^3 = 1$。

*阶不能再小。* 如果$\mathfrak{p}_2 = (x + y\omega)$，那么$x^2 + xy + 6y^2 = 2$。将其乘以四得$(2x + y)^2 + 23y^2 = 8$，所以$y = 0$且$4x^2 = 8$，这不可能。因此$c \neq 1$，而$\operatorname{Cl}(K)$是阶为$3$的循环群。
:::

方程$x^2 + xy + 6y^2 = 2$覆盖这个域的所有整数，包括坐标为半整数的元素。方程$a^2 + 23b^2 = 2$只覆盖$\mathbb{Z}[\sqrt{-23}]$，对$\mathcal{O}_K$不说明任何问题。这三个类也有几何意义，@fig:fcls-minus-23展示了这一点。

::: figure fig:fcls-minus-23 {fig=t2-fcls-minus-23 width=0.9}
把$\mathbb{Q}(\sqrt{-23})$的三个类看作格的形状：复平面中的理想$\mathcal{O}_K$、$\mathfrak{p}_2$和$\mathfrak{p}_2'$，用面积相同的格子画出。同一类中的两个理想在旋转和缩放后形状相同。$\mathfrak{p}_2$和$\mathfrak{p}_2'$的形状互为镜像。
:::

乘以数$\lambda$会旋转并拉伸平面。因此同一类中的理想构成形状相同的格，一共有三种形状。

::: example ex:fcls-minus-14 (域$\mathbb{Q}(\sqrt{-14})$的类群是阶为$4$的循环群。)
这里$\mathcal{O}_K = \mathbb{Z}[\sqrt{-14}]$、$d_K = -56$和$M_K = 4.764\ldots$。素数$2$分歧，$(2) = \mathfrak{p}_2^2$等于$\mathfrak{p}_2 = (2, \sqrt{-14})$。素数$3$分裂，因为$-14 \equiv 1 \pmod 3$，分解为$\mathfrak{p}_3 = (3, 1 + \sqrt{-14})$和$\mathfrak{p}_3' = (3, 1 - \sqrt{-14})$。没有其他范数不超过$4$的素数。

*关系。* 数$2 + \sqrt{-14}$的范数是$18 = 2 \cdot 3^2$。它不被$3$整除，而$2 + \sqrt{-14} = 3 - (1 - \sqrt{-14})$属于$\mathfrak{p}_3'$。所以$(2 + \sqrt{-14}) = \mathfrak{p}_2\mathfrak{p}_3'^2$。结合$c = [\mathfrak{p}_3]$可得$[\mathfrak{p}_2] = c^2$。所以$c$生成该群，并且$c^4 = [\mathfrak{p}_2]^2 = 1$。

*阶不会更小。* 方程$x^2 + 14y^2 = 2$无解，所以$\mathfrak{p}_2$不是主理想，$c^2 \neq 1$。$4$的因数中，不整除$2$的那个是$4$。因此$\operatorname{Cl}(K)$是阶为$4$的循环群。
:::

$\mathfrak{p}_3$的四次方有生成元$5 + 2\sqrt{-14}$，其范数为$81$（@exr:idfn-minus-14）。在@fig:fcls-minus-14中，$\mathfrak{p}_3$的各次幂绕成循环。

::: figure fig:fcls-minus-14 {fig=t2-fcls-minus-14 width=0.65}
$\mathbb{Q}(\sqrt{-14})$的类群是一个长为$4$的循环。每个箭头表示乘以$c = [\mathfrak{p}_3]$。每个类旁边写着$\mathfrak{p}_3$的各次幂以及属于它的较小素数，其中$\mathfrak{p}_5 = (5, 1 + \sqrt{-14})$。
:::

::: example ex:fcls-minus-30 ($\mathbb{Q}(\sqrt{-30})$的类群是$\mathbb{Z}/2 \times \mathbb{Z}/2$)
这里$\mathcal{O}_K = \mathbb{Z}[\sqrt{-30}]$，$d_K = -120$，$M_K = 6.973\ldots$。素数$2$、$3$和$5$整除$d_K$，所以它们分歧，而范数不超过$6$的素数是$\mathfrak{p}_2$、$\mathfrak{p}_3$和$\mathfrak{p}_5$，其中$\mathfrak{p}_p = (p, \sqrt{-30})$。

*关系。* 平方分别是$(2)$、$(3)$和$(5)$。数$\sqrt{-30}$的范数是$30$，并且属于这三个素理想，所以$(\sqrt{-30}) = \mathfrak{p}_2\mathfrak{p}_3\mathfrak{p}_5$。因此$[\mathfrak{p}_5] = [\mathfrak{p}_2][\mathfrak{p}_3]$，群由$1$、$[\mathfrak{p}_2]$、$[\mathfrak{p}_3]$和$[\mathfrak{p}_2\mathfrak{p}_3]$组成。

*阶不会更小。* 形式$x^2 + 30y^2$在$30$以下只取平方数$0, 1, 4, 9, 16, 25$作为值。所以它不取$2$、$3$和$6$，理想$\mathfrak{p}_2$、$\mathfrak{p}_3$和$\mathfrak{p}_2\mathfrak{p}_3$不是主理想。这四个类互不相同，并且每个类的平方都等于$1$。
:::

所以$\mathbb{Q}(\sqrt{-14})$和$\mathbb{Q}(\sqrt{-30})$具有相同的类数但不同的类群。

## 实二次域

在实二次域中，范数方程$x^2 - dy^2 = m$更难解，因为当$x$和$y$较大时，左边会取正值，也会取负值。变量不再自动有界。同余条件往往有帮助。

::: example ex:fcls-sqrt-10 (域 $\mathbb{Q}(\sqrt{10})$ 的类数为 $2$)
这里$\mathcal{O}_K = \mathbb{Z}[\sqrt{10}]$，$d_K = 40$，$M_K = \frac12\sqrt{40} = 3.162\ldots$。素数$2$分歧，$\mathfrak{p}_2 = (2, \sqrt{10})$。素数$3$分裂为$\mathfrak{p}_3 = (3, 1 + \sqrt{10})$和$\mathfrak{p}_3' = (3, 1 - \sqrt{10})$。

*关系。* 我们有$\mathfrak{p}_2^2 = (2)$和$\mathfrak{p}_3\mathfrak{p}_3' = (3)$。数$4 + \sqrt{10} = 3 + (1 + \sqrt{10})$的范数是$6$，它属于$\mathfrak{p}_2$和$\mathfrak{p}_3$，所以$(4 + \sqrt{10}) = \mathfrak{p}_2\mathfrak{p}_3$。所有类都是$1$或$[\mathfrak{p}_2]$，并且$[\mathfrak{p}_2]^2 = 1$。

*阶不会更小。*$\mathfrak{p}_2$的生成元$x + y\sqrt{10}$满足$x^2 - 10y^2 = \pm2$。符号可正可负，因为理想的范数为正，而生成元的范数不必为正。模$5$得$x^2 \equiv \pm2$。但模$5$的平方是$0$、$1$和$4$。所以$\mathfrak{p}_2$不是主理想，因此$h_K = 2$。
:::

## 两个高次域

::: example ex:fcls-cbrt-7 (域 $\mathbb{Q}(\sqrt[3]{7})$ 的类数为 $3$)
设$\theta = \sqrt[3]{7}$。因为$7 \not\equiv 1, 8 \pmod 9$，整数环是$\mathbb{Z}[\theta]$，其中$d_K = -27 \cdot 49 = -1323$（@prop:nrmd-pure-cubic）。所以
$$ M_K = \frac4\pi \cdot \frac{6}{27}\sqrt{1323} = 10.29\ldots . $$
像在@exr:ramk-cbrt7中那样，我们把$x^3 - 7$模$2$、$3$、$5$和$7$分解：

- $(2) = \mathfrak{p}_2\mathfrak{p}_4$，其中$\mathfrak{p}_2 = (2, \theta + 1)$的范数是$2$，$\mathfrak{p}_4 = (2, \theta^2 + \theta + 1)$的范数是$4$；
- $(3) = \mathfrak{p}_3^3$，其中$\mathfrak{p}_3 = (3, \theta - 1)$的范数是$3$；
- $(5) = \mathfrak{p}_5\mathfrak{p}_{25}$，其中$\mathfrak{p}_5 = (5, \theta - 3)$的范数是$5$，另有一个范数为$25$的素理想$\mathfrak{p}_{25}$；
- $(7) = (\theta)^3$，其中$(\theta)$的范数是$7$。

$\mathfrak{p}_{25}$的范数超过上界，所以舍去它。素理想$(\theta)$是主理想。生成元是$\mathfrak{p}_2$、$\mathfrak{p}_3$、$\mathfrak{p}_4$和$\mathfrak{p}_5$的类。

*关系。*$a + b\theta + c\theta^2$的范数是
$$ \operatorname{N}(a + b\theta + c\theta^2) = a^3 + 7b^3 + 49c^3 - 21abc . $$ {#eq:fcls-norm-cbrt-7}
所以数字$-1 + \theta$、$1 + \theta$和$2 + \theta$的范数分别是$6$、$8$和$15$。

- $(-1 + \theta) = \mathfrak{p}_2\mathfrak{p}_3$，因为这是范数为$2$和$3$的仅有的素理想。
- $(1 + \theta) = \mathfrak{p}_2^3$。事实上，$1 + \theta$属于$\mathfrak{p}_2$。如果它也属于$\mathfrak{p}_4$，它就会是$2$的倍数，但它不是。所以$\mathfrak{p}_2$是唯一的素因子。
- $(2 + \theta) = \mathfrak{p}_3\mathfrak{p}_5$，因为这是范数为$3$和$5$的仅有的素理想。

由$c = [\mathfrak{p}_2]$可得$c^3 = 1$和$[\mathfrak{p}_3] = c^{-1}$，再由$(2)$可得$[\mathfrak{p}_4] = c^{-1}$，进而得$[\mathfrak{p}_5] = [\mathfrak{p}_3]^{-1} = c$。所以$c$生成该群。

*阶不会更小。* 由@eq:fcls-norm-cbrt-7，元素的范数模$7$同余于$a^3$。模$7$的立方是$0$、$1$和$-1$。所以没有元素的范数是$2$或$-2$，$\mathfrak{p}_2$不是主理想。因此$\operatorname{Cl}(K)$是阶为$3$的循环群（@fig:fcls-cubic）。
:::

::: figure fig:fcls-cubic {fig=t2-fcls-cubic width=0.8}
$2$、$3$、$5$和$7$在$\mathbb{Q}(\sqrt[3]{7})$中的素理想按类$1$、$c$和$c^2$排列。每行对应一个素数，它与重数的乘积在类群中是$1$。范数为$25$的素理想所属的类可由其所在行得出，尽管它的范数超过上界。
:::

::: example ex:fcls-zeta-7 (域$\mathbb{Q}(\zeta_7)$的类数是$1$)
次数是$6$，有三对复嵌入，并且$\lvert d_K \rvert = 7^5 = 16807$（@ex:nrmd-cyclotomic）。所以$M_K = (\frac4\pi)^3\frac{720}{46656}\sqrt{16807} = 4.129\ldots$。设$\mathfrak{p}$是$p \neq 7$上的素理想，剩余次数为$f$。多项式$x^7 - 1$模$p$没有重根，所以$\zeta_7$在有$p^f$个元素的域$\mathcal{O}_K/\mathfrak{p}$中仍有阶$7$。因此$7$整除$p^f - 1$，并且$f$是$3$的倍数，当$p = 2$时；也是$6$的倍数，当$p = 3$时。所以$2$上的素理想范数至少为$8$，$3$上的素理想范数至少为$3^6 = 729$。（@thm:ramk-cyclotomic给出了更多信息：$f$是$p$模$7$的阶。）$K$中没有范数不超过$4$的素理想。类群由空集生成，并且$h_K = 1$。
:::

下表汇总了这七个域。最后一列给出方程或同余式，用来说明该群的阶不会更小。

| 域 | $M_K$ | 除$p\mathcal{O}_K$之外的关系 | 群 | 为何阶不会更小 |
| --- | --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt{-5})$ | $2.847$ | 无 | $\mathbb{Z}/2$ | $a^2 + 5b^2 \neq 2$ |
| $\mathbb{Q}(\sqrt{-23})$ | $3.053$ | $\omega$, $1 + \omega$ | $\mathbb{Z}/3$ | $x^2 + xy + 6y^2 \neq 2$ |
| $\mathbb{Q}(\sqrt{10})$ | $3.162$ | $4 + \sqrt{10}$ | $\mathbb{Z}/2$ | $x^2 \not\equiv \pm2 \pmod 5$ |
| $\mathbb{Q}(\sqrt{-14})$ | $4.764$ | $2 + \sqrt{-14}$ | $\mathbb{Z}/4$ | $x^2 + 14y^2 \neq 2$ |
| $\mathbb{Q}(\sqrt{-30})$ | $6.973$ | $\sqrt{-30}$ | $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $x^2 + 30y^2 \neq 2, 3, 6$ |
| $\mathbb{Q}(\sqrt[3]{7})$ | $10.291$ | $-1 + \theta$, $1 + \theta$, $2 + \theta$ | $\mathbb{Z}/3$ | $a^3 \not\equiv \pm2 \pmod 7$ |
| $\mathbb{Q}(\zeta_7)$ | $4.129$ | 无 | 平凡群 | 无需说明 |

::: check chk:fcls-by-hand
1. 在$\mathbb{Q}(\sqrt{-23})$中，素数$\mathfrak{p}_2$和$\mathfrak{p}_2'$中哪一个包含$\omega + 2$？求$(2 + \omega)$的因式分解，并与各类核对。
2. 在$\mathbb{Q}(\sqrt{10})$中，数$1 + \sqrt{10}$的范数是$-9$。分解它生成的理想。
3. 在$\mathbb{Q}(\sqrt[3]{7})$中，求$5$上范数为$25$的素理想的类。
:::
