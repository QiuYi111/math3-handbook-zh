---
title: 练习
---

::: exercise exr:indr-c3-trivial {level=1}
用类公式计算$\operatorname{Ind}_{C_3}^{S_3}1$，将其分解，并与@fig:indr-reciprocity比较。
:::

::: exercise exr:indr-regular {level=1}
证明$\operatorname{Ind}_1^G 1$是正则特征，并用互反性证明每个$\chi \in \operatorname{Irr}(G)$在其中出现$\chi(1)$次。
:::

::: exercise exr:indr-s4-d4 {level=1}
设$D_4 = \langle r, s \rangle \le S_4$，其中$r = (1\ 2\ 3\ 4)$，$s = (1\ 3)$。在类$1$、$r^2$、$\{r, r^3\}$、$\{(1\ 3), (2\ 4)\}$、$\{(1\ 2)(3\ 4), (1\ 4)(2\ 3)\}$上，除$1$外，其特征为$\lambda_1 = 1, 1, 1, -1, -1$、$\lambda_2 = 1, 1, -1, 1, -1$、$\lambda_3 = 1, 1, -1, -1, 1$和$\rho = 2, -2, 0, 0, 0$。将$S_4$的五个不可约特征限制到$D_4$，并求$D_4$的五个特征的诱导特征。
:::

::: exercise exr:indr-gl2-lines {level=1}
设 $q = 2$。证明 $\mathrm{GL}_2(\mathbb{F}_2)$ 作用于 $3$ 条 $\mathbb{F}_2^2$ 的直线之上，因此它是 $S_3$，且 $\pi - 1$ 是平面的特征。
:::

::: exercise exr:indr-transitivity-modules {level=2}
设$K \le H \le G$，并设$W$是$\mathbb{C}[K]$-模。构造$\mathbb{C}[G]$-模之间的同构$\mathbb{C}[G] \otimes_{\mathbb{C}[H]}(\mathbb{C}[H] \otimes_{\mathbb{C}[K]} W) \cong \mathbb{C}[G] \otimes_{\mathbb{C}[K]} W$。
:::

::: exercise exr:indr-push-pull-modules {level=2}
设$W$是$H$的表示，$V$是$G$的表示。证明$g \otimes (w \otimes v) \mapsto (g \otimes w) \otimes gv$给出同构$\operatorname{Ind}(W \otimes \operatorname{Res}V) \cong \operatorname{Ind}W \otimes V$。
:::

::: exercise exr:indr-rank-reciprocity {level=2}
设$G$可迁地作用在$X$和$Y$上，置换特征为$\pi_X$和$\pi_Y$，并设$H$是$X$中一点的稳定子。证明$\langle \pi_X, \pi_Y \rangle$等于$G$在$X \times Y$上的轨道数，也等于$H$在$Y$上的轨道数。对$S_4$在点集和边集上的作用计算该数。
:::

::: exercise exr:indr-dihedral {level=2}
设$n$为偶数。求$D_n$的四个线性特征标，并证明对$k = 1, \dots, n/2 - 1$，$\operatorname{Ind}\lambda_k$互不相同且不可约。证明这些就是$D_n$的全部不可约特征标。
:::

::: exercise exr:indr-affine-p {level=2}
设$p$为素数，$F$是由$\mathbb{Z}/p$上满足$a \ne 0$的映射$x \mapsto ax + b$构成的群。求其共轭类，并证明其不可约特征标为$p - 1$个线性特征标及一个次数为$p - 1$的特征标，后者由平移诱导而来。
:::

::: exercise exr:indr-q8 {level=2}
构造$Q_8$的特征标表。从$Q_8/\{\pm 1\}$得到四个线性特征标，并诱导$\langle i \rangle$的一个忠实线性特征标。
:::

::: exercise exr:indr-compute {level=2 compute=true}
把$S_5$看作$\{1, \dots, 5\}$的置换，并考察它在$10$个$\{i, j\}$上的作用。用`induce.PermRank`求置换特征和秩。将其分解为$1$、点的特征$\chi_4 = \pi - 1$以及另一个不可约特征$\chi_5$，并验证$\chi_5$的范数为$1$。对$A_5$在其$6$个$5$阶子群上的共轭作用做同样的事，并验证秩为$2$。
:::

::: exercise exr:indr-lean-char-tensor {level=2 lean=true}
Mathlib 把表示$\rho$和$\sigma$的张量积写作`ρ.tprod σ`。证明其特征标是两特征标之积；@prop:indr-push-pull用`Representation.char_tensor`正是利用了这一点。

```lean
import Mathlib.RepresentationTheory.Character

example {k G V W : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [AddCommGroup W] [Module k W] [FiniteDimensional k V] [FiniteDimensional k W]
    (ρ : Representation k G V) (σ : Representation k G W) (g : G) :
    (ρ.tprod σ).character g = ρ.character g * σ.character g := by
  sorry
```
:::

::: lean exr:indr-lean-char-tensor
:::

::: exercise exr:indr-doubly-transitive-commutant {level=3}
设$G$可迁地作用在$X$上，秩为$r$。证明$\mathbb{C}X$上满足$T_{gx, gy} = T_{x, y}$的矩阵$T$恰好是与$G$作用交换的矩阵，且它们构成维数为$r$的空间。由@prop:chor-hom-dim推出@prop:indr-rank。
:::

::: exercise exr:indr-artin-span {level=3}
不使用 Artin 定理，证明：对循环子群$A$和线性特征标$\lambda$，$\operatorname{Ind}_A^G\lambda$张成$\mathbb{C}$上的$G$类函数空间。对一个与所有这些特征标正交的类函数使用互反性。
:::

::: exercise exr:indr-function-character {level=3}
直接计算@prop:indr-function-model的函数模型$F$的特征标。利用支集在$Hg_i^{-1}$上的函数构成的子空间$F_i$，并在$g$把$F_i$映到自身时，求$g$在$F_i$上的迹。
:::

::: exercise exr:indr-normal-restriction {level=3}
设$H$在$G$中正规，且$\psi \in \operatorname{Irr}(H)$。对$g \in G$，定义$\psi^g(h) = \psi(g^{-1}hg)$。证明在陪集代表元求和的意义下$\operatorname{Res}\operatorname{Ind}\psi = \sum_i \psi^{g_i}$，并证明$\operatorname{Ind}\psi$不可约当且仅当对每个$g \notin H$都有$\psi^g \ne \psi$。用$D_n$和$F_{20}$检验。
:::

::: exercise exr:indr-brauer-reduction {level=4 source=brauer1947}
设$V$是由虚特征标$\operatorname{Ind}_E^G\varphi$的整数线性组合构成的集合，其中$E$是初等群，且$\varphi \in R(E)$。

1. 证明$V$是环$R(G)$的理想。
2. 证明 $|G| \cdot 1 \in V$。
3. 假设对于每个整除$|G|$的素数$p$，存在一个与$p$互素的整数$m_p$，满足$m_p \cdot 1 \in V$。证明$V = R(G)$。
4. 初等群的每个不可约特征标都由某个子群的线性特征标诱导而来 [@serre1977, 第8.5节]。由第3部分推出@thm:indr-brauer。
:::

::: exercise exr:indr-frobenius-1898 {level=4 source=frobenius1898}
Frobenius 依据@def:indr-induced-character的公式定义了$\operatorname{Ind}\psi$，不涉及模。

1. 由互反性证明：当$\psi$是特征标时，$\operatorname{Ind}\psi$也是特征标。
2. 证明：对$\chi \in \operatorname{Irr}(G)$，$\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = [G : H]$当且仅当$\chi$在$H$外为$0$。
3. 找出一个$\chi$用于$A_4 \le S_4$。
:::
