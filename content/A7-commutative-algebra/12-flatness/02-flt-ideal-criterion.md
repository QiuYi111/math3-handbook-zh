---
title: 理想判据
---

平坦性的定义涉及所有单射映射。只需检验有限生成理想的包含关系$I \subseteq A$。对于理想$I$和模$M$，令
$$ \mu_I : I \otimes_A M \to M, \qquad a \otimes m \mapsto am . $$ {#eq:flt-mu}
它是$I \otimes_A M \to A \otimes_A M$后接同构$A \otimes_A M \cong M$，其像为$IM$。因此$\mu_I$是单射当且仅当$I \otimes_A M \to IM$是同构（@fig:flt-ideal-criterion）。

::: theorem thm:flt-ideal-criterion (理想判据)
对于一个环$A$上的模$M$，下列条件等价。

1. $M$是平的。
2. $\mu_I : I \otimes_A M \to M$对$A$的每一个理想$I$都是单射的。
3. 对$A$的每个有限生成理想$I$，$\mu_I$是单射的。
:::

::: proof
将平坦性用于$I \to A$可得第2条，而第2条蕴涵第3条。

*3 蕴含 2。* 设$z = \sum_i a_i \otimes m_i \in I \otimes_A M$，其中$\mu_I(z) = 0$，并令$I_0$是由有限个$a_i$生成的理想。元素$z_0 = \sum_i a_i \otimes m_i$属于$I_0 \otimes_A M$，且$\mu_{I_0}(z_0) = 0$，因此由第3条得$z_0 = 0$。映射$I_0 \otimes_A M \to I \otimes_A M$把$z_0$映到$z$，所以$z = 0$。

*2 蕴含 1。* 设$M^+ = \operatorname{Hom}_{\mathbb{Z}}(M, \mathbb{Q}/\mathbb{Z})$是特征模（A6，@def:injf-character-module）。由 A6，@prop:injf-lambek，当$M^+$为单射时，$M$是平坦的。由 Baer 判据（A6，@thm:injf-baer），只需把每个$A$-线性映射$f : I \to M^+$延拓到$A$。定义
$$ \chi : I \otimes_A M \to \mathbb{Q}/\mathbb{Z}, \qquad \chi(a \otimes m) = f(a)(m) . $$ {#eq:flt-chi}
右边在 $a$ 和 $m$ 中是可加的，在 $f(ra)(m) = (rf(a))(m) = f(a)(rm)$ 中也是如此，因此由 A6 和 @thm:tnsm-universal 可得 $\chi$。由于 $\mu_I$ 是单射的，$\mu_I^+ : M^+ \to (I \otimes_A M)^+$ 是满射（A6，@prop:injf-character）。因此存在 $\psi \in M^+$ 使得 $\chi = \psi \mu_I$ 成立，即 $f(a)(m) = \psi(am) = (a\psi)(m)$。故对所有 $a \in I$ 都有 $f(a) = a\psi$，且 $r \mapsto r\psi$ 将 $f$ 延拓到 $A$。
:::

::: lean thm:flt-ideal-criterion
:::

::: figure fig:flt-ideal-criterion {fig=a7-flt-ideal-criterion width=0.85}
一个理想的判据。映射$\mu_I$是$I \otimes_A M \to A \otimes_A M$后接一个同构。平坦性使左边核为零。下面情况$A = \mathbb{Z}$、$I = (2)$、$M = \mathbb{Z}/2$：核是整个$I \otimes_A M \cong \mathbb{Z}/2$。
:::

若$A$是主理想整环，且$I = (a)$与$a \ne 0$，则$I \otimes_A M \cong M$由$a \otimes m \mapsto m$得出，且$\mu_I$是乘以$a$。因此$M$是平坦模当且仅当它没有挠结构，即A6，@thm:injf-flat-torsion-free，再次如此。其中一个方向在每个整环上成立。整环上的平坦模没有挠结构，由理想$(a)$可知。反方向可能不成立。

::: example ex:flt-maximal-ideal (一个无挠但不是平坦的模)
设$A = k[x, y]$，$M = \mathfrak{m} = (x, y)$，它是$A$的子模，因而无挠。取$z = x \otimes y - y \otimes x$，$\mathfrak{m} \otimes_A \mathfrak{m}$。则$\mu_{\mathfrak{m}}(z) = xy - yx = 0$。为证$z \ne 0$，用双线性映射$\mathfrak{m} \times \mathfrak{m} \to k$，它把$(f, g)$映到$f_x g_y$，其中$f_x$是$x$在$f$中的系数，$g_y$是$y$在$g$中的系数。当$x$和$y$在$k$上按$0$作用时，它是$A$-双线性的，因为$xf$和$yf$没有线性部分。诱导映射把$z$映到$1 \cdot 1 - 0 \cdot 0 = 1$。因此$\mu_{\mathfrak{m}}$不是单射，所以$\mathfrak{m}$不是平坦的。
:::

在戴德金环上，一个诺特整闭域，其维度至多为$1$（@def:dede-dedekind）时，这两种概念一致。该环不必是主理想环。

::: proposition prop:flt-dedekind (平坦意味着在戴德金环上是挠自由的。)
设$A$是 Dedekind 整环。一个$A$-模$M$是平坦的，当且仅当它除了$0$以外没有挠元素。
:::

::: lean prop:flt-dedekind
:::

证明是@exr:flt-dedekind。局部环$A_{\mathfrak{m}}$是域或离散赋值环（@prop:dede-local），因此是主理想整环。在它们上面，无挠模是平坦的；而平坦性可以在极大理想处检验（@prop:flt-local，其证明不依赖于此处的证明）。特别地，$\mathbb{Z}[\sqrt{-5}]$的每个理想都是平坦的，包括不是自由模的理想$(2, 1 + \sqrt{-5})$。

::: check chk:flt-ideal-criterion
1. 设$A = k[x]/(x^2)$，$M = k = A/(x)$。求$I = (x)$时的$\mu_I$。$M$是平坦的吗？
2. 为什么当$I = 0$和当$I = A$时，$\mu_I$是单射？
3. $\mathbb{Z}[x]$中的理想$(2, x)$是平坦模吗？
:::
