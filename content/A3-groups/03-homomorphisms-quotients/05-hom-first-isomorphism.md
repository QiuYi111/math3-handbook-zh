---
title: 第一个同构定理
---

在@fig:hom-fibres中，约化$\mathbb{Z}/12 \to \mathbb{Z}/4$将它的核的陪集粘合起来，每一个陪集映射到$\mathbb{Z}/4$中的一个元素。因此，核的陪集与像之间存在双射，且该双射保持加法。这对每一个同态都成立，也是本章的主要工具。

## 从商群出发的映射

::: proposition prop:hom-universal (从商群出发的映射)
设$N$是$G$的正规子群，设$\varphi : G \to H$是满足$N \subseteq \ker \varphi$的同态。则存在唯一一个同态$\bar\varphi : G/N \to H$，对所有$a$都有$\bar\varphi(aN) = \varphi(a)$，即满足$\bar\varphi \circ \pi = \varphi$。它的像为$\operatorname{im} \varphi$，它的核为$\{aN : a \in \ker \varphi\}$。
:::

::: proof
若$aN = bN$，则$a^{-1}b \in N \subseteq \ker \varphi$，所以$\varphi(a) = \varphi(b)$由@prop:hom-injective-kernel得出。由@prop:well-defined-quotient-map可知，存在唯一一个函数$\bar\varphi$满足$\bar\varphi(aN) = \varphi(a)$。它是同态：$\bar\varphi((aN)(bN)) = \bar\varphi(abN) = \varphi(ab) = \varphi(a)\varphi(b)$。其值等于$\varphi$的值，且$\bar\varphi(aN) = e$当且仅当$a \in \ker \varphi$。
:::

## 定理

::: theorem thm:hom-first-isomorphism (第一个同构定理)
设$\varphi : G \to H$是一个同态。则
$$ G/\ker \varphi \cong \operatorname{im} \varphi , $$
通过同构 $\bar\varphi(a \ker \varphi) = \varphi(a)$。
:::

::: proof
在@prop:hom-universal中取$N = \ker \varphi$，由@prop:hom-kernel-normal知它是正规子群。映射$\bar\varphi$是一个到$\operatorname{im} \varphi$上的满同态。它的核是$\{aN : a \in N\} = \{N\}$，其中只有$G/N$的单位元，所以由@prop:hom-injective-kernel知$\bar\varphi$是单射。
:::

@fig:hom-first-isomorphism以三角形画出该定理。映射$\varphi$是商映射$\pi$，将每个核的陪集粘合为一个点，然后接续同构$\bar\varphi$。对于有限$G$，该定理包含@eq:hom-count，因为$|G|/|\ker \varphi| = |\operatorname{im} \varphi|$。

::: figure fig:hom-first-isomorphism {fig=a3-hom-first-isomorphism width=0.9}
第一个同构定理。左图：一个同态 $\varphi$ 可分解为商映射 $\pi : G \to G/\ker \varphi$ 后接一个同构 $\bar\varphi$。右图：在 $\det$ 上的 $\mathrm{GL}_n(\mathbb{R})$，其核为 $\mathrm{SL}_n(\mathbb{R})$，像为 $\mathbb{R}^{\times}$。
:::

要证明商群$G/N$与已知群$H$同构，找出从$G$到$H$的满同态，其核为$N$。然后定理便完成了其余部分，我们无需计算陪集。

::: example ex:hom-first-isomorphism (已识别的商群)
1. 映射$x \mapsto (\cos 2\pi x, \sin 2\pi x)$，以复数形式写作$x \mapsto e^{2\pi i x}$，是从$(\mathbb{R}, +)$到单位圆群的同态，单位圆群是绝对值为1的复数在乘法下的集合。它的核是$\mathbb{Z}$。因此$\mathbb{R}/\mathbb{Z}$与单位圆群同构，正如@fig:hom-circle-quotient所示。
2. $\det : \mathrm{GL}_n(\mathbb{R}) \to \mathbb{R}^{\times}$是满射，其核为$\mathrm{SL}_n(\mathbb{R})$，因此$\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R}) \cong \mathbb{R}^{\times}$。两个矩阵属于$\mathrm{SL}_n(\mathbb{R})$的一个陪集，当且仅当它们有相同的行列式。@fig:hom-det-level-sets在对角矩阵上绘制这些陪集。
3. 对于$n \geq 2$，$\operatorname{sgn} : S_n \to \{1, -1\}$是满射，其核为$A_n$，所以$S_n/A_n$的阶为2。
4. 对于阶为$m$的元素$g$，映射$k \mapsto g^k$从$\mathbb{Z}$到$\langle g \rangle$的核是$m\mathbb{Z}$。因此$\langle g \rangle \cong \mathbb{Z}/m$。如果$g$的阶为无穷，核是$\{0\}$，且$\langle g \rangle \cong \mathbb{Z}$。每一个循环群都同构于$\mathbb{Z}$或某个$\mathbb{Z}/m$。
5. 映射 $\mathbb{Z}/12 \to \mathbb{Z}/4$ 是满射，其核为 $\{0, 4, 8\}$，因此 @ex:hom-quotients 的商群同构于 $\mathbb{Z}/4$。
:::

::: figure fig:hom-det-level-sets {fig=a3-hom-det-level-sets width=0.55}
$\mathrm{SL}_2(\mathbb{R})$的陪集与可逆对角矩阵$\operatorname{diag}(a, b)$相交。行列式为$c$的陪集与它们在双曲线$ab = c$上相交。深蓝色的一对是$c = 1$，即$\mathrm{SL}_2(\mathbb{R})$中的对角矩阵。两个点$\operatorname{diag}(2, 1)$和$\operatorname{diag}(1, 2)$位于同一个陪集中。
:::

## 计数同态

该定理限制了有限群之间的同态。如果$\varphi : G \to H$是同态，则$|\operatorname{im} \varphi|$整除$|G|$，因为它等于$[G : \ker \varphi]$，且由拉格朗日定理可知它整除$|H|$。例如，从$S_3$到$\mathbb{Z}/4$的同态，其像的阶为1或2。像的阶为2时，需要核的阶为3，即$A_3$，此时映射被确定：它将$A_3$映射到$0$，并将对换映射到$2$。因此，从$S_3$到$\mathbb{Z}/4$的同态恰好有两个。

::: check chk:hom-first-isomorphism
1. 利用第一个同构定理证明$\mathbb{C}^{\times}/\{z : |z| = 1\}$与乘法下的正实数集同构。
2. 是否存在从$\mathbb{Z}/6$到$S_3$的满同态？
3. 映射$\mathbb{Z} \times \mathbb{Z} \to \mathbb{Z}$、$(a, b) \mapsto a + b$的核是什么？定理给出了什么结果？
:::
