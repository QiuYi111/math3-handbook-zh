---
title: 答案与解法
---

## 自我检测

::: answer chk:ccls-opening
1. $SU(2) \times SO(3)$。通过交换因子的次序，它同构于$SO(3) \times SU(2)$。
2. $(\tfrac{1}{2}, \tfrac{1}{2})$，或$(\tfrac{1}{2}, \tfrac{1}{2}) + \mathbb{Z}^2$中的每个其他点。
3. 它是$(d(\pi), d(0)) = (-1, 1)$。这个元素在$SO(3) \times SU(2)$中变成$e$。
:::

::: answer chk:ccls-structure
1. $A = \{I\}$，$\widetilde S = SU(2) \times SU(2)$和$\Gamma = \{(1, 1), (-1, -1)\}$。
2. 紧性给出有限多个邻域，它们的像覆盖$M$。一个例子是曲面$M = \mathbb{C} \setminus \mathbb{Z}$。闭路是有界的，所以它对除有限多个整数以外的所有整数，绕数都是$0$。绕每个整数的绕数给出从$\pi_1(M)$到无穷多个$\mathbb{Z}$的直和上的满同态，而后者不是有限生成的。
3. 它是$p(\widetilde S) = SU(n)$，由@thm:ccls-structure和@ex:ccls-unitary-structure得出。
:::

::: answer chk:ccls-pi1
1. 根是$\pm1$，余根是$\pm2$。所以$\mathbb{Z}\Phi^\vee = 2\mathbb{Z}$和$\pi_1(SO(3)) \cong \mathbb{Z}/2$。
2. 在$G$中，环是$\varphi_\alpha$作用下$SU(2)$中一个单连通空间中的环的像。在$T$中，环的类对应于$X_*(T)$和$\alpha^\vee \ne 0$的元素。
3. 这里 $\Phi = \varnothing$。所以 $Z(G) \cong \operatorname{Hom}(X^*(T), U(1)) \cong T$，而 $P^\vee = i\mathfrak{t}$给出 $Z(G) \cong i\mathfrak{t}/X_*(T) \cong T$。两者都说明这个群是阿贝尔群。
:::

::: answer chk:ccls-compact-form
1. 我们两次用到它。不可约根系恰有一个最高根，所以$\theta' = \varphi(\theta)$。又对简单的$L$和$L'$，$L \oplus L'$的理想只有$0$、$L$、$L'$和$L \oplus L'$。
2. $ih$、$e - f$和$i(e + f)$。例如$\sigma(e - f) = -f + e$和$\sigma(i(e + f)) = -i(-f - e) = i(e + f)$。
3. 它是$\dim_{\mathbb{C}}L = 2 + 12 = 14$。
:::

::: answer chk:ccls-root-datum
1. $SU(2)$的根是$\pm2$，余根是$\pm1$。$SO(3)$的根是$\pm1$，余根是$\pm2$。因此它们互为对偶。
2. $(\mathbb{Z}^r, \varnothing, \mathbb{Z}^r, \varnothing)$.
3. 条件3，因为$2$是$1$的有理倍数且不是$\pm1$。对于$\pm1$的余根为$\pm2$，对于$\pm2$的余根为$\pm1$，条件1和条件2成立。
4. $SU(2) \times SU(2)$，对每个因子应用第1条。
:::

::: answer chk:ccls-theorem
1. 否。环面是阿贝尔群，所以它唯一的内自同构是恒等映射。由于没有根，$\operatorname{Aut}(R)$就是$X^\vee \cong \mathbb{Z}^2$的全部自同构构成的群$GL(2, \mathbb{Z})$。
2. 根据根数据的定义，$\Phi^\vee$是群$X^\vee$的一个子集。
3. $X = X^\vee = \mathbb{Z}^2$，其根为$\pm\mathbf{e}_1, \pm\mathbf{e}_2$，余根为$\pm2\mathbf{e}_1, \pm2\mathbf{e}_2$。保持基$\{\mathbf{e}_1, \mathbf{e}_2\}$的自同构是恒等或交换。所以$\operatorname{Aut}(G)/\operatorname{Inn}(G)$的阶为$2$。
4. 是的，$U(2)$和$SO(3) \times U(1)$是一个例子，由@pit:ccls-coroots-needed得出。相同秩的所有格都是同构的，因此根和共根的位置具有重要意义。
:::

::: answer chk:ccls-table
1. 六，每个因数对应一个：$1, 2, 3, 4, 6, 12$是$12$的因数。
2. $B_6$和$C_6$，因为$6 \cdot 13 = 78$，以及$E_6$。对于$A_n$和$D_n$，维数跳过了$78$：是$63$和$80$，或者$66$和$91$。三种类型各有两类群。
3. $SO(4)$不是单群，因为它的李代数是$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$。$SO(3)$是单群，类型为$A_1$。
4. $B_1$是$A_1$型。而$D_2$的根是$\pm\mathbf{e}_1 \pm \mathbf{e}_2$，分成两个正交对。所以它是$A_1 \times A_1$，不是不可约的。
:::

::: answer chk:ccls-g2
1. $(e_2e_5)e_3 = e_7e_3 = e_4$，依据直线$(2, 5, 7)$和$(3, 4, 7)$。而$e_2(e_5e_3) = e_2e_6 = -e_4$，依据$(3, 6, 5)$和$(2, 4, 6)$。
2. $\mathbb{H}$的自同构由$i, j$的像$u, v$决定，而$(u, v)$可以是任意一对正交的虚四元数。以$u, v, uv$为列的矩阵是一个旋转，每个旋转都这样出现。所以这个群是$SO(3)$，它是连通的。
3. 它固定了$e_1$，因此是$SU(3)$的一个子群，作用于$\mathbb{C}^3$。它是固定一个单位向量的子群，所以是$SU(2)$。
4. 二。在$\mathbb{R}^7$中，$T$的固定向量是$u$的倍数，所以在$S^6$上的不动点是$\pm u$。
:::

::: answer chk:ccls-computing
1. 矩阵$(2\ 0)$的对角元素是$2$，所以$\pi_1 \cong \mathbb{Z}/2 \times \mathbb{Z}$。矩阵$(1\ 1)$的元素是$1$，所以$Z(G) \cong U(1)$。对任意$m \ge 2$，根都不是$m$乘以格中的某个元素，而余根是$(1, 0)$的两倍。所以这是$SO(3) \times U(1)$。
2. 没有行。因此返回$\pi_1 \cong \mathbb{Z}^r$和$Z(G) \cong U(1)^r$。
3. 固定$e_1$和$e_2$的子群是$SU(2)$，因此维数为$3$。
:::

## 练习题

::: solution exr:ccls-su6
$SU(6)$的中心是循环群，阶为$6$。它对每个$6$的因数$d$都有一个子群$\Gamma_d$，而$SU(6)$的一个自同构保持每个子群不变。因此共有四个群$SU(6)/\Gamma_d$。由@cor:ccls-semisimple可知，所有这些群都是紧致的。

| $d$ | 群 | $\pi_1$ | 中心 |
| --- | --- | --- | --- |
| $1$ | $SU(6)$ | $0$ | $\mathbb{Z}/6$ |
| $2$ | $SU(6)/\{\pm I\}$ | $\mathbb{Z}/2$ | $\mathbb{Z}/3$ |
| $3$ | $SU(6)/\Gamma_3$ | $\mathbb{Z}/3$ | $\mathbb{Z}/2$ |
| $6$ | $PSU(6)$ | $\mathbb{Z}/6$ | $0$ |

中心由$|Z(G)| \cdot |\pi_1(G)| = 6$在@thm:ccls-center中得出。
:::

::: solution exr:ccls-so3-u1
两个因子的坐标是$X_*(T) = \mathbb{Z}^2$。余根是$(\pm2, 0)$。所以图中画出了$\mathbb{Z}^2$的所有点，以及从原点沿第一轴的两支箭头，每支长两步。由@thm:ccls-fundamental-group得$\pi_1 \cong \mathbb{Z}^2/\mathbb{Z}(2, 0) \cong \mathbb{Z}/2 \times \mathbb{Z}$。
:::

::: solution exr:ccls-spin-centers
$\mathrm{Spin}(5)$具有类型$B_2$，$\mathrm{Spin}(7)$具有类型$B_3$。因此两个中心都具有阶$2$。$\mathrm{Spin}(6) \cong SU(4)$具有类型$A_3$，其中心是阶为$4$的循环群。商群分别为$SO(5)$、$SO(7)$和$PSU(4)$。群$SO(6)$位于$\mathrm{Spin}(6)$与$PSU(4)$之间。
:::

::: solution exr:ccls-octonion-product
我们有$1 \cdot e_2 = e_2$，$1 \cdot e_4 = e_4$，$e_1e_2 = e_3$和$e_1e_4 = e_5$。所以乘积是$e_2 + e_3 + e_4 + e_5$。范数是$N(1 + e_1) = 2$和$N(e_2 + e_4) = 2$，乘积的范数是$4 = 2 \cdot 2$。
:::

::: solution exr:ccls-u3-dual
数据是$X = X^\vee = \mathbb{Z}^3$，带有标准配对。根是六个向量$\mathbf{e}_j - \mathbf{e}_k$，且具有$j \ne k$，每个根都是其自身的余根。对偶数据具有相同的格点和相同的集合。因此，$\mathbb{Z}^3$的恒等映射是同构。

@prop:ccls-dual-invariants说明$Z(U(3)) \cong \operatorname{Hom}(\pi_1(U(3)), U(1))$。事实上$\pi_1(U(3)) \cong \mathbb{Z}$和$\operatorname{Hom}(\mathbb{Z}, U(1)) \cong U(1)$，而中心由标量构成。
:::

::: solution exr:ccls-psu3-dual
设$\Phi$是平面$E$中的根系$A_2$，其内积使得对所有根都有$(\alpha, \alpha) = 2$。我们用这个内积把$E$与其对偶等同。于是$\alpha^\vee = 2\alpha/(\alpha, \alpha) = \alpha$。所以$\mathbb{Z}\Phi^\vee = \mathbb{Z}\Phi$且$P^\vee = P$。

$SU(3)$是单连通的。所以它的数据是$(P, \Phi, \mathbb{Z}\Phi^\vee, \Phi^\vee) = (P, \Phi, \mathbb{Z}\Phi, \Phi)$。$PSU(3)$的中心是平凡的，所以它的数据是$(\mathbb{Z}\Phi, \Phi, P^\vee, \Phi^\vee) = (\mathbb{Z}\Phi, \Phi, P, \Phi)$。这两个互为对偶。
:::

::: solution exr:ccls-small
半单群的维数$\ell + |\Phi|$是@prop:ccls-table中若干数之和。最小的是$3$，对应$A_1$；$8$，对应$A_2$；$10$，对应$B_2$。所以在维数不超过$6$时，代数$\mathfrak{s}$是$0$、$\mathfrak{su}(2)$或$\mathfrak{su}(2) \oplus \mathfrak{su}(2)$。对于$\mathfrak{s} = \mathfrak{su}(2)$，我们用@prop:ccls-one-root，其中$k = \dim G - 3$；第三种情形用@prop:ccls-four-groups。

| $\dim G$ | 群 | 个数 |
| --- | --- | --- |
| $0$ | $\{e\}$ | $1$ |
| $1$ | $U(1)$ | $1$ |
| $2$ | $U(1)^2$ | $1$ |
| $3$ | $U(1)^3$, $SU(2)$, $SO(3)$ | $3$ |
| $4$ | $U(1)^4$, $SU(2) \times U(1)$, $SO(3) \times U(1)$, $U(2)$ | $4$ |
| $5$ | $U(1)^5$, $SU(2) \times U(1)^2$, $SO(3) \times U(1)^2$, $U(2) \times U(1)$ | $4$ |
| $6$ | $U(1)^6$，三个群满足$\mathfrak{s} = \mathfrak{su}(2)$和$k = 3$，以及在@prop:ccls-four-groups中的四个群 | $8$ |

维数不超过$8$的单群具有类型$A_1$和$A_2$。它们是$SU(2)$、$SO(3)$、$SU(3)$和$PSU(3)$，因为$2$和$3$各有2个因数。
:::

::: solution exr:ccls-su2-cubed
一个中心元素是$z = (\pm1, \pm1, \pm1)$，它生成$\{e, z\}$。$SU(2)^3$的一个自同构会置换三个因子，因为它会置换三个简单理想。它在因子中固定了元素$-1$，仅在此置换下成立。所有置换都会出现。因此，商群仅取决于符号$-1$的个数$m$在$z$中的情况，不同的$m$会产生非同构的群（@cor:lcor-equivalence）。

- $m = 0$: $SU(2)^3$.
- $m = 1$: $SO(3) \times SU(2)^2$.
- $m = 2$：$SO(4) \times SU(2)$，因为$(SU(2) \times SU(2))/\{\pm(1, 1)\} \cong SO(4)$。
- $m = 3$：$SU(2)^3/\{\pm(1, 1, 1)\}$，而它不是更小群的乘积。在具有这种李代数的两个非平凡连通群的乘积中，必有一个因子具有李代数$\mathfrak{su}(2)$。它的核将是该因子中心的一个子群$SU(2)$与其余两个因子中心的一个子群的乘积。但$\{e, (-1, -1, -1)\}$不是这种乘积。
:::

::: solution exr:ccls-outer-sun
由@cor:ccls-automorphisms可知，我们寻找保持基的$f \in \operatorname{Aut}(R)$。这样的$f$给出 Dynkin 图$A_{n-1}$的一个对称。单根张成$X \otimes \mathbb{R}$，因此该对称决定$f$。反过来，一个对称给出一个线性映射，它置换根并保持整数$\beta(\alpha^\vee)$。所以它保持$P$，且对$SU(n)$有$X^*(T) = P$成立。因此，该群就是该图的对称群。对$n \ge 3$，这是一条有$n - 1 \ge 2$个顶点的线段，除恒等外唯一的对称是反射。因此其阶为$2$。

映射$x \mapsto \bar x$把中心元素$\zeta I$送到$\bar\zeta I$，其中$\zeta = e^{2\pi i/n}$。当$n \ge 3$时，有$\bar\zeta \ne \zeta$。内自同构保持中心不动，因此复共轭不是内自同构。

对$n = 2$，该图只有一个顶点，所有自同构都是内自同构。此时$\bar x = JxJ^{-1}$，其中矩阵$J$如@eq:mtor-j所给。
:::

::: solution exr:ccls-not-a-group
若$N(x) = N(y) = 1$，则由@lem:ccls-octonion-rules可得$N(xy) = 1$。又$N(x) = 1$给出$\bar xx = x\bar x = 1$，并且$\bar x(xy) = y$、$(yx)\bar x = y$。所以$\bar x$是双侧逆元。由@pit:ccls-not-associative得$(e_1e_2)e_4 = e_7$和$e_1(e_2e_4) = -e_7$。因此单位八元数不满足结合律，它们不构成群。

假设李群$G$同胚于$S^7$。那么它紧致、连通且单连通，维数为$7$。由@cor:ccls-semisimple可知它是半单的。半单群的维数是@prop:ccls-table中若干维数之和。这些维数是$3$、$8$以及$10$起的数。它们之和都不等于$7$。矛盾。
:::

::: solution exr:ccls-spin7-s7
*第一部分.* 设$u, w \in S^6$是正交的。由@lem:ccls-octonion-rules可知，$L_u$是正交的，且$L_u^2 = -1$和$L_uL_w = -L_wL_u$成立。于是$L_uL_wL_u^{-1} = -L_w$，并且$L_uL_uL_u^{-1} = L_u$。由$r_uw = w$和$r_uu = -u$可知，这就是这两种情形的公式。两边关于$w \in \mathbb{R}^7$都是线性的，所以对所有$w$成立。

设$h \in O(8)$与所有$L_w$交换，并设$a = h(1)$。则对纯虚数$w$有$h(w) = hL_w1 = L_wh(1) = wa$。这对$w = 1$也成立，所以对所有$x$有$h(x) = xa$。由$h(ww') = w\,h(w')$可得：对所有纯虚数$w, w'$有$(ww')a = w(w'a)$。记$a = r + sb$，其中$r, s$是实数，$b$是虚数单位。若$s \ne 0$，则对所有纯虚数$w, w'$有$(ww')b = w(w'b)$。由@lem:ccls-basic-triples可知，某个自同构把$b$送到$e_4$，因此对所有$w, w'$也有$(ww')e_4 = w(w'e_4)$。这对$w = e_1$和$w' = e_2$不成立。所以$s = 0$且$h = r$；又因为$h$是正交的，所以$r = \pm1$。

*第二部分.* 设$D = \{L_uL_v : u, v \in S^6\}$。它紧致且连通，包含$L_uL_{-u} = 1$和$L_uL_u = -1$，并且$D^{-1} = D$和$-D = D$。由第一部分，
$$ (L_uL_v)L_w(L_uL_v)^{-1} = L_{r_ur_vw} . $$
每个$h \in H$都对应一个旋转$\rho(h) \in SO(7)$，使$hL_wh^{-1} = L_{\rho(h)w}$成立，而且$\rho \colon H \to SO(7)$是同态。每个$\mathbb{R}^7$的旋转都是至多三对反射的乘积。所以$\rho(D \cdot D \cdot D) = SO(7)$。由第一部分知，$\rho$的核是$\{\pm1\}$。所以$H = \pm D \cdot D \cdot D = D \cdot D \cdot D$，且$H$紧致且连通。由@thm:gsub-closed-subgroup知$H$是李群，而$\rho$是两叶覆叠映射。由于$\pi_1(SO(7))$的阶为$2$，两叶连通覆叠就是万有覆叠。所以$H \cong \mathrm{Spin}(7)$。

设$h \in H$满足$h(1) = 1$。则对纯虚数$w$有$h(w) = hL_w1 = L_{\rho(h)w}h(1) = \rho(h)w$成立。所以对所有$x$有$h(wx) = hL_wx = L_{\rho(h)w}h(x) = h(w)h(x)$成立，并且$h$是$\mathbb{O}$的自同构。现在设$g \in \operatorname{Aut}(\mathbb{O})$。该群连通，所以$g$作用在$\mathbb{R}^7$上，其行列式为$1$。存在$h \in H$，使得对纯虚数$w$有$\rho(h)w = g(w)$。由于$gL_wg^{-1} = L_{g(w)}$，映射$h^{-1}g$与所有$L_w$交换。所以$g = \pm h \in H$。因此，固定$1$的子群是$\operatorname{Aut}(\mathbb{O}) = G_2$。

$1$的轨道微分同胚于$H/G_2$（@prop:gsub-orbit）。其维数为$21 - 14 = 7$。所以它是$S^7$中的开集，并且紧致。由于$S^7$连通，这个轨道就是$S^7$。
:::

::: solution exr:ccls-trivial-center
设$Z(G) = \{e\}$。由@cor:ccls-semisimple知$G$是半单的，由@thm:ccls-classification知$X^*(T) = \mathbb{Z}\Phi$。设$\Phi_1, \dots, \Phi_m$为$\Phi$的不可约分量。设$G_j = S_j/Z(S_j)$，其中$S_j$是$\Phi_j$的单连通群。则$G_j$是单紧致李群，其特征格是$\mathbb{Z}\Phi_j$。乘积$G_1 \times \dots \times G_m$具有根系$\Phi$和特征格$\bigoplus_j\mathbb{Z}\Phi_j = \mathbb{Z}\Phi$。由于该群半单，余根由根决定。所以根数据同构，由@cor:ccls-isomorphic得$G \cong G_1 \times \dots \times G_m$。
:::

::: solution exr:ccls-weights
设$G$单连通，并设$\lambda \in P$是支配的。存在$\mathfrak{g}_{\mathbb{C}}$的一个有限维不可约模，其最高权为$\lambda$（@cor:hwm-finite-classification）。由@thm:lcor-integrate知它是$G$的一个表示的导数。该表示不可约，因为$G$连通，所以不变子空间相同。

现在设$P$的每个支配权都出现。那么每个基本权$\omega_i$都是$G$的某个表示的权。所以$e^{\omega_i}$是同态$T \to U(1)$，且$\omega_i \in X^*(T)$成立。$\omega_i$是$P$的一组基，所以$P \subseteq X^*(T)$。由@lem:ccls-center-bound得$X^*(T) = P$。由于$G$半单，由@cor:ccls-simply-connected可知它单连通。
:::

::: solution exr:ccls-aut-group
连通群$G$的自同构$\phi$由它的导数决定。所以$\operatorname{Aut}(G)$是$\operatorname{Aut}(\mathfrak{g})$的子群。

*$\operatorname{Aut}(\mathfrak{g})$.* 这是$GL(\mathfrak{g})$的闭子群。它保持 Killing 型，而该型是负定的。所以它紧致。它的李代数由$\mathfrak{g}$的导子组成，这些导子是映射$\operatorname{ad}X$（@thm:kill-derivations-inner）。所以它的单位连通分支是以$\operatorname{ad}\mathfrak{g}$为李代数的连通群。这就是$\operatorname{Ad}(G) \cong G/Z(G)$。由于该群紧致，它有有限个连通分支。

*$\operatorname{Aut}(G)$.* 设$q \colon \widetilde G \to G$是万有覆叠。每个$\psi \in \operatorname{Aut}(\mathfrak{g})$都是$\widetilde G$的自同构$\Psi$的导数；并且$\psi$属于$\operatorname{Aut}(G)$当且仅当$\Psi(\ker q) = \ker q$。群$\operatorname{Aut}(\mathfrak{g})$以这种方式置换有限群$Z(\widetilde G)$的元素。$\operatorname{Ad}(G)$的元素给出内自同构，而内自同构固定中心。所以$\operatorname{Aut}(G)$包含单位连通分支$\operatorname{Ad}(G)$，且它是该分支的有限多个陪集的并。因此它闭、紧致，单位连通分支为$\operatorname{Ad}(G) \cong G/Z(G)$。

对环面$U(1)^r$，该群是$GL(r, \mathbb{Z})$，它是离散的。对$r \ge 2$，该群是无限的。所以它有无穷多个连通分支，该命题不成立。对$r = 1$，该群是$\{\pm1\}$，该命题成立。
:::

::: solution exr:ccls-commuting
思路如下。我们写出$x = \exp(2\pi iH)$，并把$Z_G(x) \cap N(T)$的元素转化为固定$H$的仿射映射。我们证明这些映射是反射的乘积，且每个反射都来自$Z_G(x)$的单位连通分支。若$G$平凡，则无需证明。

*仿射群。* 设$T$是包含$x$的极大环面，设$V = i\mathfrak{t}$带有一个被$W$保持的标量积，并设$x = \exp(2\pi iH)$满足$H \in V$。对$\alpha \in \Phi$和$k \in \mathbb{Z}$，令$s_{\alpha,k}v = v - (\alpha(v) - k)\alpha^\vee$。这是关于超平面$M_{\alpha,k} = \{v : \alpha(v) = k\}$的正交反射，我们称之为墙。设$\mathcal{A}$是由映射$v \mapsto wv + c$组成的群，其中$w \in W$，$c \in \mathbb{Z}\Phi^\vee$。由于$s_{\alpha,k}s_{\alpha,0}$是平移$k\alpha^\vee$，群$\mathcal{A}$由这些$s_{\alpha,k}$生成。它置换墙，因为对所有根有$\alpha(\beta^\vee) \in \mathbb{Z}$。每个有界集只与有限多面墙相交。所有墙的补集的连通分支称为房。$\mathcal{A}$置换这些房。

*两点之间的一条墙。* 假设从$p$到$q$的线段穿过一条反射墙$s$，且两个点都不在该墙上。则$|sq - p| < |q - p|$，因为$sq$与$p$位于同一侧。设$C$为一个房间（alcove），设$\mathcal{A}'$为由$C$各墙的反射生成的群。设$C'$为另一个房间，$p \in C$和$q \in C'$。轨道$\mathcal{A}'q$是离散的，因此存在一点$aq$，它到$p$的距离最小。若$aq \notin C$，则$C$的一条墙把$p$与$aq$分开，沿它的反射会得到更小的距离。所以$aC' = C$，且$\mathcal{A}'$在房间之间是传递的。每条墙都是某个满足$a \in \mathcal{A}'$的房间$aC$的墙，所以沿它的反射等于$as a^{-1}$与某个房间$C$的墙的反射$s$的乘积。所以$\mathcal{A}' = \mathcal{A}$。

*保持一个 alcove（基本区域）的$\mathcal{A}$中元素是$1$。* 设$b \ne 1$，且$bC = C$。写成$b = s_1 \cdots s_m$，其中$s_i$是$C$的壁$M_i$中的反射，并取$m$尽可能小。在列表$C, s_1C, s_1s_2C, \dots, bC = C$中，alcove 编号为$i$和$i + 1$的由一堵壁隔开，即$s_1 \cdots s_{i-1}M_i$。第一个是$M_1$。当列表回到$C$时，它再次穿过$M_1$。所以对某个$i \ge 2$，有$s_1 \cdots s_{i-1}M_i = M_1$。对反射而言，这意味着$(s_1 \cdots s_{i-1})s_i(s_1 \cdots s_{i-1})^{-1} = s_1$。所以$s_1 \cdots s_i = s_1(s_1 \cdots s_{i-1}) = s_2 \cdots s_{i-1}$，而$b$是$m - 2$个反射的乘积。这是矛盾。

*固定$H$的映射。* 设$a \in \mathcal{A}$满足$aH = H$。我们断言$a$是若干个反射$s_{\alpha,k}$与$\alpha(H) = k$的乘积。设$B$为以$H$为中心的一个小球，它仅与经过$H$的墙相交，且设$C$为一个蜂窝（alcove），使得$H$在其闭包中。则$aC$也包含$H$在其闭包中。取$p \in C \cap B$和$q \in aC \cap B$。在经过$H$的墙上的反射生成的群保持$B$。如上所述，可找到该群中的元素$a'$，使得经过$H$的墙不将$p$与$a'q$分开。因此，没有任何墙能将它们分开，故$a'aC = C$与$a'a = 1$。这证明了上述断言。

$Z_G(x)$是连通的。设$K$为其恒等分量，且设$g \in Z_G(x)$。环面$T$和$gTg^{-1}$是$K$的最大环面，因此$cgTg^{-1}c^{-1} = T$对某个$c \in K$成立。于是我们可以假设$g \in N(T)$。设$w \in W$为$g$的类。由$gxg^{-1} = x$得$H - wH \in X_*(T)$，且$X_*(T) = \mathbb{Z}\Phi^\vee$，因为$G$是单连通的。所以$v \mapsto wv + (H - wH)$是$\mathcal{A}$中的一个元素，它固定$H$。根据断言$w$，$s_\alpha$是反射的乘积，其中$\alpha(H) \in \mathbb{Z}$成立。对于这样的$\alpha$，有$e^\alpha(x) = 1$，因此$x$与$\mathfrak{g}_{\pm\alpha}$可交换，且$\varphi_\alpha(SU(2)) \subseteq K$。所以$n_\alpha \in K$代表了$s_\alpha$。因此$w$在$K$中有一个代表元，且$g \in KT = K$。

*环面。* $y$位于紧致连通群$K = Z_G(x)$中。因此$y$位于$K$的某个极大环面$S$中。元素$x$在$K$的中心，所以由@cor:mtor-center可知$x \in S$。并且$S$位于$G$的某个极大环面中。

*$SO(3)$。* 这一说法在这里不成立。矩阵$\operatorname{diag}(1, -1, -1)$和$\operatorname{diag}(-1, -1, 1)$可交换。极大环面是一个圆，只有一个$2$阶元素，所以它不可能同时包含这两个矩阵。
:::

::: solution exr:ccls-triality
*自同构。* 设$G = \mathrm{Spin}(8)$和$L = \mathfrak{g}_{\mathbb{C}}$，共轭为$\sigma$。设$\alpha_1, \alpha_2, \alpha_3, \alpha_4$是一个基，其中$\alpha_2$是邓肯图$D_4$的中心。像证明@thm:ccls-uniqueness中一样，选取$e_i \in \mathfrak{g}_{\alpha_i}$和$f_i = -\sigma e_i$，使$[e_i, f_i] = \alpha_i^\vee$。满足$1 \mapsto 3 \mapsto 4 \mapsto 1$和$2 \mapsto 2$的置换$\pi$是这个图的一个对称。由@thm:ccls-isomorphism可知，存在$L$的自同构$\tau$，使$\tau e_i = e_{\pi(i)}$和$\tau f_i = f_{\pi(i)}$。映射$\tau^3$和$\sigma\tau\sigma^{-1}\tau^{-1}$固定所有$e_i$和$f_i$。所以$\tau^3 = 1$，且$\tau$与$\sigma$可交换，并把$\mathfrak{g}$映到自身。由于$G$是单连通的，$\tau$是$G$的某个$3$阶自同构的微分，我们也把这个自同构记作$\tau$。

*固定代数。* 设$\mathfrak{k} = \{X \in \mathfrak{g} : \tau X = X\}$。$12$个正根是：$\alpha_2$；三个$\alpha_i$；三个$\alpha_2 + \alpha_i$；三个$\alpha_2 + \alpha_i + \alpha_j$；$\beta = \alpha_1 + \alpha_2 + \alpha_3 + \alpha_4$和$\beta + \alpha_2$；其中$i, j \in \{1, 3, 4\}$互不相同。所以$\tau$有三个固定的正根和三个长度为$3$的轨道。对长度为$3$的轨道，三个根空间之和中的固定向量维数为$1$。

对固定根$\tau$，它在根空间上是恒等映射。对$\alpha_2$，这一点成立是因为$\tau e_2 = e_2$。设$y = [e_1, [e_3, [e_4, e_2]]]$。它不为$0$，因为$\alpha_2 + \alpha_4$、$\alpha_2 + \alpha_4 + \alpha_3$和$\beta$都是根。映射$\operatorname{ad}e_1$、$\operatorname{ad}e_3$和$\operatorname{ad}e_4$两两可交换，所以$\tau y = y$。并且$[e_2, y] \ne 0$也被固定。对负根，我们使用$\sigma$。

在$i\mathfrak{t}$上，固定向量是由$\alpha_2^\vee$和$\alpha_1^\vee + \alpha_3^\vee + \alpha_4^\vee$组合而成的。所以$\dim\mathfrak{k} = 2 + 2 \cdot (3 + 3) = 14$。

*类型。* 设$K_0$为固定群$K$的单位分量。它的李代数是$\mathfrak{k}$。设$R \in i\mathfrak{t}$满足对所有$i$都有$\alpha_i(R) = 1$。它被$\tau$固定，且在$R$处没有根取$0$。所以$R$在$\mathfrak{g}$中的中心化子是$\mathfrak{t}$，在$\mathfrak{k}$中是$\mathfrak{t}$的固定元素空间$\mathfrak{t}^\tau$。所以$\mathfrak{t}^\tau$是$\mathfrak{k}$的极大阿贝尔子代数，并且$K_0$的秩是$2$，有$14 - 2 = 12$个根。如果这些根只张成一条直线，就至多有两个根。所以它们构成秩为$2$、有$12$个根的根系，其类型是$G_2$（@thm:rsys-rank-two）。这种类型的紧致连通群唯一，因为$\mathbb{Z}\Phi = P$。所以$K_0 \cong G_2$。

*$K$是连通的。* 设$S$为$K_0$的极大环面，其李代数为$\mathfrak{t}^\tau$，并设$g \in K$。乘以$K_0$中的元素后，有$gSg^{-1} = S$。用$g$共轭会置换$K_0$的根，而且是线性的。它保持根系$G_2$，所以保持夹角；它还置换六个短根，这六个短根构成正六边形。所以它是这个六边形的至多$12$个对称之一。$G_2$的韦伊群阶为$12$，所以它包含所有这些对称。因此再乘以$K_0$中的元素后，元素$g$与$S$可交换。由于$R \in i\mathfrak{t}^\tau$，中心化子$Z_G(S)$的李代数是$\mathfrak{t}$。它是连通的（@thm:mtor-centralizer），所以就是$T$，因此$g$是$T$的固定元素。

由@lem:ccls-simply-connected-lattice可知，余根$\alpha_1^\vee, \dots, \alpha_4^\vee$是$X_*(T)$的一组基。因此$T \cong U(1)^4$，且$\tau$按$\pi$置换坐标。固定元素是$(t_1, t_2, t_1, t_1)$。它们构成一个连通群，其李代数为$\mathfrak{t}^\tau$，所以它就是$S$。因此$g \in S \subseteq K_0$，且$K = K_0 \cong G_2$。
:::

::: solution exr:ccls-lattices
兰兰用函数`Between`来做`TestBetween`对`examples/G12/rootdata`的测试。它以简单余根为基，找出卡坦矩阵各行之间以及与$\mathbb{Z}^\ell$之间的所有格。

| 类型 | $\pi_1$ | 中心 | 格的数量 |
| --- | --- | --- | --- |
| $A_5$ | $0$ | $\mathbb{Z}/6$ | $1$ |
| $A_5$ | $\mathbb{Z}/2$ | $\mathbb{Z}/3$ | $1$ |
| $A_5$ | $\mathbb{Z}/3$ | $\mathbb{Z}/2$ | $1$ |
| $A_5$ | $\mathbb{Z}/6$ | $0$ | $1$ |
| $D_4$ | $0$ | $(\mathbb{Z}/2)^2$ | $1$ |
| $D_4$ | $\mathbb{Z}/2$ | $\mathbb{Z}/2$ | $3$ |
| $D_4$ | $(\mathbb{Z}/2)^2$ | $0$ | $1$ |
| $D_5$ | $0$ | $\mathbb{Z}/4$ | $1$ |
| $D_5$ | $\mathbb{Z}/2$ | $\mathbb{Z}/2$ | $1$ |
| $D_5$ | $\mathbb{Z}/4$ | $0$ | $1$ |

对$D_4$，中间的三个格都属于$SO(8)$，由@ex:ccls-so8可知。在每一行中，$|\pi_1| \cdot |Z|$是卡坦矩阵的行列式，所以$6$、$4$和$4$。
:::

::: solution exr:ccls-lean
对四元数$a$和$b$，有$\overline{ab} = \bar b\bar a$。因此$|ab|^2 = ab\,\bar b\bar a = a|b|^2\bar a = |a|^2|b|^2$，因为实数$|b|^2$与$a$可交换。对带有整数坐标$a_n$的$a = a_1 + a_2i + a_3j + a_4k$，数$|a|^2$等于$a_1^2 + a_2^2 + a_3^2 + a_4^2$。如果$b$的坐标也是整数，那么$ab$的坐标也是整数。所以两个和的乘积是$ab$四个坐标的平方和。

在Lean中，我们将范数表示为四个平方的和，且`ring`验证了多项式的恒等式。

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

example (a b : ℍ[ℝ]) : normSq (a * b) = normSq a * normSq b := by
  simp only [normSq_def', re_mul, imI_mul, imJ_mul, imK_mul]
  ring
```

Mathlib 将 `normSq`定义为乘法映射，因此 `map_mul normSq a b`也是一个证明。
:::
