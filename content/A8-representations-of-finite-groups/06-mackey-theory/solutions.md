---
title: 答案与解法
---

## 检查你的理解

::: answer chk:mck-opening
1. 由于$C_3$是正规的，$C_3gC_3 = gC_3C_3 = gC_3$。因此，双陪集是两个陪集$C_3$和$(1\ 2)C_3$。
2. 这两个双陪集各有 $12$ 个元素。对于 $g = 1$，$H \cap Y = \{1, (1\ 2)\}$，因此 $|HY| = 6 \cdot 4/2 = 12$。另一个双陪集包含剩余的 $12$ 个元素。
3. $1$ 的双陪集是 $HK$。它恰好等于 $G$ 时，双陪集只有一个。
:::

::: answer chk:mck-formula
1. 这里 $K \backslash G / 1$ 是右陪集 $Ks$ 的集合，且 $K_s = 1$。所以 $\operatorname{Res}_K\chi_{\mathrm{reg}} = [G : K]\operatorname{Ind}_1^K 1$，它等于 $[G : K]$ 乘以 $K$ 的正则表示特征标。
2. 由于 $H$ 是正规子群，$HsH = sH$ 且 $H_s = H \cap sHs^{-1} = H$。每一项都是 $\operatorname{Ind}_H^H{}^s\psi = {}^s\psi$，每个陪集 $sH$ 对应一项。
3. 有两个双陪集 $S_3 \backslash S_4 / Y$（第6.1节检查题2）。每一项都等于 $\langle 1, 1 \rangle = 1$，所以答案是 $2$。确实，$\operatorname{Ind}_Y 1 = 1 + \chi_2 + \chi_3$ 且 $\operatorname{Ind}_{S_3}1 = 1 + \chi_3$。
:::

::: answer chk:mck-criterion
1. 这里 $H$ 是正规子群，不在 $H$ 中的元素构成一个陪集 $sH$。由于对 $h \in H$ 有 ${}^{sh}\psi = {}^s({}^h\psi) = {}^s\psi$，@prop:mck-normal-criterion 中对一个 $s$ 的检验就涵盖了全部情况。
2. 在 $D_6$ 中，${}^s\lambda_k = \lambda_{-k}$，而 $\lambda_{-k} \ne \lambda_k$ 当且仅当 $2k \not\equiv 0 \pmod 6$。所以 $\operatorname{Ind}\lambda_k$ 对 $k = 1, 2, 4, 5$ 不可约，对 $k = 0, 3$ 可约。
3. 取 $s \notin H$。在 $H_s$ 上，条件2中的两个限制都是平凡特征标，因此它们不互不相交。
:::

::: answer chk:mck-clifford
1. 阿贝尔群的每个不可约特征标都是线性的，所以 $\theta(1) = 1$。
2. 由 $\lambda_1(r) = i$ 和 $srs^{-1} = r^{-1}$ 得 ${}^s\lambda_1(r) = \lambda_1(r^{-1}) = -i$。所以 ${}^s\lambda_1 \ne \lambda_1$，且 $I_{D_4}(\lambda_1) = C_4$。
3. 由 @cor:mck-index-two，$\chi$ 在 $A_3$ 之外取值为 $0$ 时恰好分裂。这对度数为 $2$ 的特征标 $2, 0, -1$ 成立，它限制为 $A_3$ 上除 $1$ 以外的两个线性特征标。特征标 $1$ 和 $\operatorname{sgn}$ 仍然不可约。
:::

::: answer chk:mck-little-group
1. 记 $D_4 = C_4 \rtimes \langle s \rangle$。$\hat C_4$ 上的轨道是 $\{\lambda_0\}$、$\{\lambda_2\}$ 和 $\{\lambda_1, \lambda_3\}$。两个不动特征标的小群是 $C_2$，给出 $4$ 个线性特征标。这一对给出一个度数为 $2$ 的特征标。
2. 这里 $H$ 固定每个 $\lambda \in \hat A$。每个轨道只有一个特征标 $\lambda$，其小群为 $H$，所以不可约特征标是乘积 $\lambda\rho$，其中 $\lambda \in \hat A$，$\rho \in \operatorname{Irr}(H)$。
3. 它有 $q$ 个不可约特征标。用 $x \mapsto x + c$ 共轭把 $x \mapsto ax + b$ 变为 $x \mapsto ax + b + (1 - a)c$，用 $x \mapsto dx$ 共轭把它变为 $x \mapsto ax + db$。所以共轭类是：$\{1\}$，除 $1$ 以外的 $q - 1$ 个平移，以及对每个 $a \ne 1$，具有该 $a$ 的 $q$ 个映射。一共 $1 + 1 + (q - 2) = q$ 个共轭类。
:::

::: answer chk:mck-gl2
1. $|B| = q(q - 1)^2 = 36$，$|T| = (q - 1)^2 = 9$ 且 $|U| = q = 4$，所以 $9 \cdot 4 = 36$。
2. 不动直线是 $\langle e_1 \rangle$，特征值为 $a$，以及 $\langle e_2 \rangle$，特征值为 $b$。由于 $\det = ab$，所以 $W(\alpha, \beta) = \alpha(a)\beta(b) + \alpha(b)\beta(a)$。
3. 有 $q(q - 1)/2 = 6$ 个尖点特征标，每个的度数为 $q - 1 = 3$。
:::

## 练习题

::: solution exr:mck-s3-double-cosets
$1$ 的双陪集是 $H$，有 $2$ 个元素，且 $|H| \cdot |H|/|H \cap H| = 2$。对 $g = (1\ 3)$，$H \cap gHg^{-1} = \{1, (1\ 2)\} \cap \{1, (2\ 3)\} = 1$，所以 $|HgH| = 4$。它是 $H$ 的补集 $\{(1\ 3), (2\ 3), (1\ 2\ 3), (1\ 3\ 2)\}$。所以有两个双陪集，共 $2 + 4 = 6$ 个元素。
:::

::: solution exr:mck-a4-inertia
用 $(1\ 2\ 3)$ 共轭循环置换除 $1$ 以外的三个特征标（第6.4节）。所以 $A_4/V_4 \cong C_3$ 移动 $\mu$，且 $I_{A_4}(\mu) = V_4$。由 @prop:mck-normal-criterion，$\operatorname{Ind}\mu$ 不可约，其度数为 $[A_4 : V_4] = 3$。
:::

::: solution exr:mck-gl2-order
第一列是 $8$ 个非零向量之一，第二列是不在第一条直线上的 $9 - 3 = 6$ 个向量之一。所以 $|G| = 48$。又 $|B| = q(q - 1)^2 = 12$，且共有 $q + 1 = 4 = 48/12$ 条直线。由 @thm:mck-gl2-degrees，有 $2$ 个度数为 $1$ 的特征标，$2$ 个度数为 $3$ 的，$1$ 个度数为 $4$ 的，以及 $3$ 个度数为 $2$ 的。作为检验，$2 + 18 + 16 + 12 = 48$。
:::

::: solution exr:mck-s4-s3
映射 $gS_3 \mapsto g(4)$ 把 $S_4/S_3$ 与 $\{1, 2, 3, 4\}$ 一一对应，所以双陪集对应于 $S_3$ 的轨道 $\{4\}$ 和 $\{1, 2, 3\}$。它们是 $S_3$，有 $6$ 个元素；以及 $S_3(3\ 4)S_3$，有 $6 \cdot 6/2 = 18$ 个元素，因为 $S_3 \cap (3\ 4)S_3(3\ 4) = \{1, (1\ 2)\}$。该公式给出
$$ \operatorname{Res}_{S_3}\operatorname{Ind}_{S_3}^{S_4}1 = 1 + \operatorname{Ind}_{\{1, (1\ 2)\}}^{S_3}1 = 2 \cdot 1 + \chi, $$
在 $1$、$(1\ 2)$ 和 $(1\ 2\ 3)$ 处的取值分别为 $4, 2, 1$。这些是这些元素在 $\{1, 2, 3, 4\}$ 上不动点的个数。
:::

::: solution exr:mck-size-fibers
这个映射是满射。设 $h'gk' = hgk$。则 $h^{-1}h' = g(kk'^{-1})g^{-1}$，所以 $x = h^{-1}h'$ 属于 $H \cap gKg^{-1}$。反之，每个 $x \in H \cap gKg^{-1}$ 给出对 $(hx, g^{-1}x^{-1}gk)$，它映射到 $hxg \cdot g^{-1}x^{-1}gk = hgk$。这两条规则互为逆映射。所以每个纤维有 $|H \cap gKg^{-1}|$ 个元素，且 $|H|\,|K| = |HgK| \cdot |H \cap gKg^{-1}|$。
:::

::: solution exr:mck-normal-norm
由互反律以及第6.2节检查题2，可得
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \operatorname{Res}_H\operatorname{Ind}\psi, \psi \rangle_H = \sum_{sH \in G/H}\langle {}^s\psi, \psi \rangle_H. $$
若 $\psi$ 不可约，则每个 ${}^s\psi$ 也不可约。当 ${}^s\psi = \psi$ 时该项为 $1$，否则为 $0$（@thm:chor-orthogonality）。满足 ${}^s\psi = \psi$ 的陪集是 $H$ 在 $I_G(\psi)$ 中的陪集。所以范数为 $[I_G(\psi) : H]$，它等于 $1$ 当且仅当 $I_G(\psi) = H$。若 $\psi$ 可约，则 $sH = H$ 对应的项为 $\langle \psi, \psi \rangle \ge 2$，其余各项至少为 $0$（@cor:chor-multiplicity）。所以 $\operatorname{Ind}\psi$ 可约。结合 @thm:chor-irreducibility，这就证明了 @prop:mck-normal-criterion。
:::

::: solution exr:mck-rank-pairs
秩为 $\langle \pi, \pi \rangle$ 对于 $\pi = \operatorname{Ind}_H^G 1$（@prop:indr-rank）。通过 @cor:mck-intertwining 与 $K = H$ 和 $\psi = \varphi = 1$ 的作用，每一项都是 $\langle 1, 1 \rangle = 1$，因此秩为 $|H \backslash G / H|$。对于 $S_n$ 上的配对，设 $H = S_2 \times S_{n-2}$ 固定配对 $\{1, 2\}$。双余集对应于 $H$ 在配对上的轨道。一个配对与 $\{1, 2\}$ 相交于 $2$、$1$ 或 $0$ 个点，且 $H$ 在每种类型的配对上是传递的。对于 $n \ge 4$，三种类型均出现，因此秩为 $3$。
:::

::: solution exr:mck-affine-seven
该群的阶为 $42$。由第6.5节检查题3，共轭类是 $\{1\}$，除 $1$ 以外的 $6$ 个平移，以及对每个 $a \in \{3, 2, 6, 4, 5\}$，$x \mapsto ax + b$ 个映射 $7$。各类的大小为 $1, 6, 7, 7, 7, 7, 7$。元素 $3$ 生成 $(\mathbb{Z}/7)^{\times}$，且对 $k = 1, \dots, 5$ 有 $3^k = 3, 2, 6, 4, 5$。设 $\omega = e^{2\pi i/6}$。由 @prop:mck-affine-group，特征标表为

| | $1$ | $x + b$ | $3x + b$ | $2x + b$ | $6x + b$ | $4x + b$ | $5x + b$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $\chi_j$ | $1$ | $1$ | $\omega^j$ | $\omega^{2j}$ | $\omega^{3j}$ | $\omega^{4j}$ | $\omega^{5j}$ |
| $\psi_6$ | $6$ | $-1$ | $0$ | $0$ | $0$ | $0$ | $0$ |

其中 $j = 0, \dots, 5$。对 $j \ne j'$，$42\langle \chi_j, \chi_{j'} \rangle = 1 + 6 + 7\sum_{k=1}^{5}\omega^{(j - j')k} = 7 - 7 = 0$。另外，$42\langle \chi_j, \psi_6 \rangle = 6 - 6 = 0$，$42\langle \psi_6, \psi_6 \rangle = 36 + 6 = 42$，且 $42\langle \chi_j, \chi_j \rangle = 7 + 35 = 42$。
:::

::: solution exr:mck-steinberg-norm
对第6.6节表中四个族的“类大小乘以 $|\mathrm{St}|^2$”求和：
$$ |G|\,\langle \mathrm{St}, \mathrm{St} \rangle = (q - 1)q^2 + \frac{(q - 1)(q - 2)}{2}q(q + 1) + \frac{q(q - 1)}{2}q(q - 1). $$
结果是 $\frac{q(q - 1)}{2}\bigl(2q + (q^2 - q - 2) + (q^2 - q)\bigr) = q(q - 1)(q^2 - 1) = |G|$。含一个块的族增加 $0$。
:::

::: solution exr:mck-index-two-induction
设$s \notin N$。由于${}^s\psi = \psi$，由@exr:mck-normal-norm可知$\operatorname{Ind}\psi$的范数为$[I_G(\psi) : N] = 2$。因此$\operatorname{Ind}\psi = \chi_1 + \chi_2$，其中$\chi_1, \chi_2$是互异的不可约特征。由@prop:indr-push-pull可知$\varepsilon \cdot \operatorname{Ind}\psi = \operatorname{Ind}(\psi \cdot \operatorname{Res}\varepsilon) = \operatorname{Ind}\psi$，所以乘以$\varepsilon$会置换$\{\chi_1, \chi_2\}$。现在由@thm:mck-formula得$\operatorname{Res}_N\operatorname{Ind}\psi = 2\psi$，且$\langle \operatorname{Res}\chi_i, \psi \rangle = \langle \chi_i, \operatorname{Ind}\psi \rangle = 1$。所以$\operatorname{Res}\chi_1 = \operatorname{Res}\chi_2 = \psi$。由于$\operatorname{Res}\chi_1$不可约，由@cor:mck-index-two得$\chi_1\varepsilon \ne \chi_1$。因此$\chi_1\varepsilon = \chi_2$。
:::

::: solution exr:mck-compute
测试`TestGL2`（位于`examples/A8/mackey/mackey_test.go`）对$p = 3, 5, 7$调用`Principal`，并从`Degrees`起对次数排序。它找到$8$、$24$和$48$个特征。对于$q = 3$，次数是$1, 1, 2, 2, 2, 3, 3, 4$。对于$q = 5$，次数是：$1$为1，出现$4$次；$5$为5，出现$6$次；且$4 + 160 + 100 + 216 = 480$。对于$q = 7$，次数是：$1$为1，出现$6$次；$7$为7，出现$8$次；且$6 + 756 + 294 + 960 = 2016$。尖点特征数分别为$3$、$10$和$21$，即$q(q - 1)/2$。`Principal`在内部检查所保留的特征是否标准正交，并检查尖点次数平方乘以个数是否等于其余部分。
:::

::: solution exr:mck-lean-double-coset
```lean
import Mathlib.GroupTheory.DoubleCoset

example {G : Type*} [Group G] (H K : Subgroup G) (a : G) :
    a ∈ DoubleCoset.doubleCoset a (H : Set G) K := by
  exact DoubleCoset.mem_doubleCoset_self H K a
```
该引理把$a = 1 \cdot a \cdot 1$写成$1 \in H$和$1 \in K$。引理`DoubleCoset.doubleCoset_eq_of_mem`说明：$b \in HaK$时$HbK = HaK$，因此两个双陪集要么相等，要么不相交。
:::

::: solution exr:mck-intertwining-direct
由@def:indr-induced-character，
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\varphi \rangle = \frac{1}{|G|\,|H|\,|K|}\sum_{g, x, y \in G}\psi^{\circ}(x^{-1}gx)\overline{\varphi^{\circ}(y^{-1}gy)}. $$
令$g = xhx^{-1}$，并令$z = y^{-1}x$。对每个$z$，有$|G|$对$(x, y)$，故和为$\frac{1}{|H|\,|K|}\sum_{z \in G}f(z)$，其中$f(z) = \sum_{h \in H}\psi(h)\overline{\varphi^{\circ}(zhz^{-1})}$。由于$\psi$和$\varphi$是类函数，故对$k \in K$有$f(kzh') = f(z)$，且$h' \in H$。于是$f$在每个$KsH$上为常数，而该集合由@prop:mck-double-coset-size知有$|K|\,|H|/|K_s|$个元素。又$shs^{-1} \in K$当且仅当$shs^{-1} \in K_s$，故$f(s) = |K_s|\,\langle {}^s\psi, \varphi \rangle_{K_s}$。求和即得@cor:mck-intertwining。

为验证公式，设$\varphi \in \operatorname{Irr}(K)$。由互反律，$\operatorname{Res}_K\operatorname{Ind}\psi$与$\varphi$的内积是左边，$\sum_s\operatorname{Ind}_{K_s}^K\operatorname{Res}{}^s\psi$与$\varphi$的内积是右边。$K$上的两个类函数若与$\operatorname{Irr}(K)$中每个元素的内积都相同，则它们相等（@thm:chor-basis）。
:::

::: solution exr:mck-clifford-module
对于$n \in N$和$w \in W$，$n(gw) = g(g^{-1}ng)w \in gW$，因为$g^{-1}ng \in N$。所以$gW$是$N$-稳定的。映射$w \mapsto gw$是从${}^gW$到$gW$的线性双射，它将作用${}^g\sigma(n)w = (g^{-1}ng)w$转化为在$gW$上的作用$n$。所以$gW \cong {}^gW$，且$gW$是不可约的。和$\sum_g gW$非零且$G$-稳定，因此它是$V$。根据$N$上的马沙克定理（@thm:msk-maschke），不可约$N$-子空间的和是这些子空间的直和，因此$\operatorname{Res}_N V = \bigoplus_{g \in R}gW$对一个集合$R$成立。

对$\theta \in \operatorname{Irr}(N)$，令$V_\theta$为特征为$\theta$的$N$-子空间的和。由第一步，$g$把$V_\theta$映满$V_{{}^g\theta}$。每个直和项$gW$的特征为${}^g\theta_W$，其中$\theta_W$是$W$的特征。所以非零部分是这些$V_{{}^g\theta_W}$，且$G$在它们上传递。 $V_{\theta_W}$的稳定子为$I_G(\theta_W)$。对模来说，这就是@thm:mck-clifford。
:::

::: solution exr:mck-little-group-count
第一部分的证明同正文。$A$中每个元素都固定$\hat A$中每个特征，所以$G_i$是$\lambda_i$在$G$中的稳定子。对$\operatorname{Res}_A\operatorname{Ind}_{G_i}^G$应用@thm:mck-formula。因为$A$正规且$A \subseteq G_i$，所以$AsG_i = sG_i$和$A_s = A$。因此$\operatorname{Res}_A\theta_{i, \rho} = \rho(1)\sum_{sG_i}{}^s\lambda_i$，即$\rho(1)$乘以轨道上$\lambda_i$之和。$\theta_{i, \rho}$的每个不可约成分限制到$A$后，都落在该轨道内。因此对$i \ne j$，$\theta_{i, \rho}$和$\theta_{j, \rho'}$没有公共成分，且$\langle \theta_{i, \rho}, \theta_{j, \rho'} \rangle = 0$。

现在设$i = j$，并记$\eta = \tilde\lambda_i\tilde\rho$和$\eta' = \tilde\lambda_i\tilde\rho'$。由互反律，$\langle \theta_{i, \rho}, \theta_{i, \rho'} \rangle = \langle \operatorname{Res}_{G_i}\operatorname{Ind}\eta, \eta' \rangle$。对$H = K = G_i$使用@thm:mck-formula，$s = 1$对应的项为$\eta$。对$s \notin G_i$，有$A \subseteq K_s$，同样可证该项限制到$A$是特征${}^{xs}\lambda_i$之和，其中$xs \notin G_i$，所以它不是$\lambda_i$。但$\operatorname{Res}_A\eta' = \rho'(1)\lambda_i$。因此这些项与$\eta'$正交，并且
$$ \langle \theta_{i, \rho}, \theta_{i, \rho'} \rangle = \langle \eta, \eta' \rangle_{G_i} = \langle \tilde\rho, \tilde\rho' \rangle_{G_i} = \langle \rho, \rho' \rangle_{H_i}, $$
这是因为$|\tilde\lambda_i| = 1$，且$\tilde\rho\overline{\tilde\rho'}$在$A$的陪集上为常数。所以这些$\theta_{i, \rho}$标准正交：它们不可约且互不相同，次数为$[G : G_i]\rho(1) = [H : H_i]\rho(1)$。证明后的计数给出$\sum\theta_{i, \rho}(1)^2 = |G|$。由@cor:chor-sum-squares，$G$没有遗漏任何不可约特征。
:::

::: solution exr:mck-borel
记$u(b) = \begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$和$t = \operatorname{diag}(a, d)$。则$tu(b)t^{-1} = u(ab/d)$。按@prop:mck-affine-group证明中的$\tau_c(u(b)) = \tau(cb)$处理，得${}^t\tau_c = \tau_{cd/a}$。因此$T$在$\hat U$上有两个轨道。轨道$\{\tau_0\}$的小群为$T$，它给出$B$的$(q - 1)^2$个线性特征，这些特征在$U$上都为$1$。满足$c \ne 0$的特征$\tau_c$组成的轨道（共$q - 1$个特征）的小群为$Z = \{aI\}$，阶为$q - 1$，它给出$q - 1$个次数为$[T : Z] = q - 1$的特征。验证一下：$(q - 1)^2 + (q - 1)(q - 1)^2 = |B|$。

设$\chi$是尖点特征。若$\operatorname{Res}_B\chi$有线性成分，则该成分在$U$上为$1$，从而给出一个被$U$固定的向量。这是不可能的，所以每个成分的次数都是$q - 1$。由于$\chi(1) = q - 1$，$\operatorname{Res}_B\chi$是一个不可约特征。
:::

::: solution exr:mck-cuspidal-values
用第6.6节的类表。每个椭圆类是某个元素$\zeta \in E^{\times} \setminus F^{\times}$的共轭类，它与$E^{\times}$的交为$\{\zeta, \zeta^q\}$。因此，关于$\{\zeta, \zeta^q\}$的函数在椭圆类上的和，等于其在$E^{\times} \setminus F^{\times}$上的和的一半。对$a \in F$，$a^q = a$，所以在$F^{\times}$上$\varphi^q = \varphi$。

范数。令$\mu = \varphi\,\overline{\varphi^q}$，它是$E^{\times}$上不同于$1$的线性特征，且$\mu = 1$在$F^{\times}$上。则$|\varphi(\zeta) + \varphi(\zeta^q)|^2 = 2 + 2\operatorname{Re}\mu(\zeta)$，且$\sum_{E^{\times} \setminus F^{\times}}\mu = 0 - (q - 1)$。所以椭圆和为$\frac{1}{2}\bigl(2(q^2 - q) - 2(q - 1)\bigr) = (q - 1)^2$，并且
$$ |G|\,\langle \chi_{\varphi}, \chi_{\varphi} \rangle = (q - 1)(q - 1)^2 + (q - 1)(q^2 - 1) + q(q - 1)(q - 1)^2 = q(q - 1)^2(q + 1). $$

列表中的1至3。由@thm:mck-principal-series的第4部分，$W(\alpha, \beta)$在$(q + 1)\alpha\beta(a)$处的值为$aI$，在$\alpha\beta(a)$处的值为$J(a)$，在椭圆类上的值为$0$；而$\chi_{\varphi}$在分裂类上的值为$0$。设$s = \sum_{a \in F^{\times}}\varphi(a)\overline{\alpha\beta(a)}$，则内积乘以$|G|$等于$(q - 1)(q + 1)s - (q^2 - 1)s = 0$。对$\alpha(\det)$，令$s' = \sum_a\varphi(a)\overline{\alpha(a^2)}$。标量和一类块的贡献给出$(q - 1)s' - (q^2 - 1)s'$。范数$N(\zeta) = \zeta^{q+1}$满足$\det\zeta = N(\zeta)$，且$\varphi \ne \alpha \circ N$，因为$\alpha \circ N$在$\zeta \mapsto \zeta^q$下不变。所以$\sum_{E^{\times}}\varphi\,\overline{\alpha \circ N} = 0$，且椭圆类的贡献给出$-q(q - 1)(0 - s') = q(q - 1)s'$。总和为$0$。因为$\alpha(\det)\mathrm{St} = W(\alpha, \alpha) - \alpha(\det)$，它也正交。

两个角色。设$\varphi' \notin \{\varphi, \varphi^q\}$和$s = \sum_{F^{\times}}\varphi\overline{\varphi'}$。则$\varphi'^q \notin \{\varphi, \varphi^q\}$成立，因为$x^{q^2} = x$在$E$上。因此四个乘积$\varphi\overline{\varphi'}$、$\varphi\overline{\varphi'^q}$、$\varphi^q\overline{\varphi'}$、$\varphi^q\overline{\varphi'^q}$之和为$0$除以$E^{\times}$，且每个乘积之和为$s$除以$F^{\times}$。总和为$(q - 1)^2s + (q^2 - 1)s + q(q - 1)\frac{1}{2}(-4s) = (q - 1)s\bigl((q - 1) + (q + 1) - 2q\bigr) = 0$。

来源表明$\chi_{\varphi}$是特征的整数线性组合。范数为$1$，且$\chi_{\varphi}(1) = q - 1 > 0$，故由@prop:chor-virtual-irreducible它不可约；又因它不在列表中，所以是尖点的。
:::

::: solution exr:mck-tensor
由@prop:indr-push-pull对$K \le G$，得$\operatorname{Ind}_K\varphi \cdot \operatorname{Ind}_H\psi = \operatorname{Ind}_K(\varphi \cdot \operatorname{Res}_K\operatorname{Ind}_H\psi)$。将$\operatorname{Res}_K\operatorname{Ind}_H\psi$展开，使用@thm:mck-formula。由@prop:indr-push-pull对$K_s \le K$，得$\varphi \cdot \operatorname{Ind}_{K_s}^K\operatorname{Res}{}^s\psi = \operatorname{Ind}_{K_s}^K(\operatorname{Res}_{K_s}\varphi \cdot \operatorname{Res}{}^s\psi)$。然后@prop:indr-transitivity得出该定理。

对$\psi = \varphi = 1$，左边是$\pi_{G/H}\pi_{G/K}$，即$G$在$G/H \times G/K$上的置换特征，因为$g$固定一对当且仅当它同时固定这对中的两项。$G$在数对上的每个轨道都包含一对$(sH, K)$，且两对$(sH, K)$和$(s'H, K)$属于同一轨道当且仅当$KsH = Ks'H$。$(sH, K)$的稳定子是$K \cap sHs^{-1} = K_s$。因此该定理将作用按轨道分解；每个轨道同构于$G/K_s$，其置换特征为$\operatorname{Ind}_{K_s}^G 1$。
:::
