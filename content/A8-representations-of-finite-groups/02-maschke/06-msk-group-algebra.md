---
title: 复数域上的群代数
---

兰兰从半单环理论中找到了$\mathbb{C}[G]$的形状：$\mathbb{C}[G] \cong M_{n_1}(\mathbb{C}) \times \dots \times M_{n_r}(\mathbb{C})$，其中$|G| = n_1^2 + \dots + n_r^2$和$r$分别是共轭类的个数（A6，@thm:artw-sum-of-squares）。所以$G$在$\mathbb{C}$上恰有$r$个不可约表示，维数为$n_1, \dots, n_r$。现在我们看到，这些事实也体现在正则表示中，其中$G$通过左乘作用在$\mathbb{C}[G]$上（@def:rgal-regular）。

::: theorem thm:msk-regular (正则表示) {lean="none: the proof needs the decomposition of the regular representation into irreducible ones with their multiplicities, which is long and left to a later pass"}
设$W$是$G$在$\mathbb{C}$上的不可约表示。则$\operatorname{Hom}_G(\mathbb{C}[G], W) \cong W$，所以$W$在$\mathbb{C}[G]$中恰好出现$\dim W$次。因此$G$在等价意义下只有有限多个不可约表示$W_1, \dots, W_r$，并且
$$ \mathbb{C}[G] \cong W_1^{\dim W_1} \oplus \dots \oplus W_r^{\dim W_r}, \qquad |G| = (\dim W_1)^2 + \dots + (\dim W_r)^2 . $$
:::

::: proof
把交织映射$f$映到$f(1) \in W$。由于$f(a) = f(a \cdot 1) = af(1)$，映射$f$由$f(1)$决定。对每个$w \in W$，映射$a \mapsto aw$是$G$-线性的，并把$1$映到$w$。所以$f \mapsto f(1)$是到$W$上的同构，且由@prop:msk-multiplicity-hom得$m_W(\mathbb{C}[G]) = \dim W$。每个不可约表示$W$因此都出现在$\mathbb{C}[G]$中，而它只有有限维$|G|$，所以只有有限多个。数维数就得到平方和。
:::

对于$S_4$，维数为$1, 1, 2, 3, 3$，且$24 = 1 + 1 + 4 + 9 + 9$，如@fig:msk-isotypic所示。对于$S_3$，维数为$1, 1, 2$，且$6 = 1 + 1 + 4$。映射$a \mapsto (\varepsilon(a), \operatorname{sgn}(a), \rho(a))$是A6中的同构$\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$（@prop:artw-cs3）。@fig:msk-regular把它显示为块矩阵。

::: figure fig:msk-regular {fig=a8-msk-regular width=0.95}
$\mathbb{C}[S_3] \cong \mathbb{C} \times \mathbb{C} \times M_2(\mathbb{C})$。$r$、 $s_3$ 和一般元素的像，都是块对角矩阵，各块大小分别为$1$、$1$和$2$。
:::

对以$g$为生成元的循环群$C_N$，$N$个不可约表示都度为$1$，即$g \mapsto \omega^k$，其中$\omega = e^{2\pi i/N}$。在正则表示中，$g$是移位$Se_j = e_{j+1}$，下标模$N$。A2中的傅里叶基$f_k$满足$Sf_k = \omega^{-k}f_k$，所以它把$\mathbb{C}[C_N]$分解为$N$条不变直线。基变换是酉矩阵$U$，满足$U_{jk} = \omega^{jk}/\sqrt{N}$（A2，@prop:cip-dft-unitary），@fig:msk-dft给出了$N = 8$的情形。

::: figure fig:msk-dft {fig=a8-msk-dft width=0.95}
$\mathbb{C}[C_8]$的傅里叶基矩阵$U$。第$j$行、第$k$列的小针指向$\omega^{jk}$的方向，其中$\omega = e^{2\pi i/8}$。
:::

## 傅里叶变换

::: definition def:msk-fourier (有限群上的傅里叶变换)
设$f : G \to \mathbb{C}$。**有限群上的傅里叶变换**$G$将$f$映为矩阵$\hat{f}(\rho) = \sum_{g \in G} f(g)\rho(g)$，该矩阵对应于$G$的每个表示$\rho$。函数$f$的傅里叶变换是列表$\hat{f}(\rho_1), \dots, \hat{f}(\rho_r)$，它遍历$W_i$上的不可约表示$\rho_i$。
:::

::: lean def:msk-fourier
:::

把$f$看成$a = \sum_g f(g)g$在$\mathbb{C}[G]$中，有$\hat{f}(\rho) = \rho(a)$。$\mathbb{C}[G]$中的乘法是卷积$(f * h)(g) = \sum_{xy = g} f(x)h(y)$，所以$\widehat{f * h}(\rho) = \hat{f}(\rho)\hat{h}(\rho)$。傅里叶变换是代数的同构$\mathbb{C}[G] \to \prod_i \operatorname{End}(W_i)$。它是单射：如果对每个$i$都有$\rho_i(a) = 0$，那么$a$在$\mathbb{C}[G]$上作为$0$作用，由@thm:msk-regular得到，所以$a = a \cdot 1 = 0$。两边维数都是$|G|$。对于$C_N$和表示$g \mapsto \omega^{-k}$，$\hat{f}$就是$\sqrt{N}X_k$，其中$X$是A2中的离散傅里叶变换（@def:cip-dft）。第3.5节用公式给出傅里叶变换的逆。

::: check chk:msk-group-algebra
1. 为什么阶为$6$的群没有度数为$3$的不可约表示？
2. 一个阶为$8$的群恰好有$4$个次数为$1$的表示。其他次数是多少？
3. 设$f(1) = 1$，且对$g \neq 1$有$f(g) = 0$。求$\hat{f}(\rho)$。
:::
