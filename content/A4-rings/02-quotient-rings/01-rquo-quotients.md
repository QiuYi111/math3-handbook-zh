---
title: 商环
---

在本章中，环具有$1$，如同第一章所述，但直到@sec:rquo-prime-maximal之前不必是可交换的。设$I$是环$R$的一个理想。则$I$是阿贝尔群$(R, +)$的一个子群，而每一个阿贝尔群的子群都是正规子群。因此A3给出商群$R/I$。其元素是这些陪集。
$$ a + I = \{a + x : x \in I\}, $$
它的和是 $(a + I) + (b + I) = (a + b) + I$。两个陪集 $a + I$ 和 $b + I$ 相等当且仅当 $a - b \in I$。我们还当理想明确时，将 $\bar a$ 写作 $a + I$，并称 $a$ 为类 $\bar a$ 的一个代表元。

## 两个班级的乘积

环$R$有一个第二个运算，我们希望这些类能继承它。自然的规则是
$$ (a + I)(b + I) = ab + I . $$ {#eq:rquo-product}
这个规则不能依赖于代表元。这就是理想的作用所在。

::: proposition prop:rquo-well-defined (乘积是良定义的)
设$I$是$(R, +)$的一个子群。规则@eq:rquo-product对$R$中的所有$a$和$b$都成立，当且仅当$I$是$R$的一个双边理想。
:::

::: proof
设$I$是理想，并设$a' = a + x$和$b' = b + y$，其中$x$、$y$都在$I$中。那么
$$ a'b' = ab + ay + xb + xy . $$
项$ay$、$xb$和$xy$位于$I$中，因为$I$从两边吸收了乘积。所以$a'b' - ab \in I$，且$a'b' + I = ab + I$。

反之，假设该规则是良定义的，设$x \in I$和$r \in R$。则$x + I = 0 + I$。该规则给出$(x + I)(r + I) = xr + I$和也给出$(0 + I)(r + I) = 0 + I$，所以$xr \in I$。同样，$(r + I)(x + I) = (r + I)(0 + I)$给出$rx \in I$。因此$I$是一个理想。
:::

::: lean prop:rquo-well-defined
:::

证明是A3中@prop:hom-quotient-group的证明，只是将群运算替换为乘积。在A3中，正规性使陪集的乘积得到良好定义。这里，@def:rng-ideal的吸收性质起到了同样的作用。

::: definition def:rquo-quotient-ring (商环)
设$I$是$R$的理想。由陪集$a + I$组成的集合$R/I$，配以加法$(a + I) + (b + I) = (a + b) + I$和乘法@eq:rquo-product，称为$R$模$I$的**商环**，读作“$R$模$I$”。映射$\pi : R \to R/I$，$\pi(a) = a + I$，称为商映射。
:::

::: lean def:rquo-quotient-ring
:::

环公理在$R/I$中成立，因为它们在代表元中成立：例如，$(\bar a \bar b)\bar c = \overline{(ab)c} = \overline{a(bc)} = \bar a(\bar b \bar c)$。$R/I$的零元是$\bar 0 = I$，它的单位元是$\bar 1$。如果$R$是交换环，则$R/I$也是交换环。商映射$\pi$由运算的定义是环同态，并且是满射。它的核是所有$a$满足$a + I = I$的元素，即$I$。因此，每一个理想都是某个环同态的核。结合@thm:rng-kernel-ideal，可得以下事实。

::: proposition prop:rquo-ideals-kernels (理想是核。)
$R$的一个子集是理想，当且仅当它是从$R$到某个环同态的核。
:::

::: lean prop:rquo-ideals-kernels
:::

商环$R/R$是零环，且$R/\{0\}$是$R$的一个复制品。

## 模 n 的整数

对于$R = \mathbb{Z}$和$I = n\mathbb{Z}$与$n \geq 1$，这些类是 Companion Volume on Proofs 中模$n$的剩余类。共有$n$个，其代表元为$0, 1, \dots, n - 1$，运算$\mathbb{Z}/n\mathbb{Z}$是 A3 及第一章中的运算$\mathbb{Z}/n$。因此环$\mathbb{Z}/n$是一个商环。@fig:rquo-cosets-z绘制了$n = 5$的五个类。

::: figure fig:rquo-cosets-z {fig=a4-rquo-cosets-z width=0.95}
从$-7$到$12$的整数，每个按模5的类标记。每条下线对应一个类$r + 5\mathbb{Z}$。五条线覆盖上行，且没有任何整数出现在两条线上。
:::

## 使用代表进行计算

在商域中计算时，我们需要一组代表元，每个类对应一个代表元，并且要能找出任意元素的代表元。对于$\mathbb{Z}/n$，除以$n$的余数同时做到了这两点。对于多项式，带余除法也实现了同样的功能。

::: example ex:rquo-reals-mod-x2 (实系数多项式对$x^2 + 1$取模)
设$R = \mathbb{R}[x]$，$I = (x^2 + 1)$是$x^2 + 1$的倍数所构成的理想。由带余除法（@prop:minp-division），$\mathbb{R}[x]$中每个$f$都等于$q(x^2 + 1) + a + bx$，其中$a$和$b$是一对实数。因此，每个等价类都有唯一一个次数小于 2 的代表元$a + bx$。记$x$所在的类为$\alpha$。那么$\alpha^2 + 1 = \bar 0$，即$\alpha^2 = -1$，而两个类的乘积是
$$ (a + b\alpha)(c + d\alpha) = ac + (ad + bc)\alpha + bd\alpha^2 = (ac - bd) + (ad + bc)\alpha . $$
这是复数$a + bi$与$c + di$的乘积。@sec:rquo-first使这一结果精确。
:::

同样的方法适用于任何次数为$n \geq 1$的多项式$f$，在域$F$上。$F[x]/(f)$类中恰好有一个次数小于$n$的代表元，即除以$f$后的余数。A2 在@prop:quo-polys-mod-p中证明了这一点，其中$F[x]/(f)$是商空间：$1, x, \dots, x^{n - 1}$的类构成一组基。现在，这个商空间也具有乘法结构。

::: example ex:rquo-gaussian-mod-3 (3的高斯整数模数)
设$R = \mathbb{Z}[i]$和$I = (3)$，其倍数为$3(c + di) = 3c + 3di$。因此，$a + bi$和$a' + b'i$属于同一类，当且仅当$3$同时整除$a - a'$和$b - b'$。每一类中有一个代表元$a + bi$，满足$a$且$b$在$\{0, 1, 2\}$中，而$\mathbb{Z}[i]/(3)$有九个元素（@fig:rquo-gaussian-classes）。例如，乘积$(1 + i)(1 + 2i) = -1 + 3i$的代表元是$2$。@sec:rquo-adjoin表明该环是一个域。
:::

::: figure fig:rquo-gaussian-classes {fig=a4-rquo-gaussian-classes width=0.85}
模3的九类$\mathbb{Z}[i]$。阴影方块包含九个代表元$a + bi$，带有$0 \le a, b \le 2$。箭头$3$和$3i$将方块移动到相邻位置，每个方块都包含每一类的一个元素。
:::

## 一侧的理想并不足够

@prop:rquo-well-defined的证明使用了理想两边的性质。一个不是右理想的左理想无法构成环。

::: pitfall pit:rquo-one-sided (左理想不会产生商环)
在$M_2(\mathbb{R})$中，设$L$是第二列为零的矩阵组成的集合。那么$L$是左理想：$X$的第二列为零时，$AX$的第二列也为零。但它不是右理想，且类的乘积没有良好定义。取$L$中的$E = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$，于是$E + L = 0 + L$。取$B = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$，得$EB = B$，它不在$L$中，而$0 \cdot B = 0$。因此$(E + L)(B + L)$将既是$B + L$，又是$0 + L$，而这是两个不同的类。
:::

对于交换环，左理想、右理想和双边理想没有区别，因此不会出现误解。由@prop:rng-matrix-ideals可知，环$M_n(F)$仅有双边理想$\{0\}$和$M_n(F)$，所以它的唯一商环是自身和零环。

::: check chk:rquo-quotients
1. 在$\mathbb{Z}/7$中，先化简再求$\overline{100} \cdot \overline{45}$。
2. 在$\mathbb{R}[x]/(x^2 + 1)$中，将$x^3 + 2x^2 + 3$的类写成$a + b\alpha$。
3. 在$\mathbb{Z}[i]/(3)$中，求$(2 + i)^2$的代表元。
4. 在$\mathbb{Q}$中，集合$2\mathbb{Z}$是一个子群但不是理想。用某一类中的两个代表元说明规则$(a + 2\mathbb{Z})(b + 2\mathbb{Z}) = ab + 2\mathbb{Z}$并非良定义的。
:::
