---
title: 典范层
---

## 行列式

在光滑曲线上，微分层的秩为$1$。在高维情况下，我们从最高阶外幂得到一个秩为$1$的层。若$M$是自由的$B$-模，其基为$m_1, \dots, m_r$，则$\Lambda^rM$是自由的，其基为$m_1 \wedge \dots \wedge m_r$。基的变换会使该元素乘以行列式（A6，@prop:talg-det-top）。

设$\mathcal{E}$是概形$X$上秩为$r$的局部自由层。*行列式*$\det\mathcal{E} = \Lambda^r\mathcal{E}$是这样的层：在使$\mathcal{E}$自由的仿射开集$U$上，它由$\Lambda^r\mathcal{E}(U)$给出。在更小的$U'$上，基底仍是基底，所以这些层在交集上一致，可以粘合。层$\det\mathcal{E}$是秩为$1$的局部自由层。第9章称它为可逆层（@def:lbd-invertible）。它的对偶是$\mathcal{L}^\vee = \mathcal{H}om(\mathcal{L}, \mathcal{O}_X)$。

::: lemma lem:smo-det (正合列中的行列式) {lean="none: the proof is long and is left to a later pass"}
设$0 \to \mathcal{E}' \to \mathcal{E} \to \mathcal{E}'' \to 0$是秩为$a$、$a + b$和$b$的局部自由层的精确序列。则$\det\mathcal{E}' \otimes \det\mathcal{E}'' \cong \det\mathcal{E}$。
:::

::: proof
设$U$是仿射开集，在其上$\mathcal{E}'$和$\mathcal{E}''$是自由的，基分别为$e_1, \dots, e_a$和$\bar{e}_{a + 1}, \dots, \bar{e}_{a + b}$。在$U$上，截面序列是正合的（@cor:qcoh-sections-exact）。把$\bar{e}_j$提升到$e_j \in \mathcal{E}(U)$。那么$e_1, \dots, e_{a + b}$是$\mathcal{E}(U)$的一组基。将
$$ (e_1 \wedge \dots \wedge e_a) \otimes (\bar{e}_{a + 1} \wedge \dots \wedge \bar{e}_{a + b}) \mapsto e_1 \wedge \dots \wedge e_{a + b} . $$
其他提升与它相差$\mathcal{E}'(U)$中的元素，并且对$e' \in \mathcal{E}'(U)$有$e_1 \wedge \dots \wedge e_a \wedge e' = 0$。所以提升怎么取无关紧要。换用其他基时，两边同时乘以同样的两个行列式。因此所有$U$上的映射在交集上一致，并粘合成一个同构。
:::

::: definition def:smo-canonical (典范层) {lean="none: the definition uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
设$X \to S$是光滑的，相对维数为$d$。$X$在$S$上的**典范层**是$\omega_{X/S} = \det\Omega_{X/S} = \Lambda^d\Omega_{X/S}$。若$X$在域$k$上光滑，我们用$\omega_X$表示$\omega_{X/\operatorname{Spec} k}$。
:::

由@thm:smo-euler及引理，得$\omega_{\mathbb{P}^n_A/A} \otimes \mathcal{O} \cong \det(\mathcal{O}(-1)^{n + 1}) = \mathcal{O}(-1)^{\otimes(n + 1)}$。所以
$$ \omega_{\mathbb{P}^n_A/A} \cong \mathcal{O}(-n - 1) . $$ {#eq:smo-canonical-projective}
在$U_0$上，取坐标$t_i = x_i/x_0$，形式$dt_1 \wedge \dots \wedge dt_n$对应$\pm x_0^{-n - 1}$。常数系数形式沿超平面$x_0 = 0$有$n + 1$阶极点。

若$X$是整概形，则对某个卡蒂埃除子$K_X$有$\omega_X \cong \mathcal{O}_X(K_X)$（@thm:lbd-cartier-pic）。它称为*典范除子*。对特征为$0$的代数闭域上的光滑射影曲线，它就是G7（@prop:cdiv-canonical）中的典范除子。G7指出，这在特征$p$下依然成立。

## 伴随公式

设$Y$是光滑曲面$X$上的光滑曲线。在$Y$的一点处，$X$的微分有两个方向：一个沿$Y$，一个横截$Y$（@fig:smo-adjunction）。第二个属于$Y$的方程。

::: figure fig:smo-adjunction {fig=g13-smo-adjunction width=0.75}
光滑曲面$X$上的光滑曲线$Y$，图中有一点处的切向量和法向量。$Y$的局部方程$f$沿切向量一阶不变，沿法向量会变化。
:::

::: theorem thm:smo-adjunction (伴随公式) {lean="none: the statement uses the canonical sheaf, which this library has not stated yet"}
设$X$关于域$k$光滑，相对维数为$d \ge 1$。设$i : Y \to X$是闭子概形，其理想$\mathcal{I}$局部由一个非零因子生成。设$Y$关于$k$光滑。那么$Y$的相对维数为$d - 1$，序列
$$ 0 \to \mathcal{I}/\mathcal{I}^2 \to i^\ast\Omega_{X/k} \to \Omega_{Y/k} \to 0 $$ {#eq:smo-conormal-exact}
是精确的，并且
$$ \omega_Y \cong i^\ast(\omega_X \otimes \mathcal{I}^\vee) . $$ {#eq:smo-adjunction}
:::

::: proof
设$y \in Y$，并设在$y$附近由$f$生成$\mathcal{I}$。由@thm:smo-regular和@thm:rlr-domain，环$\mathcal{O}_{X,y}$是整环。所以$\dim\mathcal{O}_{Y,y} = \dim\mathcal{O}_{X,y} - 1$（A7，@prop:hsam-hypersurface）。对$X$和$Y$应用@thm:smo-regular，可知$Y$在$y$处的相对维数为$d - 1$。

由@prop:smo-sheaf-rules，该序列除左端可能外都是正合的。层$\mathcal{I}/\mathcal{I}^2 = i^\ast\mathcal{I}$在$y$附近是秩为$1$的自由层，基为$f$。在各$y$的纤维中，维数分别为$1$、$d$和$d - 1$。所以$df$在$i^\ast\Omega_{X/k}$的纤维中不为$0$。选取$g_2, \dots, g_d \in \mathcal{O}_{X,y}$，使$dg_2, \dots, dg_d$构成$\Omega_{Y/k} \otimes \kappa(y)$的一组基。由中山引理，$df, dg_2, \dots, dg_d$生成秩为$d$的自由模$(i^\ast\Omega_{X/k})_y$。所以它们是一组基（A6，@prop:talg-surjective-injective）。因此在$\mathcal{O}_{Y,y} \cdot f$上$f \mapsto df$是单射。

由@lem:smo-det，得$i^\ast\omega_X \cong i^\ast\mathcal{I} \otimes \omega_Y$。与$i^\ast\mathcal{I}$的对偶作张量积，得到@eq:smo-adjunction。
:::

同构 @eq:smo-adjunction 是 **方案的伴随公式**。假设 $Y$ 是光滑的这一条件是必要的。如果 $Y$ 不是 $k$ 上的光滑情形，则在某点的纤维中 $df$ 是 $0$，且 $\Omega_{Y/k}$ 不是秩为 $d - 1$ 的局部自由层。若 $X$ 是整的，$\mathcal{I}^\vee = \mathcal{O}_X(Y)$ 为第九章中的记号（@def:lbd-cartier），则该公式对除子类而言写作 $K_Y = (K_X + Y)|_Y$。

::: corollary cor:smo-hypersurface (超曲面) {lean="none: the statement uses the canonical sheaf, which this library has not stated yet"}
设$n \ge 2$，设$k$为一个域，$F \in k[x_0, \dots, x_n]$为次数为$d \ge 1$的非零形式。假设$Y = V_+(F) \subset \mathbb{P}^n_k$在$k$上光滑。则$\omega_Y \cong \mathcal{O}(d - n - 1)|_Y$。
:::

::: proof
用$F$作乘法，是从$\mathcal{O}(-d)$到$Y$的理想$\mathcal{I}$的同构。因此$\mathcal{I}^\vee \cong \mathcal{O}(d)$。现在使用@eq:smo-canonical-projective和@thm:smo-adjunction。
:::

$Y$何时在$k$上光滑？在$U_i$上，它的方程是$f = F/x_i^d$，即关于$x_j/x_i$的多项式。由@thm:smo-regular知，$Y$在$y \in U_i$处光滑，当且仅当满足$j \neq i$的某个$\partial F/\partial x_j$在$y$处不取$0$。由欧拉公式$\sum x_j\,\partial F/\partial x_j = d \cdot F$，这等价于：$n + 1$个偏导数在$y$处不全为零。

::: example ex:smo-hypersurfaces (曲线与曲面)
1. *平面曲线。* 一条光滑三次曲线有 $\omega_Y \cong \mathcal{O}_Y$。对于@ex:smo-cubic-coordinates的三次曲线，我们在仿射部分已经看到：$dx/2y$是$\Omega$的基。次数为$d$的光滑曲线给出$\mathcal{O}(d - 3)|_Y$。这就是 G7 中的@thm:cdiv-plane-genus。
2. *四次曲面。* 设$k$的特征不等于$2$，并设$F = x_0^4 + x_1^4 + x_2^4 + x_3^4$。偏导数$4x_i^3$在$\mathbb{P}^3_k$中没有公共零点，因此$Y$光滑。这里$d - n - 1 = 0$，且$\omega_Y \cong \mathcal{O}_Y$。因此$Y$上存在无零点的$2$形式。在特征$2$时，同一个$F$就是$(x_0 + x_1 + x_2 + x_3)^4$，且$Y$不是约化的。
3. 一个二次曲面具有 $\omega_Y \cong \mathcal{O}(-2)|_Y$。对于 $x_0x_3 = x_1x_2$，这与 $\mathbb{P}^1 \times \mathbb{P}^1$一致，其中 @exr:smo-products给出了 $\Omega$作为两个$\mathcal{O}(-2)$的拉回之和。
:::

::: check chk:smo-canonical
1. 设$\mathcal{E}$是秩为$2$的局部自由层，$\mathcal{L}$是秩为$1$的局部自由层。证明$\det(\mathcal{E} \otimes \mathcal{L}) \cong \det\mathcal{E} \otimes \mathcal{L}^{\otimes 2}$。
2. 在$\mathbb{P}^4_k$中，对于哪些$d$，次数为$d$的光滑超曲面的典范层是平凡的？
3. 利用这个推论，计算$\mathbb{P}^2_k$中直线$Y$的$\omega_Y$，并与$\mathbb{P}^1_k$比较。
4. $x_0^3 + x_1^3 + x_2^3 = 0$在$\mathbb{F}_2$、$\mathbb{F}_3$、$\mathbb{F}_5$上是否光滑？
:::
