---
title: 态射与基变换
---

## 分次环的同态

两个变量中三个同次数的形式$F_0, F_1, F_2$定义从直线到平面的映射$(s : t) \mapsto (F_0 : F_1 : F_2)$，定义于它们不全为$0$之处。用环来说，这是一个把次数乘以一个常数的同态$x_i \mapsto F_i$。

::: proposition prop:prj-maps (由同态得到态射) {lean="none: Mathlib has the morphism only for elements of degree one, and not the uniqueness"}
设$\varphi : S_\bullet \to T_\bullet$是环同态，且对所有$n$有$d \ge 1$与$\varphi(S_n) \subseteq T_{dn}$。设$U$为满足$\mathfrak{q} \in \operatorname{Proj} T_\bullet$且$\varphi(S_+) \not\subseteq \mathfrak{q}$的元素的集合。

1. $U$是开集，且恰有一个态射$\psi : U \to \operatorname{Proj} S_\bullet$具有如下性质：对每个正次数的齐次元$f \in S_\bullet$，$\psi^{-1}(D_+(f)) = D_+(\varphi(f))$；在这个集合上，$\psi$由$S_{(f)} \to T_{(\varphi(f))}$、$a/f^m \mapsto \varphi(a)/\varphi(f)^m$给出。
2. 若$d = 1$且$\varphi$是满射，则$U = \operatorname{Proj} T_\bullet$，且$\psi$是闭浸入，像为$V_+(\ker\varphi)$。
:::

::: proof
1. 集合$U$是各$D_+(\varphi(f))$的并。给定的同态与分式映射$S_{(f)} \to S_{(fg)}$相容。因此在$D_+(\varphi(f)) \cap D_+(\varphi(g))$上，对应$f$和$g$的态射一致，并且可以粘合（@prop:lrs-glue-morphisms）。在点上，$\psi$是$\mathfrak{q} \mapsto \varphi^{-1}(\mathfrak{q})$，而这给出了$D_+(f)$的原像。
2. 这里$\varphi(S_+) = T_+$，且作为分次环有$T_\bullet = S_\bullet/\ker\varphi$。其余部分见@eq:prj-ideal-pieces。
:::

::: example ex:prj-projection (线性投影)
对于$0 \le r < n$，包含$A[x_0, \dots, x_r] \to A[x_0, \dots, x_n]$给出了态射
$$ \mathbb{P}^n_A \setminus V_+(x_0, \dots, x_r) \to \mathbb{P}^r_A , \qquad (a_0 : \dots : a_n) \mapsto (a_0 : \dots : a_r) . $$ {#eq:prj-projection}
闭子概形$V_+(x_0, \dots, x_r)$是投影的*中心*。它是$A$上维数为$n - r - 1$的射影空间。当$r = 0$时，目标为$\operatorname{Spec} A$，且态射可以延拓。当$r \ge 1$且$A \ne 0$时，它不能延拓到整个$\mathbb{P}^n_A$。事实上，在$A$的一个剩余域$\kappa$上工作，固定一个坐标在$\kappa$中的中心点。投影在不属于中心的每条过该点的直线上都是常数，但这些直线的值不全相同。若中心是一个点，则不同的直线有不同的值。
:::

集合$U$可以比存在态射的集合更小。对于$k[x, y]$上的$x \mapsto x^2$和$y \mapsto xy$，有$U = D_+(x)$，但态射$(x^2 : xy) = (x : y)$在那里是恒等映射，并可扩展到$\mathbb{P}^1_k$。

## 基变换

环同态$A \to S_0$使$S_\bullet$成为分次$A$-代数。此时每个$S_n$都是$A$-模。环$S_0$可能与$A$不同。

::: proposition prop:prj-base-change (Proj与基变换可交换) {lean="none: the proof is long and is left to a later pass"}
设$S_\bullet$为分次$A$-代数，$A \to B$为环同态。令$S_\bullet \otimes_A B$的$S_n \otimes_A B$位于次数$n$。则
$$ \operatorname{Proj}(S_\bullet \otimes_A B) \cong \operatorname{Proj} S_\bullet \times_{\operatorname{Spec} A} \operatorname{Spec} B , $$ {#eq:prj-base-change}
且对每个正次数的齐次元$f$，$D_+(f \otimes 1)$是$D_+(f)$的原像。
:::

::: proof
设 $T_\bullet = S_\bullet \otimes_A B$。我们有 $T_{f \otimes 1} = S_f \otimes_A B$。张量积保持直和，因此次数为 $0$ 的部分是
$$ T_{(f \otimes 1)} = S_{(f)} \otimes_A B . $$ {#eq:prj-base-change-pieces}
$S_+$中齐次元的像生成理想$T_+$。因此，集合$D_+(f \otimes 1)$覆盖$\operatorname{Proj} T_\bullet$。纤维积被开集$D_+(f) \times_{\operatorname{Spec} A} \operatorname{Spec} B$（@lem:fpr-open）覆盖，它们是环$S_{(f)} \otimes_A B$（@lem:fpr-affine）的谱。同构@eq:prj-base-change-pieces保持分式，因此可以粘合。
:::

特别地，$\operatorname{Proj} S_\bullet$在$\operatorname{Spec} A$的点$\mathfrak{p}$处的纤维是$\operatorname{Proj}(S_\bullet \otimes_A \kappa(\mathfrak{p}))$。对于整系数方程，把系数模$p$约化。

::: example ex:prj-conic (整环上的圆锥曲线)
设$C = \operatorname{Proj} \mathbb{Z}[x, y, z]/(x^2 + y^2 - z^2)$。它在奇素数$p$上的纤维是$\mathbb{F}_p$上的圆锥曲线$x^2 + y^2 = z^2$。代换$u = z - x$，$v = y$，$w = z + x$的行列式为$\pm 2$，它是模$p$的可逆元，而该代换给出$uw = v^2$。因此这条纤维经@eq:prj-weighted同构于$\mathbb{P}^1_{\mathbb{F}_p}$，其中不需要$w$，且它在$\mathbb{F}_p$上有$p + 1$个点。在$2$上，我们有
$$ x^2 + y^2 - z^2 = (x + y + z)^2 \quad \text{in } \mathbb{F}_2[x, y, z] . $$ {#eq:prj-double-line}
这条纤维是二重直线。作为集合，它是$\mathbb{F}_2$上带$3$个点的直线，且每一片都有非零的幂零函数（@fig:prj-conic-over-z）。
:::

::: figure fig:prj-conic-over-z {fig=g13-prj-conic-over-z width=0.95}
圆锥曲线$x^2 + y^2 = z^2$在$\operatorname{Spec}\mathbb{Z}$上。在$3$、$5$和$7$上，纤维是光滑圆锥曲线。在$2$上，它是二重直线，用两笔画出。这些数是在$\mathbb{F}_p$上的点数。
:::

对于非仿射的概形$S$，这里不在$S$上定义Proj。输入应是$S$的仿射开集上的分次代数族，它的语言在第8章介绍。我们已由@eq:fpr-spaces得到$S$上射影空间。

::: check chk:prj-functorial
1. 同态$k[x_0, x_1, x_2] \to k[s, t]$配以$x_0 \mapsto s^2$，$x_1 \mapsto st$，$x_2 \mapsto t^2$对应哪个态射？$U$是什么？像是什么？
2. 描述$\operatorname{Proj}\mathbb{Z}[x, y]/(x^2 - 5y^2)$在$2$、$3$、$5$和$11$处的纤维。
3. 设$S_\bullet = \mathbb{Z}[x, y]/(2x, 2y)$。求$\operatorname{Proj} S_\bullet \to \operatorname{Spec}\mathbb{Z}$的所有纤维。$S_0$是什么？
4. $\mathbb{P}^2_k$从点$(0 : 0 : 1)$出发的投影为什么不能延拓到这一点？
:::
