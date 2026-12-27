---
title: 答案与解法
---

## 自我检测

::: answer chk:abc-zero
1. 值为$d$的常值映射：它将$a$和$b$映射到基点$d$。
2. 不是。域的同态保持特征，所以不存在同时到$\mathbb{F}_2$和$\mathbb{Q}$的域同态。因此没有始对象，也没有零对象。
3. 集合$\operatorname{Hom}(0, 0)$只有一个元素，它既是$1_0$也是$0_{0, 0}$。若$1_X = 0_{X, X}$，则每个$f \colon X \to Y$都满足$f = f \circ 1_X = f \circ 0 = 0$，所以$\operatorname{Hom}(X, Y)$只有一个元素，且$X$是始对象。对偶地，$X$是终对象，因此它是零对象。
:::

::: answer chk:abc-additive
1. $i_1(x) = (x, 0)$，$i_2(y) = (0, y)$，$p_1(x, y) = x$和$p_2(x, y) = y$。然后$p_1 i_1 = 1$，$p_2 i_2 = 1$，$p_2 i_1 = 0$，$p_1 i_2 = 0$和$(i_1 p_1 + i_2 p_2)(x, y) = (x, 0) + (0, y) = (x, y)$。
2. 矩阵 $\left(\begin{smallmatrix} 1 & -h \\ 0 & 1 \end{smallmatrix}\right)$。由 @prop:abc-matrices 知，两种顺序的乘积中的元素分别为 $1$、$h - h = 0$、$0$ 和 $1$。
3. 不是。它唯一的对象$\ast$满足$1 \ne 0$，所以它不是零对象。若双积$\ast \oplus \ast = \ast$存在，就需要整数满足$p_1 i_1 = 1$，即$i_1 = \pm 1$，又要满足$p_2 i_1 = 0$，即$p_2 = 0$。这与$p_2 i_2 = 1$矛盾。
:::

::: answer chk:abc-kernels
1. 核是 $\{0, 3, 6, 9\} \cong \mathbb{Z}/4$。像是 $\{0, 4, 8\}$，所以余核是 $(\mathbb{Z}/12)/\{0, 4, 8\} \cong \mathbb{Z}/4$。
2. 子群$A_3$是正规的，因此余核是符号映射$S_3 \to S_3 / A_3 \cong \mathbb{Z}/2$。
3. 核由$(-2, 1)$生成，因为$2 \cdot (-2) + 4 \cdot 1 = 0$，且各数最大公约数为$1$。像是$2 \mathbb{Z}$，所以余核是$\mathbb{Z}/2$。
:::

::: answer chk:abc-abelian
1. 核是 $\{0, 4, 8\}$，且 $\bar f(x + \{0, 4, 8\}) = 2x$。它将 $0$、$1$、$2$ 和 $3$ 的陪集映射到 $0$、$2$、$4$ 和 $6$。
2. 不是：它的余核$\mathbb{Q}/\mathbb{Z}$不是$0$。核是$0$，所以余像是$\mathbb{Z}$。像是$\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$的核，即$\mathbb{Z}$，而$\bar f = 1$。
3. 像是$\{(2a, 4a)\}$，命题@prop:abc-free-not-abelian证明中的集合$S$是$\mathbb{Z} (1, 2)$。所以余核是$\mathbb{Z}^2 \to \mathbb{Z}$，即$(x, y) \mapsto y - 2x$。在$\mathsf{Ab}$中，余核是$\mathbb{Z} \oplus \mathbb{Z}/2$。
:::

::: answer chk:abc-exact
1. 是。因为$4 \cdot 3 = 12$，映射$x \mapsto 4x$是良定义的；它是单射，像是$\{0, 4, 8\}$。这正是模$4$约化映射的核，而该映射是满射。
2. $\operatorname{Hom}(\mathbb{Z}/3, A)$是由满足$3a = 0$的$a$组成的集合。由此得到$0 \to \mathbb{Z}/3 \to \{0, 4, 8\} \to 0 \to 0$，且第一个映射$x \mapsto 4x$是同构。所以这个序列也是右正合的。由于$\mathbb{Z}/12 \cong \mathbb{Z}/3 \oplus \mathbb{Z}/4$，该序列分裂。
3. 是。$f \oplus f$的核与像分别是$f$的核与像之和。因此一个序列正合，当且仅当它的倍增序列正合。
:::

::: answer chk:abc-chase
1. 第一部分未使用$a_5$。
2. 六个群是 $\ker a = \ker b = \mathbb{Z}$, $\ker c = \mathbb{Z}/2$, $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}$和$\operatorname{coker} c = \mathbb{Z}/2$。计算$\delta(1)$时，将$1$提升到$y = 1$。然后$b(y) = 0 = i'(0)$，因此$\delta = 0$。序列$\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2$是精确的。
3. 这里$A = B = \mathbb{Z}$、$C = 0$、$a = b = 3$和$c = 0$。所有核都是$0$、$\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}/3$和$\operatorname{coker} c = 0$。序列是$0 \to 0 \to 0 \to \mathbb{Z}/3 \xrightarrow{1} \mathbb{Z}/3 \to 0$。
:::

::: answer chk:abc-embedding
1. 若$F(X) = 0$，则$F(1_X) = 1_{F(X)} = 0 = F(0_{X, X})$。由于$F$是忠实的，故$1_X = 0$，且$X$是零对象。
2. 否。一个映射$\mathbb{Z} \oplus \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}$是整数构成的$2 \times 2$矩阵，函子的像由矩阵$\left(\begin{smallmatrix} n & 0 \\ 0 & n \end{smallmatrix}\right)$组成。交换$\left(\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\right)$不在像中。
3. 追击给出$\delta$作为一个模的同态$F(\ker c) \to F(\operatorname{coker} a)$。满射性给出一个$\mathcal{A}_0$的态射，该态射将$F$映射到它。
:::

## 练习题

::: solution exr:abc-module-zero
零模对每个模都有恰好一个同态，从每个模到它也有恰好一个同态，因此它是零对象。零态射$M \to 0 \to N$将$m$映射到$0$，再映射到$0$，因此它是$\operatorname{Hom}(M, N)$的零元。在交换带单位元环的范畴中，$\mathbb{Z}$是初始对象，零环是终端对象。零对象应当与两者同构。但不存在从零环到$\mathbb{Z}$的同态，因为这会将$1 = 0$映射到$1 \ne 0$。因此不存在零对象。
:::

::: solution exr:abc-kernel-equalizer
$f$和$0$的等化子是一个满足$f e = 0 e = 0$的态射$e$，使得每个满足$f g = 0 g = 0$的$g$都恰好以一种方式通过$e$分解。这正是核的定义。这里$(f - g)(x, y) = -2x + 2y$，核为$\{(t, t)\}$。所以等化子是$\mathbb{Z} \to \mathbb{Z}^2$，$t \mapsto (t, t)$，并且确实有$f(t, t) = 2t = g(t, t)$。
:::

::: solution exr:abc-biproduct-z2
由@thm:abc-biproduct，$B$是由入射映射$i_1$和$i_2$构成的余积。方程$p_1 i_1 = 1$和$p_1 i_2 = 0$由余积的泛性质的唯一性确定了$p_1$，同样地也确定了$p_2$。这里$p_1(x, 0) = x$和$p_1(x, x) = 0$给出$p_1(0, 1) = 0 - 1 = 1$，因此$p_1(a, b) = a + b$。而$p_2(x, 0) = 0$和$p_2(x, x) = x$给出$p_2(a, b) = b$。验证：$(i_1 p_1 + i_2 p_2)(a, b) = (a + b, 0) + (b, b) = (a + 2b, b) = (a, b)$。
:::

::: solution exr:abc-three-groups
1. 在每一点上都是精确的。映射$x \mapsto 3x$是单射，像为$\{0, 3\}$，它是模$3$约化的核，而约化是满射。
2. 精确于$\mathbb{Z}/2$和第一个$\mathbb{Z}/4$：第一个映射的像为$\{0, 2\}$，即第二个映射的核。它在最后一个$\mathbb{Z}/4$处不精确，因为第二个映射的像$\{0, 2\}$并非整个$\mathbb{Z}/4$。
3. 在两个内层位置上精确，因为$x \mapsto 2x$在$\mathbb{Z}/4$上的像和核都是$\{0, 2\}$。
:::

::: solution exr:abc-epi-cancel
若$f$是满的且$h f = 0 = 0 f$，则$h = 0$。反之，若$h f = h' f$，则$(h - h') f = 0$，所以$h = h'$。一个态射$h$通过$Y \to 0$分解，当且仅当$h = 0$，所以$Y \to 0$是$f$的余核，当且仅当每个满足$h f = 0$的$h$都有$0$。在$S_3$中，$(1\,2)$的共轭是三个对换，它们生成$S_3$。因此$\{e, (1\,2)\}$的正规闭包是$S_3$，余核是$S_3 \to 0$。包含映射不是满射，所以由@thm:cat-epi-grp可知它不是满态射。
:::

::: solution exr:abc-finite-abelian
有限阿贝尔群的子群、商和有限直和都是有限的。所以这个满子范畴包含 $0$、双积，以及 $\mathsf{Ab}$ 的核与余核。在 $\mathsf{Ab}$ 中且落在该子范畴内的核，也是该子范畴中的核；余核也是如此。所以余像、像以及映射 $\bar f$ 都与 $\mathsf{Ab}$ 中的相同，而映射 $\bar f$ 是同构。由 @thm:abc-coimage-image，该子范畴是阿贝尔的，且包含函子保持核与余核，所以它是正合的。阶为 $p$ 的幂的群以同样的方式封闭，所以它们也构成一个阿贝尔范畴。有限循环群则不是。该子范畴中 $\mathbb{Z}/2$ 与 $\mathbb{Z}/2$ 的双积满足 $\mathsf{Ab}$ 中的五个等式，所以它同构于 $\mathbb{Z}/2 \oplus \mathbb{Z}/2$，而后者不是循环群。所以该子范畴不是加性范畴。
:::

::: solution exr:abc-grp-not-additive
假设$\mathsf{Grp}$具有预加法结构。积$\mathbb{Z}/2 \times \mathbb{Z}/2$存在，所以由@thm:abc-biproduct，它也会是$\mathbb{Z}/2$和$\mathbb{Z}/2$的余积。余积在同构意义下唯一，而$\mathsf{Grp}$中的余积是自由积$\mathbb{Z}/2 \ast \mathbb{Z}/2$。它是无限的，因为单词$abab \cdots ab$是约化的且互不相同。阶为$4$的群不与它同构。对于第二部分，恒等映射与自身的逐点乘积是$x \mapsto x^2$。于是$(1\,2)^2 (2\,3)^2 = e$，但$((1\,2)(2\,3))^2$是一个$3$-轮换的平方，它不是$e$。所以$x \mapsto x^2$不是$S_3$的同态。
:::

::: solution exr:abc-hom-not-right-exact
一个映射$\mathbb{Z}/2 \to A$是满足$2a = 0$的元素$a$。所以$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$和$\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$，结果是$0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0$。它在前三个位置精确，但在$\mathbb{Z}/2$处不精确，因为$0 \to \mathbb{Z}/2$不是满射。函子$\operatorname{Hom}(-, \mathbb{Z})$给出$0 \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to 0$，即$0 \to 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$，因为$h \mapsto h \circ 2$使每个元素翻倍。乘以$2$不是满射，所以序列在右端不精确。
:::

::: solution exr:abc-split-additive
函子$F$保持和、复合、零元和恒等态射。因此，$F(i_1)$、$F(i_2)$、$F(p_1)$和$F(p_2)$满足五个方程，而$F(A \oplus C)$是$F(A)$和$F(C)$的双积。在任意双积中，序列$0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$是精确的。确实，$i_1$是单射，因为$p_1 i_1 = 1$；$p_2$是满射，因为$p_2 i_2 = 1$；且$p_2 i_1 = 0$。若$p_2 h = 0$，则$h = (i_1 p_1 + i_2 p_2) h = i_1 (p_1 h)$，所以$i_1$是$p_2$的核。分裂精确序列与这样的序列同构，且$F$保持序列的同构。在最后一部分，$- \otimes \mathbb{Z}/2$将$0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$映射到$\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$，且第一个映射不是单射。该序列不分裂。
:::

::: solution exr:abc-prove-biproduct
设 $g_1 \colon A \to Y$ 和 $g_2 \colon B \to Y$，并令 $u = g_1 p_1 + g_2 p_2$。则 $u i_1 = g_1 p_1 i_1 + g_2 p_2 i_1 = g_1$，同理可得 $u i_2 = g_2$。若 $v i_1 = g_1$ 且 $v i_2 = g_2$，则 $v = v (i_1 p_1 + i_2 p_2) = g_1 p_1 + g_2 p_2 = u$。因此 $A \oplus B$ 是一个余积。对于 $n$ 个对象，给定 $f_j \colon X \to A_j$，令 $u = \sum_j i_j f_j$。则 $p_k u = f_k$，且每个 $v$ 与 $p_k v = f_k$ 对所有 $k$ 均满足 $v = \sum_j i_j p_j v = u$。余积的论证同样适用于 $u = \sum_j g_j p_j$。
:::

::: solution exr:abc-prove-five
设 $u \in B_3$。由于 $a_4$是满射，存在 $x_4 \in A_4$使得 $g_3(u) = a_4(x_4)$。则 $a_5(f_4(x_4)) = g_4(a_4(x_4)) = g_4(g_3(u)) = 0$，所以 $f_4(x_4) = 0$，因为 $a_5$是单射。由在 $A_4$处的精确性，存在 $x_3 \in A_3$使得 $x_4 = f_3(x_3)$。则 $g_3(a_3(x_3)) = a_4(f_3(x_3)) = g_3(u)$，所以 $g_3(u - a_3(x_3)) = 0$。由在 $B_3$处的精确性，存在 $w \in B_2$使得 $u - a_3(x_3) = g_2(w)$。由于 $a_2$是满射，存在 $x_2 \in A_2$使得 $w = a_2(x_2)$。则 $a_3(f_2(x_2)) = g_2(a_2(x_2)) = u - a_3(x_3)$，所以 $u = a_3(x_3 + f_2(x_2))$。因此 $a_3$是满射。
:::

::: solution exr:abc-prove-snake
在$\ker b$处：复合$\ker a \to \ker b \to \ker c$是$p i = 0$。设$y \in \ker b$且$p(y) = 0$。则$y = i(x)$对某个$x \in A$成立，且$i'(a(x)) = b(i(x)) = 0$，所以$a(x) = 0$，因为$i'$是单射。因此$y$来自$\ker a$。

在$\operatorname{coker} b$处：复合由$p' i' = 0$诱导。设$v \in B'$满足$p'(v) \in \operatorname{im} c$，例如$p'(v) = c(z)$。由于$p$是满射，存在$y \in B$使得$z = p(y)$，且$p'(v) = c(p(y)) = p'(b(y))$成立。因此存在$x \in A'$使得$v - b(y) = i'(x)$成立，且$v$在$\operatorname{coker} b$中的类是$x + \operatorname{im} a$的像。

如果$i$是单射，则它的限制$\ker a \to \ker b$也是单射。如果$p'$是满射，则每个$w \in C'$都是某个$v$的$p'(v)$，因此$w$在$\operatorname{coker} c$中的类是$v$的类的像。
:::

::: solution exr:abc-prove-adjoint
由@thm:adj-preserves-limits的对偶，左伴随保持所有余极限。$f$的余核是$f$与$0$的余等化子，并且等于$F(0) = 0$，因为$F$是加性的。所以$F$将$f$的余核送到$F(f)$的余核。如果$A \to B \to C \to 0$是正合的，则$B \to C$是$A \to B$的余核。因此$F(B) \to F(C)$是$F(A) \to F(B)$的余核，且$F(A) \to F(B) \to F(C) \to 0$是正合的。
:::

::: solution exr:abc-prove-coimage
$f$的核是包含映射$k \colon \ker f \to M$。由@def:abc-kernel之后的第一个实例，其上核是商映射$q \colon M \to M / \ker f$。因此$\operatorname{coim} f = M / \ker f$。$f$的上核是$N \to N / f(M)$，其核是$f(M)$的包含映射$i$。因此$\operatorname{im} f = f(M)$。映射$\bar f$是满足$i \bar f q = f$的唯一映射，所以$\bar f(m + \ker f) = f(m)$。这是@thm:modh-isomorphism-theorems的同构。范畴$\mathsf{Mod}_R$是可加的，具有核与上核，且每个$\bar f$都是同构，因此由@thm:abc-coimage-image知它是阿贝尔范畴。
:::

::: solution exr:abc-grothendieck
1. 直和$\bigoplus_i A_i$是余积，因此 AB3 成立。有向集合$I$上的余极限是所有满足$x \in A_i$的对$(i, x)$构成的集合，其中两个对相等，当且仅当它们在某个$A_k$中的像一致，且$k$高于这两个下标。余极限与上核交换，因此序列的余极限在中间和右端精确。对于左端，设$x \in A_i$映射到$B_j$的余极限中的$0$。那么它在某个$B_k$中的像是$0$，从而在$A_k$中的像是$0$，因为$A_k \to B_k$是单射。所以$x$在余极限中等于$0$。这就是 AB5。直和是其有限部分和的有向余极限，而有限个单态射的和仍是单态射，因此 AB4 成立。
2. 阿贝尔群的精确序列的乘积是精确的，因为乘积的核与像逐坐标计算。这就是 AB4*。对于 AB5*，取$n$上的极限，包含映射为$p^{n + 1} \mathbb{Z} \to p^n \mathbb{Z}$，映射$\mathbb{Z}$取恒等，约化映射为$\mathbb{Z}/p^{n + 1} \to \mathbb{Z}/p^n$。极限依次为$\bigcap_n p^n \mathbb{Z} = 0$、$\mathbb{Z}$，最后得到$\mathbb{Z}_p$-进整数群$p$。群$\mathbb{Z}_p$不可数，而$\mathbb{Z}$可数，因此$\mathbb{Z} \to \mathbb{Z}_p$不是满射。极限序列$0 \to 0 \to \mathbb{Z} \to \mathbb{Z}_p \to 0$不精确。
3. 假设有限群$C$是可数多个$\mathbb{Z}/2$的余积。那么$\operatorname{Hom}(C, \mathbb{Z}/2)$将与$\mathbb{Z}/2$中元素构成的无限序列的集合一一对应。但$C$有限，所以$\operatorname{Hom}(C, \mathbb{Z}/2)$有限。
:::

::: solution exr:abc-mitchell
设$\mathcal{B}_0$是由$S$和一个零对象生成的满子范畴。给定$\mathcal{B}_n$，对$\mathcal{B}_n$中每个态射取一个核与一个余核，并对每一对对象取一个双积。设$\mathcal{B}_{n + 1}$是由这些对象与$\mathcal{B}_n$中的对象生成的满子范畴。每一步只增加一个集合，因为$\mathcal{A}$的同态集是集合。设$\mathcal{A}_0$是由所有$\mathcal{B}_n$中对象的并生成的满子范畴。它是小范畴。$\mathcal{A}_0$中每个态射或每对对象都属于某个$\mathcal{B}_n$，因此其取定的核、余核与双积属于$\mathcal{B}_{n + 1}$。这些在满子范畴$\mathcal{A}_0$中仍满足泛性质。所以$\mathcal{A}_0$是加法范畴，具有核与余核，其余像、像以及映射$\bar f$与$\mathcal{A}$中的相同。每个$\bar f$的逆属于$\mathcal{A}_0$，因为$\mathcal{A}_0$是满的。由@thm:abc-coimage-image，$\mathcal{A}_0$是阿贝尔的，且包含函子是正合的。

对于五引理，设$S$为图中十个对象，$F \colon \mathcal{A}_0 \to \mathsf{Mod}_R$如@thm:abc-freyd-mitchell所示。正合函子保持正合行、单态射、满态射和同构，因此该图的像满足$\mathsf{Mod}_R$中@thm:abc-five的假设。于是$F(a_3)$是同构。忠实正合函子反映单态射和满态射，所以$a_3$在$\mathcal{A}_0$中是单态射和满态射，从而在那里和$\mathcal{A}$中都是同构。
:::

::: solution exr:abc-compute
对于$k = 1, 2, 4, 5, 7, 8$，数$k$是模$9$和模$3$的单位。所以三个竖直映射都是同构，`Sequence`返回阶数$1, 1, 1, 1, 1, 1$。对于$k = 3$和$k = 6$，映射$a$和$c$都是$0$，因为$3 \mid k$。映射$b$的核和像都是$\{0, 3, 6\}$。所以`Sequence`返回阶数$3, 3, 3, 3, 3, 3$。对于$k = 3$，把$z \in \{0, 1, 2\}$提升为$\mathbb{Z}/9$中的$y = z$。于是$b(y) = 3z = i'(z)$，所以$\delta(z) = z$，`Delta`返回$z$在$\operatorname{coker} a = \mathbb{Z}/3$中的指数。所以$\delta$是$\mathbb{Z}/3$的恒等映射。对于$k = 6$，同样的步骤给出$\delta(z) = 2z$。在$k = 3$的序列中，映射$\ker a \to \ker b$是同构$x \mapsto 3x$，映射$\ker b \to \ker c$是$0$，$\delta$是同构，$\operatorname{coker} a \to \operatorname{coker} b$是$0$，$\operatorname{coker} b \to \operatorname{coker} c$也是同构。这与正合性一致。
:::

::: solution exr:abc-lean
两个态射$a$和$b$若满足`a ≫ f = b ≫ f`，则由`Preadditive.sub_comp`可得`(a - b) ≫ f = 0`。假设给出`a - b = 0`，再由`sub_eq_zero`得到`a = b`：

```lean
import Mathlib.CategoryTheory.Preadditive.Basic
open CategoryTheory

example {C : Type*} [Category C] [Preadditive C] {X Y : C} (f : X ⟶ Y)
    (h : ∀ {Z : C} (g : Z ⟶ X), g ≫ f = 0 → g = 0) : Mono f := by
  constructor
  intro Z a b w
  have hz : (a - b) ≫ f = 0 := by rw [Preadditive.sub_comp, w, sub_self]
  exact sub_eq_zero.mp (h _ hz)
```

Mathlib 将此结论记为 `Preadditive.mono_of_cancel_zero`，等价关系记为 `Preadditive.mono_iff_cancel_zero`。
:::
