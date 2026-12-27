---
title: 将李代数看作一个函子
---

G4 表明，李群同态 $F$ 会给出李代数同态 $dF_e$（@thm:lgp-homomorphism）。这里的新内容是：这样的映射的秩处处相同，因此它的核是李群，而双射的同态是同构。

取 $\det \colon U(n) \to U(1)$。它在 $I$ 处的微分是 $\operatorname{tr} \colon \mathfrak{u}(n) \to i\mathbb{R}$。$\det$ 的核是 $SU(n)$，$\operatorname{tr}$ 的核是 $\mathfrak{su}(n)$。这并非偶然。同态在每个点附近的表现，与它在 $e$ 附近的表现相同。

::: proposition prop:gliea-constant-rank (同态的秩处处相同) {lean="none: the proof needs the constant rank theorem for manifolds, which Mathlib does not have"}
设$F \colon G \to H$是李群的同态，且$\varphi = dF_e \colon \mathfrak{g} \to \mathfrak{h}$。

1. $F$在$G$的每一点处的秩为$\varphi$。
2. $F$ 的核是 $G$ 的一个闭嵌入子流形，也是一个李群。它的李代数是 $\ker \varphi$，维数是 $\dim G - \operatorname{rank} \varphi$。
3. 如果$F$是单射的，则$\varphi$是单射的，且$F$是浸入。
:::

::: proof
1. 由$F(gh) = F(g)F(h)$得$F \circ L_g = L_{F(g)} \circ F$。在$e$处的微分满足
$$ dF_g \circ d(L_g)_e = d(L_{F(g)})_e \circ \varphi . $$ {#eq:gliea-equivariant}
平移映射是微分同胚，因此 $dF_g$ 和 $\varphi$ 具有相同的秩 $r$。
2. $K = \ker F$ 是闭集，因为它是单点的原像。设 $k \in K$。由 @thm:sie-rank-theorem 可知，在 $k$ 和 $e \in H$ 处各有一组坐标图，使得 $F$ 在该坐标图下为 $(x^1, \dots, x^m) \mapsto (x^1, \dots, x^r, 0, \dots, 0)$。在这组坐标图中，$K$ 就是使 $x^1, \dots, x^r$ 的取值与在 $k$ 处相同的那部分点集。因此，$K$ 是维数为 $m - r$ 的嵌入子流形。由 @thm:sie-immersed-smooth 可知，$G$ 的乘积与逆运算限制到 $K$ 上后仍是光滑映射。由于 $F$ 在 $K$ 上恒为常数，$T_eK \subseteq \ker \varphi$ 成立，且二者的维数都是 $m - r$。包含映射 $K \to G$ 是同态。因此，$T_eK$ 的括号等于 $\mathfrak{g}$ 的括号。
3. 若$K = \{e\}$，则$m - r = 0$。所以$\varphi$是单射的，且由第1部分可知，每个$dF_g$也是单射的。
:::

$\det \colon GL(n, \mathbb{R}) \to \mathbb{R}^\times$ 的情形再次给出 $SL(n, \mathbb{R})$，而且现在除了 $I$ 之外不需要在任何点计算。

::: corollary cor:gliea-bijective (双射同态) {lean="none: the proof needs the constant rank theorem for manifolds, which Mathlib does not have"}
设$F \colon G \to H$是李群的双射同态，其中$G$的拓扑具有可数基。则$F$是李群的同构。
:::

::: proof
由 @prop:gliea-constant-rank 的第3部分可知，$F$ 是浸入，因此 $\dim G \le \dim H$ 成立。假设 $\dim G < \dim H$ 成立。由于 $G$ 具有可数基，@prop:pou-mini-sard 适用，从而 $F(G)$ 在 $H$ 中的测度为零。但 $F(G) = H$，而一个非空开集的测度不可能为零。因此两群的维数相等，并且每个 $dF_g$ 都可逆。根据反函数定理（@thm:tgt-inverse-function），逆映射在每一点附近都是光滑的。
:::

在 G4 中，每个流形按定义都具有可数基，本书也遵循这一规定。该推论之所以写明这一假设，是因为在那里它确实成立。设 $\mathbb{R}_d$ 是赋予离散拓扑的群 $\mathbb{R}$。如果我们允许它作为维数为 $0$ 的李群，那么恒等映射 $\mathbb{R}_d \to \mathbb{R}$ 就是一个双射的光滑同态，但没有连续的逆映射。许多书允许这种情况，因此需要这个假设。

::: pitfall pit:gliea-same-algebra
如果 $dF_e$ 是同构，$F$ 不一定也是。对于 $\rho \colon SU(2) \to SO(3)$，微分是同构，其核是 $\{I, -I\}$。对于包含映射 $SO(3) \to O(3)$，微分是 $\mathfrak{so}(3)$ 上的恒等映射，但该映射不是满射。$dF_e$ 的核是 $\ker F$ 的李代数，所以 $\ker dF_e = 0$ 只说明 $\ker F$ 是离散的。
:::

## 复合与乘积

对于同态 $F \colon G \to H$ 和 $F' \colon H \to K$，链式法则给出 $d(F' \circ F)_e = dF'_e \circ dF_e$，并且 $G$ 的单位元映到 $\mathfrak{g}$ 的单位元。在范畴的语言中，$G \mapsto \mathfrak{g}$，$F \mapsto dF_e$ 是从李群范畴到实李代数范畴的一个函子。本书其余部分要问的是：我们能往回走多远？哪些子代数来自子群（第三章），哪些代数同态来自群同态（第四章）？

两个李群的乘积 $G \times H$ 以积流形为底，仍是一个李群。它的李代数是 $\mathfrak{g} \oplus \mathfrak{h}$，其乘法为
$$ [(X, A), (Y, B)] = ([X, Y], [A, B]) . $$ {#eq:gliea-product}
确实，投影到$G$和$H$是同态，因此它们保持括号运算，且$T_eG \oplus T_eH$中的向量由其两个投影唯一确定。

::: example ex:gliea-u2 (群 $SU(2) \times U(1)$ 与群 $U(2)$)
映射 $F(A, z) = zA$ 从 $SU(2) \times U(1)$ 到 $U(2)$ 是同态，因为标量与矩阵可交换。它的微分 $(X, is) \mapsto X + isI$ 是同构，因为每个 $Y \in \mathfrak{u}(2)$ 都可以写成 $\big( Y - \frac{\operatorname{tr} Y}{2} I \big) + \frac{\operatorname{tr} Y}{2} I$。核有两个元素，即 $(I, 1)$ 和 $(-I, -1)$。因此这两个群的李代数同构。但这两个群不同构，因为它们的中心不同构：第一个群的中心是 $\{I, -I\} \times U(1)$，有两个连通分支，而第二个群的中心是圆周。@exr:gliea-un-quotient 讨论了 $U(n)$。
:::

::: check chk:gliea-functor
1. 求同态 $\mathbb{R} \to U(1)$、$t \mapsto e^{it}$的核与秩，并验证 @prop:gliea-constant-rank的第2部分。
2. 是否存在从$SU(2)$到维数为2的李群的单射同态？
3. 群 $U(1) \times U(1)$ 的李代数是 $\mathbb{R}^2$。请列举两个具有相同李代数的其他连通李群。
:::
