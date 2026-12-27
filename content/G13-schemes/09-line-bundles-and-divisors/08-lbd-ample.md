---
title: 丰富线丛
---

## 取幂之后有足够多的截面

$\mathcal{O}(1)$的截面能区分$\mathbb{P}^n$中的点，而且每个相干层在扭转之后都有足够多的截面（@thm:qcoh-serre）。这两个性质都可以用来定义任意$\mathcal{L}$的这类线丛。本节的主要定理说明，它们在相差$\mathcal{L}$的某次幂的意义下一致。

::: definition def:lbd-ample (非常丰富与丰富) {lean="none: Mathlib has no ample sheaves"}
1. 设$X$是环$A$上的概形。$X$上的可逆层$\mathcal{L}$相对于$A$是**非常丰富的可逆层**，如果存在一个$N \geq 0$和一个相对于$A$的浸入$i : X \to \mathbb{P}^N_A$，满足$\mathcal{L} \cong i^\ast\mathcal{O}(1)$。
2. 设$X$是诺特概形。$X$上的可逆层$\mathcal{L}$是**丰富的可逆层**，如果对$X$上的每个相干层$\mathcal{F}$，都存在一个$n_0$，使得对所有$n \geq n_0$，$\mathcal{F} \otimes \mathcal{L}^n$都是整体生成的。
:::

这些是哈特肖恩的定义。格罗滕迪克允许浸入进入一个准相干层$\mathcal{E}$的丛$\mathbb{P}(\mathcal{E})$。对于准紧致且分离的$X$，如果$X_s$中满足$s \in \Gamma(X, \mathcal{L}^n)$、$n \geq 1$的仿射集覆盖$X$，他就称$\mathcal{L}$是丰富的@grothendieck1961a。Stacks 项目也采用后一种做法，针对准紧致的$X$。在诺特概形上，这种形式的“丰富”与我们的定义等价，下面证明的第一步正是这一等价性的一半。

“非常丰富”依赖于$A$，而“丰富”不依赖。在仿射诺特概形上的层$\mathcal{O}$，每个相干层都是整体生成的，所以$\mathcal{O}$在那里是丰富的。同样，这也适用于此类概形的开子概形$W$，例如去掉原点的平面。$W$上的相干层可由@prop:qcoh-extend-coherent延拓为相干层，且它的截面可以限制。

::: lemma lem:lbd-ample-rules (幂与闭子方案) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
设$X$是诺特的，且$\mathcal{L}$在$X$上可逆。

1. 对于$m \geq 1$，层$\mathcal{L}$是丰富的，当且仅当$\mathcal{L}^m$是丰富的。
2. 若$\mathcal{L}$是丰富的，且$j : Z \to X$是闭子方案，则$j^\ast\mathcal{L}$是丰富的。
:::

::: proof
1. 若$\mathcal{L}$是丰富的，则由定义可知$\mathcal{L}^m$也是丰富的。设$\mathcal{L}^m$是丰富的，$\mathcal{F}$是相干的。对$m$层$\mathcal{F} \otimes \mathcal{L}^r$（其中$0 \leq r < m$）应用关于$\mathcal{L}^m$的定义，并取这些$m$的上界的最大值。每个$n$都等于$qm + r$。
2. 设$\mathcal{G}$在$Z$上是相干的。则$j_\ast\mathcal{G}$是相干的。若$j_\ast\mathcal{G} \otimes \mathcal{L}^n$是整体生成的，则它的拉回$\mathcal{G} \otimes (j^\ast\mathcal{L})^n$也是整体生成的，因为$j^\ast j_\ast\mathcal{G} = \mathcal{G}$。
:::

::: theorem thm:lbd-ample (丰富即某个幂是非常丰富的) {lean="none: the statement uses ample sheaves, which Mathlib does not have"}
设$A$是诺特环，$X$是$A$上的有限型概形，$\mathcal{L}$在$X$上可逆。则$\mathcal{L}$是丰富的，当且仅当对某个$m \geq 1$，$\mathcal{L}^m$相对于$A$是非常丰富的。
:::

::: proof
概形$X$是诺特的（@prop:mph-finite-type-permanence）。

*若$\mathcal{L}^m$非常丰富。* 根据引理，我们可以取$m = 1$。于是$\mathcal{L} = i^\ast\mathcal{O}(1)$，其中$i : X \to W$是到$P = \mathbb{P}^N_A$的开子概形$W$中的闭浸入。设$\mathcal{F}$是$X$上的相干层。层$i_\ast\mathcal{F}$在$W$上是相干的。由@prop:qcoh-extend-coherent，存在$P$上的相干层$\mathcal{G}$，使得$\mathcal{G}|_W \cong i_\ast\mathcal{F}$。由@thm:qcoh-serre，对于$P$本身，层$\mathcal{G}(n)$对所有足够大的$n$都是整体生成的。那么它在$X$上的拉回也是整体生成的，而这个拉回就是$i^\ast i_\ast\mathcal{F} \otimes \mathcal{L}^n = \mathcal{F} \otimes \mathcal{L}^n$。

*若$\mathcal{L}$丰富。第一步：对每个$x \in X$，存在一个$n \geq 1$和一个$s \in \Gamma(X, \mathcal{L}^n)$，使得$X_s$是仿射的且包含$x$。* 设$U$是$x$的一个仿射开邻域，$\mathcal{L}$在它上面有基$e$。设$\mathcal{I}$是以$X \setminus U$为点集的闭子概形的理想层。它是相干的。所以对某个$n \geq 1$，$\mathcal{I} \otimes \mathcal{L}^n$是整体生成的。它在$x$处的茎是$\mathcal{L}^n_x$，因此它有一个整体截面$s$能生成$\mathcal{L}^n_x$。作为$\mathcal{L}^n$的截面，它满足$x \in X_s$。在一点$y \notin U$处有$\mathcal{I}_y \subseteq \mathfrak{m}_y$，所以$s$不能生成$\mathcal{L}^n_y$。因此$X_s \subseteq U$。取$s|_U = ae^n$，我们得到$X_s = D(a)$，这是一个仿射集。

*第二步：浸入。* 空间 $X$ 是拟紧的。因此，有限多个这样的集合 $X_{s_1}, \dots, X_{s_r}$ 覆盖它。把 $s_i$ 换成幂次，这不会改变集合 $X_{s_i}$。于是所有 $s_i$ 都是同一个 $\mathcal{L}^n$ 的截面。环 $B_i = \Gamma(X_{s_i}, \mathcal{O}_X)$ 在 $A$ 上由有限多个元素 $b_{ij}$ 生成。根据 @lem:qcoh-extend，存在一个 $e \geq 1$，使得每个 $b_{ij}s_i^e$ 都是某个截面 $t_{ij} \in \Gamma(X, \mathcal{L}^{ne})$ 的限制，并且对所有 $i$ 和 $j$ 都可以取同一个 $e$，因为更大的 $e$ 也可行。截面 $s_i^e$ 生成 $\mathcal{L}^{ne}$，因此 $s_i^e$ 和 $t_{ij}$ 一起给出一个态射 $\varphi : X \to \mathbb{P}^N_A$（@thm:lbd-maps）。令 $V_i \subseteq \mathbb{P}^N_A$ 为属于 $s_i^e$ 的那个坐标的标准仿射集。于是 $\varphi^{-1}(V_i) = X_{s_i}$。环同态 $\mathcal{O}(V_i) \to B_i$ 的取值为 $t_{ij}/s_i^e = b_{ij}$，因此它是满射。所以对每个 $i$，$X_{s_i} \to V_i$ 都是闭浸入，而 $\varphi$ 是到开集 $V_1 \cup \dots \cup V_r$ 中的闭浸入。因此 $\varphi$ 是浸入，且 $\varphi^\ast\mathcal{O}(1) \cong \mathcal{L}^{ne}$。
:::

在第二步中，像可能遗漏 $\mathbb{P}^N_A$ 中位于 $V_i$ 之外的一部分。所以一般说来，这个浸入不是闭浸入。如果 $X$ 在 $A$ 上是 proper 的，并且有一个丰沛层，那么 $X$ 是拟射影且 proper 的。所以它在 $A$ 上是射影的（@prop:prj-quasi-proper）。

## 哪些线丛是丰沛的

::: example ex:lbd-ample-pn (射影空间与二次曲面)
设 $k$ 是一个域，且 $n \geq 1$。在 $\mathbb{P}^n_k$ 上的层 $\mathcal{O}(d)$ 是丰沛的，当且仅当 $d > 0$。对于 $d > 0$，这就是定理，因为 $\mathcal{O}(1)$ 是非常丰沛的，再加上引理。对于 $d \leq 0$，任何满足 $m \geq 0$ 的层 $\mathcal{O}(-1) \otimes \mathcal{O}(d)^m$ 都不是全局生成的。

在$\mathbb{P}^1_k \times_k \mathbb{P}^1_k$上，带有投影$p$和$q$，设$\mathcal{O}(a, b) = p^\ast\mathcal{O}(a) \otimes q^\ast\mathcal{O}(b)$。层$\mathcal{O}(1, 1)$是通过塞格嵌入（@prop:prj-segre）将$\mathcal{O}(1)$的拉回。因此它是非常 ample 的。层$\mathcal{O}(1, 0) = p^\ast\mathcal{O}(1)$是全局生成的，并给出映射$p$。但它不是 ample：其在$p$的一个纤维$\{x\} \times \mathbb{P}^1_k$上的限制是$\mathcal{O}$，这在$\mathbb{P}^1_k$上不是 ample 的。在@exr:lbd-ample-quadric中可以找到所有 ample 的$\mathcal{O}(a, b)$，如@fig:lbd-ample所示。
:::

::: figure fig:lbd-ample {fig=g13-lbd-ample width=0.8}
把 $\mathbb{P}^1 \times \mathbb{P}^1$ 上的层 $\mathcal{O}(a, b)$ 看作格点上的点 $(a, b)$。丰沛的那些满足 $a, b > 0$，它们构成开象限。其他全局生成的层位于它的边界上。其余的都不是全局生成的。标出的三个层是那个例子中的，其中 $\mathcal{O}(1, 0)$ 给出投影 $p$，$\mathcal{O}(0, 1)$ 给出 $q$。
:::

::: example ex:lbd-ample-elliptic (丰沛，但不是非常丰沛)
设 $k$ 是一个域，且 $\operatorname{char} k \neq 2$，设 $E \subset \mathbb{P}^2_k$ 是三次曲线 $y^2z = x^3 - xz^2$，带有有理点 $Q = (0 : 1 : 0)$。多项式 $x^3 - x$ 没有重因子。所以 $E$ 中由 $z \neq 0$ 给出的那部分是整的且正规的（@exr:mph-normal-double-cover）。在 $Q$ 附近取 $y = 1$。于是 $z(1 + xz) = x^3$，所以 $x$ 生成 $Q$ 处的极大理想，且 $v_Q(z) = 3$。因此 $E$ 是整的且正规的。直线 $z = 0$ 与 $E$ 只交于 $Q$。所以 $\mathcal{O}(1)|_E \cong \mathcal{O}_E(3Q)$，且 $\mathcal{O}_E(Q)$ 是丰沛的。

它不是全局生成的。截面是一个函数 $g$，它在 $Q$ 之外正则，且 $v_Q(g) \geq -1$。所以 $g = a(x) + b(x)y$，其中多项式为 $a$ 和 $b$，这里 $x$ 和 $y$ 是 $z = 1$ 的坐标。它们在 $Q$ 处的阶分别为 $-2$ 和 $-3$。$a(x)$ 和 $b(x)y$ 的阶一为偶数、一为奇数，所以不会抵消。阶数 $-1$ 不会出现。因此 $g$ 是常数，而 $Q$ 是 $\mathcal{O}_E(Q)$ 的基点。特别地，$\mathcal{O}_E(Q)$ 不是非常丰沛的。
:::

::: check chk:lbd-ample
1. 设 $X$ 是某个域上的有限型概形。证明：若 $X$ 是仿射的，则 $\mathcal{O}_X$ 是丰沛的。这时 $\mathcal{O}_X$ 相对于 $k$ 是非常丰沛的吗？
2. 设 $\mathcal{L}$ 是诺特概形上的丰沛线丛，$\mathcal{M}$ 是可逆层。证明：对所有充分大的 $n$，$\mathcal{L}^n \otimes \mathcal{M}$ 都是全局生成的；并由此推出 $\mathcal{M}$ 是两个全局生成的可逆层的商。
3. 在定理的证明中，哪里用到了 $X$ 是 $A$ 上的有限型这一条件？
4. 对于哪些 $d$，$\mathcal{O}(d)$ 在 $\mathbb{P}^0_k$ 上是丰沛的？
:::
