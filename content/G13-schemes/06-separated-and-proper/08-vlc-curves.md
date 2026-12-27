---
title: 曲线没有洞
---

## 从局部环到一个邻域

设 $C$ 为去掉一个点的正规曲线，设 $X$ 为恰当的。从该曲线到 $X$ 的态射是一个移动点。缺失点处的局部环是离散赋值环。因此，该准则在那里给出一个极限（@fig:vlc-extend）。

::: figure fig:vlc-extend {fig=g13-vlc-extend width=0.95}
一个从不含点 $c$ 的曲线 $C$ 到恰当概形 $X$ 的态射 $u$。赋值准则说明 $c$ 的像作为 $\operatorname{Spec}\mathcal{O}_{C,c}$ 上的提升存在。由 @lem:vlc-spread 可知，该提升在 $c$ 的邻域 $V$ 上有定义。图中显示的是实曲线。图中没有显示一般点，在该点处 $u$ 与提升一致。
:::

该准则只给出从 $\operatorname{Spec}\mathcal{O}_{C,c}$ 出发的态射。该概形比 $c$ 的每个邻域都小。有限型条件使我们能够离开它。

::: lemma lem:vlc-spread (从局部环出发展开) {lean="none: the proof is long and is left to a later pass"}
设 $C$ 和 $X$ 是 $S$ 上的概形，其中 $C$ 是整的，$X$ 是 $S$ 上局部有限型的。设 $c \in C$，且设 $h : \operatorname{Spec}\mathcal{O}_{C,c} \to X$ 是 $S$-态射。则存在包含 $c$ 的开邻域 $V$，以及一个 $S$-态射 $v : V \to X$，使其与 $\operatorname{Spec}\mathcal{O}_{C,c} \to V$ 复合后得到 $h$。
:::

::: proof
设 $x$ 是闭点在 $h$ 下的像，设 $s$ 是 $c$ 和 $x$ 在 $S$ 中的公共像。选取 $s$ 的仿射开邻域 $\operatorname{Spec} D$，$x$ 的仿射开邻域 $\operatorname{Spec} B$，以及 $c$ 的仿射开邻域 $\operatorname{Spec} A$，后两个邻域都在 $\operatorname{Spec} D$ 上。包含闭点的 $\operatorname{Spec}\mathcal{O}_{C,c}$ 的开子集就是整个空间。因此 $h$ 由 $D$-代数的同态 $\varphi : B \to \mathcal{O}_{C,c}$ 给出。由 @def:mph-finite-type 可写 $B = D[b_1, \dots, b_m]$。环 $A$ 是整环，且 $\mathcal{O}_{C,c}$ 是它在素理想 $\mathfrak{p}$ 处的局部化。因此存在 $a_1, \dots, a_m \in A$ 和 $g \in A \setminus \mathfrak{p}$，使得 $\varphi(b_i) = a_i/g$。于是
$$ \varphi(B) \subseteq A_g \subseteq \mathcal{O}_{C,c} . $$ {#eq:vlc-spread}
设 $V = \operatorname{Spec} A_g$，设 $v$ 是 $\varphi : B \to A_g$ 的态射。
:::

## 在缺失点上的扩展

域 $k$ 上的*正规曲线*是指 $k$ 上整的、正规的、分离的、有限型的且维数为 $1$ 的概形。

::: theorem thm:vlc-extend (从正常曲线出发的态射扩展) {lean="none: the proof is long and is left to a later pass"}
设 $C$ 是域 $k$ 上的正规曲线，设 $U$ 是 $C$ 的非空开子概形，设 $X$ 在 $k$ 上是恰当的。则每个 $k$-态射 $u : U \to X$ 都恰好延拓为一个 $k$-态射 $C \to X$。
:::

::: proof
*唯一性。* 开集 $U$ 在 $C$ 中稠密，概形 $C$ 是约化的，且 $X$ 是分离的。因此 @prop:vlc-agree 的第 1 部分适用。

*在每个缺失点处的提升。* 设 $K$ 为 $C$ 的函数域，且设 $c \in C \setminus U$。则 $c$ 不是一般点。环 $O = \mathcal{O}_{C,c}$ 是诺特的、整闭的整环，其分式域为 $K$，且它不是域。由 @prop:mph-dimension 知其维数至多为 $1$，因此它是 $1$。由 @thm:dede-dvr 知 $O$ 是离散赋值环。$u$ 到一般点上的限制是一个态射 $a : \operatorname{Spec} K \to X$。结合 $\operatorname{Spec} O \to C \to \operatorname{Spec} k$，它构成 $X \to \operatorname{Spec} k$ 的赋值图示。设 $h_c : \operatorname{Spec} O \to X$ 是其从 @thm:vlc-proper 出发的提升。由 @lem:vlc-spread 知，它延拓为 $c$ 的邻域 $V_c$ 上的 $k$-态射 $v_c : V_c \to X$。

*粘合。* 态射 $u$ 和 $v_c$ 在一般点处都给出 $a$。每个交 $U \cap V_c$ 或 $V_c \cap V_{c'}$ 都是具有相同一般点的整概形。由 @prop:vlc-agree 的第 2 部分可知，这些态射在那里一致。因此它们粘合成一个态射 $C \to X$。
:::

该证明没有用到 $C$ 是分离的。对于具有两个原点的仿射直线，这两个原点都是去掉它们后那条直线的缺失点，并且都得到同一个像。由准则中的唯一性，到分离概形的态射无法区分这两个原点。

该定理推广了 @prop:cdiv-extend。那里 $k$ 是代数闭的，曲线是光滑且拟射影的，目标是射影的。那里的证明要除以一致化元的最低次幂。我们在 @ex:vlc-projective-space 中做了同样的事，而现在判据取代了坐标。

::: example ex:vlc-extend-fails (每个假设都是必需的。)
1. *目标不是恰当的。* 从 $\mathbb{A}^1_k \setminus \{0\}$ 到 $\mathbb{A}^1_k$ 的态射 $1/t$ 不能延拓到 $\mathbb{A}^1_k$。作为到 $\mathbb{P}^1_k$ 的态射，它可以延拓，在 $0$ 处取值为 $\infty$。
2. *曲线不是正规的。* 设 $2 \ne 0$ 在 $k$ 中成立，设 $C$ 为带有结点 $o = (0, 0)$ 的曲线 $y^2 = x^2(x + 1)$。在 $U = C \setminus \{o\}$ 上取 $u = y/x$，把它看作到 $\mathbb{P}^1_k$ 的态射。态射 $n : \mathbb{A}^1_k \to C$，$s \mapsto (s^2 - 1, s(s^2 - 1))$，对 $s \ne \pm 1$ 满足 $u(n(s)) = s$。若 $u$ 延拓到 $w : C \to \mathbb{P}^1_k$，则由 @prop:vlc-agree 知 $w \circ n$ 是 $\mathbb{A}^1_k$ 的包含。但 $n(1) = n(-1) = o$，矛盾。结点处的两条分支有两个极限。
3. *维数是 $2$。* 从去掉原点的平面到 $\mathbb{P}^1_k$ 的态射 $(x : y)$ 不能延拓（@exr:vlc-plane）。原点处的局部环是正规的，但它不是赋值环。
:::

## 整点与有理点

在定理的证明中，我们只用域 $k$ 来得到离散赋值环。Dedekind 整环的素理想也能给出离散赋值环。

::: proposition prop:vlc-dedekind (有理点是整点) {lean="none: the proof is long and is left to a later pass"}
设 $A$ 为 Dedekind 整环，其分式域为 $K$，设 $X$ 在 $\operatorname{Spec} A$ 上是恰当的。则 $X$ 上取值为 $K$ 的每个点，都在 $\operatorname{Spec} A$ 上延拓为惟一的取值为 $A$ 的点：
$$ X(A) = X(K) . $$ {#eq:vlc-dedekind}
:::

::: proof
若 $A = K$，则无需证明。设 $A \ne K$ 和 $C = \operatorname{Spec} A$。概形 $C$ 是整的。由 @prop:dede-local 可知，它在非零素理想处的局部环是离散赋值环。因此，对每个闭点，该准则给出一个提升；并且利用 @lem:vlc-spread 和 $S = \operatorname{Spec} A$，可把提升延拓到邻域上。这些邻域覆盖 $C$。这些态射在一般点处一致，因此可以粘合，并且结果唯一，这些都由 @prop:vlc-agree 保证。
:::

对 $A = \mathbb{Z}$，这说明 $X(\mathbb{Z}) = X(\mathbb{Q})$。因此，由 $X(\mathbb{Q}) = X(\mathbb{Z}) \to X(\mathbb{F}_p)$，$\mathbb{Z}$ 上恰当概形的每个有理点都在每个素数 $p$ 处有模约化。@fig:vlc-reduction 把 $\mathbb{P}^1$ 的一个有理点显示为一条穿过各纤维的路径。对 $\mathbb{A}^1_{\mathbb{Z}}$，这两个集合是 $\mathbb{Z}$ 和 $\mathbb{Q}$。分母中的素数是洞，路径在那里离开仿射直线。

::: figure fig:vlc-reduction {fig=g13-vlc-reduction width=0.95}
点 $(2/3 : 4/5) = (5 : 6)$ 属于 $\mathbb{P}^1(\mathbb{Q})$，它在各素数处归约到 $13$。每一列显示 $\mathbb{P}^1(\mathbb{F}_p)$ 的 $p + 1$ 个点，其中坐标 $u = b/a$ 是 $(a : b)$ 的坐标，$\infty$ 在最上方。标出的点是这些归约。路径只在 $p = 5$ 处取 $\infty$。两列之间的线只是帮助眼睛看，因为 $\operatorname{Spec}\mathbb{Z}$ 在各素数之间没有点。
:::

## 添加缺失的点

不恰当的概形可能是去掉若干点的恰当概形。仿射直线是去掉 $\infty$ 后的 $\mathbb{P}^1_k$。恰当概形在 $k$ 上的开子概形是分离的，并且是 $k$ 上有限型的。Nagata 证明了不需要其他条件。

::: theorem thm:vlc-nagata (紧化) {lean="none: the proof needs Nagata's compactification theorem, which Mathlib does not have"}
设 $S$ 是准紧致且准分离的概形，设 $X \to S$ 是分离且有限型的。则存在在 $S$ 上恰当的概形 $\overline{X}$，以及在 $S$ 上的开浸入 $X \to \overline{X}$。
:::

这是**Nagata 紧化定理**。我们不证明它。定理的陈述见 [@stacksproject2026, Tag 0F41]。Nagata 最先对代数簇证明了它 [@nagata1962b]。紧化概形 $\overline{X}$ 不是唯一的：射影平面既是 $\mathbb{P}^2_k$ 的开子概形，也是 $\mathbb{P}^1_k \times_k \mathbb{P}^1_k$ 的开子概形。对于 $k$ 上的正规曲线，正规紧化至多有一个，且在同构意义下唯一（@exr:vlc-curves-isomorphic）。

::: check chk:vlc-curves
1. 将态射 $t \mapsto (t^2 : t^3 : t)$ 从 $\mathbb{A}^1_k \setminus \{0\}$ 延拓到 $\mathbb{P}^2_k$ 上，且该延拓在 $0$ 之上、在 $\mathbb{P}^1_k$ 中的 $\infty$ 之上都成立。
2. 设 $C$ 是 $k$ 上的正规曲线。证明 $C$ 的函数域中的每个元素都给出一个态射 $C \to \mathbb{P}^1_k$。哪个态射不是由函数给出的？
3. 为什么 @lem:vlc-spread 需要有限型？请看 $h = \mathrm{id}$ 以及 $C = \mathbb{A}^1_k$ 和 $X = \operatorname{Spec} k[t]_{(t)}$。
4. 是否有 $X(\mathbb{Z}) = X(\mathbb{Q})$ 等于 $X = \operatorname{Spec}\mathbb{Z}[x]/(2x - 1)$？哪条假设不成立？
:::
