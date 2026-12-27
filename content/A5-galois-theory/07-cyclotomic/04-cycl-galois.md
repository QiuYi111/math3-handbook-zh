---
title: 伽罗瓦群
---

$\mathbb{Q}(\zeta_n)$的自同构由它在$\zeta_n$处的取值决定，而这个取值必须是本原$n$次单位根。由不可约性，每个本原根都会出现。因此可以从指数读出这个群。@ex:ftgt-zeta7对$n = 7$这样做了，本节对每个$n$都这样做。

## 单位群

::: theorem thm:cycl-galois-group (分圆域的伽罗瓦群)
设$n \geq 1$，$\zeta = \zeta_n$。对每个满足$\gcd(a, n) = 1$的$a$，恰有一个$\sigma_a \in \operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$满足$\sigma_a(\zeta) = \zeta^a$。映射$a \bmod n \mapsto \sigma_a$是一个同构：
$$ (\mathbb{Z}/n\mathbb{Z})^\times \to \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) . $$
特别地，该群是阶为$\varphi(n)$的阿贝尔群。
:::

::: proof
设$G = \operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$。该扩张是伽罗瓦扩张，所以由@thm:ftgt-galois-equiv和@thm:cycl-irreducible得$\lvert G\rvert = [\mathbb{Q}(\zeta) : \mathbb{Q}] = \varphi(n)$。

设 $\sigma \in G$。则 $\sigma(\zeta)$是 $\Phi_n$的根，即 $\zeta$的最小多项式，因此有 $\sigma(\zeta) = \zeta^a$且满足 $\gcd(a, n) = 1$。由于 $\zeta$的阶为 $n$，故类 $a \bmod n$由 $\sigma$确定。称其为 $\omega(\sigma)$。这给出了一个映射 $\omega : G \to (\mathbb{Z}/n\mathbb{Z})^\times$。

它是同态：若$\sigma(\zeta) = \zeta^a$且$\tau(\zeta) = \zeta^b$，则$\sigma\tau(\zeta) = \sigma(\zeta^b) = \sigma(\zeta)^b = \zeta^{ab}$。它是单射，因为$\sigma$由$\sigma(\zeta)$决定。两个群的元素个数都是$\varphi(n)$，所以$\omega$是同构。其逆映射把$a$送到$\sigma_a$。
:::

::: lean thm:cycl-galois-group
:::

群$(\mathbb{Z}/n\mathbb{Z})^\times$就是A3中的群$U(n)$。它的结构在A3中已经知道（@prop:fab-units-structure，@cor:fab-units-cyclic）。当$n$是$1, 2, 4, p^k$或奇素数$p$的$2p^k$时，它是循环群；对其他$n$，它是循环群之积。复共轭是自同构$\sigma_{-1}$，因为$\bar\zeta = \zeta^{-1}$。

每个阿贝尔群的子群都是正规的。因此，由@thm:ftgt-fundamental可知，$\mathbb{Q}(\zeta_n)$的每一个子域关于$\mathbb{Q}$都是伽罗瓦扩张，其伽罗瓦群是$(\mathbb{Z}/n\mathbb{Z})^\times$的商群。

## 七次单位根

设$\zeta = \zeta_7$。群$(\mathbb{Z}/7\mathbb{Z})^\times$是阶为6的循环群，由3生成。6的每个因数对应一个子群：平凡群，阶为2的$\{1, 6\}$，阶为3的$\{1, 2, 4\}$，以及整个群。

子群$\{1, 6\}$是$\{1, \sigma_{-1}\}$，复共轭。其不变域包含$\zeta + \zeta^{-1} = 2\cos(2\pi/7)$，其度数为3（由@prop:rcc-heptagon可知）。$\{1, 6\}$的指数也是3，因此不变域是$\mathbb{Q}(\cos(2\pi/7))$。

子群 $\{1, 2, 4\}$ 固定 $\eta = \zeta + \zeta^2 + \zeta^4$，并且将 $\eta' = \zeta^3 + \zeta^5 + \zeta^6$ 映到自身。如 @ex:ftgt-period 中那样，$\eta + \eta' = -1$ 和 $\eta\eta' = 2$。因此 $\eta$ 是 $x^2 + x + 2$ 的一个根，其根为 $(-1 \pm \sqrt{-7})/2$。固定域是 $\mathbb{Q}(\sqrt{-7})$。@fig:cycl-zeta7-lattices 绘制两个格。

::: figure fig:cycl-zeta7-lattices {fig=a5-cycl-zeta7-lattices width=0.95}
$\mathbb{Q}(\zeta_7)$的基本定理。左图：$(\mathbb{Z}/7\mathbb{Z})^\times$的子群，一个阶为6的循环群，边上的数字表示指数。右图：子域，边上的数字表示次数。每个子群位于其不变域的相同位置，且阶数上下颠倒。
:::

## 八次单位根

当$n = 8$时，群$(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$不是循环群：除1以外的每个元素阶都是2。它是克莱因四元群$V_4$。设$\zeta = \zeta_8 = (1 + i)/\sqrt 2$，每个阶为2的子群固定一个和：

- $\sigma_7$固定$\zeta + \zeta^7 = \sqrt 2$；
- $\sigma_5$固定$\zeta^2 = i$，因为$\zeta^{10} = \zeta^2$；
- $\sigma_3$固定$\zeta + \zeta^3 = i\sqrt 2 = \sqrt{-2}$。

所以$\mathbb{Q}(\zeta_8)$有三个二次子域$\mathbb{Q}(\sqrt 2)$、$\mathbb{Q}(i)$和$\mathbb{Q}(\sqrt{-2})$（@fig:cycl-zeta8-lattices）。其结构与@prop:ftgt-v4中的$\mathbb{Q}(\sqrt 2, \sqrt 3)$相同，只是多了其他平方根。

::: figure fig:cycl-zeta8-lattices {fig=a5-cycl-zeta8-lattices width=0.95}
$\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$的基本定理。左图：$(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$的子群，即克莱因四元群。右图：不动域。每条边在左边的指数为2，在右边的次数为2。
:::

## 合成与交

不同级的循环域通过最大公约数和最小公倍数相互联系。

::: proposition prop:cycl-compositum (循环域的复合与交集) {lean="none: the proof is long and is left to a later pass"}
设 $m, n \geq 1$、$d = \gcd(m, n)$ 和 $l = \operatorname{lcm}(m, n)$。则 $\mathbb{Q}(\zeta_m)\mathbb{Q}(\zeta_n) = \mathbb{Q}(\zeta_l)$ 且 $\mathbb{Q}(\zeta_m) \cap \mathbb{Q}(\zeta_n) = \mathbb{Q}(\zeta_d)$。
:::

::: proof
由于$\zeta_m = \zeta_l^{l/m}$和$\zeta_n = \zeta_l^{l/n}$，合成域包含于$\mathbb{Q}(\zeta_l)$。数$l/m$和$l/n$互素，因此对某些整数$u, v$，有$u(l/m) + v(l/n) = 1$。于是$\zeta_l = \zeta_m^u\zeta_n^v$位于合成域中。

对于交，记$L = \mathbb{Q}(\zeta_m)$和$F = \mathbb{Q}(\zeta_n)$。由@prop:ftgt-compositum，得$[LF : F] = [L : L \cap F]$。所以
$$ [L \cap F : \mathbb{Q}] = \frac{[L : \mathbb{Q}][F : \mathbb{Q}]}{[LF : \mathbb{Q}]} = \frac{\varphi(m)\varphi(n)}{\varphi(l)} = \varphi(d) . $$
最后一步用到$\varphi(k) = k\prod_{p \mid k}(1 - 1/p)$和$mn = ld$。素数整除$m$或$n$，当且仅当它整除$l$；它同时整除两者，当且仅当它整除$d$。现在$\mathbb{Q}(\zeta_d)$位于$L \cap F$中，且次数为$\varphi(d)$，所以它就是二者的交。
:::

对于$m = 3$和$n = 5$，该命题给出$\mathbb{Q}(\zeta_3) \cap \mathbb{Q}(\zeta_5) = \mathbb{Q}$，如@ex:cycl-phi15所示。对于互素的$m$和$n$，则由@prop:ftgt-compositum的第2部分得到$(\mathbb{Z}/mn\mathbb{Z})^\times \cong (\mathbb{Z}/m\mathbb{Z})^\times \times (\mathbb{Z}/n\mathbb{Z})^\times$，即A3（@cor:sdp-units-crt）中的同构。

::: check chk:cycl-galois
1. $(\mathbb{Z}/12\mathbb{Z})^\times$中的哪个元素是$\mathbb{Q}(\zeta_{12})$上的复共轭？该群是循环群吗？
2. 求$\{1, 11\}$在$\mathbb{Q}(\zeta_{12})$中的不动域。
3. $\mathbb{Q}(\zeta_{12}) \cap \mathbb{Q}(\zeta_{18})$是什么？
:::
