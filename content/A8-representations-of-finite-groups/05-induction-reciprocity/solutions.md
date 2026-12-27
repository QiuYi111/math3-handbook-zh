---
title: 答案与解法
---

## 自测

::: answer chk:indr-opening
1. $S_3$中的元素$1$、$(1\ 2)$和$(1\ 2\ 3)$分别属于$S_4$的类$1$、$(1\ 2)$和$(1\ 2\ 3)$。因此$\operatorname{Res}\chi_3 = 3, 1, 0$。这是$S_3$在$\{1, 2, 3\}$上的特征标，等于$1 + \chi$。
2. 一个线性特征是一个同态 $G \to \mathbb{C}^{\times}$。它在 $H$ 上的限制是一个同态 $H \to \mathbb{C}^{\times}$，因此它是 $H$ 的一个线性特征。
3. 由于$|G| = 2|H|$和$\langle \chi, \chi \rangle = 1$，
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\Bigl(|G| - \sum_{g \notin H}|\chi(g)|^2\Bigr) = 2 - \frac{1}{|H|}\sum_{g \notin H}|\chi(g)|^2. $$
若对某个$g \notin H$有$\chi(g) \ne 0$，则范数小于$2$。范数是正整数，因此等于$1$，由@thm:chor-irreducibility可知$\operatorname{Res}\chi$不可约。
:::

::: answer chk:indr-induced
1. $(1\ 2)(3\ 4)$所在的类有$3$个元素，全在$V_4$中。因此该处的值是$\frac{24}{4 \cdot 3} \cdot 3 = 6$。在$1$处的值是$6$，其余各类都与$V_4$不相交。因此$\operatorname{Ind}1 = 6, 0, 6, 0, 0$，它等于$1 + \operatorname{sgn} + 2\chi_2$。
2. 如果$H$正规且$g \notin H$，那么对所有$x$都有$x^{-1}gx \notin H$。因此每一项$\psi^{\circ}(x^{-1}gx)$都等于$0$。
3. 不是。$\operatorname{Ind}\psi$的次数是$2\psi(1)$，是偶数。
:::

::: answer chk:indr-reciprocity
1. 在$\bar\lambda$处唯一的边指向$\chi$，因此$\operatorname{Ind}\bar\lambda = \chi$。由类公式，在$1$处值为$2$，在$r$处值为$\frac{6}{3 \cdot 2}(\omega^2 + \omega) = -1$，在反射处值为$0$。
2. 如果$\psi = \psi_1 + \psi_2$，其中$\psi_1$和$\psi_2$是特征标，那么$\operatorname{Ind}\psi = \operatorname{Ind}\psi_1 + \operatorname{Ind}\psi_2$是两个特征标之和，因此是可约的。
3. 所有不可约特征$\mu$属于$G$都是线性的。由互反性可知，$\langle \operatorname{Ind}\lambda, \mu \rangle_G = \langle \lambda, \operatorname{Res}\mu \rangle_H$，当$\operatorname{Res}\mu = \lambda$时为$1$，否则为$0$。因此，$\operatorname{Ind}\lambda$是$\mu$与$\operatorname{Res}\mu = \lambda$的和，其度数$[G : H]$等于它们的个数。
:::

::: answer chk:indr-permutation
1. 元素$(1\ 2)$固定$\{\{1, 2\}, \{3, 4\}\}$，并交换对$\{\{1, 3\}, \{2, 4\}\}$与$\{\{1, 4\}, \{2, 3\}\}$。因此稳定子有$2$个轨道，秩为$2$，依据@prop:indr-rank。
2. 一个点的稳定子是平凡的，因此它在$n$上具有$C_n$个轨道，秩为$n$。此外$\pi = n, 0, \dots, 0$和$\langle \pi, \pi \rangle = n^2/n = n$。
3. 该群在$n(n - 1)$个不同的有序点对上是传递的。由轨道-稳定子定理，轨道的大小整除$|G|$。
:::

::: answer chk:indr-tables
1. $(1\ 2)(3\ 4)$所在的类与$C_3$不相交。$A_4$中$(1\ 2\ 3)$所在的类有$4$个元素，与$C_3$只交于$(1\ 2\ 3)$，因此该处的值为$\frac{12}{3 \cdot 4} = 1$，$(1\ 3\ 2)$也是如此。因此$\operatorname{Ind}1 = 4, 0, 1, 1 = 1 + \psi$。
2. 子群$\langle i \rangle$是阿贝尔群，指数为$2$，因此每个次数最多为$2$。由$8 = \sum \chi(1)^2$和$5$个类，次数为$1, 1, 1, 1, 2$。
3. 两者在$4$处的值都是$1$，在$T$外都是$0$。在平移上，值是$\frac{20}{5 \cdot 4}$乘以$\zeta^{2b}$对$b \ne 0$的和，即$\zeta^2 + \zeta^4 + \zeta + \zeta^3 = -1$。
:::

::: answer chk:indr-artin-brauer
1. 在$E = C \times P$中，循环因子$C$与$C$交换，也与$P$交换，因此它是中心的。$S_3$的中心是平凡的，所以$C = 1$和$S_3 = P$就构成一个$p$-群。但$|S_3| = 6$。
2. 在$1, g, g^2, g^3$、$\theta_{C_4} = 0, 4, 0, 4$和$2 - 2\lambda_2 = 2 - 2, 2 + 2, 2 - 2, 2 + 2$处。
3. $\operatorname{Ind}$把特征标映为特征标，即诱导表示的特征标，并且它是线性的。因此它把特征标之差映为特征标之差。
:::

::: answer chk:indr-functions
1. 当$H = G$时，有$f(x) = \sigma(x)f(1)$，所以$f$由$f(1)$决定，并且每个$w \in W$都给出这样的一个$f$。另外$(g \cdot f)(1) = f(g) = \sigma(g)f(1)$，所以$f \mapsto f(1)$与$G$交换。
2. $\dim F = [G : H]\dim W = 3$.
3. 固定的$f$对所有$x, g$满足$f(xg) = f(x)$，因此它是常数，而且这些常数属于$F$。不动空间的维数是$1 = \langle \pi, 1 \rangle$。
:::

## 练习题

::: solution exr:indr-c3-trivial
在$1$处的值是$2$。在$r$处，类$\{r, r^2\}$包含于$C_3$，值为$\frac{6}{3 \cdot 2}(1 + 1) = 2$。在反射处的值是$0$。因此$\operatorname{Ind}1 = 2, 0, 2 = 1 + \operatorname{sgn}$。在@fig:indr-reciprocity中，位于$1 \in \operatorname{Irr}(C_3)$的边通向$1$和$\operatorname{sgn}$。
:::

::: solution exr:indr-regular
对于$H = 1$，$\operatorname{Ind}1(g) = \sum_{x \in G}1^{\circ}(x^{-1}gx)$，当$g = 1$时等于$|G|$，否则等于$0$。这正是$\chi_{\mathrm{reg}}$。由互反律，$\langle \operatorname{Ind}_1^G 1, \chi \rangle_G = \langle 1, \operatorname{Res}\chi \rangle_1 = \chi(1)$。
:::

::: solution exr:indr-s4-d4
在$S_4$中，$r^2 = (1\ 3)(2\ 4)$和$(1\ 2)(3\ 4)$都是双换位，$r$是一个$4$-循环，$(1\ 3)$是一个换位。因此限制是
$$ 1 \mapsto 1, \quad \operatorname{sgn} \mapsto 1, 1, -1, -1, 1 = \lambda_3, \quad \chi_2 \mapsto 2, 2, 0, 0, 2 = 1 + \lambda_3, $$
$$ \chi_3 \mapsto 3, -1, -1, 1, -1 = \rho + \lambda_2, \qquad \chi_3' \mapsto 3, -1, 1, -1, -1 = \rho + \lambda_1. $$
互反律从$D_4$这一侧读出相同的重数：
$$ \operatorname{Ind}1 = 1 + \chi_2, \quad \operatorname{Ind}\lambda_1 = \chi_3', \quad \operatorname{Ind}\lambda_2 = \chi_3, \quad \operatorname{Ind}\lambda_3 = \operatorname{sgn} + \chi_2, \quad \operatorname{Ind}\rho = \chi_3 + \chi_3'. $$
次数是$3, 3, 3, 3, 6$，是$D_4$中次数的$[S_4 : D_4] = 3$倍。
:::

::: solution exr:indr-gl2-lines
$\mathbb{F}_2^2$的每条线都只含一个非零向量，因此这$3$条线就是那$3$个非零向量。若一个矩阵固定所有这些线，它就固定了一组基，因此是$I$，并且该作用是忠实的。由于$|\mathrm{GL}_2(\mathbb{F}_2)| = (4 - 1)(4 - 2) = 6$，该作用给出到$S_3$的同构。于是$\pi = 3, 1, 0$和$\pi - 1 = 2, 0, -1 = \chi$。
:::

::: solution exr:indr-transitivity-modules
定义$\Phi(g \otimes (h \otimes w)) = gh \otimes w$。该表达式在内张量积中对$\mathbb{C}[K]$平衡，在外张量积中对$\mathbb{C}[H]$平衡：$gh' \otimes (h \otimes w)$和$g \otimes (h'h \otimes w)$都映到$gh'h \otimes w$。因此$\Phi$是良定义的，并且与$G$交换。映射$\Phi'(g \otimes w) = g \otimes (1 \otimes w)$也是良定义的，因为$gk \otimes (1 \otimes w) = g \otimes (k \otimes w) = g \otimes (1 \otimes kw)$。于是$\Phi\Phi' = 1$，并且$\Phi'\Phi(g \otimes (h \otimes w)) = gh \otimes (1 \otimes w) = g \otimes (h \otimes w)$。对于特征标，这一结论也可由@prop:indr-transitivity和@cor:chor-determines推出。
:::

::: solution exr:indr-push-pull-modules
设$\Phi(g \otimes (w \otimes v)) = (g \otimes w) \otimes gv$。对$h \in H$，$gh \otimes (w \otimes v)$和$g \otimes (hw \otimes hv)$都映到$(gh \otimes w) \otimes ghv$，因此$\Phi$良定义。它与$G$交换：元素$g'$把$g \otimes (w \otimes v)$映到$g'g \otimes (w \otimes v)$，而$\Phi$再把它映到$(g'g \otimes w) \otimes g'gv = g'\bigl((g \otimes w) \otimes gv\bigr)$。它是满射，因为$(g_i \otimes w) \otimes v = \Phi(g_i \otimes (w \otimes g_i^{-1}v))$。两边维数都是$[G : H]\dim W\dim V$，因此$\Phi$是同构。其特征标形式是@prop:indr-push-pull。
:::

::: solution exr:indr-rank-reciprocity
元素$g$固定$X \times Y$的$\pi_X(g)\pi_Y(g)$个点。这些值是整数，因此由Burnside引理，$\langle \pi_X, \pi_Y \rangle = \frac{1}{|G|}\sum_g \pi_X(g)\pi_Y(g)$是$X \times Y$上的轨道数。由$\pi_X = \operatorname{Ind}_H^G 1$，互反性给出$\langle 1, \operatorname{Res}\pi_Y \rangle_H$，即$H$作用于$Y$的轨道数。对于$S_4$的点和边，有$\frac{1}{24}(4 \cdot 6 + 6 \cdot 2 \cdot 2) = 2$。点$4$的稳定子$S_3$在边上给出两类轨道：“经过$4$的边”和“不经过$4$的边”。
:::

::: solution exr:indr-dihedral
交换子$srs^{-1}r^{-1} = r^{-2}$生成$\langle r^2 \rangle$，其为正规子群，且$D_n/\langle r^2 \rangle$的阶为$4$，所有平方元皆平凡。因此，四个一维特征将$r$和$s$独立地映射到$\pm 1$，依据@prop:rgal-linear-abelianization。根据第5.5节，$\operatorname{Ind}\lambda_k$的范数为$1$当且仅当$2k \not\equiv 0$，即当$k \ne 0, n/2$成立。对于$1 \le k < l \le n/2 - 1$，互反律给出$\langle \operatorname{Ind}\lambda_k, \operatorname{Ind}\lambda_l \rangle = \langle \lambda_k, \lambda_l + \lambda_{-l} \rangle = 0$，因为$k \not\equiv \pm l$。因此，这些$n/2 - 1$个次数为$2$的特征彼此不同。由于$4 + 4(n/2 - 1) = 2n$，该列表由@cor:chor-sum-squares完成。
:::

::: solution exr:indr-affine-p
平移构成循环正规子群$T \cong C_p$，阶为$p - 1$，且$F/T \cong (\mathbb{Z}/p)^{\times}$。用$x \mapsto cx$共轭$x \mapsto x + b$得到$x \mapsto x + cb$，因此非平凡平移构成一个共轭类，交换子充满$T$。所以$F$有$p - 1$个一维特征标。映射$x \mapsto ax + b$满足$a \ne 1$，它固定$b/(1 - a)$，并与$x \mapsto ax$共轭。它的中心化子是$\{x \mapsto a'x\}$，所以它的共轭类有$p$个元素，即映射$x \mapsto ax + b$。这样得到$1 + 1 + (p - 2) = p$个类；此外还有一个不可约特征标，其次数为$d$，且$p(p - 1) = (p - 1) + d^2$，所以$d = p - 1$。设$\theta(x \mapsto x + b) = \zeta^b$，其中$\zeta = e^{2\pi i/p}$。则$\operatorname{Ind}_T\theta$在$1$处取值$p - 1$，在平移上取值$\frac{p(p - 1)}{p(p - 1)}\sum_{b \ne 0}\zeta^b = -1$，在其他处取值$0$。它的范数为$\frac{(p - 1)^2 + (p - 1)}{p(p - 1)} = 1$。
:::

::: solution exr:indr-q8
这些类是$\{1\}$、$\{-1\}$、$\{\pm i\}$、$\{\pm j\}$和$\{\pm k\}$。商群$Q_8/\{\pm 1\}$的阶为$4$，且其中所有元素的平方都是单位元，所以它是$V_4$。它的四个特征标给出$1, 1, \pm 1, \pm 1, \pm 1$，后三个的乘积等于$1$。设$\lambda(i) = i$定义在$\langle i \rangle$上。类公式给出$\operatorname{Ind}\lambda = 2, -2, 0, 0, 0$：在$-1$处的值是$\frac{8}{4 \cdot 1}\lambda(-1) = -2$，在$\pm i$处是$\frac{8}{4 \cdot 2}(i - i) = 0$。其范数为$\frac{1}{8}(4 + 4) = 1$，而$4 + 4 = 8$补全了特征标表。
:::

::: solution exr:indr-compute
测试`TestS5Pairs`（在`examples/A8/induce/induce_test.go`中）验证了这一点。它把每个置换在$10$个点上延拓到这些点的对，用`Closure`构造$S_5$，并对点和点对调用`PermRank`。在类型$1^5$、$2\,1^3$、$3\,1^2$、$2^2\,1$、$4\,1$、$3\,2$和$5$的类上，类大小为$1, 10, 20, 15, 30, 20, 24$时，点对给出$\pi = 10, 4, 1, 2, 0, 1, 0$。
$$ \langle \pi, \pi \rangle = \tfrac{1}{120}(100 + 160 + 20 + 60 + 20) = 3. $$
由$\chi_4 = 4, 2, 1, 0, 0, -1, -1$，得$\langle \pi, \chi_4 \rangle = \frac{1}{120}(40 + 80 + 20 - 20) = 1$。所以$\chi_5 = \pi - 1 - \chi_4 = 5, 1, -1, 1, -1, 1, 0$，其范数为$\frac{1}{120}(25 + 10 + 20 + 15 + 30 + 20) = 1$。测试验证$1$、$\chi_4$和$\chi_5$是标准正交的。对于$A_5$，测试`TestA5SixPoints`找出$6$个阶为$5$的子群，让$A_5$通过共轭作用于这些子群，并求出秩为$2$，因此由@thm:indr-doubly-transitive，该作用是双传递的。
:::

::: solution exr:indr-lean-char-tensor
```lean
import Mathlib.RepresentationTheory.Character

example {k G V W : Type*} [Field k] [Group G] [AddCommGroup V] [Module k V]
    [AddCommGroup W] [Module k W] [FiniteDimensional k V] [FiniteDimensional k W]
    (ρ : Representation k G V) (σ : Representation k G W) (g : G) :
    (ρ.tprod σ).character g = ρ.character g * σ.character g := by
  rw [Representation.char_tensor, Pi.mul_apply]
```
引理`Representation.char_tensor`给出函数相等：$\chi_{\rho \otimes \sigma} = \chi_\rho \cdot \chi_\sigma$。`Pi.mul_apply`计算两个函数的乘积在$g$处的值。
:::

::: solution exr:indr-doubly-transitive-commutant
设$P_g$是$g$的置换矩阵。则$(P_gTP_g^{-1})_{gx, gy} = T_{x, y}$，所以$T$与所有$P_g$交换当且仅当$T_{gx, gy} = T_{x, y}$。这样的$T$在$G$作用于$X \times X$的每个轨道上为常数。$r$个轨道的指示矩阵构成一组基，因此该空间的维数为$r$。由@prop:chor-hom-dim，这个维数是$\dim \operatorname{End}_G(\mathbb{C}X) = \langle \pi, \pi \rangle$。
:::

::: solution exr:indr-artin-span
设$\varphi$是类函数，且对每个这样的$A$和$\lambda$，有$\langle \varphi, \operatorname{Ind}_A\lambda \rangle_G = 0$。由互反性，对$A$的每个一维特征标$\lambda$，有$\langle \operatorname{Res}_A\varphi, \lambda \rangle_A = 0$。这些是$A$的类函数的一组基（@thm:chor-basis和@thm:rgal-abelian-degree-one），所以$\operatorname{Res}_A\varphi = 0$。每个$g$属于循环子群$\langle g \rangle$，所以$\varphi(g) = 0$。张成空间的正交补是$0$，所以张成空间包含所有类函数。
:::

::: solution exr:indr-function-character
陪集$Hg_i^{-1}$无重叠地覆盖$G$，因此$F = \bigoplus_i F_i$，且$f \mapsto f(g_i^{-1})$把$F_i$等同于$W$。函数$g \cdot f$的支集在$(\text{support of } f)g^{-1}$上，所以$g$把$F_i$映到$F_j$，且$Hg_i^{-1}g^{-1} = Hg_j^{-1}$，即$gg_iH = g_jH$。只有满足$g_i^{-1}gg_i \in H$的$F_i$才对迹有贡献。对它们，
$$ (g \cdot f)(g_i^{-1}) = f\bigl((g_i^{-1}gg_i)g_i^{-1}\bigr) = \sigma(g_i^{-1}gg_i)f(g_i^{-1}), $$
所以$F_i$的迹是$\psi(g_i^{-1}gg_i)$。和是$\sum_i \psi^{\circ}(g_i^{-1}gg_i) = \operatorname{Ind}\psi(g)$。
:::

::: solution exr:indr-normal-restriction
对于$h \in H$，每一个$x^{-1}hx$都在$H$中。写出$x = g_iy$用$y \in H$。然后
$$ \operatorname{Ind}\psi(h) = \frac{1}{|H|}\sum_i\sum_{y \in H}\psi(y^{-1}g_i^{-1}hg_iy) = \sum_i \psi(g_i^{-1}hg_i) = \sum_i \psi^{g_i}(h). $$
每个$\psi^g$都是$H$的不可约特征标，范数为$\psi$，且对$y \in H$有$\psi^{gy} = \psi^g$。于是由互反律，$\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle = \langle \psi, \sum_i \psi^{g_i} \rangle$是满足$\psi^g = \psi$的陪集$gH$的个数。它等于$1$当且仅当对所有$g \notin H$都有$\psi^g \ne \psi$。在$D_n$中，$\lambda_k^s = \lambda_{-k}$，它与$\lambda_k$不同当且仅当$2k \not\equiv 0$。在$F_{20}$中，由$x \mapsto ax$实施共轭把$\theta$送到$b \mapsto \zeta^{b/a}$，而后者与$\theta$不同当$a \ne 1$。
:::

::: solution exr:indr-brauer-reduction
1. $V$对加法和取负封闭。对于$\chi \in R(G)$，@prop:indr-push-pull给出$\chi \cdot \operatorname{Ind}_E\varphi = \operatorname{Ind}_E(\varphi \cdot \operatorname{Res}\chi)$，且$\varphi \cdot \operatorname{Res}\chi \in R(E)$。
2. 循环群$A$对每个素数$p$都是初等群：它是其Sylow$p$子群与一个阶与$p$互素的循环群的乘积。@thm:indr-artin的证明写成$|G| \cdot 1 = \sum_A \operatorname{Ind}_A\theta_A$，其中$\theta_A \in R(A)$。
3. 没有素数$p$同时整除$|G|$和$m_p$，因为当$p$整除$|G|$时，$p \nmid m_p$。所以存在整数$a$和$b_p$，满足$a|G| + \sum_p b_pm_p = 1$，且$1 = a|G| \cdot 1 + \sum_p b_pm_p \cdot 1 \in V$。包含$1$的理想是$R(G)$。
4. 每个$\varphi \in R(E)$都是$E$的不可约特征标的整数线性组合，每个形如$\operatorname{Ind}_{E'}^E\lambda$。初等群的子群$E'$是初等群。由@prop:indr-transitivity，$\operatorname{Ind}_E^G\operatorname{Ind}_{E'}^E\lambda = \operatorname{Ind}_{E'}^G\lambda$。所以$G$的每个特征标都是如@thm:indr-brauer的整数线性组合。Brauer证明的难点在于$m_p$的存在性[@serre1977，第10章]。
:::

::: solution exr:indr-frobenius-1898
1. 对于$\chi \in \operatorname{Irr}(G)$，$\langle \operatorname{Ind}\psi, \chi \rangle = \langle \psi, \operatorname{Res}\chi \rangle_H$是至少为$0$的整数，因为二者都是$H$的特征标（@cor:chor-multiplicity）。由@thm:chor-basis，$\operatorname{Ind}\psi = \sum_\chi \langle \operatorname{Ind}\psi, \chi \rangle\chi$，这是次数为$[G : H]\psi(1) > 0$的特征标。
2. $\langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\bigl(|G| - \sum_{g \notin H}|\chi(g)|^2\bigr) = [G : H] - \frac{1}{|H|}\sum_{g \notin H}|\chi(g)|^2$。等号成立当且仅当对所有$g \notin H$，有$\chi(g) = 0$。
3. $\chi_2 = 2, 0, 2, -1, 0$在奇置换处取值为$0$。其限制$\lambda + \bar\lambda$的范数为$2 = [S_4 : A_4]$。
:::
