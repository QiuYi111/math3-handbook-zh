---
title: 三维李代数
---

第一章找到了两个维数为$2$的李代数：阿贝尔代数和具有$[x, y] = y$的代数。两者都是可解的。在维数为$3$、定义在$\mathbb{C}$上的情形中，本章的定理按$[L, L]$的维数（@fig:nsol-dim-three）对所有李代数进行分类。在列表中，未给出的基向量的括号运算为$0$，除规则$[u, v] = -[v, u]$外。

::: proposition prop:nsol-dim-three (三维李代数) {lean="none: a classification up to isomorphism; Mathlib has no classification of Lie algebras of dimension three"}
设$L$是$\mathbb{C}$上的$3$维李代数。则$L$恰好同构于下列代数之一，每个代数都带有一组基$x, y, z$。

1. $\dim [L, L] = 0$:阿贝尔代数。
2. $\dim [L, L] = 1$ 和 $[L, L] \subseteq Z(L)$：海森堡代数，带有 $[x, y] = z$。
3. $\dim [L, L] = 1$且$[L, L] \not\subseteq Z(L)$：具有$[x, y] = y$的代数，再加上中心直线$\mathbb{C}z$。
4. $\dim [L, L] = 2$：或者是对某个$\mu \ne 0$满足$[x, y] = y$和$[x, z] = \mu z$的代数$L_\mu$，或者是满足$[x, y] = y$和$[x, z] = y + z$的代数。这里$L_\mu$同构于$L_\nu$当且仅当$\nu = \mu$或$\nu = 1/\mu$。
5. $\dim [L, L] = 3$：代数 $\mathfrak{sl}_2$。
:::

::: figure fig:nsol-dim-three {fig=a9-nsol-dim-three width=0.95}
维度为$3$的$\mathbb{C}$上的李代数，按$[L, L]$的维度$0$、$1$、$2$或$3$分列五列，其中维度$1$的列分为两列。每格给出一组基$x, y, z$的非零括号运算。维度$2$的列包含一族$L_\mu$，每对$\{\mu, 1/\mu\}$对应一个代数，以及具有若尔当块的代数。
:::

::: proof
每一个代数都存在。第一章给出了阿贝尔代数，$\mathfrak{sl}_2$和海森堡代数$\mathfrak{n}_3$。第3项的代数是$E_{11}, E_{12}, E_{33}$在$\mathfrak{gl}_3$中的张成。对于第4项，设$\varphi$为一个可逆的$2 \times 2$矩阵，并在$\mathfrak{gl}_3$中令$x$为块矩阵，其左上角为$\varphi$，其余位置为$0$。那么$[x, E_{13}]$和$[x, E_{23}]$分别是列$\varphi e_1$和$\varphi e_2$放入列$3$的结果。通过$\varphi = \operatorname{diag}(1, \mu)$得到$L_\mu$，通过$\varphi = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$得到最后一个代数。每一个都是$\mathfrak{gl}_3$的子代数，因此满足雅可比恒等式。一个同构映射将$[L, L]$映到$[L, L]$，并将$Z(L)$映到$Z(L)$，因此不同项中的代数不相互同构。

第2项和第3项。设 $[L, L] = \mathbb{C}z$。若 $z$ 是中心元，则把它扩充成一 组基 $x, y, z$。于是 $[x, y] = cz$ 成立，其中 $c \ne 0$，否则所有括号都为零。把 $z$ 换成 $cz$，就得到海森堡代数。若 $[L, L] = \mathbb{C}y$，而 $y$ 不是中心元，则选 $x$，使 $[x, y] \ne 0$ 成立。于是 $[x, y] = ay$ 成立，其中 $a \ne 0$；再把 $x$ 换成 $x/a$，使 $[x, y] = y$ 成立。扩充成一组基 $x, y, w$，满足 $[x, w] = by$ 和 $[y, w] = cy$。于是 $z = w + cx - by$ 满足 $[x, z] = by - by = 0$ 和 $[y, z] = cy + c[y, x] = cy - cy = 0$。因此 $z$ 是中心元。

第4项。设 $D = [L, L]$ 的维数为 $2$。两个维数为 $2$ 的李代数都可解，而 $L/D$ 是阿贝尔的，所以由 @prop:nsol-solvable-closed 知 $L$ 可解。由 @cor:nsol-derived-nilpotent 知，$D$ 是幂零的。满足 $[x, y] = y$ 的代数不是幂零的，因为它的下中心列停留在 $\mathbb{C}y$。所以 $D$ 是阿贝尔的。取 $x \notin D$。于是 $L = \mathbb{C}x + D$，并且 $[L, L]$ 由 $[x, D]$ 和 $[D, D] = 0$ 张成。所以 $\varphi = \operatorname{ad} x|_D$ 把 $D$ 满射到 $D$ 上，且可逆。另取 $x' = sx + d$，满足 $s \ne 0$ 和 $d \in D$，得到 $\operatorname{ad} x'|_D = s\varphi$，因为 $D$ 是阿贝尔的。由约当标准型（A2，第6章），$D$ 的某个基 $y, z$ 使 $\varphi$ 的矩阵为 $\operatorname{diag}(\alpha, \beta)$，或为一个特征值是 $\alpha$ 的单个约当块，其中 $\alpha \ne 0$。把 $x$ 换成 $x/\alpha$，得到 $L_\mu$，其中 $\mu = \beta/\alpha$。在约当块的情形，把 $x$ 换成 $x/\alpha$，把 $z$ 换成 $\alpha z$，就得到最后一个代数。现在设 $\theta \colon L_\mu \to L_\nu$ 是同构。它把 $D$ 满射到 $D$ 上，并把 $x$ 映到某个 $sx + d$，所以 $s\varphi_\nu$ 和 $\varphi_\mu$ 共轭。它们的特征值相同：$\{s, s\nu\} = \{1, \mu\}$。所以 $s = 1$ 与 $\nu = \mu$，或 $s = \mu$ 与 $\nu = 1/\mu$。反过来，在 $L_\mu$ 中，基 $x/\mu, z, y$ 的括号关系与 $L_{1/\mu}$ 相同。约当块在共轭和缩放后仍是约当块，所以最后一个代数不是任何 $L_\mu$。

第5项。设 $[L, L] = L$。则 $L^1 = L$，所以 $L$ 不是幂零的；由 @thm:nsol-engel 知，某个 $x \in L$ 使 $\operatorname{ad} x$ 不是幂零的。每个 $\operatorname{ad} u$ 的迹都是 $0$，因为 $\operatorname{ad}[a, b] = [\operatorname{ad} a, \operatorname{ad} b]$ 的迹为 $0$，而且括号张成 $L$。又 $\operatorname{ad} x(x) = 0$，所以 $\operatorname{ad} x$ 的特征值是 $0, \alpha, \beta$，其中 $\alpha + \beta = 0$。若 $\alpha = 0$，则所有特征值都是 $0$，由凯莱-哈密顿定理知 $\operatorname{ad} x$ 是幂零的。所以 $\alpha \ne 0$，三个特征值 $0, \alpha, -\alpha$ 互不相同。取特征向量 $x, y, z$，满足 $[x, y] = \alpha y$ 和 $[x, z] = -\alpha z$。由雅可比恒等式

$$
[x, [y, z]] = [[x, y], z] + [y, [x, z]] = \alpha[y, z] - \alpha[y, z] = 0,
$$

所以 $[y, z] \in \mathbb{C}x$，即 $\operatorname{ad} x$ 的核。记 $[y, z] = cx$。这里 $c \ne 0$，否则 $[L, L]$ 属于 $y$ 和 $z$ 的张成空间。令 $h = 2x/\alpha$，$e = y$ 和 $f = 2z/(c\alpha)$。则 $[h, e] = 2e$，$[h, f] = -2f$ 和 $[e, f] = 2cx/(c\alpha) = h$，正是 $\mathfrak{sl}_2$ 的括号关系。
:::

所以 $\mathfrak{sl}_2$ 是 $\mathbb{C}$ 上维数为 $3$ 的唯一不可解李代数。

::: example ex:nsol-dim-three-examples (在列表中找出这个代数)
代数 $\mathfrak{b}_2$ $[\mathfrak{b}_2, \mathfrak{b}_2] = \mathbb{C}E_{12}$，而 $E_{12}$ 不是中心元。所以它属于第3项。第3项的证明从 $x = E_{11}$ 和 $y = E_{12}$ 开始。然后 $w = E_{22}$ 满足 $[x, w] = 0$ 和 $[y, w] = E_{12}$，所以 $b = 0$ 和 $c = 1$，中心元是 $z = E_{22} + E_{11}$。
:::

::: check chk:nsol-low-dimension
1. $L_1$ 在 @prop:nsol-dim-three 的哪一项中？在那里，$D$ 上的 $\operatorname{ad} x$ 是什么？
2. 求代数 $L_\mu$ 的 $Z(L)$。
3. 列表中的哪些代数是幂零的？
:::
