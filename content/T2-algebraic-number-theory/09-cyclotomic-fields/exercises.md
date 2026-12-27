---
title: 练习
---

::: exercise exr:cyfd-norm-seven {level=1}
证明$1 - \zeta_7$的范数是$7$，且$7$是$(1 - \zeta_7)^6$的一个单位倍。
:::

::: exercise exr:cyfd-disc-fifteen {level=1}
证明$\mathbb{Q}(\zeta_{15})$的判别式为$1265625$，分别用@eq:cyfd-discriminant和@eq:nrmd-composite各证一次。哪些素数分歧？
:::

::: exercise exr:cyfd-split-five {level=1}
$2$和$11$在$\mathbb{Q}(\zeta_5)$中如何分解？给出它们上方素理想的范数，并给出$11$中每个素理想的一个生成元。
:::

::: exercise exr:cyfd-forty-nine {level=1}
证明$1 + 2^7 \equiv 3^7 \pmod{49}$。这说明，用模$49$的同余来证明$p = 7$的第一种情况时，能得到什么？
:::

::: exercise exr:cyfd-one-plus-zeta {level=2}
设$n > 1$为奇数。证明$1 + \zeta_n$是$\mathbb{Z}[\zeta_n]$中的单位，并把它写成$\zeta_n$的幂乘以一个实数。对哪些偶数$n$，$1 + \zeta_n$不是单位？
:::

::: exercise exr:cyfd-one-minus-zeta {level=2}
设$n > 1$为整数，且不是素数的幂。证明$1 - \zeta_n$是单位。
:::

::: exercise exr:cyfd-discriminant {level=2}
证明 @prop:cyfd-discriminant。

1. 设 $q = p^k > 2$ 和 $m = \varphi(q)$。利用方程 $q\zeta_q^{q-1} = \Phi_q'(\zeta_q)(\zeta_q^{q/p} - 1)$ 证明判别式的绝对值为 $q^m/p^{q/p}$。
2. 对素因子的个数作归纳，证明该公式对所有$n \geq 3$成立。
:::

::: exercise exr:cyfd-small-units {level=2}
对$x \in \mathbb{Z}[\zeta_5]$，设$T(x) = \sum_{a=1}^{4}\lvert\sigma_a(x)\rvert^2$。这表示$x$在全部四个嵌入下的平方和的大小。

1. 证明 $T(x) \geq 4$ 对于 $x \neq 0$。
2. 找出所有满足$T(u) < 14$的单位$u$。一共有多少个？
:::

::: exercise exr:cyfd-eleven {level=2}
设$x, y, z$为整数。

1. 证明$x^5 + y^5 = z^5$蕴含$11 \mid xyz$。
2. 证明$x^7 + y^7 = z^7$蕴含$29 \mid xyz$。
:::

::: exercise exr:cyfd-b32 {level=2}
$B_{32}$的分子是$-7709321041217$，并且
$$ B_{14} = \tfrac76, \quad B_{16} = -\tfrac{3617}{510}, \quad B_{18} = \tfrac{43867}{798}, \quad B_{20} = -\tfrac{174611}{330} . $$

1. 证明$37$是不规则的。
2. 证明$17$、$19$和$23$都是规则素数。
3. 为什么$B_{36}$不在$p = 37$的列表中？
:::

::: exercise exr:cyfd-euclidean-five {level=3}
证明@prop:cyfd-euclidean对于$p = 5$成立。设$x = \sum_{i=0}^{4}x_i\zeta_5^i$，其中$x_i$为有理数，且设$T(x) = \sum_{a=1}^{4}\lvert\sigma_a(x)\rvert^2$。

1. 证明 $T(x) = \sum_{i < j}(x_i - x_j)^2$。
2. 可以通过给$x_i$加上整数，使它们全部落在一个长度为$\frac45$的区间内。
3. 证明则有$T(x) \leq \frac{96}{25}$和$\lvert\operatorname{N}(x)\rvert < 1$，并完成证明。
:::

::: exercise exr:cyfd-jacobi {level=3}
证明 @prop:cyfd-jacobi。对于（c）和（d），将两个高斯和相乘，并合并具有相同和 $s + t$ 的项 $\chi(s)\psi(t)\zeta_p^{s+t}$。
:::

::: exercise exr:cyfd-quadratic-subfield {level=3}
本题不要使用高斯和。

1. 设$p$为奇素数。证明$\mathbb{Q}(\zeta_p)$恰有一个二次子域$E$。利用分歧素数证明$E = \mathbb{Q}(\sqrt{p^*})$，其中$p^* = (-1)^{(p-1)/2}p$。
2. 找出$\mathbb{Q}(\zeta_8)$的三个二次子域，方法相同。
:::

::: exercise exr:cyfd-two-forms {level=3}
使用环$\mathbb{Z}[\omega]$与$\omega = \zeta_3$。

1. 证明：素数$p$能表示成$x^2 + xy + y^2$（其中$x, y$为整数），当且仅当$p = 3$或$p \equiv 1 \pmod 3$。
2. 证明同样的素数能表示成形式$x^2 + 3y^2$。三个相伴元$\alpha$、$\omega\alpha$、$\omega^2\alpha$中有一个属于$\mathbb{Z}[\sqrt{-3}]$。
:::

::: exercise exr:cyfd-infinitely-many {level=3}
证明@thm:cyfd-infinite。你可以使用库默尔准则和两个定理，这些定理无需证明。

- *施陶特与克劳森。* 对偶数$n \geq 2$，$B_n$的分母是所有满足$p - 1 \mid n$的素数$p$的乘积。
- *库默尔同余。* 设$p \geq 5$为素数，设$m, n \geq 2$为偶数，且满足$m \equiv n \not\equiv 0 \pmod{p - 1}$。则$p$不整除$\frac{B_m}{m}$和$\frac{B_n}{n}$的分母，并且$\frac{B_m}{m} \equiv \frac{B_n}{n} \pmod p$。

1. 利用 N5 中的@eq:gz-zeta-even，证明当$n \to \infty$为偶数时，$\left\lvert \frac{B_n}{n} \right\rvert$趋于无穷大。
2. 设$p_1, \dots, p_s$为不规则素数。选取$2(p_1 - 1) \cdots (p_s - 1)$的一个倍数$n$，满足$\left\lvert \frac{B_n}{n} \right\rvert > 1$，并找出一个不在列表中的不规则素数。
:::

::: exercise exr:cyfd-class-number-one {level=4 source=masleymontgomery1976}
兰兰和蒙哥马利证明了对于$n \not\equiv 2 \pmod 4$，环$\mathbb{Z}[\zeta_n]$具有唯一分解性，当且仅当为$n = 1$以及这些$29$值：
$$ \begin{gathered} 3, 4, 5, 7, 8, 9, 11, 12, 13, 15, 16, 17, 19, 20, 21, 24, 25, 27, 28, 32, \\ 33, 35, 36, 40, 44, 45, 48, 60, 84 . \end{gathered} $$

1. 设$23 \mid n$且$3 \nmid \varphi(n)$。用@prop:cyfd-twenty-three中的方法证明$\mathbb{Z}[\zeta_n]$不具有唯一分解。
2. 证明$\mathbb{Z}[\zeta_{47}]$没有唯一分解。使用$\mathbb{Q}(\sqrt{-47})$和数$\frac{9 + \sqrt{-47}}{2}$。
3. 这个方法为什么没有说明$\mathbb{Z}[\zeta_{31}]$的情况？
4. 阅读文章[@masleymontgomery1976]，找出哪些估计只留下有限个$n$。
:::

::: exercise exr:cyfd-compute-irregular {level=2 compute=true}
计算所有小于 $1000$ 且索引为 $k$ 的不规则素数。共有多少个？其中哪些素数有多个索引？分别将具有 $0$、$1$、$2$ 和 $3$ 个索引的素数所占比例，与均值为 $\frac12$ 的泊松分布进行比较。
:::

::: exercise exr:cyfd-lean {level=2 lean=true}
用 Lean 证明：对于整数，方程 $x^3 + y^3 = z^3$ 没有满足 $3 \nmid xyz$ 的解。在 `ZMod 9` 中进行证明；在该结构中，`decide` 可以检查每个类的立方。

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

theorem first_case_three (x y z : ℤ) (h : ¬ (3 : ℤ) ∣ x * y * z) :
    x ^ 3 + y ^ 3 ≠ z ^ 3 := by
  sorry
```
:::
