---
title: 答案与解法
---

## 自我检测

::: answer chk:pdual-examples
1. 对偶单元有$4$个位于三角形中心的顶点，$6$条边（每条边对应一条），以及$4$个$2$维单元。每个顶点位于$3$条边上，因此其对偶单元是三角形。这些三角形又构成一个四面体的表面：四面体是自己的对偶。
2. 它的对偶单元是五边形，$5$个三角形与这个顶点相接，每个角上一个。
3. 系数取在$\mathbb{Z}/2$中时，符号无关紧要。$s^*$的余边界是包含$s$作为面的全部单纯形之和。$s$的对偶胞的边界是相同单纯形的对偶胞之和。
:::

::: answer chk:pdual-orientation
1. 设$a < x < b$。边界映射把$H_1(\mathbb{R} \mid x)$满射到$H_0(\mathbb{R} \setminus x) \cong \mathbb{Z}^2$的增广的核上，而$[b] - [a]$生成这个核。两个局部定向是$\pm ([b] - [a])$："向右"和"向左"。
2. 一个连通流形，若其基本群的阶为奇数，则没有指数为$2$的子群，因此@prop:pdual-orientation-cover的第4部分适用。
3. 每个圆有两种定向，且可独立选择。所以$M$有$4$种定向，$\hat{M}$有$4$个连通分支，每个圆上有两个。
:::

::: answer chk:pdual-fundamental-class
1. 兰兰对$M$的定向限制在开集$U$上，因为$U$中的球是$M$中的球，且割补操作将局部群识别为相同。若一个闭合连通流形可定向，则@thm:pdual-top-homology的第一部分会推出$H_n(M) \cong \mathbb{Z}$。
2. $[S^2] = \pm ([1, 2, 3] - [0, 2, 3] + [0, 1, 3] - [0, 1, 2])$，即实心单纯形$[0, 1, 2, 3]$的边界。
3. 是的。由@prop:cell-rpn得$H_3(\mathbb{R}P^3) \cong \mathbb{Z}$，因为$3$是奇数。由@thm:pdual-top-homology的第2部分可知，闭连通不可定向的$3$维流形满足$H_3 = 0$。
:::

::: answer chk:pdual-cap
1. $\varphi \frown \sigma = \varphi([v_0, v_1, v_2]) \, [v_2, v_3]$.
2. 这里 $p = 0$ 和 $\varphi \frown \sigma = \varphi(v_0) [v_0, v_1]$，所以 $\partial (\varphi \frown \sigma) = \varphi(v_0) (v_1 - v_0)$。另一方面，$\varphi \frown \partial \sigma = \varphi(v_1) v_1 - \varphi(v_0) v_0$ 和 $\delta \varphi \frown \sigma = (\varphi(v_1) - \varphi(v_0)) v_1$。它们的差是 $\varphi(v_0) (v_1 - v_0)$。
3. 由第3部分，$(\alpha \smile \beta) \frown [T] = \beta \frown (\alpha \frown [T]) = \beta \frown [b]$。这是$H_0(T)$中的一个类，其增广$\beta(b) = 1$，由@eq:pdual-cap-top给出，所以它是$[\mathrm{pt}]$。由@eq:cup-torus，$\alpha \smile \beta = \gamma$，以及由第11.4节的计算，$\gamma \frown [T] = [\mathrm{pt}]$。
:::

::: answer chk:pdual-duality
1. 由@eq:pdual-hc-rn得$H^1_c(\mathbb{R}) \cong \mathbb{Z}$，其余群都是$0$。对偶性给出$H^0_c(\mathbb{R}) \cong H_1(\mathbb{R}) = 0$和$H^1_c(\mathbb{R}) \cong H_0(\mathbb{R}) \cong \mathbb{Z}$。
2. 由@thm:pdual-closed得$H^2(M) \cong H_1(M) \cong \mathbb{Z}$。由@eq:coh-uct-z还得$H_2(M) \cong H^1(M) \cong \operatorname{Hom}(H_1(M), \mathbb{Z}) \cong \mathbb{Z}$，因为$H_0(M)$是自由群。
3. $\mathbb{R}^n$不是紧致的，所以$H^n_c$是对紧集取极限，而不是整个空间上的$H^n$。事实上$H^n(\mathbb{R}^n) = 0$，因为$\mathbb{R}^n$可缩，而$H^n_c(\mathbb{R}^n) \cong \mathbb{Z}$。
:::

::: answer chk:pdual-consequences
1. $b_0 = b_4 = 1$、$b_1 = b_3 = 1$和$b_2 = 3$，所以$\chi(M) = 1 - 1 + 3 - 1 + 1 = 3$。
2. 矩阵的对角线上有两个块$\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$，其余位置为零。其行列式为$1 \cdot 1 = 1$。
3. 配对 $H^2(\mathbb{C}P^2) \times H^2(\mathbb{C}P^2) \to \mathbb{Z}$。它的矩阵是 $(\langle x \smile x, [\mathbb{C}P^2] \rangle)$，其行列式为 $\pm 1$。
:::

## 习题

::: solution exr:pdual-torus-form
$Q_T(2 \alpha + \beta, \alpha + \beta) = 2 Q_T(\alpha, \beta) + Q_T(\beta, \alpha) = 2 - 1 = 1$，因为$Q_T(\alpha, \alpha) = Q_T(\beta, \beta) = 0$。$Q_T(\alpha + \beta, \alpha + \beta) = 0$，因为该形式是交错的。在基$u = \alpha + \beta$，$v = \beta$下，$Q_T(u, v) = Q_T(\alpha, \beta) = 1$且$Q_T(v, u) = -1$。所以矩阵又是$\left( \begin{smallmatrix} 0 & 1 \\ -1 & 0 \end{smallmatrix} \right)$，行列式为$1$。
:::

::: solution exr:pdual-three-manifold
$H_0 = \mathbb{Z}$、$H_3 = \mathbb{Z}$、$H_1 = \mathbb{Z}^2$和$H_2 \cong H^1 \cong \operatorname{Hom}(H_1, \mathbb{Z}) \cong \mathbb{Z}^2$。由@eq:coh-uct-z、$H^0 = \mathbb{Z}$、$H^1 = \mathbb{Z}^2$、$H^2 = \mathbb{Z}^2$和$H^3 = \mathbb{Z}$。

以$H_1 = \mathbb{Z}^2 \oplus \mathbb{Z}/3$为起点，仍以$H_2 \cong H^1 \cong \mathbb{Z}^2$，自由。接着$H^2 \cong \mathbb{Z}^2 \oplus \mathbb{Z}/3$，其中扭率从$H_1$上升至$H^3 \cong \mathbb{Z}$。这与$H^2 \cong H_1$中的@thm:pdual-closed一致。
:::

::: solution exr:pdual-cpn-betti
$\mathbb{C}P^2$的次数为$1, 0, 1, 0, 1$，$\mathbb{C}P^3$的次数为$1, 0, 1, 0, 1, 0, 1$。两者从两端读都相同。$\mathbb{C}P^n$有$n + 1$个胞腔，维数全为偶数，所以$\chi(\mathbb{C}P^n) = n + 1$。
:::

::: solution exr:pdual-lean-det
公式$\det \left( \begin{smallmatrix} a & b \\ c & d \end{smallmatrix} \right) = a d - b c$给出$0 \cdot 0 - 1 \cdot (-1) = 1$。

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic

example : Matrix.det !![(0 : ℤ), 1; -1, 0] = 1 := by
  rw [Matrix.det_fin_two_of]
  norm_num
```
:::

::: solution exr:pdual-rp2
由@prop:coh-rpn得$H^\bullet(\mathbb{R}P^2) = \mathbb{Z}, 0, \mathbb{Z}/2$。所以$H^0 = \mathbb{Z}$，但$H_2 = 0$；$H^2 = \mathbb{Z}/2$，但$H_0 = \mathbb{Z}$。系数取$\mathbb{Z}/2$时，@thm:coh-uct-homology给出$H_k(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$，对$k = 0, 1, 2$：$2$次来自$\operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2)$，$1$次来自$\mathbb{Z}/2 \otimes \mathbb{Z}/2$。@prop:coh-rpn在每一维给出上同调的$\mathbb{Z}/2$。所以@thm:pdual-closed的各维群相同，而该映射与$\mathbb{Z}/2$基本类相关的对应关系为$a \mapsto a \frown [\mathbb{R}P^2]$。
:::

::: solution exr:pdual-odd-euler
$\chi(\mathbb{R}P^3) = 1 - 0 + 0 - 1 = 0$、$\chi(L(m, r)) = 1 - 0 + 0 - 1 = 0$和$\chi(T^3) = 1 - 3 + 3 - 1 = 0$。在维度$4$中，$\chi(\mathbb{C}P^2) = 3$和$\chi(S^4) = 2$，而$S^1 \times S^3$包含维度$0, 1, 3, 4$和$\chi = 1 - 1 - 1 + 1 = 0$的胞。对于$n = 4$，$(-1)^{4-k} = (-1)^k$，因此$k$和$4 - k$的项相等，并相加而非抵消。
:::

::: solution exr:pdual-cp2-ring
$\mathbb{C}P^2$是一个带定向的闭$4$维流形，且$H^2 = \mathbb{Z} x$、$H^4 \cong \mathbb{Z}$，如@prop:pdual-cpn的证明中那样。配对$H^2 \times H^2 \to \mathbb{Z}$的$1 \times 1$矩阵为$(\langle x \smile x, [\mathbb{C}P^2] \rangle)$，由@thm:pdual-pairing可知其行列式为$\pm 1$。因此，$x^2$在$H_4$的生成元$[\mathbb{C}P^2]$上取值为$\pm 1$，且$x^2$生成$H^4$。

由于$f^*$保持杯积，故$f^*(x^2) = (d x)^2 = d^2 x^2$。设$f_* [\mathbb{C}P^2] = e [\mathbb{C}P^2]$。由自然性，
$$ e \langle x^2, [\mathbb{C}P^2] \rangle = \langle x^2, f_* [\mathbb{C}P^2] \rangle = \langle f^* x^2, [\mathbb{C}P^2] \rangle = d^2 \langle x^2, [\mathbb{C}P^2] \rangle , $$
以及$\langle x^2, [\mathbb{C}P^2] \rangle = \pm 1$，所以$e = d^2 \ge 0$。
:::

::: solution exr:pdual-z2-class
三角剖分曲面的每条边恰好位于两个三角形上。因此，所有$10$个三角形之和的边界是各边之和的两倍，模$0$即为$2$。由于没有$3$维单形，由@thm:shom-simplicial-singular可知整数$2$维闭链是$H_2(\mathbb{R}P^2) = 0$。符号为$\pm 1$的三角形之和不为$0$，所以它不是闭链。该和在$H_2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \mathbb{Z}/2$中是非零元，由@thm:pdual-fundamental-class的第二部分，它就是$[\mathbb{R}P^2]$。

对于克莱因瓶，@eq:coh-klein-boundary给出模$2$的$\partial (\sigma + \tau) = 2 b \equiv 0$。在$\mathbb{Z}$上，$\partial (x \sigma + y \tau) = (y - x) a + (x + y) b + (x - y) c$仅当$x = y = 0$时为$0$。
:::

::: solution exr:pdual-noncompact
如果$M$是$R$定向的，则$H_n(M; R) \cong H^0_c(M; R)$。对于紧致的$K \subseteq M$，$H^0(M \mid K; R)$中的类是在$M$上局部常值的函数，因此是常数，且在$M \setminus K \ne \emptyset$上为零。所以$H^0(M \mid K; R) = 0$，$H_n(M; R) = 0$。

一般地，设 $z$ 是一个代表 $\alpha \in H_n(M; R)$ 的闭链。它的像紧致，因此位于一个具有紧致闭包的开集 $U$ 中。令 $V = M \setminus \bar{U}$。对于 $x \in V$，链 $z$ 位于 $M \setminus x$ 中，所以 $\alpha_x = 0$。相容族 $x \mapsto \alpha_x$ 的零点集是开闭集，因此它在连通的整个 $M$ 上为零。由 @lem:pdual-compact 的第 2 部分，$\alpha$ 在 $H_n(M \mid \bar{U}; R) = H_n(M, V; R)$ 中的像是 $0$。在三元组 $(M, U \cup V, V)$ 的序列中，
$$ H_{n+1}(M, U \cup V; R) \to H_n(U \cup V, V; R) \to H_n(M, V; R) , $$
由@lem:pdual-compact的第一部分，第一个群为$H_{n+1}(M \mid \bar{U} \setminus U; R) = 0$。因此$z$在$H_n(U \cup V, V; R) \cong H_n(U; R)$中为$0$，且$z$在$U$中为边界，所以在$M$中也是边界。

由对偶性，$H^k_c(S^1 \times \mathbb{R}) \cong H_{2-k}(S^1)$，即$0$，$\mathbb{Z}$，$\mathbb{Z}$，对$k = 0, 1, 2$成立。$M_g \setminus \{ x \}$形变收缩到$2 g$个圆的楔和，因此$H^k_c$是$0$，$\mathbb{Z}^{2g}$，$\mathbb{Z}$。开莫比乌斯带的同伦型是一个圆，结合$\mathbb{Z}/2$后，$H^k_c$是$0$，$\mathbb{Z}/2$，$\mathbb{Z}/2$。
:::

::: solution exr:pdual-pairing-compute
`examples/G5/duality`中的程序给出环面的对偶胞$14, 21, 7$、亏格为$2$的对偶胞$26, 39, 11$以及亏格为$3$的对偶胞$38, 57, 15$，其中数字分别是三角形、边和顶点的个数。配对矩阵的大小分别为$2$、$4$和$6$，是反对称的，行列式为$1$。对于环面，该矩阵为$\left( \begin{smallmatrix} 0 & -1 \\ 1 & 0 \end{smallmatrix} \right)$。对于$\mathbb{R}P^2$，整数配对不成立，因为三角形无法定向，而模$2$的配对为$(1)$。测试`TestDualTorus`、`TestDualGenusTwoAndRP2`和`TestPairing`检验这些值。
:::

::: solution exr:pdual-top-homology-proof
由@thm:coh-uct-homology可知$H_k(M \mid x; \mathbb{Z}/2) \cong H_k(M \mid x) \otimes \mathbb{Z}/2 \oplus \operatorname{Tor}(H_{k-1}(M \mid x), \mathbb{Z}/2)$。整数群在$n$维为$\mathbb{Z}$，其余维为$0$，所以这在$n$维为$\mathbb{Z}/2$，其余维为$0$。群$\mathbb{Z}/2$只有一个生成元，所以每个点上$\mu_x$恰好只有一种选择。对于球$B$，由@lem:pdual-convex，$H_n(M \mid B; \mathbb{Z}/2) \cong \mathbb{Z}/2$的非零类限制到$B$的每个点上都得到非零类。所以这些选择局部一致，它们构成唯一的$\mathbb{Z}/2$定向。

现在取$A = M$代入@lem:pdual-compact，其中$R = \mathbb{Z}/2$。第一部分给出$H_k(M; \mathbb{Z}/2) = 0$，适用于$k > n$。第三部分应用于定向，得到一个每点取值非零的类，因此$H_n(M; \mathbb{Z}/2) \ne 0$。由第二部分，一个类由其一致族决定。对于连通的$M$，两个一致族相等的点集既开又闭，因此一个族由它在一点处的值决定。该值在$\mathbb{Z}/2$中，所以$H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$。在$\mathbb{Z}$上，定向在第三部分起作用：值为生成元的族只有在$M$可定向时才存在。取$\mathbb{Z}/2$时，这一步无需验证。
:::

::: solution exr:pdual-cap-cup-proof
设$\varphi$的次数为$p$，记$\sigma \vert [v_i, \ldots, v_j]$为$\sigma \colon \Delta^n \to X$的一个面。则
$$ f_\# (f^\# \varphi \frown \sigma) = \varphi(f \sigma \vert [v_0, \ldots, v_p]) \, f \sigma \vert [v_p, \ldots, v_n] = \varphi \frown f_\# \sigma . $$
如果$\psi$的次数为$n - p$，那么$\psi(\varphi \frown \sigma) = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \psi(\sigma \vert [v_p, \ldots, v_n])$，由@eq:cup-cup可知它就是$(\varphi \smile \psi)(\sigma)$。如果$\psi$的次数为$q$，且$p + q \le n$，令$\tau = \sigma \vert [v_p, \ldots, v_n]$。则
$$ \psi \frown (\varphi \frown \sigma) = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \psi(\sigma \vert [v_p, \ldots, v_{p+q}]) \, \sigma \vert [v_{p+q}, \ldots, v_n] , $$
因为$\tau$的前$q + 1$个顶点是$v_p, \ldots, v_{p+q}$。这就是$(\varphi \smile \psi) \frown \sigma$。这三个恒等式对$\sigma$都是线性的，所以对链成立。由@prop:pdual-cap-boundary，余闭链与闭链的帽积是闭链；当余闭链变为上边界，或闭链变为边界时，帽积只差一个边界。因此这些恒等式传到同调类上。
:::

::: solution exr:pdual-duality-rn
紧集$K \subseteq U$的凸包是紧的，且包含在$U$中，因此紧凸集$C \subseteq U$是共尾的。由切除和@lem:pdual-convex，$H_\bullet(U \mid C)$在$n$维为$\mathbb{Z} g_C$，其余维为$0$；这类集合之间的限制映射是同构，因为它们都同构地限制到同一点上。由@thm:coh-uct，$H^n(U \mid C; R) \cong \operatorname{Hom}(\mathbb{Z} g_C, R) \cong R$，其他群为$0$。所以$H^n_c(U; R) \cong R$，且对$k \ne n$有$H^k_c(U; R) = 0$。由于$U$可缩，由上同调的增广可知$H_0(U; R) \cong R$，且对$j > 0$有$H_j(U; R) = 0$。

所以在$k \ne n$维中两个群都是$0$，而在$n$维中只需找出一个生成元的像。设$\varphi(g_C) = 1$，令$\mu_C = u g_C$，其中$u$是$R$的单位。由@eq:pdual-cap-top，$\varepsilon(\varphi \frown \mu_C) = \varphi(\mu_C) = u$。因此$D_U$把生成元映为生成元的$u$倍，从而是同构。取反定向会把$u$变为$-u$。
:::

::: solution exr:pdual-cp2-sum
设$M' = M \setminus B$和$N' = N \setminus B'$，其中球取小开球，于是$M \# N = M' \cup N'$，而$M' \cap N'$是粘合球面$S$的领$S^3 \times (-1, 1)$。由 Mayer-Vietoris 序列，配合$H^1(S^3) = H^2(S^3) = 0$，得到$H^2(M \# N) \cong H^2(M') \oplus H^2(N')$。对$M = M' \cup \bar{B}$作同样的论证给出$H^2(M) \cong H^2(M')$，对$N$也一样。把$S$坍缩为一点的映射$c \colon M \# N \to M \vee N$诱导出这些同构。它保持杯积，且由@prop:cup-wedge，来自$M$和来自$N$的类的乘积为零。$c$与坍缩映射$M \vee N \to M$的复合在$M'$的每个内点附近都是同胚，所以由@thm:pdual-top-homology它把$[M \# N]$映为$[M]$。因此$Q_{M \# N} = Q_M \oplus Q_N$。

由@thm:cup-kunneth，$H^2(S^2 \times S^2)$有基$a = \mathrm{pr}_1^* u$、$b = \mathrm{pr}_2^* u$，其中$a^2 = b^2 = 0$，且$a b$是$H^4$的生成元。所以矩阵为$\left( \begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix} \right)$，符号差为$0$。$\mathbb{C}P^2 \# \mathbb{C}P^2$的形式为$\left( \begin{smallmatrix} 1 & 0 \\ 0 & 1 \end{smallmatrix} \right)$，符号差为$2$。同伦等价$h$把$[X]$映到$\pm [Y]$，并由@prop:pdual-cap-cup给出$Q_Y(a, b) = \pm Q_X(h^* a, h^* b)$。所以它保持符号差的绝对值，而两个空间不同。

$\mathbb{C}P^2 \# \overline{\mathbb{C}P^2}$的形式为$\left( \begin{smallmatrix} 1 & 0 \\ 0 & -1 \end{smallmatrix} \right)$，符号差为$0$。它有一个满足$Q(v, v) = 1$的向量，这是奇数。在$S^2 \times S^2$上，$Q(x a + y b, x a + y b) = 2 x y$总是偶数。变号不改变奇偶性，所以这两个空间也不同。
:::

::: solution exr:pdual-degree-one
由自然性（@prop:pdual-cap-cup），$f_*(f^* a \frown [M]) = a \frown f_* [M] = a \frown [N]$。由@thm:pdual-closed，每个$y \in H_k(N)$都是某个$a \in H^{n-k}(N)$的$a \frown [N]$，所以$y = f_*(f^* a \frown [M])$，且$f_*$是满射。如果$f^* a = 0$，那么$a \frown [N] = 0$，所以$a = 0$，从而$f^*$是单射。若存在映射$S^2 \to T$满足$f_* [S^2] = [T]$，就会得到满射$H_1(S^2) = 0 \to H_1(T) \cong \mathbb{Z}^2$，这是不可能的。
:::

::: solution exr:pdual-hc-mv
设$M = S^1 \times \mathbb{R}$，$C_r = S^1 \times [-r, r]$。每个紧集都包含在某个$C_r$中。空间$M$的同伦型是$S^1$，而$M \setminus C_r$的同伦型是$S^1$的两份拷贝。在配对$(M, M \setminus C_r)$的上同调序列中，对$j = 0, 1$的限制$H^j(M) \cong \mathbb{Z} \to H^j(M \setminus C_r) \cong \mathbb{Z}^2$是对角映射，它们是单射。所以$H^0(M \mid C_r) = 0$，而$H^1(M \mid C_r)$和$H^2(M \mid C_r)$是余核$\mathbb{Z}^2 / \Delta \cong \mathbb{Z}$。对$r < s$，限制映射是同构，所以$H^\bullet_c(M) = 0, \mathbb{Z}, \mathbb{Z}$，这与@exr:pdual-noncompact中对偶性的预测一致。

$M$具有$S^1$的同伦型，但$H^2_c(S^1) = H^2(S^1) = 0$。因此$H^\bullet_c$不是同伦不变量。设$f \colon M \to N$是适当映射。对于紧集$K \subseteq N$，$f$将$(M, M \setminus f^{-1}(K))$映到$(N, N \setminus K)$，并给出$H^k(N \mid K) \to H^k(M \mid f^{-1}(K)) \to H^k_c(M)$。这些映射与$K \subseteq L$的限制相容。因此它们在直和上定义了一个映射，该映射消去关系，从而得到一个映射$H^k_c(N) \to H^k_c(M)$。
:::

::: solution exr:pdual-poincare1899b
对于$k$-单纯形$s$，对偶胞$s^\vee$的维数为$n - k$，其边界是包含$s$的$(k+1)$-单纯形$t$对应的胞$t^\vee$的并。将$s^\vee$定向，使得$s$与$s^\vee$共同给出$M$在$s$中心处的定向。则胞边界的表达式为$\partial s^\vee = \epsilon_k \sum_t [t : s] \, t^\vee$，其中$[t : s]$是$\delta s^* = \sum_t [t : s] \, t^*$与$\epsilon_k = \pm 1$的关联数，而$k$仅依赖@eq:pdual-dual-matrices，正如$n = 2$所示。因此，$s^* \mapsto s^\vee$在每一维中符号固定后，是从$\mathcal{K}$的余链复形到对偶胞的胞链复形的同构，其中$k$映到$n - k$。由@thm:cell-cellular-singular和@thm:shom-simplicial-singular结合@cor:coh-quasi-iso，可得$H_{n-k}(M) \cong H^k(M)$。接着@eq:coh-uct-z给出了贝蒂数与挠部分的对称性，如@cor:pdual-betti-symmetry所示。对于$\mathbb{R}P^2$，单纯形无法一致定向，因此无法选定符号$\epsilon_k [t : s]$，同构仅在模$2$意义下存在，正如@prop:pdual-dual-surface第2部分所述。
:::

::: solution exr:pdual-lefschetz1926
曲线$c_1$是$t \mapsto t (p, q)$，其中$t \in [0, 1)$；而$c_2$是$u \mapsto u (r, s)$。它们相交于$t (p, q) - u (r, s) \in \mathbb{Z}^2$，即满足$A (t, u) \in \mathbb{Z}^2$处，其中$A$是以$(p, q)$和$(- r, - s)$为列的矩阵。集合$A^{-1} \mathbb{Z}^2$是一个格，它包含$\mathbb{Z}^2$，指数为$|\det A| = |p s - q r|$。该格在$[0, 1)^2$中的点表示剩余类，因此共有$|p s - q r|$个交点。在每个交点处，切向量为$(p, q)$和$(r, s)$，所以所有交点的符号均为$p s - q r$的符号。

在同调中，$[c_1] = p [a] + q [b]$和$[c_2] = r [a] + s [b]$。由于$\alpha \frown [T] = [b]$和$\beta \frown [T] = - [a]$，这些类为$a_1 = q \alpha - p \beta$和$a_2 = s \alpha - r \beta$。由@prop:pdual-cap-cup第2部分，
$$ Q_T(a_1, a_2) = \langle a_2, a_1 \frown [T] \rangle = (s \alpha - r \beta)(p a + q b) = p s - q r . $$
因此，这个形式与带符号的交点计数一致。
:::
