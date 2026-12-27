---
title: 答案与解法
---

## 自我检测

::: answer chk:dzet-opening
1. 圆盘$x^2 + y^2 \leq 10$有$37$个点，因此$I(10) = 36/4 = 9$。另一种计数是$10 - 3 + 2 - 1 + 1 = 9$，来自$d = 1, 3, 5, 7, 9$。
2. $\frac{2\pi}{2\sqrt8} = 1.11\ldots$。特征在$1, 3, 5, 7$处的值为$1, 1, -1, -1$，因此级数为$1 + \frac13 - \frac15 - \frac17 + \frac19 + \frac1{11} - \cdots$。
3. 不是$0$的值依次是$1$和$-1$。因此，任意连续值的和是$-1$、$0$或$1$。
:::

::: answer chk:dzet-series
1. 它在$s > 0$处收敛，因为系数之和有界。对于$s \leq 0$，各项不趋于$0$。它在$s > 1$处绝对收敛。
2. $A(m) = 2\lfloor m/2\rfloor$与$m$的差至多为$1$。因此$c = 1$和$b = 0$。该函数是$\sum 2(2k)^{-s} = 2^{1-s}\zeta(s)$。
3. $m^{-s}$的系数是$m$的正因数个数。
:::

::: answer chk:dzet-counting
1. 有$(\lfloor t\rfloor + 1)^2$个点。这个数在$t^2$和$(t + 1)^2 = t^2 + 2t + 1 \leq t^2 + 3t$之间。所以$C = 3$足够。
2. $\Lambda$的余体积是$2$，主项是$\frac{\pi}{2}t^2$。
3. 在$k = \lfloor t\rfloor \geq 1$和$t/k \leq 2$中。对于小的$t$，一个细胞已经可能过多。
:::

::: answer chk:dzet-ideals
1. 这里 $d_K = -20$ 和 $w_K = 2$，所以 $\kappa_K = \pi/\sqrt{20} = 0.702\ldots$。由 $h_K = 2$ 我们预计大约有 $1405$ 个理想，其中约有一半是主理想。
2. 以$\varepsilon = (1 + \sqrt5)/2$为基准，集合$F$由$1 \leq \lvert x_1/x_2\rvert < \varepsilon^2 = (3 + \sqrt5)/2$和$x_2 \neq 0$给出。
3. 每个主理想在$F$中恰好有$w_K$个生成元，因此格点对每个理想计数$w_K$次。
:::

::: answer chk:dzet-formula
1. 对于$\mathbb{Q}(i)$来说是$\frac{2\pi}{4 \cdot 2} = \frac{\pi}{4}$。对于$\mathbb{Q}(\sqrt2)$来说是$\frac{2\log(1 + \sqrt2)}{\sqrt8} = 0.623\ldots$。
2. 因数是 $(1 - 2^{-s})^{-1}$、$(1 - 9^{-s})^{-1}$ 和 $(1 - 5^{-s})^{-2}$。
3. 留数是 $\frac{8 \cdot 0.525\ldots}{2 \cdot 7} = 0.300\ldots$。$K$的三个嵌入都是实嵌入。因子 $(2\pi)^{r_2}$来自复坐标的角度，而这里没有复坐标。
:::

::: answer chk:dzet-l-functions
1. 元$2$生成$(\mathbb{Z}/5\mathbb{Z})^\times$，因此$\chi(2)$是$1, i, -1, -i$之一。第一个的导子为$1$，其余几个的导子为$5$。
2. 由$3$得到特征$1$，以及$\chi_{-3}$所对应的那个特征。由$5$得到四个特征，每个特征对应模$5$的一个剩余类。
3. $\zeta_K(s) = \zeta(s)L(s, \chi_{-4})L(s, \chi_8)L(s, \chi_{-8})$ 对 $3$ 模 $8$ 的阶是 $2$，因此其因子是 $(1 - 9^{-s})^{-2}$。对于 $17 \equiv 1$，它是 $(1 - 17^{-s})^{-4}$。
:::

::: answer chk:dzet-quadratic
1. 该特征在$1$处取值为$1, 2, 4, 8$，和为$15$；在$-1$处取值为$7, 11, 13, 14$，和为$45$。因此$h = 30/15 = 2$。
2. 利用$\omega = e(1/3)$我们得到$G(1) = \omega - \omega^2 = i\sqrt3$、$G(2) = \omega^2 - \omega = -i\sqrt3$和$G(3) = 1 - 1 = 0$。
3. $L(1, \chi_8) = \frac{2\log(1 + \sqrt2)}{\sqrt8} = 0.623\ldots$，且该级数为$1 - \frac13 - \frac15 + \frac17 + \cdots$。
:::

::: answer chk:dzet-density
1. 这些是模 $10$ 的四个类中，与 $10$ 互素的 $1$ 和 $9$ 类。密度为 $\frac12$，这些素数在 $\mathbb{Q}(\sqrt5)$ 中分裂。
2. 这个域的度数为$4$，且是伽罗瓦域，因此密度为$\frac14$。条件是$p \equiv \pm1 \pmod 8$和$p \equiv \pm1 \pmod{12}$，即$p \equiv \pm1 \pmod{24}$。
3. 它们是完全分裂于伽罗瓦闭包中的素数，该闭包的度为$6$。其密度为$\frac16$。
:::

::: answer chk:dzet-functional-equation
1. 当 $r_1 + r_2 = 1$。这些是 $\mathbb{Q}$以及虚二次域。对于 $\mathbb{Q}(i)$，其值为 $-\frac14$。
2. $\frac{a^2}{25} - \frac a5$的值为$a = 1, 2, 3, 4$，即$-\frac{4}{25}, -\frac{6}{25}, -\frac{6}{25}, -\frac{4}{25}$，而$\chi_5(a)$等于$1, -1, -1, 1$。和为$\frac{12 - 8}{25}$。常数$\frac16$被消去。
3. 它提到$h\log\varepsilon$。这个乘积在$h = 1$较大时可能很大，当$\varepsilon$较大时。
:::

## 练习题

::: solution exr:dzet-gauss-ten
由@eq:dzet-gauss-coefficients可知，它们是$1, 1, 0, 1, 2, 0, 0, 1, 1, 2$。这些理想是$(1)$、$(1 + i)$、$(2)$、$(2 \pm i)$、$(2 + 2i)$、$(3)$和$(3 \pm i)$，对应范数$1, 2, 4, 5, 8, 9, 10$。
:::

::: solution exr:dzet-eisenstein
这里 $r_1 = 0$, $r_2 = 1$, $h_K = R_K = 1$, $w_K = 6$ 和 $d_K = -3$。余数是 $\frac{2\pi}{6\sqrt3} = \frac{\pi}{3\sqrt3} = 0.604\ldots$。
:::

::: solution exr:dzet-minus-seven
模$7$的平方数是$1, 2, 4$，其和为$7$，其余类是$3, 5, 6$，其和为$14$。所以$h(-7) = -\frac{7 - 14}{7} = 1$。
:::

::: solution exr:dzet-euler-five
整数环是 $\mathbb{Z}[\sqrt[3]2]$。模 $5$ 时有 $x^3 - 2 = (x - 3)(x^2 + 3x + 4)$，第二个因子的判别式为 $-7 \equiv 3$，不是平方数。因此有两个素因子，其范数分别为 $5$ 和 $25$，因子为 $(1 - 5^{-s})^{-1}(1 - 25^{-s})^{-1}$。素因子 $2$ 完全分裂，其因子为 $(1 - 2^{-s})^{-1}$。模 $7$ 的立方是 $0, 1, -1$，所以 $x^3 - 2$ 在此模下无根且不可约。因子为 $(1 - 343^{-s})^{-1}$。
:::

::: solution exr:dzet-half-plane
1. 差别是$s\int_m^{m+1}x^{-s-1}\,dx$，以及$\lvert x^{-s-1}\rvert = x^{-\sigma-1}$。
2. 由$a_m = A(m) - A(m-1)$可得
$$ \sum_{m=M+1}^{N}\frac{a_m}{m^s} = \frac{A(N)}{N^s} - \frac{A(M)}{(M+1)^s} + \sum_{m=M+1}^{N-1}A(m)\bigl(m^{-s} - (m+1)^{-s}\bigr) . $$
设 $\sigma > b$。前两项至多为 $2CM^{b-\sigma}$。对于 $m \leq x$，有 $\lvert A(m)\rvert \leq Cm^b \leq Cx^b$，因此最后的和至多为 $C\lvert s\rvert\int_M^\infty x^{b-\sigma-1}\,dx = C\lvert s\rvert\frac{M^{b-\sigma}}{\sigma - b}$。在半平面的一个紧子集上，存在数 $\delta > 0$ 和 $R$，满足 $\sigma \geq b + \delta$ 与 $\lvert s\rvert \leq R$。在此区域内，和至多为 $(2C + CR/\delta)M^{-\delta}$，且当 $M \to \infty$ 趋于无穷时，它趋于 $0$。因此该级数在此区域上一致收敛，由魏尔斯特拉斯判别法可知其和函数是全纯的。
3. $\sum a_mm^{-s_0}$的部分和收敛，因此有界，且$b = 0$成立。由第1部分可知，级数$\sum(a_mm^{-s_0})m^{-(s-s_0)}$在$\operatorname{Re}(s - s_0) > 0$处收敛，且在紧子集上一致收敛。
:::

::: solution exr:dzet-euler
设 $\sigma = \operatorname{Re} s > 1$。所有素理想上的 $(\operatorname{N}\mathfrak{p})^{-\sigma}$之和至多为 $\zeta_K(\sigma)$，因此是有限的，且乘积绝对收敛。没有因子是 $0$，所以乘积不是 $0$。对于 $X \geq 1$，仅有有限多个 $\mathfrak{p}$ 满足 $\operatorname{N}\mathfrak{p} \leq X$。我们将它们的几何级数 $\sum_k(\operatorname{N}\mathfrak{p})^{-ks}$ 相乘。范数是乘性的，因此乘积等于所有由这些 $\mathfrak{p}$ 的乘积构成的理想 $\mathfrak{a}$ 上的 $(\operatorname{N}\mathfrak{a})^{-s}$ 之和，且每个理想恰好出现一次，由唯一分解定理保证。所有范数不超过 $X$ 的理想均包含在其中。因此，该乘积与 $\zeta_K(s)$ 的差至多为 $\operatorname{N}\mathfrak{a} > X$ 上的 $(\operatorname{N}\mathfrak{a})^{-\sigma}$ 之和。该和趋于 $0$。
:::

::: solution exr:dzet-minus-163
我们有 $\chi(p) = -1$ 对于 $p \leq 37$，所以对于 $m \leq 40$，当 $m$ 有偶数或奇数个素因子（计重数）时，值 $\chi(m)$ 是 $1$ 或 $-1$。该级数是
$$ 1 - \tfrac12 - \tfrac13 + \tfrac14 - \tfrac15 + \tfrac16 - \tfrac17 - \tfrac18 + \tfrac19 + \tfrac1{10} - \tfrac1{11} - \tfrac1{12} - \cdots = \frac{\pi}{\sqrt{163}} = 0.246\ldots . $$
残差很小，因为判别式很大且 $h_K = 1$。从理想的角度来看：所有小素数都是不变的，因此范数小于 $41$ 的唯一理想是 $(1), (2), \dots, (6)$。
:::

::: solution exr:dzet-quadratic
两边都是在$\operatorname{Re} s > 1$处绝对收敛的欧拉乘积，因此我们比较在$p$处的因子。右边是$(1 - p^{-s})^{-1}(1 - \chi_d(p)p^{-s})^{-1}$。如果$p$分裂，则存在两个范数为$p$的素数，且有$\chi_d(p) = 1$。两边都是$(1 - p^{-s})^{-2}$。如果$p$是不裂的，则存在一个范数为$p^2$的素数，且有$\chi_d(p) = -1$。两边都是$(1 - p^{-2s})^{-1}$。如果$p$是分歧的，则存在一个范数为$p$的素数，且有$\chi_d(p) = 0$。两边都是$(1 - p^{-s})^{-1}$。
:::

::: solution exr:dzet-disc
$N(t)$个正方形的总面积是$N(t)$。正方形上任意一点到其中心的距离最多为$\frac{\sqrt2}{2}$。因此，这些正方形位于半径为$t + \frac{\sqrt2}{2}$的圆盘内。它们覆盖了半径为$t - \frac{\sqrt2}{2}$的圆盘，因为平面上的每个点都位于某个中心为整数坐标的正方形内。因此
$$ \lvert N(t) - \pi t^2\rvert \leq \pi\left(\sqrt2\,t + \tfrac12\right) \leq \pi\left(\sqrt2 + \tfrac12\right)t < 7t . $$
:::

::: solution exr:dzet-zeta-eight
由@prop:cyfd-splitting可知，它们是模$8$下阶为$1$的奇素数，即$p \equiv 1 \pmod 8$。前五个是$17, 41, 73, 89, 97$。其密度为$\frac14$。三个二次域具有特征$\chi_{-4}$、$\chi_8$、$\chi_{-8}$，这三个特征在每个奇素数处的乘积为$1$。对于$p \not\equiv 1 \pmod 8$，并非所有三个值都是$1$，因此有两个是$-1$，一个是$1$。具体而言，$5$给出$\mathbb{Q}(i)$，$7$给出$\mathbb{Q}(\sqrt2)$，$3$给出$\mathbb{Q}(\sqrt{-2})$。
:::

::: solution exr:dzet-half-sum
设$D = \lvert d\rvert$，$S = \sum_{0<a<D}a\chi_d(a) = -hD$，且设$H$和$T$分别为$\chi_d(a)$和$a\chi_d(a)$关于$0 < a < D/2$的和。

*奇数 $d$.* 用 $\chi_d(D - a) = -\chi_d(a)$ 把配对 $a, D - a$ 得到 $S = 2T - DH$。每个小于 $D$ 的偶数是 $2a$，每个奇数是 $D - 2a$ 加上 $0 < a < D/2$。所以
$$ S = \chi_d(2)\sum_{0<a<D/2}\bigl(2a - (D - 2a)\bigr)\chi_d(a) = \chi_d(2)(4T - DH) . $$
由于$\chi_d(2) = \pm1$，我们得到$\chi_d(2)S = 4T - DH$和$2S = 4T - 2DH$。差值是$(\chi_d(2) - 2)S = DH$，加上$S = -hD$后变为$(2 - \chi_d(2))h = H$。

*偶数 $d$.* 这里 $d = d_1d_2$ 与 $d_1 \in \{-4, 8, -8\}$ 和 $d_2$ 为奇数。我们有 $D/2 = \frac{\lvert d_1\rvert}{2}\lvert d_2\rvert$。因此 $a + D/2$ 模 $\lvert d_2\rvert$ 为 $a$，且模 $\lvert d_1\rvert$ 为 $a + \frac{\lvert d_1\rvert}{2}$。对于奇数 $a$，这会改变 $\chi_{d_1}$ 的符号，如同在 @thm:dzet-gauss-sum 的证明中所示。故
$$ S = \sum_{0<a<D/2}\bigl(a - (a + D/2)\bigr)\chi_d(a) = -\frac D2H , $$
因为偶数和$D/2$的值是$0$。所以$h = \frac H2$，且$\chi_d(2) = 0$。
:::

::: solution exr:dzet-residues
设 $d = -p$。这是一个基本判别式，满足 $\chi_d(a) = \left(\frac ap\right)$，且 $d < -4$。式 @eq:dzet-half-sum中的和是小于 $p/2$的剩余类个数减去非剩余类个数。它等于 $(2 - \chi_d(2))h$与 $h \geq 1$及 $\chi_d(2) = \pm1$的乘积，因此为正数。对于 $p \equiv 3 \pmod 8$，有 $d \equiv 5 \pmod 8$，所以 $\chi_d(2) = -1$，该和为 $3h$。
:::

::: solution exr:dzet-bauer
复合域$M = KL$是 Galois 的，相对于$\mathbb{Q}$。设$H_K$和$H_L$分别为$M$关于$K$和关于$L$的 Galois 群。则$H_K \cap H_L = 1$。由@prop:ramk-split-subfield可知，$p$在$K$和在$L$中完全分解，当且仅当每个分解群$D(\mathfrak{P})$包含于$H_K$和$H_L$中。这意味着$D(\mathfrak{P}) = 1$，即$p$在$M$中完全分解。

现在假设在$K$中完全分裂的素数在$L$中也完全分裂，至多有限个例外。那么它们在$M$中也完全分裂，至多有限个例外。由@thm:dzet-split-density和$\frac{1}{[K:\mathbb{Q}]} \leq \frac{1}{[M:\mathbb{Q}]}$可知。所以$[M : \mathbb{Q}] \leq [K : \mathbb{Q}]$成立，而$K \subseteq M$推出$M = K$和$L \subseteq K$。如果这些素数在两者中都完全分裂，则$L \subseteq K$和$K \subseteq L$成立。
:::

::: solution exr:dzet-no-root
设$a$是$f$、$K = \mathbb{Q}(a)$、$n = [K : \mathbb{Q}] \geq 2$的根，设$L$是$K$的伽罗瓦闭包，次数为$N$。对所有但有限多个$p$，素数$p$不整除$\mathbb{Z}[a]$的索引，且$f$模$p$无重根。对于这些$p$，$f$模$p$的根的个数为$n_1(p)$，由@thm:ramk-kummer-dedekind得出。假设$n_1(p) \geq 1$对所有$p$成立（除了一个有限集合）。在$K$中完全分裂的素数，正是在$L$中完全分裂的素数，它们具有$n_1(p) = n$。因此由@thm:dzet-split-density
$$ \sum_p\frac{n_1(p)}{p^s} \geq \sum_p\frac{1}{p^s} + (n - 1)\sum_{p \text{ split}}\frac{1}{p^s} + O(1) = \left(1 + \frac{n-1}{N} + o(1)\right)\log\frac{1}{s-1} $$
对于$s \to 1$。由@lem:dzet-degree-one可知左边是$\log\frac{1}{s-1} + O(1)$。这是个矛盾。
:::

::: solution exr:dzet-cube-coefficients
数字$a_{p^k}$是将$k$表示为$p$上残差次数之和的方法数，其中每个素数对应一个和项$f_ik_i$，其残差次数为$k_i \geq 0$。

- 对于$p = 2$和$p = 3$，存在一个次数为$1$的素元，以及$a_{p^k} = 1$。
- 对于$p \equiv 2 \pmod 3$、$p \neq 2$，映射$x \mapsto x^3$在模$p$下是双射。因此有一个根，且次数为$1$和$2$。然后$a_{p^k} = \lfloor k/2\rfloor + 1$。
- 对于$p \equiv 1 \pmod 3$有三个根或没有根。如果$2$是模$p$的立方数，则$a_{p^k} = \binom{k+2}{2}$。如果不是，则存在一个次数为$3$的素理想，且$a_{p^k}$是$1$当$3 \mid k$成立，否则为$0$。

系数是乘性的。由于$2$模$7$不是立方，因此有$a_7 = 0$，而$a_1, \dots, a_{12}$中的其余项都是$1$。所以$I_K(10) = 9$。我们有$775 = 25 \cdot 31$与$a_{25} = 2$，且$4^3 = 64 \equiv 2 \pmod{31}$得出$a_{31} = 3$。所以$a_{775} = 6$。
:::

::: solution exr:dzet-perlis
1. 由 $\left(\frac{-1}{p}\right)\left(\frac2p\right) = \left(\frac{-2}{p}\right)$ 可知，$2, -2, -1$ 中的一个是模 $p$ 的平方。若 $\pm2 = u^2$，则 $u^8 = 16$。若 $-1 = i^2$，则 $(1 + i)^2 = 2i$，且 $(1 + i)^8 = 16$。因此 $16 = t^8$ 模 $p$。由于 $p \nmid 6$，$x^8 - 3$ 与 $x^8 - 48$ 的判别式都与 $p$ 互素，所以 @thm:ramk-kummer-dedekind 可用于 $\mathbb{Z}[\alpha]$ 和 $\mathbb{Z}[\beta]$。模 $p$ 有 $x^8 - 48 = t^8\bigl((x/t)^8 - 3\bigr)$。因此，这两个多项式的不可约因式一一对应，且次数相同。

2. *素数 $3$.* 两个多项式在 $3$ 处都是艾森斯坦多项式。因此 $3$ 在 $K$ 和 $L$ 中完全分岔。

*$K$ 中的素数 $2$。* 多项式 $(x + 1)^8 - 3$ 的常数项是 $-2$，且除首项和末项外，其余系数都是偶数。它是关于 $2$ 的艾森斯坦多项式，因此 $2$ 在 $K$ 中完全分歧。

*$L$ 中的素数 $2$。* 同样，由 $(x + 1)^4 - 3$ 可知 $2$ 在 $M$ 中完全分歧。设 $\mathfrak{q}$ 是 $2$ 上方的素理想。数 $\pi = b - 1$ 是这个多项式的根，它的范数是 $\pm2$，且 $(\pi) = \mathfrak{q}$。由 $3 = (1 + \pi)^4$ 可得
$$ \pi^4 = 2(1 - 2\pi - 3\pi^2 - 2\pi^3) , $$
而 $2$ 是 $\pi^4$ 乘以 $\mathfrak{q}$ 处的一个单位，所以 $2/\pi^4 \equiv 1 \pmod{\pi^2}$。因此 $u = 2b/\pi^4 \equiv b = 1 + \pi \pmod{\pi^2}$。由于 $\beta^2 = 2\alpha^2 = 2b$，域 $M$ 位于 $L$ 中，并且 $L = M(\beta) = M(\sqrt u)$ 与 $\sqrt u = \beta/\pi^2$。该次数为 $[L : M] = 2$。设 $\mathfrak{Q}$ 为 $L$ 中 $\mathfrak{q}$ 上的一个素点，其在 $\mathfrak{q}$ 上的分歧指数为 $e$。数 $u - 1 = (\sqrt u - 1)(\sqrt u + 1)$ 在 $\mathfrak{q}$ 处的赋值为 $1$，所以它在 $\mathfrak{Q}$ 处的赋值为 $e$。其中一个因子位于 $\mathfrak{Q}$ 中，另一个也是如此，因为它们相差 $2$。所以 $e \geq 2$。那么 $\mathfrak{Q}$ 是 $\mathfrak{q}$ 上唯一的素点，且它的剩余次数为 $1$。

3. 由第1和第2部分可知，$\zeta_K$ 与 $\zeta_L$ 在每个素数处的欧拉因子都相同。因此 $\zeta_K = \zeta_L$。假设 $K$ 与 $L$ 同构，则 $K$ 包含 $x^8 - 48$ 的一个根。因为 $K \subset \mathbb{R}$，这个根是实数，所以它是 $\pm\beta$。于是 $\sqrt2 = \beta/\alpha$ 属于 $K$。域 $M$ 不包含 $\sqrt2$。若它包含，则 $M = \mathbb{Q}(\sqrt2, \sqrt3)$ 是 $\mathbb{Q}$ 上的伽罗瓦扩张，但 $x^4 - 3$ 的根 $ib$ 不在 $M \subset \mathbb{R}$ 中。因此 $M(\sqrt2) = K = M(\sqrt b)$，因为 $[K : M] = 2$ 且 $\alpha = \sqrt b$。两个二次扩张 $M(\sqrt2)$ 与 $M(\sqrt b)$ 相等，仅当 $2b$ 是 $M$ 中的平方。但那样就有 $\beta \in M$ 且 $L = M$。矛盾。
:::

::: solution exr:dzet-compute-hr
@alg:dzet-ideal-count 中的程序给出 $I_K(10^5)$；在 @eq:dzet-hr 中把极限换成 $X = 10^5$，得到

| 多项式 | $x^3 - 2$ | $x^3 - x - 1$ | $x^3 + x^2 - 2x - 1$ | $x^3 - x^2 - 3x - 3$ |
| --- | --- | --- | --- | --- |
| $I_K(10^5)$ | $81471$ | $36820$ | $30037$ | $114204$ |
| $h_KR_K \approx$ | $1.3475$ | $0.2810$ | $0.5256$ | $3.1482$ |

前两个域的调节子分别是 $1.347\ldots$ 和 $0.281\ldots$，第三个域的是 $0.525\ldots$。第四个域是 $\mathbb{Q}(\sqrt[3]{10})$，其调节子为 $3.148\ldots$（@ex:unth-pure-cubics、@exr:unth-minus-23、@prop:unth-real-cubic）。因此类数应为 $1$。
:::

::: solution exr:dzet-lean
极限的幂等于幂的极限，且 $(s - 1)^2\zeta(s)^2 = \bigl((s - 1)\zeta(s)\bigr)^2$。

```lean
import Mathlib.NumberTheory.LSeries.RiemannZeta

open Filter Topology in
example : Tendsto (fun s : ℂ => (s - 1) ^ 2 * riemannZeta s ^ 2)
    (𝓝[≠] 1) (𝓝 1) := by
  have h := riemannZeta_residue_one.pow 2
  simpa [mul_pow] using h
```
:::
