---
title: 练习
---

::: exercise exr:svk-reduce-words {level=1}
化简自由群$F_2$（由$a$和$b$生成）中的三个词$a b b^{-1} a^{-1} b a$、$a b a^{-1} a b^{-1} b a^{-1}$和$b^{-1} a a^{-1} b a b a^{-1} b^{-1}$。在满足$a \mapsto (1, 0)$和$b \mapsto (0, 1)$的同态$F_2 \to \mathbb{Z}^2$下，哪些约化词映到$0$？其中哪些在$F_2$中等于$1$？
:::

::: exercise exr:svk-theta {level=1}
设$\Theta$是 theta 图，有两个顶点$p$和$q$，三条边$e_1$、$e_2$、$e_3$，均从$p$到$q$。取极大树$T = e_1$，把@thm:svk-graph-free中的回路$\gamma_{e_2}$和$\gamma_{e_3}$写成沿边的路径。证明$\pi_1(\Theta, p) \cong F_2$。这个群中哪个元素是沿$e_2$去、沿$e_3$回的回路所在的同伦类？
:::

::: exercise exr:svk-cube-rank {level=1}
设$X$是由立方体的棱构成的图，有$8$个顶点和$12$条边。求$X$的一棵极大树，并列出树外的边。$\pi_1(X)$的秩是多少？用$E - V + 1$验证答案。
:::

::: exercise exr:svk-lean-commutator {level=1 lean=true}
在 Lean 中证明：两个字母的自由群的两个生成元的换位子不是$1$。在 Mathlib 中，`FreeGroup (Fin 2)`是字母$0$和$1$上的自由群，`of i`是字母$i$。该群中的相等关系是可判定的，依据是`FreeGroup.toWord`的约化词。

```lean
import Mathlib.GroupTheory.FreeGroup.Reduce

open FreeGroup

example : (of 0 * of 1 * (of 0)⁻¹ * (of 1)⁻¹ : FreeGroup (Fin 2)) ≠ 1 := by
  sorry
```
:::

::: exercise exr:svk-pseudo-projective {level=2}
设 $n \ge 2$，设 $X_n$是盘 $D^2$沿每个点 $z$在 $S^1$上被粘合到 $e^{2 \pi i / n} z$所得的商空间。证明 $X_n$同胚于将一个盘沿 $z \mapsto z^n$附着在圆周上的空间，并且 $\pi_1(X_n) \cong \mathbb{Z}/n$。由此得出，对不同的 $n$，空间 $X_n$具有不同的同伦类型。哪一个 $X_n$是射影平面？
:::

::: exercise exr:svk-sphere-wedge-circle {level=2}
求$S^2 \vee S^1$和$S^1 \vee S^2 \vee \mathbb{R}P^2$的基本群，并验证@prop:svk-wedge的假设。第二个群是阿贝尔群吗？
:::

::: exercise exr:svk-two-lines {level=2}
设 $X$ 为 $\mathbb{R}^3$ 去掉两条过原点的不同直线所得的空间。证明 $X$ 可以形变收缩到去掉四个点的单位球面上，并且 $\pi_1(X) \cong F_3$。当这两条直线平行时，这个群是什么？
:::

::: exercise exr:svk-dihedral-index-two {level=2}
在无限二面体群 $\mathbb{Z}/2 \ast \mathbb{Z}/2 = \langle s, t \mid s^2, t^2 \rangle$ 中，证明其约化词长度为偶数的元素构成指数为 $2$ 的子群。证明这个子群由 $s t$ 生成，并且同构于 $\mathbb{Z}$。使用 @ex:svk-infinite-dihedral。
:::

::: exercise exr:svk-rp2-wedge {level=2}
求 $\mathbb{R}P^2 \vee \mathbb{R}P^2$ 的基本群，并验证 @prop:svk-wedge 的假设。证明这个群是无限群，尽管每个 $\mathbb{R}P^2$ 的群阶都是 $2$，并找出一个无限阶元素。
:::

::: exercise exr:svk-abelianize-compute {level=2 compute=true}
使用 Go 包 `freegroup` 中的函数 `Reduce` 和 `Abelianize`。化简 @exr:svk-reduce-words 中的词。然后计算群 $\langle a, b \mid a^3 b^{-2} \rangle$、$\langle a, b \mid a^2 b^2 \rangle$、$\langle a, b, c \mid a^2 b^4 c^6 \rangle$、$\langle a, b \mid a b a^{-1} b^{-2} \rangle$ 和 $\langle a, b, c \mid a b a^{-1} b^{-1}, a^2 c^{-3} \rangle$ 的阿贝尔化。手动检查前两个结果。
:::

::: exercise exr:svk-klein-mobius {level=2}
证明代换 $x = a b$、$y = b^{-1}$ 给出从 $\langle a, b \mid a b a b^{-1} \rangle$ 到 $\langle x, y \mid x^2 y^2 \rangle$ 的同构。因此，克莱因瓶 $K$ 与 @prop:svk-surfaces 的曲面 $N_2$ 有同构的基本群。（求出逆代换，并在两个方向上使用 @thm:pres-dyck。）
:::

::: exercise exr:svk-arcs-circle {level=2}
用开弧 $U = S^1 \setminus \{ -1 \}$ 和 $V = S^1 \setminus \{ 1 \}$ 覆盖 $S^1$，取基点 $i$。证明映射 $\pi_1(U) \ast \pi_1(V) \to \pi_1(S^1)$ 不是满射。找出 @thm:svk-van-kampen 的证明中失效的一步，并说明为什么绕一圈的闭路不能写成 $U$ 中与 $V$ 中（基点均为 $i$）的闭路之积。
:::

::: exercise exr:svk-universal-proof {level=3}
证明 @thm:svk-free-product-universal。通过 @prop:svk-reduced-words 的作用或对词长归纳，说明约化词上的公式 $\varphi$ 是同态。证明它是唯一延拓映射 $\varphi_\alpha$ 的同态。
:::

::: exercise exr:svk-tree-contractible {level=3}
证明每棵树 $T$ 都是可缩的，不论边的个数是有限还是无限。固定一个顶点 $x_0$，令 $d(v)$ 为从 $x_0$ 走到顶点 $v$ 的路径所需的最少边数。证明每条边连接两个顶点 $v$ 和 $w$，且满足 $d(w) = d(v) + 1$；又证明每个顶点 $v \neq x_0$ 恰好在一条边 $e_v$ 上，这条边通向离 $x_0$ 更近的顶点。利用这一事实：长度为正的闭路若从不沿最后一条边往回走，则包含一条经过互不相同各边的闭路。在时间区间 $[2^{-n-1}, 2^{-n}]$ 内，把每条满足 $d(v) = n + 1$ 的边 $e_v$ 滑向下端点。证明这给出 $T$ 的一个收缩，且 @lem:htpy-quotient-product。
:::

::: exercise exr:svk-genus-onto-free {level=3}
设 $g \ge 2$。证明由 $a_1 \mapsto a$、$a_2 \mapsto b$ 以及所有其他生成元 $\mapsto 1$ 确定的同态，是从 $M_g$ 的群到自由群 $F_2$ 的良定义满同态。由此推出 $M_g$ 的群不是阿贝尔群。找出一个诱导该同态的映射 $M_g \to S^1 \vee S^1$。
:::

::: exercise exr:svk-torus-knot {level=3}
设 $p, q \ge 1$ 互素，设 $k_{p, q}$ 为 $S^3$ 中的曲线 $\theta \mapsto (e^{i p \theta}, e^{i q \theta}) / \sqrt{2}$。仿照 @prop:svk-trefoil 的证明，证明 $S^3 \setminus k_{p, q}$ 的群为 $\langle x, y \mid x^p = y^q \rangle$。证明当 $p = 1$ 时该群为 $\mathbb{Z}$，而当 $p, q \ge 2$ 时该群非阿贝尔。
:::

::: exercise exr:svk-seifert {level=4 source=seifert1931}
Seifert 通过沿边界粘合简单块构造了 $3$ 维空间，并计算了它们的群。设 $p \ge 0$ 和 $q$ 为互素整数。沿边界环面用同胚 $h$ 粘合两个实心环面 $S^1 \times D^2$。设 $h$ 把第二个实心环面上的圆周 $\{ 1 \} \times S^1$ 映到第一个实心环面上一条绕 $S^1 \times \{ 1 \}$ $p$ 次、绕 $\{ 1 \} \times S^1$ $q$ 次的曲线。证明所得空间的群为 $\mathbb{Z}/p$，其中 $\mathbb{Z}/0 = \mathbb{Z}$。把 $S^3$ 看成如 @prop:svk-trefoil 中的两个实心环面时，$p$ 取何值可得到它的群？（先把第二个实心环面作为一个圆盘粘上，再粘上一个球。）
:::

::: exercise exr:svk-van-kampen {level=4 source=vankampen1933}
范坎彭也研究了交集不连通的覆盖。设 $X = U \cup V$，其中 $U$ 与 $V$ 开且道路连通，并且 $U \cap V$ 恰有两个道路连通分支 $A$ 和 $B$。设 $a \in A$、$b \in B$，令 $\gamma$ 为先在 $U$ 中从 $a$ 到 $b$ 的路径，再接上 $V$ 中从 $b$ 到 $a$ 的路径。证明 $\pi_1(X, a)$ 由 $[\gamma]$ 以及 $\pi_1(U, a)$ 和 $\pi_1(V, a)$ 的像生成。把这个结论用于环面：环面被两个开环带覆盖，它们的交集是两个开环带。若 $U$ 与 $V$ 单连通，证明 $\pi_1(X, a)$ 是循环群。
:::
