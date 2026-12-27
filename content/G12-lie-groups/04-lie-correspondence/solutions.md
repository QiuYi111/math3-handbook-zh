---
title: 答案与解法
---

## 自我检测

::: answer chk:lcor-opening
1. 四元数是$\cos(\theta/2) + \sin(\theta/2)\mathbf{n}$。当$\theta = 6\pi$时，它是$\cos 3\pi = -1$。转奇数个整圈后停在$-1$。
2. 只有同态$q \mapsto I$。它的微分是$0$，且$SU(2)$连通，所以没有别的。
3. 对于整数$c$，具有这种微分的同态将$e^{ix}$映射为$e^{icx}$。对于$x = 2\pi$，这得到$e^{2\pi ic} = 1$，因此$c \in \mathbb{Z}$。反之，对每个整数$c$，$z \mapsto z^c$是同态。
:::

::: answer chk:lcor-subgroups
1. 这个群是$SL(n, \mathbb{R})$。它是一个连通李子群（@prop:gliea-connected），其李代数为$\mathfrak{sl}(n, \mathbb{R})$，根据@thm:lcor-subgroup的第2部分，这样的群只有一个。
2. $H_1 \subseteq H_2$，因为$\exp \mathfrak{h}_1 \subseteq \exp \mathfrak{h}_2$。$H_2$的指数映射是$\exp$的限制。所以$H_1$也是$H_2$中带有李代数$\mathfrak{h}_1$的连通李子群。
3. 第一步中，$X * Y$是由$X$和$Y$的一系列括号构成，并位于$\mathfrak{h}$之中。过渡映射和乘法都使用了这一点。第四步再次用到了$\operatorname{Ad}(\exp Z)\mathfrak{h} = \mathfrak{h}$。
:::

::: answer chk:lcor-universal-cover
1. 该群是$\mathbb{R}^n$，带有投影$\mathbb{R}^n \to \mathbb{R}^n/\mathbb{Z}^n$，其核是$\mathbb{Z}^n$。
2. 该群必须是连通的。G5中，万有覆叠对路径连通空间成立。证明还用到一点：每次比较两个提升时，覆叠都是连通的。
3. 不。这个空间与8字形同伦，而8字形的基本群不是阿贝尔群（@ex:svk-figure-eight）。由@prop:lcor-pi1-abelian，李群不会这样。
:::

::: answer chk:lcor-integrate
1. 只有平凡的那个。微分$\varphi$满足$\varphi([X, Y]) = [\varphi(X), \varphi(Y)] = 0$，因为$\mathfrak{h}$是阿贝尔的。由于$\mathfrak{g} = [\mathfrak{g}, \mathfrak{g}]$，便有$\varphi = 0$。
2. 设$G = H = \mathbb{R}/\mathbb{Z}$，$\varphi(x) = \sqrt2 \, x$。则$K$是环面$G \times H$上过$(0, 0)$、斜率为$\sqrt2$的曲线。它稠密，但不闭合。
3. $\gamma$的左速度是$2\pi i$。所以$h^{-1}h' = 2\pi ic$，且$h(t) = e^{2\pi ict}$。环路$\gamma$生成$\pi_1(U(1))$。因此$\varphi$能精确积分当且仅当$h(1) = e^{2\pi ic} = 1$，即$c \in \mathbb{Z}$。
:::

::: answer chk:lcor-third
1. 单连通群是$\mathbb{R}$。它的离散子群是$a\mathbb{Z}$，其中$a \ge 0$；当$a > 0$时，$x \mapsto x/a$把$a\mathbb{Z}$映到$\mathbb{Z}$。所以这些群是$\mathbb{R}$和$\mathbb{R}/\mathbb{Z} \cong U(1)$。
2. 在$[\mathfrak{g}, \mathfrak{g}] \ne \mathfrak{g}$中成立，由此给出余维为$1$的理想$\mathfrak{n}$。该理想仍是可解的，所以归纳可以继续。
3. 是。$\operatorname{Ad} \colon G \to GL(\mathfrak{g})$的核是连通群$G$的中心（@cor:gliea-center）。所以$\operatorname{Ad}$是一一的，且$G$与$GL(\mathfrak{g})$的一个李子群同构。
:::

::: answer chk:lcor-spin
1. 元素是 $(i, i)$ 和 $(-i, -i)$。该映射固定 $1$ 和 $i$。它将 $j$ 映到 $ij\bar i = -iji = -j$，并将 $k$ 映到 $-k$。
2. 不。两者都有代数$\mathfrak{so}(4)$，而@ex:lcor-so4-groups表明它们不同构。
3. 它们是两个矩阵$\operatorname{diag}(e, e^{-1})$和$-\operatorname{diag}(e, e^{-1})$。
:::

::: answer chk:lcor-not-matrix
1. 它单连通。正因如此，$\varphi_{\mathbb{C}}$才能积分。
2. 是。由@ex:lcor-un-cover，它是$SU(n) \times \mathbb{R}$。配对$(A, t)$映到分块矩阵，两块分别为$A$和$\begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$。
3. 是。该代数是$\mathfrak{sl}(2, \mathbb{R})$，它由矩阵构成。
:::

::: answer chk:lcor-unitary-trick
1. 从代数到群的两个步骤：从$\mathfrak{su}(n)$到$SU(n)$，以及从$\mathfrak{sl}(n, \mathbb{C})$到$SL(n, \mathbb{C})$。其他步骤只需群是连通的。
2. 是。设$F$是$U(1)$的连续表示，且$dF(i) = iB$。则$e^{2\pi iB} = I$，所以$B$可对角化，特征值为整数。因此$F$是若干映射$z \mapsto z^k$之和，其中$k \in \mathbb{Z}$，且这些映射可延拓到$\mathbb{C}^\times$。延拓是唯一的，因为它的微分是复线性的。对代数来说命题不成立：$ix \mapsto icx$仅在$c \in \mathbb{Z}$时能积分。
3. $V_0$、$V_2$和$V_4$，维数分别为$1$、$3$和$5$。
:::

::: answer chk:lcor-computing
1. 在$\cos 540° + \sin 540° \, \mathbf{n} = -1$处，因为这是三个整圈。
2. 向量$(a + d, c - b)$是$(2, -2)$。因此$\theta = -45°$。
3. 它是$0$。对于一个对称正定矩阵$g$，我们有$g = R(0)g$，因此$\theta = 0$始终成立。
:::

## 练习题

::: solution exr:lcor-so3-groups
单连通群是$SU(2)$，其中心是$\{1, -1\}$（@ex:gliea-center-sun）。该群有两个子群$\{1\}$和$\{1, -1\}$。由@cor:lcor-equivalence，这些群是$SU(2)$和$SU(2)/\{1, -1\} \cong SO(3)$。它们不同构，因为基本群分别有一个和两个元素。
:::

::: solution exr:lcor-spin4-kernel
两对恰好在相差因子$(1, 1)$或$(-1, -1)$时给出同一个映射。所以每种映射找出一对就够了。

二元组$(1, -1)$给出$x \mapsto -x$，$(-1, 1)$也一样。由于$\overline{(\bar p)} = p$，二元组$(\bar p, \bar p)$给出$x \mapsto \bar pxp$，$(-\bar p, -\bar p)$也一样。二元组$(p, q)$固定$1$，当且仅当$p\bar q = 1$，即$p = q$。
:::

::: solution exr:lcor-abelian-groups
单连通群是$\mathbb{R}^n$加上运算。它等于自身的中心。一个离散子群是$\Gamma = \mathbb{Z}v_1 + \dots + \mathbb{Z}v_k$，由线性无关的向量（@lem:gexp-discrete）构成。$\mathbb{R}^n$的线性自同构将$v_1, \dots, v_k$映射到标准基的前$k$个向量。因此由@cor:lcor-equivalence可知，该群同构于$\mathbb{R}^n/(\mathbb{Z}^k \times \{0\}) = (\mathbb{R}/\mathbb{Z})^k \times \mathbb{R}^{n - k}$，具有$0 \le k \le n$。一个阿贝尔连通群具有阿贝尔代数，所以这些都属于此类。

对于不同的 $k$，它们彼此不同构，因为基本群是 $\mathbb{Z}^k$。这又用到了 @thm:gexp-abelian。
:::

::: solution exr:lcor-not-product
取$K = \{(q, q) : q \in SU(2)\}$。它是闭集，因为它是两个坐标相等的点的集合。它是连通集，是$SU(2)$的像。若$K = H_1 \times H_2$，则$H_1$和$H_2$分别是$K$在两个投影下的像，因此两者都是$SU(2)$。但$(1, -1) \notin K$。李代数是$\{(X, X) : X \in \mathfrak{su}(2)\}$。
:::

::: solution exr:lcor-so3-su2
设$F \colon SO(3) \to SU(2)$是一个同态。$dF_I$的核是$\mathfrak{so}(3)$的一个理想，且该理想是单的。如果它等于$\mathfrak{so}(3)$，则$dF_I = 0$和$F$都是平凡的，因为$SO(3)$是连通的。

假设核是$0$。那么$dF_I$是双射，因为两者的维数都是$3$。群$SU(2)$是单连通的，所以由@lem:lcor-covering-hom可知$F$是同构。但这不成立，因为$\pi_1(SO(3))$有两个元素。
:::

::: solution exr:lcor-heisenberg-groups
$\mathrm{Heis}$的流形是$\mathbb{R}^3$，所以$\mathrm{Heis}$是单连通群。由@eq:gliea-heisenberg可知，元素$(x, y, z)$和$(x', y', z')$可交换当且仅当$xy' = x'y$。因此中心是$\{(0, 0, z)\} \cong \mathbb{R}$。它的离散子群是$\{0\}$和$\Gamma_c = \{(0, 0, cm) : m \in \mathbb{Z}\}$，其中$c > 0$（@lem:gexp-discrete）。

当$s \ne 0$时，映射$(x, y, z) \mapsto (x, sy, sz)$是$\mathrm{Heis}$的自同构，因为$s(z + z' + xy') = sz + sz' + x(sy')$。当$s = 1/c$时，它把$\Gamma_c$映到$\Gamma_1$。所以由@cor:lcor-equivalence可知，在同构意义下有两个群，即$\mathrm{Heis}$和$\mathrm{Heis}/\Gamma_1$。它们的基本群分别是平凡群和$\mathbb{Z}$。
:::

::: solution exr:lcor-derivation
设 $\alpha_t(x, y, z) = (e^tx, e^{-t}y, z)$。它是一个同态，因为 $(e^tx)(e^{-t}y') = xy'$，且 $\alpha_{-t}$是它的逆。它在 $e$处的微分具有矩阵 $\operatorname{diag}(e^t, e^{-t}, 1) = e^{tD}$。由于 $\mathrm{Heis}$是连通的，因此不存在其他具有相同微分的自同构。

在$\mathrm{Heis} \rtimes \mathbb{R}$中，设$(h, s)$属于中心。它与$(e, s')$可交换当且仅当$\alpha_{s'}(h) = h$。对每个$s'$，这给出$h = (0, 0, z)$。于是$h$是$\mathrm{Heis}$的中心元，而$(h, s)$与$(h', 0)$可交换当且仅当$\alpha_s(h') = h'$。对每个$h'$，这给出$s = 0$。所以中心是$\{((0, 0, z), 0) : z \in \mathbb{R}\} \cong \mathbb{R}$。
:::

::: solution exr:lcor-light-cone
1\. 设矩阵 $X$ 满足 $X^* = X$、$\det X = 0$ 和 $\operatorname{tr} X > 0$，其特征值为 $0$ 和 $\lambda = \operatorname{tr} X > 0$。设 $u$ 是对应于特征值 $\lambda$ 的单位特征向量。则 $X = \lambda uu^* = vv^*$，其中 $v = \sqrt\lambda \, u$。反之，$vv^*$ 的秩为 $1$，迹为 $|v|^2 > 0$。若 $vv^* = ww^*$，则两者的像相同，因此 $w = cv$；再结合 $|c|^2vv^* = vv^*$ 得 $|c| = 1$。反之，若 $w = cv$ 且 $|c| = 1$，则得 $ww^* = vv^*$。

2\. 一条光线 $X$ 和 $-X$ 中恰有一个的迹为正，因为 $X \ne 0$ 的迹就是它的非零特征值。因此，光线对应于 $\mathbb{C}^2$ 中的复直线 $\mathbb{C}v$，而这些复直线对应于数 $\zeta = v_1/v_2$。我们有 $A(vv^*)A^* = (Av)(Av)^*$。因此，对于 $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$，其作用为
$$ \zeta \mapsto \frac{a\zeta + b}{c\zeta + d} , \qquad \infty \mapsto \frac{a}{c} , $$
其中分母为$0$的分数是$\infty$。

3\. 核中的元素 $A$ 固定每条光线，因此它把 $\mathbb{C}^2$ 中的每条复直线都映到自身。于是 $A = cI$，且 $c^2 = \det A = 1$。$I$ 和 $-I$ 都在核中。
:::

::: solution exr:lcor-wedge
1\. 次数为$2$的元素满足$\omega \wedge \eta = \eta \wedge \omega$，所以$B$是对称的。令$e_{ij} = e_i \wedge e_j$。则
$$ B(e_{12}, e_{34}) = 1 , \quad B(e_{13}, e_{24}) = -1 , \quad B(e_{14}, e_{23}) = 1 , $$
以及任意两个不同基元的所有其他乘积，还有所有 $B(e_{ij}, e_{ij})$，都是 $0$。因此 $B$ 是非退化的。矩阵 $A$ 按 $\det A$ 作用于 $\Lambda^4\mathbb{C}^4$。所以 $B(A\omega, A\eta) = \det A \cdot B(\omega, \eta)$，且 $SL(4, \mathbb{C})$ 保持 $B$ 不变。

2\. 在实空间 $\Lambda^2\mathbb{R}^4$ 上，三对向量中的每一对各张成一个平面，$B$ 在每个平面上有一个正号和一个负号：取 $e_{12} \pm e_{34}$，以此类推。所以 $B$ 的符号差为 $(3, 3)$。群 $SL(4, \mathbb{R})$ 是连通的，因此它映入 $SO(3, 3)_0$。若 $A$ 的作用是恒等变换，则对所有 $u$ 和 $v$ 有 $(Au) \wedge (Av) = u \wedge v$。于是 $A$ 把每个平面映到自身，也把作为两个平面交线的每条直线映到自身。因此 $A = cI$，且 $c^2 = 1$。所以核是 $\{I, -I\}$，微分是单射（@prop:gliea-constant-rank）。两者的维数都是 $15$。由 @lem:lcor-covering-hom 可知该映射是满射。
:::

::: solution exr:lcor-un-characters
代数 $\mathfrak{u}(1)$ 是阿贝尔的，所以 $\varphi$ 在所有括号上取值为 $0$。我们来证明 $\varphi$ 在 $\mathfrak{su}(n)$ 上取值为 $0$。当 $n = 1$ 时，这个代数是 $0$。当 $n \ge 2$ 时，代数 $\mathfrak{sl}(n, \mathbb{C})$ 是半单的（@ex:kill-semisimple），所以它由自己的括号张成（@cor:kill-ideals）。它是 $\mathfrak{su}(n) + i \, \mathfrak{su}(n)$（@eq:gliea-skew-hermitian），并且它的括号都在 $[\mathfrak{su}(n), \mathfrak{su}(n)]$ 与 $i[\mathfrak{su}(n), \mathfrak{su}(n)]$ 的和中。所以 $\mathfrak{su}(n) = [\mathfrak{su}(n), \mathfrak{su}(n)]$，且 $\varphi$ 在那里取值为 $0$。迹把 $\mathfrak{u}(n)$ 满射到 $i\mathbb{R}$ 上，其核为 $\mathfrak{su}(n)$。因此 $\varphi = c \operatorname{tr}$，其中 $c \in \mathbb{R}$，并且每个这样的映射都是同态。

闭环 $\gamma(t) = \operatorname{diag}(e^{2\pi it}, 1, \dots, 1)$ 是 $\exp(tX)$ 与 $X = \operatorname{diag}(2\pi i, 0, \dots, 0)$ 的乘积。若 $F$ 是具有微分 $\varphi$ 的同态，则 $F(\gamma(t)) = e^{t\varphi(X)} = e^{2\pi ict}$。当 $t = 1$ 时，我们得到 $e^{2\pi ic} = 1$。所以 $\varphi$ 能沿闭环积分，当且仅当 $c \in \mathbb{Z}$，这是必要条件。它也是充分条件：当 $c \in \mathbb{Z}$ 时，同态 $F(A) = (\det A)^c$ 的微分是 $c \operatorname{tr}$。因此，同态 $U(n) \to U(1)$ 就是幂 $\det^c$，其中 $c \in \mathbb{Z}$。
:::

::: solution exr:lcor-su2-gl2r
设$F$是连续同态。它是光滑的（@thm:gexp-continuous-smooth）。设$\varphi \colon \mathfrak{su}(2) \to \mathfrak{gl}(2, \mathbb{R})$是它的微分。由于$\mathfrak{su}(2)$是单的，它由括号张成，所以 $\ker \varphi$ 要么是 $0$，要么是整个 $\mathfrak{su}(2)$。交换子的迹是 $0$，所以 $\varphi$ 的像位于 $\mathfrak{sl}(2, \mathbb{R})$ 中。若 $\ker \varphi = 0$，则 $\varphi$ 是从 $\mathfrak{su}(2)$ 到 $\mathfrak{sl}(2, \mathbb{R})$ 的同构，因为两者的维数都是 $3$。这与 @prop:gliea-two-real-forms 矛盾。所以 $\varphi = 0$，且 $F$ 是平凡的，因为 $SU(2)$ 是连通的。
:::

::: solution exr:lcor-center-sl2
用 $dp$ 把 $\widetilde G$ 的代数与 $\mathfrak{sl}(2, \mathbb{R})$ 等同起来。于是对 $x \in \widetilde G$ 有 $\operatorname{Ad}(x) = \operatorname{Ad}(p(x))$，因为 $p \circ C_x = C_{p(x)} \circ p$。连通群的中心是 $\operatorname{Ad}$ 的核（@cor:gliea-center）。所以 $Z(\widetilde G) = p^{-1}(Z(SL(2, \mathbb{R})))$。与 $SL(2, \mathbb{R})$ 中所有元素都可交换的矩阵，也与 $\operatorname{diag}(2, \frac12)$ 和 $R(\pi/2)$ 可交换。因此它是 $cI$，且 $c^2 = 1$。所以 $Z(\widetilde G) = p^{-1}(\{I, -I\})$。

设 $r \colon \mathbb{R} \to \widetilde G$ 是 $\theta \mapsto R(\theta)$ 的提升，且 $r(0) = \tilde e$。它是同态，是同一个代数映射的积分。由第4.7节，$p$ 的核是无限循环群，生成元为 $r(2\pi)$。由于 $p(r(\pi)) = -I$，集合 $p^{-1}(-I)$ 是 $r(\pi)\ker p$。所以 $Z(\widetilde G) = \ker p \cup r(\pi)\ker p$，且 $r(\pi)^2 = r(2\pi)$。因此 $r(\pi)$ 生成 $Z(\widetilde G)$。它具有无限阶，因为它的平方具有无限阶。子群 $\ker p$ 由偶次幂组成，所以它的指数是 $2$。
:::

::: solution exr:lcor-automorphisms
*群 $\operatorname{Aut}(\mathfrak{g})$。* 它是由所有满足 $a[X, Y] = [aX, aY]$（对所有 $X$ 和 $Y$）的 $a \in GL(\mathfrak{g})$ 组成的集合，所以它是闭子群。由 @thm:gsub-closed-subgroup 可知它是李群，它的代数由所有满足 $e^{tD} \in \operatorname{Aut}(\mathfrak{g})$（对所有 $t$）的 $D \in \mathfrak{gl}(\mathfrak{g})$ 组成。如果 $D$ 是这样的映射，那么对 $e^{tD}[X, Y] = [e^{tD}X, e^{tD}Y]$ 求导并在 $t = 0$ 处取值，表明 $D$ 是一个导子。反过来，对导子 $D$，每个 $e^{tD}$ 都是自同构，这可由 @lem:lcor-semidirect 证明的第1步得到。所以这个代数是 $\operatorname{Der}(\mathfrak{g})$。

*群 $\operatorname{Aut}(G)$。* 由 @cor:lcor-equivalence 的第3部分，映射 $f \mapsto df_e$ 是从 $\operatorname{Aut}(G)$ 到 $\operatorname{Aut}(\mathfrak{g})$ 的群同构。我们赋予 $\operatorname{Aut}(G)$ 一个光滑结构，使得它是李群同构。于是 $df_e$ 是 $f$ 的光滑函数。把 @lem:lcor-semidirect 的证明第3步中的 $H$ 换成 $\operatorname{Aut}(G)$、把 $N$ 换成 $G$，就表明 $(f, g) \mapsto f(g)$ 是光滑的。那一步只用到：作为 $h$ 的函数，$a_h$ 是光滑的，以及 $N$ 是连通的。
:::

::: solution exr:lcor-ideal-closed
商群$\mathfrak{g}/\mathfrak{n}$是一个李代数。由@thm:lcor-lie-third可知，存在一个与其代数相同的单连通群$Q$。对于一般的商群，这需要用到阿多定理。由@thm:lcor-integrate可知，投影$\mathfrak{g} \to \mathfrak{g}/\mathfrak{n}$可积分得到一个同态$F \colon G \to Q$。$F$的核是一个闭合的正规子群，其代数为$\mathfrak{n}$（@prop:gliea-constant-rank）。设$N$为$\ker F$的单位连通分量。它在$\ker F$中是闭合的，因此也在$G$中。它是$G$的一个连通李子群，其代数为$\mathfrak{n}$。因此，它是@thm:lcor-subgroup的子群。由$g \in G$进行共轭作用是$\ker F$的一个同胚，且固定$e$，因此将$N$映射到自身，故$N$是正规子群。

在环面$\mathbb{R}^2/\mathbb{Z}^2$中，代数的每个子空间都是理想。直线$\mathbb{R}(1, \sqrt2)$给出一个稠密子群，它不闭。
:::

::: solution exr:lcor-heisenberg-not-matrix
群$\mathrm{Heis}$是矩阵群，依据@eq:gliea-heisenberg。如同@exr:lcor-heisenberg-groups，令$\Gamma = \{(0, 0, cm) : m \in \mathbb{Z}\}$，其中$c > 0$。设$F \colon \mathrm{Heis}/\Gamma \to GL(n, \mathbb{C})$为同态。我们证明$F$不是单射。证明不需要$F$连续。

取素数$p > n$，设$u$为$(0, 0, c/p)$的类。它在中心里，且$u^p$是单位元。它也是$(1, 0, 0)$的类$x$和$(0, c/p, 0)$的类$y$的交换子$xyx^{-1}y^{-1}$。

设$F(u) \ne I$。由$F(u)^p = I$，矩阵$F(u)$可对角化，并有特征值$\zeta \ne 1$，满足$\zeta^p = 1$。设$W$为其特征空间。矩阵$F(x)$和$F(y)$与$F(u)$交换，因此把$W$映到自身。在$W$上，$F(x)$与$F(y)$的交换子行列式为$1$。它也等于$\zeta I$，行列式为$\zeta^{\dim W}$。所以$\zeta^{\dim W} = 1$，且$p$整除$\dim W$。但$1 \le \dim W \le n < p$，矛盾。

所以$F(u) = I$。类$u$不是单位元，因为$0 < c/p < c$。因此$F$不是单射。
:::

::: solution exr:lcor-solvable-subgroups
对$\dim G$进行归纳。维数为$0$时无需证明。设$\dim G \ge 1$，设$\mathfrak{h}$为$\mathfrak{g}$的子代数，$H$为其连通李子群。

*群$G$。* 如同@thm:lcor-lie-third证明中的情形2，设$\mathfrak{n}$为余维$1$且包含$[\mathfrak{g}, \mathfrak{g}]$的理想。设$N$为李代数$\mathfrak{n}$对应的单连通群。单连通群是唯一的，因此可取$G = N \rtimes \mathbb{R}$。集合$N = \{(n, 0)\}$在$G$中闭，其李代数可解。

*情形1：$\mathfrak{h} \subseteq \mathfrak{n}$。* 那么$H$是$N$的连通李子群。由归纳假设，它在$N$中闭且单连通。

*情形2：$\mathfrak{h}$不在$\mathfrak{n}$中。* 取$y \in \mathfrak{h}$，使其在$\mathbb{R}$中的分量为$1$，并令$\mathfrak{h}' = \mathfrak{h} \cap \mathfrak{n}$。则$\mathfrak{h} = \mathfrak{h}' \oplus \mathbb{R}y$，且$\mathfrak{h}'$是$\mathfrak{h}$的理想。设$H'$为$N$的连通李子群，其李代数为$\mathfrak{h}'$。由归纳假设，它在$N$中闭且单连通。特别地，它是嵌入子流形（@prop:gsub-embedded-closed）。

投影$G \to \mathbb{R}$是同态，所以$\exp ty = (c(t), t)$，其中$c$是$N$中的光滑曲线。映射
$$ \Psi \colon N \times \mathbb{R} \to G , \qquad \Psi(n, t) = n \exp ty = (n \, c(t), \, t) $$
是微分同胚，逆映射为$(n, t) \mapsto (n \, c(t)^{-1}, t)$。所以$H'' = \Psi(H' \times \mathbb{R})$在$G$中闭，且与$H' \times \mathbb{R}$微分同胚。它连通且单连通。

集合$H''$是子群：$\operatorname{Ad}(\exp ty) = e^{t \operatorname{ad} y}$把$\mathfrak{h}$的理想$\mathfrak{h}'$映到自身，所以$\exp ty$正规化$H'$。闭子群$H''$的李代数包含$\mathfrak{h}'$和$y$，其维数为$\dim \mathfrak{h}' + 1 = \dim \mathfrak{h}$。所以它就是$\mathfrak{h}$，且由@thm:lcor-subgroup得$H'' = H$。
:::

::: solution exr:lcor-ten-paths
该程序给出
$$ 0, \; -2, \; -6, \; -12, \; -20, \; -30, \; -42, \; -56, \; -72, \; -90 , $$
每条路径都取$4000$步。这些数是$j - j^2$。事实上，第一个因子绕正向$j$圈。第二个因子可形变为$R(-2\pi j^2t)$，其绕数为$-j^2$。由@eq:lcor-winding-sum，乘积的绕数为$j - j^2$。

取$100$步时，算法对$\gamma_{10}$给出$10$。一步中第二个因子恰好转一整圈，所以在所有采样点它都是$I$。算法只看到路径$R(20\pi t)$。角度一步内变化超过$\pi$，因此输入不被允许。测试`TestTenPaths`同时给出两种结果。
:::

::: solution exr:lcor-lean-kernel
设$q = a + bi + cj + dk$，其中$a^2 + b^2 + c^2 + d^2 = 1$。$i$在$qi\bar q$中的系数为$a^2 + b^2 - c^2 - d^2$，依假设它等于$1$。所以$c = d = 0$。$j$在$qj\bar q$中的系数为$a^2 - b^2 + c^2 - d^2 = 1$，所以$b = 0$。于是$a^2 = 1$。

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

theorem kernel_conj (q : ℍ[ℝ]) (hq : normSq q = 1)
    (h : ∀ x : ℍ[ℝ], q * x * star q = x) : q = 1 ∨ q = -1 := by
  have h1 := congrArg QuaternionAlgebra.imI (h ⟨0, 1, 0, 0⟩)
  have h2 := congrArg QuaternionAlgebra.imJ (h ⟨0, 0, 1, 0⟩)
  rw [normSq_def'] at hq
  simp at h1 h2
  have hb : q.imI ^ 2 = 0 := by nlinarith [sq_nonneg q.imI, sq_nonneg q.imK]
  have hc : q.imJ ^ 2 = 0 := by nlinarith [sq_nonneg q.imJ, sq_nonneg q.imK]
  have hd : q.imK ^ 2 = 0 := by nlinarith [sq_nonneg q.imJ, sq_nonneg q.imK]
  have ha : (q.re - 1) * (q.re + 1) = 0 := by nlinarith
  have hb' := pow_eq_zero_iff two_ne_zero |>.1 hb
  have hc' := pow_eq_zero_iff two_ne_zero |>.1 hc
  have hd' := pow_eq_zero_iff two_ne_zero |>.1 hd
  rcases mul_eq_zero.1 ha with h3 | h3
  · left
    have h4 : q.re = 1 := by linarith
    ext <;> simp [h4, hb', hc', hd']
  · right
    have h4 : q.re = -1 := by linarith
    ext <;> simp [h4, hb', hc', hd']
```
:::
