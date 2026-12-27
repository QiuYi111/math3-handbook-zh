---
title: 答案与解法
---

## 自我检测

::: answer chk:ramk-opening
1. 模 $20$这些素数是 $1$、$3$和$9$。因此，这三个同余式都有解。
2. $13^2 = 169 = 6 \cdot 29 - 5$。这两个素理想是$(29, \sqrt{-5} - 13)$和$(29, \sqrt{-5} + 13)$。
3. 两种情况都是一，$x = 0$对应$p = 2$，$x = 2$对应$p = 3$。
:::

::: answer chk:ramk-efg
1. 所有$e_i$都是$1$，所以$f_i$之和为$4$。各列表为$4$；$1, 3$；$2, 2$；$1, 1, 2$和$1, 1, 1, 1$。
2. $e_1 + e_2 = 5$，所以这些数对是 $(1, 4)$、$(2, 3)$、$(3, 2)$ 和 $(4, 1)$。在每一对中，至少有一个数大于 $1$，因此 $\mathfrak{p}$ 是分歧的。
3. 设$\mathfrak{p}$是$K$中位于$p$之上的素理想，$\mathfrak{P}$是$L$中位于$\mathfrak{p}$之上的素理想。$\mathfrak{P}$中位于$p$之上的$e$和$f$都是$1$，且它们是$\mathfrak{p}$对应的值的倍数。因此，$K$中位于$p$之上的所有素理想都满足$e = f = 1$。
:::

::: answer chk:ramk-kummer-dedekind
1. 这里$d = -7$。素数$2$完全分裂，因为$-7 \equiv 1 \pmod 8$。同样，$11$也完全分裂，因为$-7 \equiv 4 = 2^2$。素数$3$和$5$是惰性的，因为$-7 \equiv 2 \pmod 3$和$-7 \equiv 3 \pmod 5$都不是平方数。素数$7$分歧。
2. 积是$x^3 + 11x^2 + 33x + 20 \equiv x^3 - 2$。$x^2 + 7x + 5$的判别式是$29 \equiv 7$，模$11$的平方剩余是$0, 1, 3, 4, 5, 9$。因此该因式不可约。这两个素理想是范数为$11$的$(11, \theta + 4)$，以及范数为$121$的$(11, \theta^2 + 7\theta + 5)$。
3. 设 $x = a + bi$ 与 $x\mathbb{Z}[i] \subseteq \mathbb{Z}[2i]$。则 $x$ 和 $ix = -b + ai$ 在 $\mathbb{Z}[2i]$ 中，所以 $b$ 和 $a$ 是偶数。反之 $2\mathbb{Z}[i] \subseteq \mathbb{Z}[2i]$。因此导数为 $2\mathbb{Z}[i]$。
:::

::: answer chk:ramk-criterion
1. 多项式的判别式是$-23$。对于$p \neq 23$，它模$p$不为$0$。因此没有重因子，且$p$不整除指数$m$。由@thm:nrmd-index可知$m^2$整除$23$。所以$m = 1$。
2. $x^2 - d = (x - 1)^2 + 2u(x)$，其中$u(x) = x - \frac{1 + d}{2}$。多项式$x - 1$整除$\bar u(x)$当且仅当$u(1) = \frac{1 - d}{2}$为偶数，即$d \equiv 1 \pmod 4$成立。这正是$\sqrt d$的指数为$2$的情形。
3. 不对。在这种情况下$\mathcal{O}_K/2\mathcal{O}_K \cong \mathbb{F}_2 \times \mathbb{F}_4 \cong \mathbb{F}_2[x]/(x(x^2 + x + 1))$。令$b \in \mathcal{O}_K$对应于$x$的类。那么$1, b, b^2$是$\mathcal{O}_K$模$2$的一组基。因此它们在$\mathbb{Q}$上线性无关，用一组整基表示它们的矩阵的行列式为奇数。其绝对值是$b$的指数。
:::

::: answer chk:ramk-discriminant
1. 只有$23$。模$23$有$x^3 - x - 1 \equiv (x - 10)^2(x - 3)$。这两个素理想分别具有$e = 2$和$e = 1$，二者的$f = 1$都相同。
2. $-283 = m^2d_K$，其中指数为$m$，且$283$是素数。因此$m = 1$和$d_K = -283$，只有$283$分歧。
3. $21 \equiv 1 \pmod 4$，所以$d_K = 21$，且$3$和$7$分歧。$15 \equiv 3 \pmod 4$，所以$d_K = 60$，且$2$、$3$和$5$分歧。
:::

::: answer chk:ramk-different
1. 一组整基是$1, \omega$，其中$\omega = (1 + \sqrt5)/2$。设$\alpha = x + y\sqrt5$。那么$\operatorname{Tr}(\alpha) = 2x = a$和$\operatorname{Tr}(\alpha\omega) = x + 5y = b$都必须是整数。所以$\sqrt5\,\alpha = 5y + x\sqrt5 = \frac{(2b - a) + a\sqrt5}{2}$是域中的任意整数，因为$2b - a \equiv a \pmod 2$。对偶基是$\frac{1}{\sqrt5}\mathcal{O}_K$，微分是$(\sqrt5)$，其范数为$5 = d_K$。
2. 这里$e = p - 1$不能被$p$整除。所以指数是$p - 2$。$(1 - \zeta_p)$的范数是$p$，没有其他素数分歧，且$\operatorname{N}\mathfrak{D} = p^{p-2}$。这就是判别式的绝对值。
3. 多项式的判别式也是$-44$，因此指数是$1$。模$2$时，该多项式为$(x + 1)^3$。所以$e = 3$，指数为$2$，因为$2 \nmid 3$。模$11$时，它是$(x - 3)^2(x - 6)$。所以$e = 2$和$e = 1$，指数分别为$1$和$0$。微分的范数是$2^2 \cdot 11 = 44$。
:::

::: answer chk:ramk-galois
1. $e > 1$和$efg = 6$得出$(2, 1, 3)$、$(2, 3, 1)$、$(3, 1, 2)$、$(3, 2, 1)$和$(6, 1, 1)$。
2. 素数$2$在$\mathbb{Q}(i)$中分歧，在$\mathbb{Q}(\sqrt5)$中惰性。因此$e = f = 2$和$g = 1$。故$D$是整个群，且$I = \operatorname{Gal}(L/\mathbb{Q}(\sqrt5))$。素数$5$在$\mathbb{Q}(\sqrt5)$中分歧，在$\mathbb{Q}(i)$中分裂。所以$e = g = 2$和$f = 1$，且$D = I = \operatorname{Gal}(L/\mathbb{Q}(i))$。
3. $A_3$的不动域是$\mathbb{Q}(\omega)$。在其中$7 = (3 + \omega)(2 - \omega)$，因为$\omega^2 = -1 - \omega$。这两个因子生成范数为$7$的素理想，且它们在$L$中都是惰性的。
:::

::: answer chk:ramk-frobenius
1. $2$模$15$的阶是$4$，且$\varphi(15) = 8$。因此$f = 4$和$g = 2$。$7$模$20$的阶是$4$，因为$7^2 \equiv 9$且$9^2 \equiv 1$。所以$f = 4$和$g = 2$再次成立。
2. $\sqrt2 = \zeta_8 + \zeta_8^{-1}$，其中$\zeta_8$的选取不确定。当$a \equiv \pm 1 \pmod 8$时，它被$\sigma_a$固定，而$\sigma_{\pm 3}$使它变号。因此满足条件的素数$p \equiv \pm 1 \pmod 8$完全分裂。
3. 阶分别为$f = 2$、$3$和$1$。这些类包括$3$个对换、$2$个长度为$3$的循环，以及恒等元素。
:::

::: answer chk:ramk-shapes
1. $p$在$K$中完全分裂，当且仅当它在伽罗瓦闭包中完全分裂，也就是当它的弗罗贝尼乌斯类是单位元时。密度为$1/n!$。
2. 在次数为$3$的伽罗瓦扩张中，一个不分歧的素数要么完全分裂，要么是惰性的。这个群有一个$1$阶元素和两个$3$阶元素。对应的比例为$\frac13$和$\frac23$。
3. $109 = 1^2 + 27 \cdot 2^2$ 和 $127 = 10^2 + 27 \cdot 1^2$。
:::

## 练习题

::: solution exr:ramk-sqrt-5
这个环是$\mathbb{Z}[a]$的商，其中$a = \sqrt{-5}$，$f(x) = x^2 + 5$，因此任意$p$都可行。模$2$有$f(x) \equiv (x + 1)^2$，所以$(2) = (2, a + 1)^2$，$e = 2$，$f = 1$。模$3$有$f(x) \equiv x^2 - 1 = (x - 1)(x + 1)$，所以$(3) = (3, a - 1)(3, a + 1)$，二者都满足$e = f = 1$。模$5$有$f(x) \equiv x^2$，所以$(5) = (5, a)^2 = (a)^2$，$e = 2$，$f = 1$。
:::

::: solution exr:ramk-sqrt-10
这个环是$\mathbb{Z}[\sqrt{10}]$，因为$10 \equiv 2 \pmod 4$。模$7$的平方是$0, 1, 2, 4$和$10 \equiv 3$。所以$(7)$是一个范数为$49$的素元。模$13$时有$6^2 = 36 \equiv 10$。所以
$$ (13) = (13, \sqrt{10} - 6)(13, \sqrt{10} + 6) . $$
如果其中一个因子是$(x + y\sqrt{10})$，那么它的范数会给出$x^2 - 10y^2 = \pm 13$，因此$x^2 \equiv \pm 3 \pmod 5$。模$5$的平方是$0, 1, 4$。所以这些因子不是主因子。
:::

::: solution exr:ramk-zeta-7
幂$2$、$4$、$8 \equiv 1$表明$2$对$7$的阶为$3$。因此$f = 3$和$g = 6/3 = 2$。对$2$模而言，
$$ x^6 + x^5 + x^4 + x^3 + x^2 + x + 1 \equiv (x^3 + x + 1)(x^3 + x^2 + 1) . $$
这些因式在$\mathbb{F}_2$中没有根，因此是次数为$3$的不可约因式。整数环是$\mathbb{Z}[\zeta_7]$，而@thm:ramk-kummer-dedekind给出了两个具有$f = 3$的素理想。
:::

::: solution exr:ramk-sqrt-23
$-23 \equiv 1 \pmod 4$，所以$d_K = -23$，且仅有$23$是分歧的，$(23) = (\sqrt{-23})^2$。由于$-23 \equiv 1 \pmod 8$，$2$完全分裂。由于$-23 \equiv 1 \pmod 3$，$3$也完全分裂。由于$-23 \equiv 2 \pmod 5$不是平方数，$5$是惰性的。
:::

::: solution exr:ramk-cbrt7
设 $\theta = \sqrt[3]{7}$。二次型 $x^3 - 7$ 的判别式为 $-27 \cdot 49$，因此只有 $3$ 和 $7$ 能整除索引。由 @ex:ramk-criterion-pure 知，$3$ 不能整除，因为 $7 \not\equiv 0, 1, 8 \pmod 9$。对于 $p = 7$，有 $f(x) = x^3 + 7 \cdot (-1)$，且 $x$ 不整除 $u(x) = -1$。所以索引为 $1$。现在

- $x^3 - 7 \equiv (x + 1)(x^2 + x + 1) \pmod 2$，因此 $(2) = (2, \theta + 1)(2, \theta^2 + \theta + 1)$ 具有范数 $2$ 和 $4$；
- $x^3 - 7 \equiv (x + 2)^3 \pmod 3$，所以 $(3) = (3, \theta + 2)^3$；
- $x^3 - 7 \equiv (x + 2)(x^2 + 3x + 4) \pmod 5$，且第二个因式的判别式$-7 \equiv 3$不是平方数，因此$(5)$是范数为$5$和$25$的素因子的乘积；
- $x^3 - 7 \equiv x^3 \pmod 7$，所以 $(7) = (7, \theta)^3 = (\theta)^3$。
:::

::: solution exr:ramk-cbrt10
用$\theta^3 = 10$可计算$b^2 = (7 + 4\theta + \theta^2)/3$和$b^3 = (19 + 7\theta + 4\theta^2)/3$。所以$b^3 - b^2 - 3b - 3 = 0$，因为$\theta$和$\theta^2$的系数相消且$\frac{19 - 7}{3} - 1 - 3 = 0$。数$b$不是有理数，故其次数为$3$，且$x^3 - x^2 - 3x - 3$是它的最小多项式。模$3$时，它等于$x^2(x - 1)$。由于$b$的索引为$1$，
$$ (3) = (3, b)^2(3, b - 1) . $$
所以$3$是分岔的，但不是完全分岔的。因式分解$x^3 - 10 \equiv (x - 1)^3$对此没有说明，因为$3$整除$\theta$的指数。
:::

::: solution exr:ramk-tower
设$\mathfrak{a}$是$L$的一个分式理想，且设$T = \operatorname{Tr}_{L/K}(\mathfrak{a})$是$\mathcal{O}_K$-模。一个分式理想包含于$\mathfrak{D}_{L/F}^{-1}$当且仅当它的迹属于$\mathcal{O}_F$，因为它在$\mathcal{O}_L$的乘法下封闭。同样的结论也适用于$L/K$和$K/F$。迹具有传递性和$K$上的线性性质。因此，以下条件等价：

- $\mathfrak{a} \subseteq \mathfrak{D}_{L/F}^{-1}$;
- $\operatorname{Tr}_{K/F}(T) \subseteq \mathcal{O}_F$;
- $T \subseteq \mathfrak{D}_{K/F}^{-1}$;
- $\mathfrak{D}_{K/F}T \subseteq \mathcal{O}_K$;
- $\operatorname{Tr}_{L/K}(\mathfrak{D}_{K/F}\mathfrak{a}) \subseteq \mathcal{O}_K$;
- $\mathfrak{D}_{K/F}\mathfrak{a} \subseteq \mathfrak{D}_{L/K}^{-1}$;
- $\mathfrak{a} \subseteq (\mathfrak{D}_{L/K} \cdot \mathfrak{D}_{K/F}\mathcal{O}_L)^{-1}$.

（如果$T = 0$，则它们都成立。）因此，两个分式理想$\mathfrak{D}_{L/F}^{-1}$和$(\mathfrak{D}_{L/K} \cdot \mathfrak{D}_{K/F}\mathcal{O}_L)^{-1}$包含相同的分式理想，它们相等。

对于$F = \mathbb{Q}$我们取范数。由@thm:ramk-different-norm和@cor:ramk-norm-extension，
$$ \lvert d_L \rvert = \operatorname{N}\mathfrak{D}_L = \operatorname{N}\mathfrak{D}_{L/K} \cdot (\operatorname{N}\mathfrak{D}_K)^{[L : K]} = \operatorname{N}\mathfrak{D}_{L/K} \cdot \lvert d_K \rvert^{[L : K]} . $$
理想 $\mathfrak{D}_{L/K}$ 的范数是一个正整数，因此 $d_K^{[L : K]}$ 整除 $d_L$。
:::

::: solution exr:ramk-composite
设$N$是$\mathbb{Q}$的伽罗瓦扩张，且包含$KL$，其伽罗瓦群为$G$，令$H_K$和$H_L$分别为固定$K$和$L$的子群。设$\mathfrak{P}$是$N$上的$p$的一个素理想。由@prop:ramk-split-subfield、$D(\mathfrak{P}) \subseteq H_K$和$D(\mathfrak{P}) \subseteq H_L$可知，交集$H_K \cap H_L$是固定$KL$的群。因此，对每一个$\mathfrak{P}$在$p$上的扩张，有$D(\mathfrak{P}) \subseteq \operatorname{Gal}(N/KL)$，且同一命题说明$p$在$KL$中完全分裂。
:::

::: solution exr:ramk-i-sqrt5
由@exr:ramk-composite和@chk:ramk-efg可知，$p$在$L = \mathbb{Q}(i, \sqrt5)$中完全分解，当且仅当它在$\mathbb{Q}(i)$和$\mathbb{Q}(\sqrt5)$中完全分解。这意味着$p \equiv 1 \pmod 4$和$p \equiv \pm 1 \pmod 5$，即$p \equiv 1, 9 \pmod{20}$。

对于$p = 2$我们有$e = f = 2$、$g = 1$，对于$p = 5$我们有$e = g = 2$、$f = 1$（@chk:ramk-galois）。其他所有素数都是不分裂的，因为$d_L = 400$。其分解群是循环群，$L$的群是两个阶为$2$的群的乘积。所以如果$p$不完全分裂，则$f = 2$且$g = 2$。一个惯性素数会有阶为$4$的循环分解群，而这样的素数并不存在。
:::

::: solution exr:ramk-eisenstein
1. 设 $a^n = -(c_{n-1}a^{n-1} + \dots + c_1a + c_0)$，其中 $p$整除所有 $c_i$ 和 $p^2 \nmid c_0$。设 $\mathfrak{p}$是$K$关于$p$的素理想，其赋值为$v$，分圆指数为$e = v(p)$。则 $a^n \in p\mathcal{O}_K$，因此 $v(a) \geq 1$。我们有 $v(c_0) = e$，且 $v(c_ia^i) \geq e + i\,v(a) > e$对 $i \geq 1$成立。所以 $n\,v(a) = v(a^n) = e$。由于 $e \leq n$，得到 $e = n$和 $v(a) = 1$。因此 $p$是完全分圆的。
2. $a\mathcal{O}_K = \mathfrak{p}\mathfrak{b}$的范数，其中$\mathfrak{p} \nmid \mathfrak{b}$，是$p \cdot \operatorname{N}\mathfrak{b}$，且$p \nmid \operatorname{N}\mathfrak{b}$，因为$\mathfrak{p}$是$p$上的唯一素因子。所以$p$恰好整除$\operatorname{N}(a)$一次。设$g(x)$为乘法由$a$在$K$上诱导的特征多项式。其约化形式是乘法由$a$在$\mathcal{O}_K/p\mathcal{O}_K = \mathcal{O}_K/\mathfrak{p}^n$上诱导的特征多项式。此映射是幂零的，因为$a^n \in \mathfrak{p}^n$。所以$\bar g(x) = x^n$，且$p$整除$g(x)$的所有系数（从第二项起）。常数项是$\pm\operatorname{N}(a)$。所以$g(x)$在$p$处是艾森斯坦的。它不可约，根为$a$，因此是$a$的最小多项式，且$[\mathbb{Q}(a) : \mathbb{Q}] = n$。
:::

::: solution exr:ramk-decomposition
1. 若$\sigma \notin D$，则$\sigma\mathfrak{P} \neq \mathfrak{P}$。因此由中国剩余定理，存在$a \in \mathcal{O}_L$属于类$\bar a$模$\mathfrak{P}$，且对所有$\sigma \notin D$满足$a \in \sigma\mathfrak{P}$。多项式$h(x) = \prod_{\sigma \in G}(x - \sigma(a))$的系数在$\mathcal{O}_K$中。对$\sigma \notin D$也有$\sigma^{-1} \notin D$，所以$a \in \sigma^{-1}\mathfrak{P}$且$\sigma(a) \in \mathfrak{P}$。令$m$为这些$\sigma$的个数。模$\mathfrak{P}$有$\bar h(x) = x^m\prod_{\sigma \in D}(x - \bar\sigma(\bar a))$，其中$\bar\sigma$是$\sigma$作用于$\ell$的运算。多项式$\bar h(x)$的系数在$k$中，且$\bar a$是其根。令$\gamma \in \operatorname{Gal}(\ell/k)$。则$\gamma(\bar a)$也是根，且它不是$0$。所以$\gamma(\bar a) = \bar\sigma(\bar a)$对某个$\sigma \in D$成立。由于$\bar a$生成$\ell^\times$，故$\gamma = \bar\sigma$。因此该同态是满射的。

   $\mathfrak{P}$的轨道有$g$个元素，所以$\lvert D \rvert = \lvert G \rvert/g = ef$。群$\operatorname{Gal}(\ell/k)$是阶为$f$的循环群，其核为$I$。因此$D/I$是阶为$f$的循环群，且$\lvert I \rvert = e$。

2. $L/L^D$ 的群是 $D$。它在 $L$ 的素数上对 $\mathfrak{P} \cap L^D$ 进行传递作用，并固定 $\mathfrak{P}$。因此 $\mathfrak{P}$ 是唯一的。让 $e'$ 和 $f'$ 属于 $\mathfrak{P}$ 对 $\mathfrak{P} \cap L^D$。然后是 $e'f' = \lvert D \rvert = ef$。由 @eq:ramk-tower-ef 知，$e'$ 整除 $e$，且 $f'$ 整除 $f$。因此 $e' = e$ 和 $f' = f$，以及 $\mathfrak{P} \cap L^D$ 对 $\mathfrak{p}$ 的数值是 $1$ 和 $1$。

3. 设$\ell'$为$\mathfrak{P} \cap L^I$的剩余域。$L/L^I$的群是$I$，它也是$\mathfrak{P}$在此扩张中的分解群和惯性群。由第1部分，$I \to \operatorname{Gal}(\ell/\ell')$是满射的。但$I$中的每一个元素在$\ell$上作用为恒等。因此$\ell = \ell'$，且$\mathfrak{P}$对$\mathfrak{P} \cap L^I$的剩余次数为$1$。其分圆指数为$\lvert I \rvert = e = [L : L^I]$，所以$\mathfrak{P} \cap L^I$在$L$中完全分圆。由第2部分及@eq:ramk-tower-ef，$\mathfrak{P} \cap L^I$对$\mathfrak{P} \cap L^D$的数为$1$和$f$。由于$[L^I : L^D] = \lvert D \rvert/\lvert I \rvert = f$，素数$\mathfrak{P} \cap L^D$在$L^I$中是不变的。
:::

::: solution exr:ramk-unramified
1. 我们有$L = \mathbb{Q}(i, \sqrt5)$和$d_L = 400$，所以$p \neq 2, 5$上的一个素理想在$\mathbb{Q}$上是不分支的，也在$K$上是不分支的。设$\mathfrak{P}$是$L$上$2$的一个素理想。由于$2$在$\mathbb{Q}(\sqrt5)$中是不分支的，$\mathfrak{P}$在$2$上的分圆指数至多为$[L : \mathbb{Q}(\sqrt5)] = 2$。但它在$K$中已经为$2$。因此，从$K$到$L$的分圆指数是$1$。对$5$同样使用$\mathbb{Q}(i)$的方法。
2. $K$上的范数是$x^2 + 5y^2$。范数为$2$、$3$或$7$的素数不是主素数，因为$x^2 + 5y^2$都不是这些数。素数$2$、$3$和$7$在$\mathbb{Q}(\sqrt5)$中是惰性的，因此它们在$L$中的每个素因子都有偶数的剩余次数。在$K$中，它们的素因子具有剩余次数$1$。所以$K$中的这些素数在$L$中是惰性的。

   其他的素数是主素理想。它们是$(\sqrt{-5})$、$(11)$，以及$29$上方两个素理想$(3 \pm 2\sqrt{-5})$。素数$5$在$\mathbb{Q}(i)$中分裂，因此$L$中位于它上方的素理想至少有两个，而$(\sqrt{-5})$完全分裂。素数$11$在$\mathbb{Q}(\sqrt5)$中分裂，因此$(11)$在$L$中完全分裂。素数$29$模$20$同余于$9$，并且在$L$（@exr:ramk-i-sqrt5）中完全分裂；它在$K$中的因子也完全分裂。
:::

::: solution exr:ramk-frobenius-23
1. 由@prop:ramk-cycles，我们模$p$计算根。对$p = 2, 3, 13, 29, 31$没有根。因此该多项式不可约，循环长度是$3$，并且在$L$中，$f = 3$、$g = 2$。对$p = 5, 7, 11, 17, 19$恰有一个根$2$，并且$5$、$6$、$5$、$6$。所以一个弗罗贝尼乌斯元是对换，并且$f = 2$、$g = 3$。
2. 数$f$是偶数，当且仅当弗罗贝尼乌斯元是对换，即奇排列。判别式的平方根是$i < j$时差$a_i - a_j$的乘积，而奇排列会改变它的符号。所以$f$是偶数，当且仅当$p$在$\mathbb{Q}(\sqrt{-23})$上的弗罗贝尼乌斯元不是$1$。由@thm:ramk-reciprocity，取$q = 23$和$q^* = -23$，这意味着$p$不是模$23$的平方。由定理的证明，这也对$p = 2$成立。模$23$的平方是$1, 2, 3, 4, 6, 8, 9, 12, 13, 16, 18$，其中包括$2$、$3$、$13$、$29 \equiv 6$和$31 \equiv 8$。
3. 在立方域 $(23) = \mathfrak{p}^2\mathfrak{q}$（@chk:ramk-discriminant）中。所以 $e$是偶数且 $g \geq 2$。由 $efg = 6$得 $e = 2$、$f = 1$和 $g = 3$。
:::

::: solution exr:ramk-three-quadratics
$13$、$17$和$221 = 13 \cdot 17$都不是$\mathbb{Q}$中的平方，因此没有有理根。对$p = 2$取$x = 1$。模$13$，有$17 \equiv 2^2$；模$17$，有$13 \equiv 8^2$。对另一个$p$，如果$13$和$17$不是模$p$的平方，那么它们的乘积$221$是平方，因为勒让德符号是乘性的。

设$L = \mathbb{Q}(\sqrt{13}, \sqrt{17})$。它的群的阶为$4$，且不是循环群。无分歧素数有循环的分解群$D$，因此$\lvert D \rvert \leq 2$。分歧素数是$13$和$17$。对它们，$\lvert D \rvert = ef = 2$，因为$13$在$\mathbb{Q}(\sqrt{17})$中分裂，$17$在$\mathbb{Q}(\sqrt{13})$中分裂。所以域$L^D$包含$\mathbb{Q}(\sqrt{13})$、$\mathbb{Q}(\sqrt{17})$、$\mathbb{Q}(\sqrt{221})$中的一个，且由@prop:ramk-split-subfield，$p$在其中分裂。这给出三个因式之一的根。
:::

::: solution exr:ramk-infinitely-many
设$L$是$K$的伽罗瓦闭包，并设$L = \mathbb{Q}(a)$，其中$a$是整数，其最小多项式为$f(x)$。

*一个素数$p$整除某个值$f(m)$，但不整除$\operatorname{disc} f$，则在$K$中完全分裂。* 这样的$p$不整除$a$的指数，且$p$是无分歧的。多项式$\bar f(x)$有一个根，所以$L$中位于$p$上方的某个素理想有$f = 1$。由@thm:ramk-transitive，它们都有$e = f = 1$。所以$p$在$L$中完全分裂，进而在$K$中完全分裂。

*无穷多个素数整除$f(x)$的值。* 如果$f(0) = 0$，则$f(x) = x$，这很清楚。否则设$c = f(0)$，并假设只有$p_1, \dots, p_s$整除这些值。设$P$是它们的乘积。那么$f(cPt) = c\,(1 + P\,w(t))$，其中$w(t)$是一个非常数的整系数多项式。对很大的整数$t$，数$1 + P\,w(t)$不是$\pm 1$。它有一个素因子，且这不是$p_i$中的任何一个。这是矛盾。只有有限多个素数整除$\operatorname{disc} f$，所以结论成立。
:::

::: solution exr:ramk-root-everywhere
1. 若 $p = 3$，则 $1$ 是 $x^2 + x + 1$ 的根。若 $p \equiv 1 \pmod 3$，则 $\mathbb{F}_p^\times$ 中存在阶为 $3$ 的元素，且该元素是 $x^2 + x + 1$ 的根。若 $p \equiv 2 \pmod 3$，则立方运算是 $\mathbb{F}_p$ 上的双射，且 $x^3 = 2$ 有解。不存在有理根。
2. 首先我们化简$f$。若$c$是首项系数，$n$是次数，则$c^{n-1}f(x/c)$是首一且具有整数系数的多项式。若$r$是$f$模$p$的根，则$cr$是新多项式的根，且没有有理根。我们还可以去掉重复的不可约因式。因此设$f$为首一且具有互异根的多项式，其分裂域为$L$， Galois群为$G$。由Chebotarev定理，对$\sigma \in G$存在一个素数$p \nmid \operatorname{disc} f$，其Frobenius类包含$\sigma$。由于$f$在模$p$下有根，故它有一个次数为$1$的因式。由@prop:ramk-cycles知，$\sigma$有一个长度为$1$的循环。
3. 设$f$如第2节所述。若$f$不可约且次数为$n \geq 2$，则$G$在根上是传递的。根据Burnside引理（A3，@thm:act-burnside），$G$中元素平均有$1$个不动根。单位元有$n > 1$个不动根，因此某些元素没有不动根。这与第2节矛盾。所以$f$可约，且它没有次数为$1$的因式。在次数$2$和$3$时这是不可能的，在次数$4$时存在两个不同的次数为$2$的因式。设$H_1$和$H_2$分别为$G$中固定第一个因式和第二个因式根的子群。它们是真子群。若$G$中的某个元素固定二次因式的某一个根，则它也固定该根的另一个根。因此由第2节可知，$G$中的每个元素要么属于$H_1$，要么属于$H_2$。一个群不能是两个真子群的并集：取$\sigma \notin H_1$和$\tau \notin H_2$，则$\sigma \in H_2$和$\tau \in H_1$，而$\sigma\tau$既不在其中。因此次数至少为$5$。
:::

::: solution exr:ramk-compute-23
$10000$以内有$1229$个素数，所以剩下$1228$个。把函数`Frobenius`作用于@alg:ramk-frobenius，得到

| 形状 | 质数 | 比例 | 预测值 |
| --- | --- | --- | --- |
| 完全分解 | 193 | 0.1572 | 0.1667 |
| 范数 $p$ 和 $p^2$ | 627 | 0.5106 | 0.5000 |
| 惰性的 | 408 | 0.3322 | 0.3333 |

这个群是$S_3$，因为判别式$-23$不是平方数。完全分裂的前五个素数是$59$、$101$、$167$、$173$和$211$。
:::

::: solution exr:ramk-lean
两个理想相乘，若其中一个由一个生成元生成，则乘积由生成元的乘积生成。对第二部分，$(2 + i) = (2 - i)$将推出$2 + i = (2 - i)c$。$c = a + bi$的实部和虚部满足$2 = 2a + b$和$1 = 2b - a$。所以$5a = 3$，这是不可能的，而`omega`能找出这一点。

```lean
import Mathlib

example :
    Ideal.span {(5 : GaussianInt)} =
        Ideal.span {(⟨2, 1⟩ : GaussianInt)} *
          Ideal.span {(⟨2, -1⟩ : GaussianInt)} ∧
      Ideal.span {(⟨2, 1⟩ : GaussianInt)} ≠
        Ideal.span {(⟨2, -1⟩ : GaussianInt)} := by
  constructor
  · rw [Ideal.span_singleton_mul_span_singleton]
    congr 2
  · intro h
    have h1 : (⟨2, 1⟩ : GaussianInt) ∈
        Ideal.span {(⟨2, -1⟩ : GaussianInt)} :=
      h ▸ Ideal.mem_span_singleton_self _
    obtain ⟨c, hc⟩ := Ideal.mem_span_singleton.mp h1
    have hre := congrArg Zsqrtd.re hc
    have him := congrArg Zsqrtd.im hc
    simp only [Zsqrtd.re_mul, Zsqrtd.im_mul] at hre him
    omega
```
:::
