---
title: 练习
---

::: exercise exr:cycl-small-phi {level=1}
由@prop:cycl-product的乘积公式计算$\Phi_6$、$\Phi_8$和$\Phi_{12}$。然后证明：当$p$为素数且$k \geq 1$时，$\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$；当$m > 1$为奇数时，$\Phi_{2m}(x) = \Phi_m(-x)$。（比较两边的根。）
:::

::: exercise exr:cycl-degree-15 {level=1}
求$[\mathbb{Q}(\zeta_{15}) : \mathbb{Q}]$，并把$(\mathbb{Z}/15\mathbb{Z})^\times$写成循环群的乘积。$\mathbb{Q}(\zeta_{15})$有多少个二次子域？利用$\mathbb{Q}(\zeta_3)$和$\mathbb{Q}(\zeta_5)$为它们命名。
:::

::: exercise exr:cycl-sqrt5 {level=1}
设$\zeta = \zeta_5$。证明$(1 + 2\zeta + 2\zeta^4)^2 = 5$。由此推出$\mathbb{Q}(\sqrt 5)$是$\mathbb{Q}(\zeta_5)$的二次子域，并求出$(\mathbb{Z}/5\mathbb{Z})^\times$中固定它的子群。
:::

::: exercise exr:cycl-roots-fq {level=1}
证明$\mathbb{F}_q$恰好包含$\gcd(n, q - 1)$个$n$次单位根。$\mathbb{F}_7$、$\mathbb{F}_{11}$和$\mathbb{F}_{25}$中各有多少个六次单位根？
:::

::: exercise exr:cycl-value-at-one {level=2}
设$n \geq 2$。证明：当$n$是素数$p$的幂时，$\Phi_n(1) = p$；否则$\Phi_n(1) = 1$。（把$x - 1$除到乘积公式两边，再令$x = 1$。）
:::

::: exercise exr:cycl-subfields-13 {level=2}
画出$\mathbb{Q}(\zeta_{13})$的子域格，标出次数。为每个子域命名一个生成它的高斯周期。证明二次子域是$\mathbb{Q}(\sqrt{13})$。
:::

::: exercise exr:cycl-roots-in-field {level=2}
证明：当$n$为奇数时，$\mathbb{Q}(\zeta_n)$中的单位根就是$2n$次单位根；当$n$为偶数时，是$n$次单位根。（若$\zeta_m \in \mathbb{Q}(\zeta_n)$，比较$\varphi(n)$与$\varphi(\operatorname{lcm}(m, n))$。）
:::

::: exercise exr:cycl-cubic-7 {level=2}
证明$\mathbb{Q}(\cos(2\pi/7))$是$\mathbb{Q}(\zeta_7)$唯一的三次子域，且它在$\mathbb{Q}$上是伽罗瓦的，伽罗瓦群是3阶循环群。当$\lambda = 2\cos(2\pi/7)$时，把$x^3 + x^2 - 2x - 1$的另外两个根写成$\lambda$的多项式。
:::

::: exercise exr:cycl-phi8-mod-q {level=2}
用@thm:cycl-mod-q证明：$x^4 + 1$模素数$q \equiv 1 \pmod 8$分解为四个一次因式，模其他每个奇素数分解为两个二次因式。与@exr:ffld-x4-plus-1比较。
:::

::: exercise exr:cycl-periods-17-compute {level=2 compute=true}
用包`examples/A5/cyclotomic`中的`Periods`和`PeriodPolynomial`计算$p = 17$的长度为8、4和2的高斯周期及其所满足的多项式。数值验证@prop:cycl-periods-17的四个二次因式，并计算@ex:cycl-gauss-formula中的嵌套根式。对$p = 257$和长度128、64做同样的事。
:::

::: exercise exr:cycl-lean-phi12 {level=2 lean=true}
在Lean中证明$\Phi_{12}$的次数为$\varphi(12) = 4$。引理`Polynomial.natDegree_cyclotomic`给出次数为`Nat.totient 12`，而`decide`或`rfl`计算它。

```lean
example : (Polynomial.cyclotomic 12 ℚ).natDegree = 4 := by
  sorry
```
:::

::: lean exr:cycl-lean-phi12
:::

::: exercise exr:cycl-integer-galois {level=3}
给出@thm:cycl-integer-coeffs的第二个证明。先证明$\mathbb{Q}(\zeta_n)$的每个自同构置换本原$n$次单位根，不用@thm:cycl-irreducible。由此推出$\Phi_n$的系数是有理数。再用@prop:pring-irreducible-over-fraction-field证明它们是整数。
:::

::: exercise exr:cycl-phi12-direct {level=3}
不用@thm:cycl-irreducible证明$\Phi_{12} = x^4 - x^2 + 1$在$\mathbb{Q}$上不可约：说明它没有有理根，也不能在$\mathbb{Z}[x]$上分解成两个首一二次多项式之积。然后在@thm:cycl-irreducible证明的第2步中取$n = 12$和$p = 2$，找出论证失效的两个地方。
:::

::: exercise exr:cycl-wantzel-tower {level=3}
不用@thm:ftgt-constructible-2group证明@thm:cycl-gauss-wantzel的“若”部分。假设$\varphi(n) = 2^k$。取$(\mathbb{Z}/n\mathbb{Z})^\times$的一个子群链，每个子群在前一个中的指数为2（@prop:jh-p-group-series）。证明它们的不动域构成从$\mathbb{Q}$到$\mathbb{Q}(\zeta_n)$的二次扩张塔，并应用@thm:rcc-tower。
:::

::: exercise exr:cycl-fermat-factors {level=3}
设$F_m = 2^{2^m} + 1$。证明$F_m = \Phi_{2^{m+1}}(2)$。由@prop:cycl-primes-1-mod-n推出$F_m$的每个素因子都$\equiv 1 \pmod{2^{m+1}}$。用欧拉因子$641$检验$F_5$这一情形，并推出对每个$k$，都有无穷多个素数满足$\equiv 1 \pmod{2^k}$。
:::

::: exercise exr:cycl-real-subfield {level=3}
设 $n \geq 3$。证明 $\mathbb{Q}(\zeta_n) \cap \mathbb{R} = \mathbb{Q}(\cos(2\pi/n))$，它在 $\mathbb{Q}$ 上的次数为 $\varphi(n)/2$，且其伽罗瓦群为 $(\mathbb{Z}/n\mathbb{Z})^\times/\{\pm 1\}$。求所有 $n$，使得 $\cos(2\pi/n)$ 的次数为 3。
:::

::: exercise exr:cycl-gauss-17 {level=4 source=gauss1801}
阅读高斯《算术研究》第七节@gauss1801，他将圆周分割，并研究正十七边形。高斯用符号$(f, \lambda)$表示周期，记$f$项、到$\zeta^\lambda$的周期。将他的步骤翻译为@prop:cycl-periods-17。然后对$p = 257$应用他的方法，一直做到长度为64的周期。求出长度为128的两个周期所满足的二次方程。再求出其上的二次方程，使四个长度为64的周期满足它们。
:::

::: exercise exr:cycl-kummer {level=4 source=kummer1847}
库默尔@kummer1847研究了分圆整数环$\mathbb{Z}[\zeta_p]$。证明$\prod_{a=1}^{p-1}(1 - \zeta_p^a) = p$，且当$p \nmid a$时，$(1 - \zeta_p^a)/(1 - \zeta_p)$是$\mathbb{Z}[\zeta_p]$中的单位。由此推得$p = u(1 - \zeta_p)^{p-1}$，其中$u$是单位。然后阅读库默尔关于理想数的论述，并说明$\mathbb{Z}[\zeta_{23}]$中唯一分解为何失效。
:::
