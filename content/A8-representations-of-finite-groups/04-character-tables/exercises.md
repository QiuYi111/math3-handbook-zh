---
title: 练习
---

::: exercise exr:ctab-klein {level=1}
写出$C_2 \times C_2$的表，并写出@prop:ctab-direct-product。检验行关系和列关系，并把正规子群列为核的交。
:::

::: exercise exr:ctab-centralizers {level=1}
利用@thm:ctab-column-orthogonality，从@fig:ctab-dihedral和@fig:ctab-a4的表中求出$D_5$和$A_4$的中心化子的阶以及类的大小。
:::

::: exercise exr:ctab-s3-last-row {level=1}
这个群$S_3$有三个共轭类，以及线性特征标$1$和$\operatorname{sgn}$。用第4.2节的方法求其字符表的最后一行，不借助表示。
:::

::: exercise exr:ctab-a4-kernels {level=1}
从$A_4$的字符表中找出每个不可约特征标的核、所有正规子群$A_4$、导出子群和中心。
:::

::: exercise exr:ctab-column-proof {level=2}
用另一种方法证明@thm:ctab-column-orthogonality。设$h \in G$属于类$C$，设$\delta_C$是在$C$上取$1$、在其他地方取$0$的函数。

1. 证明$\langle \delta_C, \chi \rangle = |C|\,\overline{\chi(h)}/|G|$。
2. 将$\delta_C$在类函数（@thm:chor-basis）的基$\operatorname{Irr}(G)$下展开，并求其在$g$处的值。
:::

::: exercise exr:ctab-kernel-proof {level=2}
设$\chi$为$\rho$的特征标，且设$Z(\chi) = \{g \in G : |\chi(g)| = \chi(1)\}$。

1. 证明$Z(\chi)$是$g$中使$\rho(g)$为数量矩阵的元素组成的集合，并且它是一个包含$\ker\chi$的正规子群。
2. 证明$Z(\chi)/\ker\chi$是循环群。
3. 求$Z(\psi)$和$\ker\psi$，对应字符$\psi$的度数为$2$的$D_4$，以及$\psi$的度数为$3$的$A_4$。
:::

::: exercise exr:ctab-direct-product-proof {level=2}
证明@prop:ctab-direct-product，不用计数共轭类。说明$\chi \times \psi$是正交归一的，并用@cor:chor-sum-squares说明不存在其他不可约特征标。然后给出$C_2 \times S_3$和$S_3 \times S_3$的不可约特征标的次数。
:::

::: exercise exr:ctab-d5 {level=2}
用@fig:ctab-dihedral中$D_5$的字符表。

1. 用$\varphi^2 = \varphi + 1$验证$\psi_1$和$\psi_2$是正交归一的。
2. 证明$\psi_1^2 = \chi_1 + \chi_2 + \psi_2$。
3. 从字符表中找出$D_5$的所有正规子群。
:::

::: exercise exr:ctab-commuting-proof {level=2}
1. 用Burnside引理（@thm:act-burnside）证明@prop:ctab-commuting-pairs，考虑$G$通过共轭作用在自身上。
2. 设$G$是一个非交换群。证明$G/Z(G)$不是循环群，并且$k \le (|G| + |Z(G)|)/2$，其中$k$是共轭类数。
3. 由此推出：在$G$中随机取两个元素，它们可交换的概率至多为$5/8$，并且$D_4$能达到这个概率。
:::

::: exercise exr:ctab-s4-products {level=2}
在$S_4$中，令$t$为对换类。

1. 用@thm:ctab-class-constants计算$z_tz_t$。
2. 通过数两个对换的乘积来验证结果。
3. $(1\ 2\ 3\ 4)$能用多少种方式写成对换$x$和$3$-轮换$y$的乘积$xy$？用公式计算，并列出这些对。
:::

::: exercise exr:ctab-gl2f3-compute {level=2 compute=true}
把$\mathrm{GL}_2(\mathbb{F}_3)$实现为$48$阶矩阵群，或$\mathbb{F}_3^2$中$8$个非零向量的置换群。计算各共轭类及其元素的阶和类的大小，并运行@alg:ctab-dixon和@alg:ctab-check。找出核中含有$-I$的行，将它们与$S_4$的字符表对照。检查字符表有$8$个类，次数为$1, 1, 2, 2, 2, 3, 3, 4$，并找出$i\sqrt{2}$出现在哪里。
:::

::: exercise exr:ctab-lean-commuting {level=2 lean=true}
Mathlib 证明了@prop:ctab-commuting-pairs等于`card_comm_eq_card_conjClasses_mul_card`。利用它来证明下面的命题。这里`Nat.card (ConjClasses G)`是共轭类数$k$。

```lean
import Mathlib

example (G : Type*) [Group G] [Finite G] :
    Nat.card {p : G × G // Commute p.1 p.2} = Nat.card (ConjClasses G) * Nat.card G := by
  sorry
```
:::

::: lean exr:ctab-lean-commuting
:::

::: exercise exr:ctab-normal-proof {level=3}
设$N$是$G$的正规子群，设$\operatorname{Irr}(G \mid N)$是由满足$N \subseteq \ker\chi$的$\chi \in \operatorname{Irr}(G)$组成的集合。

1. 证明$\sum_{\chi \in \operatorname{Irr}(G \mid N)}\chi(1)^2 = |G : N|$。
2. 证明$\theta_N = \sum_{\chi \in \operatorname{Irr}(G \mid N)}\chi(1)\chi$在$N$上取值$|G : N|$，在$N$以外取值$0$。
3. 再次推出$N = \bigcap_{\chi \in \operatorname{Irr}(G \mid N)}\ker\chi$。
:::

::: exercise exr:ctab-class-constants-proof {level=3}
设$C_1, \dots, C_m$为若干类，不必互异，满足$h_t \in C_t$，且设$g \in G$。设$N(g)$为满足$x_t \in C_t$和$x_1x_2\cdots x_m = g$的元组$(x_1, \dots, x_m)$的个数。

1. 证明：
$$ N(g) = \frac{|C_1|\cdots|C_m|}{|G|}\sum_{\chi \in \operatorname{Irr}(G)}\frac{\chi(h_1)\cdots\chi(h_m)\overline{\chi(g)}}{\chi(1)^{m-1}} . $$
2. 验证情形$m = 1$就是@thm:ctab-column-orthogonality。
3. 在$A_5$中，数三元组$(x, y, w)$的个数：其中$x$的阶为$2$，$y$的阶为$3$，$w$属于$(1\ 2\ 3\ 4\ 5)$所在的类，且$xyw = 1$。
:::

::: exercise exr:ctab-sl2f3 {level=3}
设$G = \mathrm{SL}_2(\mathbb{F}_3)$。

1. 证明$|G| = 24$，$-I$是唯一的阶为$2$的元素，并且通过作用在$\mathbb{F}_3^2$的四条直线上可得$G/\{\pm I\} \cong A_4$。
2. 设 $a = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ 和 $b = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$。证明 $aba^{-1}b^{-1} = -I$。
3. 假设$G$有$7$个共轭类。证明其不可约特征标的次数为$1, 1, 1, 2, 2, 2, 3$。
:::

::: exercise exr:ctab-three-classes {level=3}
设$G$是一个恰有三个共轭类的有限群。

1. 设$c_2$和$c_3$分别为除$\{1\}$外两个类的中心化子的阶。证明$1 = 1/|G| + 1/c_2 + 1/c_3$。
2. 求所有解，使用$c_2, c_3 \le |G|$。
3. 推导出 $G$ 等于 $C_3$ 或 $S_3$。
:::

::: exercise exr:ctab-burnside-method {level=4 source=burnside1911}
Burnside 用类矩阵在$\mathbb{C}$上计算了字符表。设$G = D_4$，其类为$1$、$\{r^2\}$、$\{r, r^3\}$、$\{s, r^2s\}$和$\{rs, r^3s\}$。

1. 计算类$r$和$s$的类矩阵$M_r$和$M_s$。
2. 证明$M_r$的特征值为$2, 2, -2, -2, 0$，因此它不把$\mathbb{C}^5$分解成直线。
3. 用$M_s$分裂它的特征子空间，并恢复$D_4$的字符表。
4. 证明对任意群，都存在组合$\sum_i c_iM_i$，其中复数$c_i$取适当的取值，使它有$r$个不同的特征值。
:::

::: exercise exr:ctab-dixon-mod-p {level=4 source=dixon1967}
手算$A_4$的@alg:ctab-dixon。把它的类编号为$1$、$a$、$b$、$a'$，其中$g = (1\ 2\ 3) \in a$，$(1\ 2)(3\ 4) \in b$，$g^{-1} \in a'$。

1. 证明$e = 6$，并证明$p = 7$是使$p \equiv 1 \pmod 6$和$p^2 > 48$成立的最小素数。
2. 证明$M_a$的行分别为$(0, 1, 0, 0)$、$(0, 0, 0, 4)$、$(0, 3, 0, 0)$、$(4, 0, 4, 0)$。
3. 求$M_a$模$7$的特征值和特征向量。
4. 恢复各次数，并求出模$7$的值，其中$z = 3$是阶为$6$的元素。
5. 用$m_t$的公式，把线性特征标在$g$处的值作为$\mathbb{Z}[\zeta_6]$中的元素求出。
:::
