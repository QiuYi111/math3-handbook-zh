---
title: 平方根与单射极限
---

映射定理的证明除蒙特尔定理外还用了两个工具。第一个是无零点函数的平方根，它把单射映射变成一个像避开某个圆盘的映射。第二个用控制映入圆盘的非常数单射映射的极限。

## 平方根

::: proposition prop:rmt-square-root (单射映射的平方根)
设$U$是单连通区域，$f$在$U$上全纯且无零点。则存在$U$上的全纯函数$h$，满足$h^2 = f$。若$f$是单射，则$h$也是单射，且集合$h(U)$与$-h(U)$不相交。
:::

::: proof
根$h$由@cor:cint-log-simply-connected（取$m = 2$）存在。设$f$是单射。若$h(z_1) = h(z_2)$或$h(z_1) = -h(z_2)$，则$f(z_1) = h(z_1)^2 = h(z_2)^2 = f(z_2)$，从而$z_1 = z_2$。在第二种情形下这给出$h(z_1) = -h(z_1)$，于是$h(z_1) = 0$，进而$f(z_1) = 0$，这是排除的。所以$h$是单射的，且$h$的任何值都不等于另一值的相反数。
:::

::: lean prop:rmt-square-root
:::

第二个结论才是有用的。由开映射定理（@thm:argp-open-mapping），集合$h(U)$是开的，所以对每个$a \in U$，它包含圆盘$D(h(a), \rho)$。于是$-h(U)$包含$D(-h(a), \rho)$，而$h(U)$避开这个圆盘。@fig:rmt-square-root画出了形状像字母C的区域的图景。

::: figure fig:rmt-square-root {fig=n5-rmt-square-root width=1}
(a) 区域$U = \{ \frac12 < |z| < 2 , \ |\arg z| < \frac{5\pi}{6} \}$，它不含$0$，以及点$b = 1$。(b) $U$在主平方根下的像$V$，以及$-V$。它们不相交，所以$V$避开了以$-1$为中心、半径为$\rho = 1 - \frac{1}{\sqrt 2}$的圆盘，该圆盘用虚线画出。
:::

## 单射映射的极限

对于一个区域$U$和一个点$a \in U$，设
$$ \mathcal{S}_a = \{ g \in H(U) : g \text{ is injective}, \ g(U) \subseteq \mathbb{D}, \ g(a) = 0 \} . $$ {#eq:rmt-family}
这是映射定理证明所寻找映射的家庭。其成员被$1$所限制，因此根据蒙特尔定理是正规族。下一个定理找出它的极限。

::: theorem thm:rmt-injective-limit (族中的极限) {lean="none: rests on cor:argp-univalent-limits"}
设$U$为一个区域，$a \in U$，且$g_n \in \mathcal{S}_a$在$g$处局部一致收敛。则要么$g \in \mathcal{S}_a$，要么$g$是常数$0$。因此，$\mathcal{S}_a$在$H(U)$中的闭包是$\mathcal{S}_a \cup \{ 0 \}$。
:::

::: proof
极限$g$是全纯的，其中$g(a) = \lim g_n(a) = 0$和$|g| \le 1$在$U$上成立。由@cor:argp-univalent-limits可知，这来自Hurwitz定理，$g$是单射或常数。若为常数，则为常数$g(a) = 0$。若为单射，则不为常数，因此由最大模原理（@thm:cif-maximum-modulus）可知，$|g|$在$U$内无最大值。具有$|g(z)| = 1$的点将给出一个最大值，因此$|g| < 1$在$U$和$g \in \mathcal{S}_a$上成立。
:::

常数$0$是可能的：$g_n(z) = z/n$在$\mathcal{S}_0$内对$U = \mathbb{D}$和$g_n \to 0$成立。为使极限远离$0$，证明将使用在$a$处的导数。若$|g_n'(a)| \ge c > 0$对所有$n$成立，则$|g'(a)| \ge c$由魏尔斯特拉斯定理得出，因此$g$不是常数，且$g \in \mathcal{S}_a$。

::: check chk:rmt-roots
设 $U = \mathbb{C} \setminus (-\infty, 0]$ 和 $f(z) = z$。指出 $f$ 在 $U$ 上的一个平方根 $h$，描述 $h(U)$ 和 $-h(U)$，并给出关于 $-1$ 的最大圆盘，该圆盘被 $h(U)$ 所避开。
:::

