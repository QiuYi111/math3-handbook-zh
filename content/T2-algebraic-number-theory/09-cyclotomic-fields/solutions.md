---
title: 答案与解法
---

## 自我检验

::: answer chk:cyfd-opening
1. $x^3 + y^3 = (x + y)(x + \zeta_3 y)(x + \zeta_3^2 y)$。对于 $x = 2$、$y = 1$，第一个因子是 $3$，其余两个因子的乘积是 $4 - 2 + 1 = 3$。总乘积是 $9 = 8 + 1$。
2. 对于$T = -x/y$，只有当$p$为奇数时我们才得到$T^p - 1 = -\frac{x^p}{y^p} - 1$。公式$x^p - y^p = \prod_i(x - \zeta^i y)$对每个$p$都成立。
3. 数 $-4$ 是 $-1 \cdot 2^2$，单位 $-1$ 在 $\mathbb{Z}$ 中不是平方。正确结论是：每个因子都是一个单位乘以一个平方。
:::

::: answer chk:cyfd-integers
1. 对于$n = 16$，它是$\frac{16^8}{2^8} = 2^{24} = 16777216$。对于$n = 20$，它是$\frac{20^8}{2^8 \cdot 5^2} = 4000000$。两个符号都是$+$，因为$\varphi(n)/2 = 4$。
2. 是的。$\zeta_5 + \zeta_5^4 = 2\cos\frac{2\pi}{5} = \frac{\sqrt5 - 1}{2}$，所以这个数是$1 + \zeta_5 + \zeta_5^4$。
3. 这个引理需要有一个系数是 $0$。这里所有系数都是 $1$，其和为 $0$。
:::

::: answer chk:cyfd-splitting
1. $p = 2$：$e = 2$、$f = 4$、$g = 1$。$p = 3$ 和 $p = 7$：$e = 1$、$f = 4$、$g = 2$。$p = 5$：$e = 4$、$f = 1$、$g = 2$。
2. 这个数域属于$H = \{1, -1\}$。因此这些是素数$p \equiv \pm1 \pmod 7$。
3. $7$ 模 $5$ 的阶是 $4$，所以 $7$ 上方的唯一素理想范数为 $7^4$。范数为 $7$ 的元素将生成范数为 $7$ 的素理想。
:::

::: answer chk:cyfd-units
1. $u/\bar u = \zeta_7$，并且由$2r \equiv 1 \pmod 7$得到$r = 4$。于是$\varepsilon = \zeta_7^{-4} + \zeta_7^{-3} = \zeta_7^3 + \zeta_7^4 = 2\cos\frac{6\pi}{7}$。
2. 不对。商$\lambda/\bar\lambda$是$-\zeta$，这不是$\zeta$的幂。该引理是关于单位的，而$\lambda$不是单位。
3. $u = \zeta_5(1 + \zeta_5)$ 和 $u/\bar u = \zeta_5^3$。所以 $r = 4$ 和 $\varepsilon = \zeta_5^{-3} + \zeta_5^{-2} = \zeta_5^2 + \zeta_5^3 = -\frac{1 + \sqrt5}{2}$。
:::

::: answer chk:cyfd-regular
1. 商$\frac{5 + \zeta_3}{3}$接近$2$，余数是$5 + \zeta_3 - 6 = -\lambda$。由于$\lambda$整除$3$，一个最大公约数是$\lambda = 1 - \zeta_3$。
2. $\mathfrak{a}$的类的阶同时整除$23$和$3$，因此它是$1$。
3. 在最后一步中，理想$\mathfrak{p}^{11}$是主理想的当且仅当它的类的阶$3$整除$11$。
:::

::: answer chk:cyfd-first-case
1. 根据费马小定理$x^p \equiv x \pmod p$，因此同余式模$p$成立为$x + y \equiv z$。它有解$1 + 1 \equiv 2$，且满足$p \nmid xyz$。
2. 第一步中，要看到这三个数模$p$不全相等，且$p \nmid x + y$；第五步中为$k = 0$和$k \geq 2$。
3. 对于$x = y = 1$，数$1 + \zeta^i$当$i \neq 0$时是单位，因此没有公因子。对于$x = 2$、$y = 3$，我们有$2 + 3\zeta^i = 5 - 3(1 - \zeta^i)$，且五个数都能被$\lambda$整除。
:::

::: answer chk:cyfd-exponent-three
1. $x + y = 9$的 $v = 4$ 为 4。$1 + 8\omega$的范数是$1 - 8 + 64 = 57 = 3 \cdot 19$，所以$v = 1$；对共轭$1 + 8\omega^2$也一样。它们的和为$6 = v(513)$，因为$513 = 27 \cdot 19$。
2. 下降过程从$u = 1$引出一个带有另一个单位$u_1$的方程。如果该定理只涉及$u = 1$，那么这个新方程并不能构成它的反例。
3. 模 $9$ 时，左边是 $0$ 或 $\pm2$，右边是 $\pm3$。差值（的绝对值为）$\pm3$、$\pm1$ 和 $\pm5$，而 $9$ 不能整除其中任何一个。
:::

::: answer chk:cyfd-criterion
1. 模 $7$ 有 $B_1 = -\frac12 = 3$。对于 $k = 2$，方程是 $1 + 3B_1 + 3B_2 = 0$，所以 $3B_2 = -10 = 4$ 和 $B_2 = 6$。当 $B_3 = 0$ 时，$k = 4$ 的方程是 $1 + 5B_1 + 10B_2 + 5B_4 = 0$。所以 $5B_4 = -76 = 1$ 和 $B_4 = 3$。这两个类都不是 $0$，所以 $7$ 是正则的。
2. 它不规则，因为$16 \leq 3617 - 3$。
3. 对于$11$，我们需要$B_2, \dots, B_8$，它们的分子是$\pm1$。对于$13$，我们还需要$B_{10}$，其分子是$5$。数字$B_{12}$不需要。
:::

::: answer chk:cyfd-jacobi
1. 幂$3^0, \dots, 3^5$为$1, 3, 2, 6, 4, 5$。因此在$\chi = 1$处为$1, 6$，在$\chi = \omega$处为$3, 4$，在$\chi = \omega^2$处为$2, 5$。乘积$\chi(t)\chi(1 - t)$对应于$t = 2, 3, 4, 5, 6$为$\omega^2, 1, \omega^2, 1, \omega^2$。和为$2 + 3\omega^2 = -1 - 3\omega$，其范数为$1 - 3 + 9 = 7$。
2. $244 = 1^2 + 27 \cdot 3^2$和$1 \equiv 1 \pmod 3$。所以$A = 1$和$\lvert B \rvert = 3$，一共有$61 - 2 + 1 = 60$个点。
3. $11 \equiv 2 \pmod 3$，所以有 $11$ 个点。
:::

::: answer chk:cyfd-after
1. 指数$\lfloor 2a/5 \rfloor$是$0, 0, 1, 1$。我们有$\sigma_3^{-1} = \sigma_2$和$\sigma_4^{-1} = \sigma_4$。因此理想是$\sigma_2(\mathfrak{a})\sigma_4(\mathfrak{a})$。
2. 指数是$0$和$1$，因此它是$\sigma_2(\mathfrak{a}) = \bar{\mathfrak{a}}$。$\mathbb{Z}[\zeta_3]$的所有理想都是主理想，因此这没有提供新信息。
3. 指数是$k = 62$和$k = 110$，所以群是$C_{95}$和$C_{47}$。该定理对于$i$为偶数的$C_i$没有任何说明。
:::

## 练习题

::: solution exr:cyfd-norm-seven
$1 - \zeta_7$的共轭是$1 - \zeta_7^a$（$1 \leq a \leq 6$），它们就是对应于$\Phi_7(x) = 1 + x + \dots + x^6$的根$r$的数$1 - r$。所以范数是$\Phi_7(1) = 7$。由@eq:cyfd-ratio，每个商$\frac{1 - \zeta_7^a}{1 - \zeta_7}$都是单位。所以$7 = \prod_a(1 - \zeta_7^a)$等于单位乘以$(1 - \zeta_7)^6$。
:::

::: solution exr:cyfd-disc-fifteen
这里$\varphi(15) = 8$。该公式给出$\frac{15^8}{3^{8/2} \cdot 5^{8/4}} = \frac{3^8 \cdot 5^8}{3^4 \cdot 5^2} = 3^4 \cdot 5^6 = 81 \cdot 15625 = 1265625$，符号为$(-1)^4 = 1$。第二种方法使用$\mathbb{Q}(\zeta_3)$（判别式为$-3$，次数为$2$）和$\mathbb{Q}(\zeta_5)$（判别式为$125$，次数为$4$）。所以判别式是$(-3)^4 \cdot 125^2 = 81 \cdot 15625$。分歧素数是$3$和$5$。
:::

::: solution exr:cyfd-split-five
$2$模$5$的阶是$4$，所以$2$惰性，其上的唯一素理想是$(2)$，范数为$16$。由于$11 \equiv 1 \pmod 5$，素理想$11$完全分裂，分裂成四个范数为$11$的素理想。由@ex:cyfd-factor-five，元素$2 + \zeta_5$的范数为$11$。所以它的共轭$2 + \zeta_5$、$2 + \zeta_5^2$、$2 + \zeta_5^3$和$2 + \zeta_5^4$生成范数为$11$的素理想。伽罗瓦群在四个素理想上可迁，所以每个素理想恰好出现一次。
:::

::: solution exr:cyfd-forty-nine
我们有$1 + 2^7 = 129 = 2 \cdot 49 + 31$和$3^7 = 2187 = 44 \cdot 49 + 31$。所以方程$x^7 + y^7 = z^7$在模$49$下有解$(1, 2, 3)$，并且$7 \nmid 1 \cdot 2 \cdot 3$。因此模$49$的同余关系不会产生矛盾，而在模$9$和模$25$下，对于指数$3$和$5$，它确实会产生矛盾。
:::

::: solution exr:cyfd-one-plus-zeta
设 $\zeta = \zeta_n$。我们有 $1 + \zeta = \frac{1 - \zeta^2}{1 - \zeta}$。由于 $n$是奇数，故 $\zeta = (\zeta^2)^{(n+1)/2}$。因此逆元 $\frac{1 - \zeta}{1 - \zeta^2} = 1 + \zeta^2 + \dots + \zeta^{2 \cdot \frac{n-1}{2}}$也在 $\mathbb{Z}[\zeta]$中。

设 $r = \frac{n+1}{2}$。则 $1 + \zeta = \zeta^r(\zeta^{-r} + \zeta^{1-r})$，且 $1 - r \equiv r \pmod n$。所以第二个因子是 $\zeta^r + \zeta^{-r}$，是一个实数。

当$n$为偶数时，我们写$1 + \zeta_n = 1 - (-\zeta_n)$。若$4 \mid n$，则$-\zeta_n$的阶为$n$。若$n = 2m$且$m$为奇数，则它的阶为$m$。由@lem:cyfd-lambda和@exr:cyfd-one-minus-zeta，对于阶为$j > 1$的单位根$\xi$，数$1 - \xi$是单位元当且仅当$j$不是素数幂。所以$1 + \zeta_n$不是单位元，当且仅当$n = 2$（此时为$0$）、$n = 2^k$且$k \geq 2$、$n = 2q$且具有奇素数的幂次$q > 1$。
:::

::: solution exr:cyfd-one-minus-zeta
我们有$\frac{x^n - 1}{x - 1} = \prod_{d \mid n,\, d > 1}\Phi_d(x)$，在$x = 1$处这给出$n = \prod_{d \mid n,\, d > 1}\Phi_d(1)$。如果$d = p^i$是素数幂，则$\Phi_d(1) = p$。对于每个恰好整除$n$$a$次的素数$p$，有$a$个这样的因子$d = p, \dots, p^a$。所以素数幂合起来贡献因子$n$。因此，在所有其他因子$\Phi_d(1)$上的乘积为$1$。这些数是整数，所以每个都是$\pm1$。如果$n$不是素数幂，则$\operatorname{N}(1 - \zeta_n) = \Phi_n(1) = \pm1$，由@prop:nrmd-units，$1 - \zeta_n$是单位。
:::

::: solution exr:cyfd-discriminant
1. 由@thm:cyfd-integers和@prop:nrmd-power-basis，判别式的绝对值为$\lvert\operatorname{N}(\Phi_q'(\zeta_q))\rvert$。该方程给出$\lvert\operatorname{N}(\Phi_q'(\zeta_q))\rvert = \frac{q^m}{\lvert\operatorname{N}(\zeta_q^{q/p} - 1)\rvert}$。数$\zeta_q^{q/p} = \zeta_p$是本原$p$次单位根。其域$\mathbb{Q}(\zeta_p)$的次数为$p - 1$，从该域看$\zeta_p - 1$的范数为$\pm p$。$\mathbb{Q}(\zeta_q)$对这个域的次数是$\frac{m}{p-1} = \frac qp$。所以从$\mathbb{Q}(\zeta_q)$看范数为$\pm p^{q/p}$。
2. 由第1部分和$\frac qp = \frac{\varphi(q)}{p-1}$，对素数幂$q > 2$来说绝对值是正确的。对$q = 2$也正确，此时两边都是$1$。现令$n = qm$如@thm:cyfd-integers的证明中所示。判别式是$d_K^{\varphi(m)}d_L^{\varphi(q)}$。结合$\varphi(q)\varphi(m) = \varphi(n)$，其绝对值为
$$ \frac{q^{\varphi(n)}}{p^{\varphi(n)/(p-1)}} \cdot \frac{m^{\varphi(n)}}{\prod_{\ell \mid m}\ell^{\varphi(n)/(\ell-1)}} = \frac{n^{\varphi(n)}}{\prod_{\ell \mid n}\ell^{\varphi(n)/(\ell-1)}} , $$
其中$\ell$遍历素数。对于$n \geq 3$，该域没有实嵌入，因为$\zeta_n$的任何共轭都不是实数。所以$r_2 = \frac{\varphi(n)}{2}$，而@prop:nrmd-sign给出符号。
:::

::: solution exr:cyfd-small-units
1. 四个数$\lvert\sigma_a(x)\rvert^2$为正数，它们的乘积是$\operatorname{N}(x)^2 \geq 1$。算术平均数至少等于几何平均数，所以$\frac{T(x)}{4} \geq 1$。
2. 由第4节，单位是$u = \pm\zeta_5^j\gamma^k$，其中$\gamma = \frac{1 + \sqrt5}{2}$。共轭$\sigma_1, \sigma_4$固定$\gamma$，而$\sigma_2, \sigma_3$把它送到$-\gamma^{-1}$。所以$T(u) = 2(\gamma^{2k} + \gamma^{-2k})$。当$k = 0$时，这是$4$。当$k = \pm1$时，它是$2 \cdot 3 = 6$，因为$\gamma^2 + \gamma^{-2} = (\gamma - \gamma^{-1})^2 + 2 = 3$。当$k = \pm2$时，它是$2(3^2 - 2) = 14$，对于更大的$\lvert k \rvert$则更大。所以满足$T(u) < 14$的单位是$\pm\zeta_5^j$、$\pm\zeta_5^j\gamma$和$\pm\zeta_5^j\gamma^{-1}$。共有$30$个。
:::

::: solution exr:cyfd-eleven
1. 若$11 \nmid a$，则$(a^5)^2 = a^{10} \equiv 1 \pmod{11}$，所以$a^5 \equiv \pm1$。假设$11 \nmid xyz$。则$x^5 + y^5$模$11$为$0$或$\pm2$，且$z^5$为$\pm1$。这是不可能的。
2. 若$29 \nmid a$，则$a^7$是$t^4 = 1$在$\mathbb{F}_{29}$中的根。由于$12^2 = 144 \equiv -1$，根是$\pm1$和$\pm12$。其中两个的和是$0$、$\pm2$、$\pm11$、$\pm13$和$\pm24$，以及$24 \equiv -5$。这些数中没有一个是模$29$的$\pm1$或$\pm12$。
:::

::: solution exr:cyfd-b32
1. $37 \cdot 208360028141 = 7709321041217$，以及$32 \leq 37 - 3$。由库默尔准则，$37$是不正则的。
2. 对于$17$，我们需要$B_2, \dots, B_{14}$的分子，它们是$\pm1$、$5$、$-691$和$7$。我们有$691 = 40 \cdot 17 + 11$，所以$17$不能整除其中任何一个。对于$19$，我们还需要$3617 = 190 \cdot 19 + 7$和$691 = 36 \cdot 19 + 7$。对于$23$，我们需要到$B_{20}$为止的分子。$691$、$3617$、$43867$和$174611$模$23$的余数是$1$、$6$、$6$和$18$。这些数都不是$0$，所以这三个素数都是正则的。
3. 该准则用到指数$p - 3 = 34$。对于$k = p - 1 = 36$，@eq:cyfd-bernoulli中的系数$k + 1 = 37$模$37$为$0$，由冯·施陶特–克劳森定理，$37$整除$B_{36}$的分母。
:::

::: solution exr:cyfd-euclidean-five
1. 若加上$a = 0$的项，则$\sum_{a=0}^{4}\bigl\lvert\sum_i x_i\zeta_5^{ai}\bigr\rvert^2 = \sum_{i,j}x_ix_j\sum_{a=0}^{4}\zeta_5^{a(i-j)} = 5\sum_i x_i^2$。$a = 0$的项是$(\sum_i x_i)^2$。所以$T(x) = 5\sum x_i^2 - (\sum x_i)^2$。在此表达式中，每个$x_i^2$的系数是$4$，每个带有$i < j$的$x_ix_j$的系数是$-2$。这就是$\sum_{i<j}(x_i - x_j)^2$。
2. 把$x_i$的小数部分放在长为$1$的圆上。五个点把圆分成五段，其中一段至少长$\frac15$。在这一段剪开圆。则所有点都落在长度至多为$\frac45$的区间上，且它们与$x_i$相差整数。
3. 把$x_i$改变整数，会使$x$改变$\kappa$中一个元素$\mathbb{Z}[\zeta_5]$。函数$\sum_{i<j}(x_i - x_j)^2$对每个变量都是凸的，所以在该区间上，当每个$x_i$取两端之一时最大。当$k$个点在一端时，和为$k(5 - k)\frac{16}{25} \leq 6 \cdot \frac{16}{25} = \frac{96}{25}$。由算术-几何平均不等式
$$ \lvert\operatorname{N}(x - \kappa)\rvert = \Bigl(\prod_{a=1}^{4}\lvert\sigma_a(x - \kappa)\rvert^2\Bigr)^{1/2} \leq \Bigl(\frac{T(x - \kappa)}{4}\Bigr)^2 \leq \Bigl(\frac{24}{25}\Bigr)^2 < 1 . $$
$\mathbb{Q}(\zeta_5)$的每一个元素都具有形式$\sum x_i\zeta_5^i$。所以对于$\alpha, \beta \in \mathbb{Z}[\zeta_5]$与$\beta \neq 0$，我们取$x = \alpha/\beta$，并乘以$\lvert\operatorname{N}(\beta)\rvert$。这就是带余除法。
:::

::: solution exr:cyfd-jacobi
（a）$J(\chi_0, \chi_0) = \sum_t 1 = p$，和$J(\chi_0, \chi) = \sum_t\chi(1 - t) = 0$。和$J(\chi, \chi_0)$是$\sum_t\chi(t) = 0$。

（b）$t = 1$的项是$0$。对于$t \neq 1$，我们有$\chi(t)\bar\chi(1 - t) = \chi\bigl(\frac{t}{1 - t}\bigr)$。映射$t \mapsto s = \frac{t}{1-t}$是从$\mathbb{F}_p \setminus \{1\}$到$\mathbb{F}_p \setminus \{-1\}$的双射，其逆映射为$s \mapsto \frac{s}{1+s}$。因此，和为$\sum_{s \neq -1}\chi(s) = 0 - \chi(-1)$。

对于（c）和（d），设$\chi$和$\psi$是非平凡的。则
$$ g(\chi)g(\psi) = \sum_{r \in \mathbb{F}_p}\Bigl(\sum_{s \in \mathbb{F}_p}\chi(s)\psi(r - s)\Bigr)\zeta_p^r . $$
对于$r \neq 0$我们代入$s = rt$，内层和为$\chi(r)\psi(r)J(\chi, \psi)$。对于$r = 0$它是$\psi(-1)\sum_{s \neq 0}\chi(s)\psi(s)$。

(c) 设 $\psi = \bar\chi$。对于 $r \neq 0$，内层和为 $J(\chi, \bar\chi) = -\chi(-1)$，对于 $r = 0$，它为 $\chi(-1)(p - 1)$。由于 $\sum_{r \neq 0}\zeta_p^r = -1$，乘积为 $\chi(-1) + \chi(-1)(p - 1) = \chi(-1)p$。此外 $\overline{g(\chi)} = \sum_t\bar\chi(t)\zeta_p^{-t} = \chi(-1)g(\bar\chi)$，通过代换 $t \mapsto -t$。因此 $\lvert g(\chi)\rvert^2 = \chi(-1)^2p = p$。

（d）若$\chi\psi \neq \chi_0$，则$r = 0$的内层和为$0$。因此$g(\chi)g(\psi) = J(\chi, \psi)\sum_{r \neq 0}\chi(r)\psi(r)\zeta_p^r = J(\chi, \psi)g(\chi\psi)$。由（c）知，三个高斯和的绝对值均为$\sqrt p$，所以$\lvert J(\chi, \psi)\rvert = \sqrt p$。
:::

::: solution exr:cyfd-quadratic-subfield
1. 伽罗瓦群是偶数阶的循环群 $p - 1$。因此它恰好有一个指数为 $2$的子群，并且恰好存在一个二次子域 $E = \mathbb{Q}(\sqrt d)$，其判别式为平方自由数 $d \neq 1$。素数 $\ell \neq p$在 $\mathbb{Q}(\zeta_p)$中无分歧，故也在 $E$中无分歧。由 @thm:ramk-discriminant可知仅 $p$整除 $d_E$。所以 $d_E$是奇数，且 $d_E = d \equiv 1 \pmod 4$。$d$的唯一素因子是 $p$，因此 $d = p$或 $d = -p$。在这两个之中，恰好一个是 $1$模 $4$，且它是 $p^*$。
2. 群$(\mathbb{Z}/8\mathbb{Z})^\times$是两个阶为$2$的群的乘积，所以它有三个指数为$2$的子群。只有$2$能在这些子域中分歧。所以$d$没有奇素因子，并且$d$是$-1$、$2$或$-2$。由于有三个子域，这三个数都会出现。这些子域分别是$\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt2)$和$\mathbb{Q}(\sqrt{-2})$。
:::

::: solution exr:cyfd-two-forms
1. 我们有$\operatorname{N}(x - y\omega) = x^2 + xy + y^2$。模$3$时，它是$(x - y)^2$，所以它是$0$或$1$。所以具有这种形式的素数要么是$3$，要么模$3$同余于$1$。反过来，$3 = 1 + 1 + 1$。若$p \equiv 1 \pmod 3$，则$p$在$\mathbb{Q}(\omega)$中完全分裂，而且$p$上方的一个素理想的范数为$p$。由@prop:cyfd-euclidean可知它是主理想。它的生成元$x - y\omega$的范数为$p$。
2. 若$p = x^2 + 3y^2$，则$p \equiv x^2 \pmod 3$。所以$p = 3$或$p \equiv 1 \pmod 3$。反过来，$3 = 0^2 + 3 \cdot 1^2$。设$p \equiv 1 \pmod 3$时，$\alpha = a + b\omega$的范数为$p$。那么$\omega\alpha = -b + (a - b)\omega$且$\omega^2\alpha = (b - a) - a\omega$。$\omega$的系数是$b$、$a - b$和$-a$。它们的和是$0$，所以它们不会全是奇数。因此，这三个数中有一个是$c + 2e\omega = (c - e) + e\sqrt{-3}$，其中$c$和$e$是整数。它的范数是$p = (c - e)^2 + 3e^2$。
:::

::: solution exr:cyfd-infinitely-many
1. 对于$n = 2k$，公式给出$\lvert B_n \rvert = \frac{2 \cdot n!}{(2\pi)^n}\zeta(n) \geq \frac{2 \cdot n!}{(2\pi)^n}$，其中$\zeta$是黎曼ζ函数。所以$\left\lvert\frac{B_n}{n}\right\rvert \geq \frac{2(n-1)!}{(2\pi)^n}$，且它趋于无穷大，因为阶乘的增长速度比任何次幂都快。
2. 设 $M = 2(p_1 - 1)\cdots(p_s - 1)$。由第1部分可知，存在 $n$ 的倍数 $M$，且满足 $\left\lvert\frac{B_n}{n}\right\rvert > 1$。$\frac{B_n}{n}$ 化为最简形式后的分子既不是 $\pm1$，也不是 $0$。因此它有一个素因子 $p$。若 $p - 1$ 整除 $n$，则根据冯·斯塔乌特-克劳森定理，$p$ 整除 $B_n$ 的分母，而不能整除 $\frac{B_n}{n}$ 的分子。所以 $p - 1 \nmid n$。这排除了 $p_1, \dots, p_s$，也排除了 $2$ 和 $3$，因为 $n$ 是偶数。设 $m$ 为 $n$ 模 $p - 1$ 的余数。它是偶数且不是 $0$，故 $2 \leq m \leq p - 3$。由库默尔同余式得 $\frac{B_m}{m} \equiv \frac{B_n}{n} \equiv 0 \pmod p$。因此 $p$ 整除 $B_m$ 的分子，且 $p$ 是不规则素数，根据判据可知其不在列表中。因此，没有任何有限列表包含所有不规则素数。
:::

::: solution exr:cyfd-class-number-one
1. 设 $L = \mathbb{Q}(\zeta_n)$ 和 $K = \mathbb{Q}(\sqrt{-23}) \subseteq \mathbb{Q}(\zeta_{23}) \subseteq L$。设 $\mathfrak{p}$ 是 $K$ 上 $2$ 的一个素理想。假设 $\mathfrak{p}\mathcal{O}_L = (\alpha)$。每个 $\sigma \in \operatorname{Gal}(L/K)$ 将 $\mathfrak{p}\mathcal{O}_L$ 映射到自身。因此 $\beta = \prod_\sigma\sigma(\alpha)$ 在 $\mathcal{O}_K$ 中，且 $\beta\mathcal{O}_L = \mathfrak{p}^h\mathcal{O}_L$ 与 $h = [L : K] = \varphi(n)/2$。由 @lem:idfn-extension 得 $\mathfrak{p}^h = (\beta)$。所以 $3$ 整除 $h$，与 $3 \nmid \varphi(n)$ 相矛盾。理想 $\mathfrak{p}\mathcal{O}_L$ 不是主理想。
2. 我们有$-47 \equiv 1 \pmod 8$，所以$(2) = \mathfrak{p}\mathfrak{p}'$在$K = \mathbb{Q}(\sqrt{-47})$中。方程$a^2 + 47b^2 = 8$无解，因此$\mathfrak{p}$不是主理想。数$\frac{9 + \sqrt{-47}}{2}$的范为$\frac{81 + 47}{4} = 32$，且不能被$2$整除。所以它生成$\mathfrak{p}^5$或$\mathfrak{p}'^5$，而$\mathfrak{p}$类的阶为$5$。$\mathbb{Q}(\zeta_{47})$关于$K$的次数为$23$，且$5 \nmid 23$。如同第一部分，$\mathfrak{p}\mathcal{O}_L$不是主理想。
3. 在$K = \mathbb{Q}(\sqrt{-31})$中，$2$上的素元具有阶为$3$的类，因为$a^2 + 31b^2 = 8$无解，而$\frac{1 + \sqrt{-31}}{2}$的范数为$8$。但$\mathbb{Q}(\zeta_{31})$在$K$上的次数为$15$，是$3$的倍数。因此范数论证无法得出矛盾。根据马斯利与蒙哥马利的定理，该环没有唯一分解性质，但这需要另一种证明。
4. 本部分是阅读项目。寻找一个随$n$增长的类数下界，或其因数，并研究剩余有限列表的处理方法。第10章的类数公式是背景知识。
:::

::: solution exr:cyfd-compute-irregular
用@alg:cyfd-irregular计算小于$1000$的前$167$个奇素数。一共有$64$个不规则素数。

| 范围 | 不规则素数 |
|---|---|
| 从 $0$ 到 $250$ | $37$、$59$、$67$、$101$、$103$、$131$、$149$、$157$、$233$ |
| 从 $250$ 到 $500$ | $257$, $263$, $271$, $283$, $293$, $307$, $311$, $347$, $353$, $379$, $389$, $401$, $409$, $421$, $433$, $461$, $463$, $467$, $491$ |
| 从 $500$ 到 $750$ | $523$, $541$, $547$, $557$, $577$, $587$, $593$, $607$, $613$, $617$, $619$, $631$, $647$, $653$, $659$, $673$, $677$, $683$, $691$, $727$ |
| 从 $750$ 到 $1000$ | $751$, $757$, $761$, $773$, $797$, $809$, $811$, $821$, $827$, $839$, $877$, $881$, $887$, $929$, $953$, $971$ |

有三个下标的素数是$491$（下标为$292, 336, 338$），然后是$617$（$20, 174, 338$），以及$647$（$236, 242, 554$）。有两个下标的素数有十一个：$157$、$353$、$379$、$467$、$547$、$587$、$631$、$673$、$691$、$809$和$929$。例如，$691$的下标为$12$和$200$。从$5$开始的$166$个素数中，$102$、$50$、$11$和$3$分别有$0$、$1$、$2$和$3$个下标。它们所占的比例分别为$0.614$、$0.301$、$0.066$和$0.018$。泊松分布给出的是$0.607$、$0.303$、$0.076$和$0.013$。
:::

::: solution exr:cyfd-lean
`cube`式是对九类的检验：在$\mathbb{Z}/9\mathbb{Z}$中，要么$3a = 0$，要么$a^3 = \pm 1$。在`key`中，若$3a$，$3b$或$3c$是$0$，则$3abc = 0$。若不然，$a^3 + b^3 = c^3$是关系$\pm 1 \pm 1 = \pm 1$，且模$9$为假。所以$9 \mid 3xyz$，且$3 \mid xyz$。

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

theorem first_case_three (x y z : ℤ) (h : ¬ (3 : ℤ) ∣ x * y * z) :
    x ^ 3 + y ^ 3 ≠ z ^ 3 := by
  intro e
  have cube : ∀ a : ZMod 9, 3 * a = 0 ∨ a ^ 3 = 1 ∨ a ^ 3 = -1 := by
    decide
  have key : ∀ a b c : ZMod 9, a ^ 3 + b ^ 3 = c ^ 3 →
      3 * (a * b * c) = 0 := by
    intro a b c e
    rcases cube a with ha | ha | ha
    · linear_combination (b * c) * ha
    all_goals rcases cube b with hb | hb | hb
    any_goals linear_combination (a * c) * hb
    all_goals rcases cube c with hc | hc | hc
    any_goals linear_combination (a * b) * hc
    all_goals
      rw [ha, hb, hc] at e
      exact absurd e (by decide)
  have e9 : (x : ZMod 9) ^ 3 + (y : ZMod 9) ^ 3 = (z : ZMod 9) ^ 3 := by
    exact_mod_cast congrArg (Int.cast : ℤ → ZMod 9) e
  have h9 : ((3 * (x * y * z) : ℤ) : ZMod 9) = 0 := by
    push_cast
    exact key x y z e9
  have d : (9 : ℤ) ∣ 3 * (x * y * z) :=
    (ZMod.intCast_zmod_eq_zero_iff_dvd _ 9).mp h9
  omega
```
:::
