---
title: 答案与解法
---

## 自我检测

::: answer chk:cycl-roots
1. $\mathbb{C}$中的本原八次单位根是$e^{2\pi ik/8}$，其中$k = 1, 3, 5, 7$，即$(\pm 1 \pm i)/\sqrt 2$。在$\mathbb{F}_{13}$中，$5^2 = 25 = -1$，所以5的阶为4。本原四次单位根是5和$5^3 = 8$。
2. 群$\mathbb{F}_{17}^\times$是阶为16的循环群，所以满足$a^n = 1$的元素有$\gcd(n, 16)$个。这给出$n = 8$时的8个根，以及$n = 12$时的4个根。当$n = 17$时，$x^{17} - 1 = (x - 1)^{17}$，所以唯一的根是1。
3. $\zeta_{10}^2$是本原五次根，所以$\mathbb{Q}(\zeta_5) \subseteq \mathbb{Q}(\zeta_{10})$。反之，$-\zeta_5$的阶为$\operatorname{lcm}(2, 5) = 10$，所以它是$\mathbb{Q}(\zeta_5)$中的本原十次根。每个本原十次根都是它的幂。
:::

::: answer chk:cycl-polynomials
1. 15的因数是1、3、5、15，所以
$$ \Phi_{15} = \frac{(x^{15} - 1)(x - 1)}{(x^3 - 1)(x^5 - 1)} = x^8 - x^7 + x^5 - x^4 + x^3 - x + 1 . $$
2. $\Phi_2(1) = 2$，$\Phi_3(1) = 3$，$\Phi_4(1) = 1^2 + 1 = 2$和$\Phi_6(1) = 1 - 1 + 1 = 1$。
3. 在$\mathbb{Z}[x]$中除以$g$时，每一步都按$g$的首项系数做除法。如果$g$是首一的，这就是除以1，结果永远不会离开$\mathbb{Z}$。对于$g = 2x - 1$，$x$除以$g$的商是$1/2$。
:::

::: answer chk:cycl-irreducible
1. 由@thm:cycl-irreducible可知，度数为$\varphi(12) = 4$和$\varphi(20) = 8$。
2. $f$是首一且不可约的，它有一个根$\zeta^p$。$\zeta^p$的最小多项式整除$f$，因此等于$f$。
3. 两次。首先，$\zeta^p$只有在$p \nmid n$时才是本原$n$次根。其次，导数$nx^{n-1}$只有在$p \nmid n$时才是$\mathbb{F}_p[x]$中的非零元。
:::

::: answer chk:cycl-galois
1. 复共轭将$\zeta$映射为$\zeta^{-1} = \zeta^{11}$，因此它是$\sigma_{11}$。群$\{1, 5, 7, 11\}$不是循环群：$5^2 = 25$、$7^2 = 49$和$11^2 = 121$模12都等于$1$，所以它是$V_4$。
2. 这个群$\{1, 11\}$由复共轭生成，所以不变域是$\mathbb{Q}(\zeta_{12}) \cap \mathbb{R}$，次数为2。它包含$\zeta + \zeta^{-1} = 2\cos(\pi/6) = \sqrt 3$，因此是$\mathbb{Q}(\sqrt 3)$。
3. 由@prop:cycl-compositum可知$\mathbb{Q}(\zeta_6) = \mathbb{Q}(\sqrt{-3})$，因为$\gcd(12, 18) = 6$。
:::

::: answer chk:cycl-periods
1. 在$(\mathbb{Z}/13\mathbb{Z})^\times$中，阶为3的子群是$H = \{1, 3, 9\}$，因为$3^3 = 27 \equiv 1$。它的陪集是$\{1, 3, 9\}$、$\{2, 5, 6\}$、$\{4, 10, 12\}$和$\{7, 8, 11\}$。四个周期是$\zeta + \zeta^3 + \zeta^9$、$\zeta^2 + \zeta^5 + \zeta^6$、$\zeta^4 + \zeta^{10} + \zeta^{12}$和$\zeta^7 + \zeta^8 + \zeta^{11}$。每个周期的次数都是$e = 4$，依据@prop:cycl-periods-fixed。
2. $\varphi(51) = 2 \cdot 16 = 32$，所以五十一边形是可构造的。$\varphi(63) = 6 \cdot 6 = 36$，所以六十三边形不可构造。$\varphi(1020) = \varphi(4)\varphi(3)\varphi(5)\varphi(17) = 2 \cdot 2 \cdot 4 \cdot 16 = 256$，所以一千零二十边形是可构造的。
3. 由第2部分，$\xi_0\xi_2 = -1$和$\xi_1\xi_3 = -1$分别是两个二次式的常数项。所以四个数的乘积为$1$。
:::

::: answer chk:cycl-quadratic
1. $p^* = -3, 5, -11, 13$。$\mathbb{Q}(\zeta_{11})$的二次子域是$\mathbb{Q}(\sqrt{-11})$。
2. 由于$\sqrt{-5} = i\sqrt 5$与$i \in \mathbb{Q}(\zeta_4)$及$\sqrt 5 \in \mathbb{Q}(\zeta_5)$，得$\sqrt{-5} \in \mathbb{Q}(\zeta_{20})$。假设$\sqrt{-5} \in \mathbb{Q}(\zeta_n)$。由@prop:cycl-compositum知它属于$\mathbb{Q}(\zeta_n) \cap \mathbb{Q}(\zeta_{20}) = \mathbb{Q}(\zeta_d)$且含$d = \gcd(n, 20)$。对于$d \neq 20$，$d$整除4或10，且$\mathbb{Q}(\zeta_d)$为$\mathbb{Q}$、$\mathbb{Q}(i)$或$\mathbb{Q}(\zeta_5)$。前两个不含$\sqrt{-5}$。$\mathbb{Q}(\zeta_5)$的唯一二次子域是$\mathbb{Q}(\sqrt 5)$。因此$d = 20$，$20 \mid n$，且最小的$n$为20。
3. 是的，它是$(x^2 - 2)(x^2 - 3)$的分裂域，其群为$V_4$，是阿贝尔群。由于$\sqrt 2 \in \mathbb{Q}(\zeta_8)$和$\sqrt 3 = -i\sqrt{-3} \in \mathbb{Q}(\zeta_{12})$，它包含于$\mathbb{Q}(\zeta_{24})$。
:::

::: answer chk:cycl-mod-q
1. 模 12，$5^2 = 25 \equiv 1$，所以 $e = 2$ 且 $\Phi_{12}$ 是模 5 下 $4/2 = 2$ 个不可约二次因式的乘积。由于 $13 \equiv 1 \pmod{12}$，它在模 13 下分解为四个一次因式。
2. 由@thm:cycl-mod-q可知，$\Phi_5$在模$q \neq 5$下不可约当且仅当$q$生成$(\mathbb{Z}/5\mathbb{Z})^\times$，即当且仅当$q \equiv 2$或$3 \pmod 5$。模5时，$\Phi_5 \equiv (x - 1)^4$。
3. 31 是质数，且 $31 = 6 \cdot 5 + 1$。接下来 $\Phi_5(3) = 81 + 27 + 9 + 3 + 1 = 121 = 11^2$，又因为 $11 = 2 \cdot 5 + 1$。
:::

## 练习题

::: solution exr:cycl-small-phi
$\Phi_6 = (x^6 - 1)/(\Phi_1\Phi_2\Phi_3) = (x^6 - 1)/((x^3 - 1)(x + 1)) = (x^3 + 1)/(x + 1) = x^2 - x + 1$。接下来$\Phi_8 = (x^8 - 1)/(x^4 - 1) = x^4 + 1$，因为4的因数就是8的因数中除8以外的那些。最后，12的因数中不整除6的是4和12，所以
$$ \Phi_{12} = \frac{x^{12} - 1}{(x^6 - 1)(x^2 + 1)} = \frac{x^6 + 1}{x^2 + 1} = x^4 - x^2 + 1 . $$

对于$p^k$，$p^k$的除$p^k$外的约数是$p^{k-1}$的约数。因此，结合$y = x^{p^{k-1}}$，
$$ \Phi_{p^k}(x) = \frac{x^{p^k} - 1}{x^{p^{k-1}} - 1} = \frac{y^p - 1}{y - 1} = \Phi_p(y) . $$
对奇数$m$，$\zeta$的阶为$m$当且仅当$-\zeta$的阶为$2m$，且$\varphi(2m) = \varphi(m)$。由于$m > 1$是奇数，$\varphi(m)$是偶数，且
$$ \Phi_m(-x) = \prod (-x - \zeta) = \prod (x + \zeta) = \prod (x - (-\zeta)) = \Phi_{2m}(x) , $$
所有本原$m$次单位根$\zeta$的乘积。
:::

::: solution exr:cycl-degree-15
次数是 $\varphi(15) = 8$。由 @cor:sdp-units-crt可知，$(\mathbb{Z}/15\mathbb{Z})^\times \cong (\mathbb{Z}/3\mathbb{Z})^\times \times (\mathbb{Z}/5\mathbb{Z})^\times \cong \mathbb{Z}/2 \times \mathbb{Z}/4$。二次子域对应于指数为 2 的子群。指数为 2 的子群包含所有平方元，而平方元构成 $\{0\} \times 2\mathbb{Z}/4$。对它的商群是 $\mathbb{Z}/2 \times \mathbb{Z}/2$，它有三个阶为 2 的子群。因此有三个二次子域。它们是 $\mathbb{Q}(\sqrt{-3}) = \mathbb{Q}(\zeta_3)$、$\mathbb{Q}(\sqrt 5) \subset \mathbb{Q}(\zeta_5)$（@exr:cycl-sqrt5）和 $\mathbb{Q}(\sqrt{-15})$，由乘积 $\sqrt{-3}\sqrt 5$生成。
:::

::: solution exr:cycl-sqrt5
利用$\zeta^5 = 1$展开：
$$ (1 + 2\zeta + 2\zeta^4)^2 = 1 + 4\zeta + 4\zeta^4 + 4\zeta^2 + 8\zeta^5 + 4\zeta^8 = 9 + 4(\zeta + \zeta^2 + \zeta^3 + \zeta^4) = 9 - 4 = 5 . $$
所以 $\sqrt 5 = \pm(1 + 2\zeta + 2\zeta^4)$位于 $\mathbb{Q}(\zeta_5)$中。群 $(\mathbb{Z}/5\mathbb{Z})^\times$是阶为 4 的循环群，因此它有一个指数为 2 的子群，且 $\mathbb{Q}(\zeta_5)$有一个二次子域。即 $\mathbb{Q}(\sqrt 5)$。映射 $\sigma_4$交换 $\zeta$与 $\zeta^4$，因此它固定 $\sqrt 5$。映射 $\sigma_2$将 $1 + 2\zeta + 2\zeta^4$映射到 $1 + 2\zeta^2 + 2\zeta^3 = -(1 + 2\zeta + 2\zeta^4)$。因此该子群是 $\{1, 4\}$。
:::

::: solution exr:cycl-roots-fq
$\mathbb{F}_q$中的$n$次单位根就是满足$a^n = 1$的$a \in \mathbb{F}_q^\times$。群$\mathbb{F}_q^\times$是阶为$q - 1$的循环群（@prop:fab-field-cyclic）。在阶为$m$的循环群中，方程$a^n = 1$恰好有$\gcd(n, m)$个解。因此，$\mathbb{F}_7$有$\gcd(6, 6) = 6$个六次单位根，$\mathbb{F}_{11}$有$\gcd(6, 10) = 2$个，$\mathbb{F}_{25}$有$\gcd(6, 24) = 6$个。
:::

::: solution exr:cycl-value-at-one
用$x^n - 1 = \prod_{d \mid n}\Phi_d$除以$\Phi_1 = x - 1$，再代入$x = 1$：
$$ n = \prod_{d \mid n, \ d > 1} \Phi_d(1) . $$
对$n = p^k$，由@exr:cycl-small-phi得$\Phi_{p^k}(1) = \Phi_p(1) = p$。对其他的$n$，用强归纳法。把$n$的除数$d > 1$分组。对每个素数$p$，若$p^a$是$p$在$n$中的精确幂，则除数$p, \dots, p^a$贡献$p^a$。对所有$p$求和，这些贡献为$n$。其他每个除数$d > 1$都至少有两个不同的素因子，而对$d < n$，归纳法给出$\Phi_d(1) = 1$。剩下的就是$\Phi_n(1) = 1$。
:::

::: solution exr:cycl-subfields-13
这个群是$(\mathbb{Z}/13\mathbb{Z})^\times$，阶为12的循环群，生成元为2，因为$2^4 = 16 \equiv 3 \neq 1$和$2^6 = 64 \equiv -1$。它有每个阶$f \mid 12$的一个子群，因此$\mathbb{Q}(\zeta_{13})$有每个次数$12/f$的一个子域。次数为$a$的子域包含在次数为$b$的子域中，当且仅当$a \mid b$。所以子域的格是12的因数的格。

由@prop:cycl-periods-fixed，次数为$e$的子域由长度为$f = 12/e$的周期生成：

- 六次：$\zeta + \zeta^{12}$，在 $H = \{1, 12\}$上；
- 四次：$\zeta + \zeta^3 + \zeta^9$，在$\{1, 3, 9\}$上；
- 三次：$\zeta + \zeta^5 + \zeta^8 + \zeta^{12}$，在 $\{1, 5, 8, 12\}$上；
- 二次：平方$a = 1, 3, 4, 9, 10, 12$上的$\zeta^a$之和。

由于$13 \equiv 1 \pmod 4$、$p^* = 13$，且二次子域是$\mathbb{Q}(\sqrt{13})$，依据@prop:cycl-quadratic-subfield。
:::

::: solution exr:cycl-roots-in-field
设 $K = \mathbb{Q}(\zeta_n)$。若 $n$为奇数，$-\zeta_n$是$K$中的一个本原$2n$次单位根。因此，$K$包含 $2n$次单位根（当$n$为奇数时），以及$n$次单位根（当$n$为偶数时）。

反之，设$\zeta_m \in K$且$L = \operatorname{lcm}(m, n)$。由@prop:cycl-compositum得$\mathbb{Q}(\zeta_L) = \mathbb{Q}(\zeta_m)\mathbb{Q}(\zeta_n) = K$，故$\varphi(L) = \varphi(n)$。比较素因子：若素数$p$整除$n$且在$L$中的幂次更高，则它使$\varphi$至少乘以$p$。新素数$p$使$\varphi$乘以$(p - 1)p^{j-1}$，而该因子仅为 1 当且仅当$p = 2$且$j = 1$。因此$L = n$，或$n$为奇数且$L = 2n$。两种情形下，$\zeta_m$都在上面列出的根中。
:::

::: solution exr:cycl-cubic-7
群 $(\mathbb{Z}/7\mathbb{Z})^\times$是阶为6的循环群，因此它有一个阶为2的子群，即 $\{1, 6\}$。三次子域对应于指数为3的子群，因此恰好有一个。子群 $\{1, 6\}$由复共轭生成，其固定域包含 $\lambda = \zeta + \zeta^6 = 2\cos(2\pi/7)$。由 @prop:cycl-periods-fixed知，它是 $\mathbb{Q}(\lambda)$。该群是阿贝尔群，因此该子群是正规子群，且 $\mathbb{Q}(\lambda)$是伽罗瓦扩张，其伽罗瓦群为 $(\mathbb{Z}/7\mathbb{Z})^\times/\{\pm 1\}$，是阶为3的循环群。

其他的根是 $\sigma_2(\lambda) = \zeta^2 + \zeta^5 = \lambda^2 - 2$ 和 $\sigma_3(\lambda) = \zeta^3 + \zeta^4$。三个根的和为 $\zeta + \dots + \zeta^6 = -1$，所以 $\zeta^3 + \zeta^4 = -1 - \lambda - (\lambda^2 - 2) = 1 - \lambda - \lambda^2$。
:::

::: solution exr:cycl-phi8-mod-q
这里 $\varphi(8) = 4$，而 $(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$中的每一个平方都等于 1。因此，奇素数 $q$对 8 的阶为 $e = 1$当 $q \equiv 1 \pmod 8$成立，否则为 $e = 2$。由 @thm:cycl-mod-q可知，$x^4 + 1$在第一种情况下是四个一次因式的乘积，在第二种情况下是两个不可约二次因式的乘积。对于 $q = 2$，有 $x^4 + 1 = (x + 1)^4$。在任何情况下，$x^4 + 1$都不是不可约的，正如 @exr:ffld-x4-plus-1所发现的那样。
:::

::: solution exr:cycl-periods-17-compute
`PeriodPolynomial(17, 8)`返回$-4, 1, 1$，即$x^2 + x - 4$，而`Periods(17, 8)`给出$1.5616$和$-2.5616$。长度为4的四个周期约为$2.0495$、$0.3442$、$-0.4879$和$-2.9057$。它们满足$x^4 + x^3 - 6x^2 - x + 1$。可验证$\xi_0 + \xi_2 = 1.5616 = \eta_0$和$\xi_0\xi_2 = -1$，同样地验证$\xi_1$和$\xi_3$。长度为2的第一个周期是$\lambda_0 = 1.8649$，因此$8\lambda_0 = 14.9196 = 16\cos(2\pi/17)$。@ex:cycl-gauss-formula的嵌套根式给出相同的值。

对于$p = 257$，长度为128的两个周期是$7.5156$和$-8.5156$，是$x^2 + x - 64$的根。长度为64的四个周期约为$9.2461$、$1.5842$、$-1.7305$和$-10.0998$，是$x^4 + x^3 - 96x^2 - 16x + 256$的根。第一项与第三项之和为$7.5156$，第二项与第四项之和为$-8.5156$。每一对的乘积为$-16$。
:::

::: solution exr:cycl-lean-phi12
该引理将次数改写为`Nat.totient 12`，核计算该次数。

```lean
example : (Polynomial.cyclotomic 12 ℚ).natDegree = 4 := by
  rw [Polynomial.natDegree_cyclotomic]
  decide
```

用策略`rfl`代替`decide`也能关闭目标。
:::

::: solution exr:cycl-integer-galois
域$K = \mathbb{Q}(\zeta_n)$是$x^n - 1$的分裂域，因此它关于$\mathbb{Q}$是伽罗瓦扩张（@thm:ftgt-galois-equiv）。自同构$\sigma$把$K$中的$n$次单位根映到自身，并且是单射。所以$\sigma(\zeta)$与$\zeta$的阶相同，且$\sigma$置换本原$n$次单位根。因此它置换$\Phi_n = \prod (x - \zeta)$的因式，并保持每个系数不变。由@thm:ftgt-fundamental可知，整个群的不动域是$\mathbb{Q}$，所以$\Phi_n \in \mathbb{Q}[x]$。

现在设$x^n - 1 = \Phi_n g$，其中$g = \prod_{d \mid n, d < n} \Phi_d$在$\mathbb{Q}[x]$中首一，且$x^n - 1$在$\mathbb{Z}[x]$中本原。由@prop:pring-irreducible-over-fraction-field可知，对某个$a \in \mathbb{Q}$，有$a\Phi_n \in \mathbb{Z}[x]$和$a^{-1}g \in \mathbb{Z}[x]$。它们的首项系数$a$和$a^{-1}$都是整数，所以$a = \pm 1$和$\Phi_n \in \mathbb{Z}[x]$。
:::

::: solution exr:cycl-phi12-direct
首一多项式$x^4 - x^2 + 1$的有理根必为整数且整除 1，而$\pm 1$的值为 1。由@prop:pring-irreducible-over-fraction-field可知，只需排除在$\mathbb{Z}[x]$中分解为$(x^2 + ax + b)(x^2 + cx + d)$的情形。比较系数得$c = -a$、$a(d - b) = 0$、$b + d - a^2 = -1$和$bd = 1$。所以$b = d = \pm 1$，且$a^2 = 1 + b + d$为 3 或$-1$。没有整数$a$能满足，故$\Phi_{12}$不可约。

取$n = 12$和$p = 2$时，步骤 2 两次受阻。首先，$\zeta^2$的阶为 6，所以它不是$\Phi_{12} = fg$的根，于是$g(\zeta^2) = 0$不成立。其次，导数$12x^{11}$在$\mathbb{F}_2[x]$中为 0，所以@lem:irrt-squarefree给不出任何信息。事实上，$\Phi_{12} \equiv x^4 + x^2 + 1 = (x^2 + x + 1)^2$模 2 有重因式。
:::

::: solution exr:cycl-wantzel-tower
设$G = (\mathbb{Z}/n\mathbb{Z})^\times$，其阶为$\varphi(n) = 2^k$，由@thm:cycl-galois-group知它是伽罗瓦群。由@prop:jh-p-group-series可知，存在子群链$G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_k = \{1\}$，满足$|G_i| = 2^{k-i}$。设$K_i$为$G_i$的不动域。由@thm:ftgt-fundamental可知，
$$ \mathbb{Q} = K_0 \subseteq K_1 \subseteq \dots \subseteq K_k = \mathbb{Q}(\zeta_n) , $$
且$[K_{i+1} : K_i] = [G_i : G_{i+1}] = 2$。所以每一步都是二次扩张。由@thm:rcc-tower可知，$\zeta_n$可构造，正$n$边形也可构造。
:::

::: solution exr:cycl-fermat-factors
由@exr:cycl-small-phi，$\Phi_{2^{m+1}}(x) = \Phi_2(x^{2^m}) = x^{2^m} + 1$，得$F_m = \Phi_{2^{m+1}}(2)$。素因子$q$为$F_m$的奇数，故$q \nmid 2^{m+1}$，且由@prop:cycl-primes-1-mod-n得$q \equiv 1 \pmod{2^{m+1}}$。对于$m = 5$，$641 = 5 \cdot 128 + 1 \equiv 1 \pmod{64}$，如预测所示。

这些数$F_m$两两互质。事实上，由归纳法$F_0F_1 \cdots F_{m-1} = F_m - 2$，所以$F_j$与$F_m$的任一公因数整除 2，而所有$F_m$都是奇数。因此，取$m \geq k - 1$时各$F_m$的质因数互不相同，且每个都满足$\equiv 1 \pmod{2^k}$。
:::

::: solution exr:cycl-real-subfield
复共轭限制在$K = \mathbb{Q}(\zeta_n)$上为$\sigma_{-1}$。当$n \geq 3$时，$\zeta_n$不是实数，所以$\sigma_{-1}$的阶为 2。它的不动域是$K \cap \mathbb{R}$，由@thm:ftgt-fundamental知其次数为$\varphi(n)/2$，且它包含$\cos(2\pi/n) = (\zeta_n + \zeta_n^{-1})/2$。又$\zeta_n$是$x^2 - 2\cos(2\pi/n)x + 1$的根，所以$[K : \mathbb{Q}(\cos(2\pi/n))] \leq 2$。因此$\mathbb{Q}(\cos(2\pi/n)) = K \cap \mathbb{R}$。子群$\{\pm 1\}$是正规的，所以$K \cap \mathbb{R}$的伽罗瓦群是$(\mathbb{Z}/n\mathbb{Z})^\times/\{\pm 1\}$。

当$\varphi(n) = 6$时，次数为3，即为$n = 7, 9, 14, 18$。
:::

::: solution exr:cycl-gauss-17
高斯周期$(f, \lambda)$是长度为$f$、包含$\zeta^\lambda$的周期。当$p = 17$时，取$(8, 1) = \eta_0$、$(8, 3) = \eta_1$、$(4, 1) = \xi_0$、$(4, 3) = \xi_1$和$(2, 1) = \lambda_0$。他的步骤是@prop:cycl-periods-17的四个部分，按@ex:cycl-gauss-formula的顺序求解。

对于$p = 257$，$(\mathbb{Z}/257\mathbb{Z})^\times$是阶为$256 = 2^8$的循环群，所以经过八次二次步骤得到$\zeta$。两个长度为 128 的周期之和为$-1$。由@prop:cycl-quadratic-subfield可知，它们的差的平方等于$p^* = 257$，所以它们的积为$(1 - 257)/4 = -64$。因此它们是方程$x^2 + x - 64$的根，即$(-1 \pm \sqrt{257})/2$。四个长度为 64 的周期是方程$x^4 + x^3 - 96x^2 - 16x + 256$的根。为求其积，设$\xi_0$和$\xi_2$是$\eta_0$中的两个长度为 64 的周期。它们的积是$64^2 = 4096$个$\zeta$的幂之和。没有指数为 0，因为$-1$模 257 是四次幂。如@prop:cycl-periods-17第二部分那样计数，256 个非零指数各出现 16 次。所以$\xi_0\xi_2 = 16 \cdot (-1) = -16$，对$\eta_1$也是同样。它们两两配为方程$x^2 - \eta_0x - 16$和$x^2 - \eta_1x - 16$的根，其中$\eta_0 = (-1 + \sqrt{257})/2$。这些值见@exr:cycl-periods-17-compute。
:::

::: solution exr:cycl-kummer
将$x = 1$代入$\Phi_p(x) = \prod_{a=1}^{p-1}(x - \zeta^a) = 1 + x + \dots + x^{p-1}$，得$\prod_a (1 - \zeta^a) = p$。对$p \nmid a$，
$$ \frac{1 - \zeta^a}{1 - \zeta} = 1 + \zeta + \dots + \zeta^{a-1} \in \mathbb{Z}[\zeta] . $$
取$b$使$ab \equiv 1 \pmod p$。则$\zeta = (\zeta^a)^b$，且逆元$(1 - \zeta)/(1 - \zeta^a) = 1 + \zeta^a + \dots + \zeta^{a(b-1)}$也在$\mathbb{Z}[\zeta]$中。所以商是单位$u_a$，并且$p = \prod_a (1 - \zeta)u_a = u(1 - \zeta)^{p-1}$与$u = \prod_a u_a$。

对于$p = 23$，取素数$47 \equiv 1 \pmod{23}$。由@thm:cycl-mod-q可知，$\Phi_{23}$模 47 分解为 22 个一次因式。库默尔理论表明，每个一次因式都有一个 47 作为因子。但$\mathbb{Z}[\zeta_{23}]$中没有元素的范数为 47，所以这些因子中没有一个是实际元素。它们是理想数，其立方才是实际元素。$\mathbb{Z}[\zeta_{23}]$中不可约元素的分解不唯一，而理想素因子的分解是唯一的。
:::
