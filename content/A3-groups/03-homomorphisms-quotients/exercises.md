---
title: 练习
---

::: exercise exr:hom-test-maps {level=1}
哪些映射是同态？为每个答案给出理由。

1. $\mathbb{Z} \to \mathbb{Z}$, $x \mapsto 3x$.
2. $\mathbb{R}^{\times} \to \mathbb{R}^{\times}$, $x \mapsto \lvert x \rvert$.
3. $(\mathbb{R}, +) \to (\mathbb{R}, +)$, $x \mapsto x^2$.
4. $\mathrm{GL}_2(\mathbb{R}) \to \mathrm{GL}_2(\mathbb{R})$, $A \mapsto A^{-1}$.
5. $\mathbb{Z}/6 \to \mathbb{Z}/3$, $a \mapsto a \bmod 3$.
6. $S_3 \to S_3$, $\sigma \mapsto (1\ 2)\sigma$.
:::

::: exercise exr:hom-kernels-images {level=1}
求每个同态的核与像。

1. $\mathbb{Z} \to \mathbb{Z}/6$, $x \mapsto 4x \bmod 6$.
2. $\mathbb{C}^{\times} \to \mathbb{R}^{\times}$, $z \mapsto \lvert z \rvert$.
3. $D_4 \to \{1, -1\}$将旋转映射到$1$，将反射映射到$-1$。
4. $\mathbb{Z}/12 \to \mathbb{Z}/12$, $x \mapsto 3x$.
:::

::: exercise exr:hom-normal-d4 {level=1}
@fig:cos-opening展示了$D_4$的十个子群。判断其中哪些是正规子群，并验证共有六个。
:::

::: exercise exr:hom-aut-z8 {level=2}
列出 $\mathbb{Z}/8$ 的自同构作为映射 $\mu_k$。写出 $\operatorname{Aut}(\mathbb{Z}/8)$ 的表，并证明它同构于克莱因四元群，而不是 $\mathbb{Z}/4$。
:::

::: exercise exr:hom-center-dn {level=2}
设 $n \geq 3$。证明当 $n$ 为奇数时，有 $Z(D_n) = \{e\}$；当 $n$ 为偶数时，有 $Z(D_n) = \{e, r^{n/2}\}$。
:::

::: exercise exr:hom-z2-mod-diagonal {level=2}
证明 $(\mathbb{Z} \times \mathbb{Z})/\langle (1, 1) \rangle \cong \mathbb{Z}$。$(\mathbb{Z} \times \mathbb{Z})/\langle (2, 0) \rangle$是什么？
:::

::: exercise exr:hom-center-cyclic-quotient {level=2}
设$G$为一个群，且$G/Z(G)$是循环群。证明$G$是阿贝尔群。由此可知，不存在阶为8、满足$|Z(G)| = 4$的群$G$。
:::

::: exercise exr:hom-commutator-dn {level=2}
设 $n \geq 3$。证明 $D_n' = \langle r^2 \rangle$。当 $n$ 为奇数或偶数时，分别求 $D_n/D_n'$ 的阶。
:::

::: exercise exr:hom-homs-z6-z4 {level=2}
1. 求从$\mathbb{Z}/6$到$\mathbb{Z}/4$的所有同态。
2. 证明从$\mathbb{Z}/m$到$\mathbb{Z}/n$的同态数目是$\gcd(m, n)$。
:::

::: exercise exr:hom-quotient-table {level=2 compute=true}
使用@alg:hom-quotient-table这个包。

1. 从生成元$(1\ 2\ 3\ 4)$和$(1\ 2)$以及由$(1\ 2)(3\ 4)$和$(1\ 3)(2\ 4)$生成的子群$V$出发，构造$S_4$的乘法表。打印$S_4/V$的表格，并验证它不是阿贝尔群。
2. 求六个陪集的阶，并解释为什么$S_4/V \cong S_3$。
3. 对$D_4$及其旋转$\langle r \rangle$做同样的处理。
:::

::: exercise exr:hom-correspondence-proof {level=3}
证明@thm:hom-correspondence。证明$\pi(H)$是子群，$\pi^{-1}(\bar H)$是包含$N$的子群，这两个映射互为逆映射，并且它们保持包含关系、指数和正规性。
:::

::: exercise exr:hom-second-proof {level=3}
证明 @thm:hom-second-isomorphism。
:::

::: exercise exr:hom-inner-center {level=3}
证明 $\operatorname{Inn}(G) \cong G/Z(G)$。求 $\operatorname{Inn}(D_4)$ 和 $\operatorname{Inn}(S_3)$。
:::

::: exercise exr:hom-aut-cyclic-proof {level=3}
证明 @prop:hom-aut-cyclic。
:::

::: exercise exr:hom-no-onto-q8-z4 {level=3}
证明不存在从$Q_8$到$\mathbb{Z}/4$的满同态，尽管$Q_8$含有阶为4的元素。
:::

::: exercise exr:hom-squares {level=3}
设$G^2$是$G$中由所有元素的平方$x^2$生成的子群。证明$G^2$是正规子群，$G/G^2$中的每一个元素都是其自身的逆元，并且$G' \subseteq G^2$。
:::

::: exercise exr:hom-noether-operators {level=4 source=noether1927}
诺特提出了模的同构定理，而模是带有运算的阿贝尔群。设$M$为一个阿贝尔群，运算记为$+$，设$\Omega$为一个集合。假设$\Omega$中的每个$\omega$都通过同态$x \mapsto \omega x$作用于$M$。一个$\Omega$-子群是满足$\omega N \subseteq N$对所有$\omega$都成立的子群$N$，一个$\Omega$-映射是满足$\varphi(\omega x) = \omega\varphi(x)$的同态$\varphi$。

1. 证明$\omega(x + N) = \omega x + N$在$M/N$上对$\Omega$-子群$N$是良定义的。
2. 证明$\Omega$-映射的核和像都是$\Omega$-子群，且@thm:hom-first-isomorphism的同构是$\Omega$-映射。
3. 陈述并证明$\Omega$-子群的第二和第三同构定理。
4. 当$\Omega$为空集时、$\Omega$是作用在向量空间上的域$F$时，以及$\Omega = \{T\}$是向量空间上的线性算子$T$时，$\Omega$-子群分别是什么？
:::
