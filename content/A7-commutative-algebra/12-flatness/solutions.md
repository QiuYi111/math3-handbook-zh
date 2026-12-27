---
title: 答案与解法
---

## 自我检测

::: answer chk:flt-opening
1. 对于$n \ge 2$则不然：乘以$n$在$\mathbb{Z}$上是单射，张量积后在$\mathbb{Z}/n \neq 0$上是$0$。对于$n = 1$，目标环是零环，也就是零模，它是平坦的。
2. $x^2y^5 = (xy)^2y^3 = t^2y^3$和$3x^4y = 3t\,x^3$，所以该元素是$t^2 \cdot y^3 + 3t \cdot x^3$。
3. 它是$k[x, u]/(x, xu - 1) = 0$，因为$1 = xu - (xu - 1)$位于理想中。纤维是空的。
:::

::: answer chk:flt-ideal-criterion
1. $I \cong A/(x) = k$，所以$I \otimes_A M \cong k \otimes_A k \cong k$不是$0$。但$\mu_I(x \otimes m) = xm = 0$。所以$\mu_I$是非零模上的零映射，$M$不是平坦的。
2. 对于$I = 0$，模$I \otimes_A M$是$0$。对于$I = A$，映射$\mu_I$是同构$A \otimes_A M \cong M$。
3. 不能。设$\mathfrak{m} = (2, x)$。空间$\mathfrak{m}/\mathfrak{m}^2$在$\mathbb{F}_2$上的基为$2, x$。设$f_2$和$f_x$是$f \in \mathfrak{m}$的类在两个坐标上的分量。双线性映射$(f, g) \mapsto f_2 g_x$到$\mathbb{F}_2$在$\mathfrak{m} \otimes \mathfrak{m}$上诱导一个映射，把$2 \otimes x - x \otimes 2$映到$1$。所以这个元素不是$0$，而$\mu_{\mathfrak{m}}$把它映到$2x - x \cdot 2 = 0$。
:::

::: answer chk:flt-equational
1. 这里$a = (4, -6)$，列$x$的元素是$3, 2$。取$q = 1$，有列$B$，其元素为$3, 2$，再取$y = 1$。则$x = By$，$aB = 12 - 12 = 0$。
2. 一个平凡的形式为 $\bar 1 = \sum_j b_j y_j$，其中 $x b_j = 0$属于 $k[x]$。于是所有的 $b_j = 0$，所以 $\bar 1 = 0$，这是错的。
3. 不能。假设$x = \sum_j b_{1j}y_j$和$y = \sum_j b_{2j}y_j$，其中$y_j \in (x, y)$，且$y b_{1j} - x b_{2j} = 0$。则$b_{1j} = x c_j$和$b_{2j} = y c_j$，其中$c_j \in k[x, y]$，因为$x$整除$yb_{1j}$。所以$x = x\sum_j c_jy_j$，且$1 = \sum_j c_j y_j$属于$(x, y)$。这是错的。
:::

::: answer chk:flt-local
1. $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$，所以$\mathbb{Z}/2$是秩为$1$的自由模的直和因子。它是投射的且平坦的。它不是自由模，因为非零有限自由模至少有$6$个元素。
2. 表示矩阵只有一列，元素为$1, 2$。所以$\operatorname{Fitt}_0 = 0$，因为没有$2 \times 2$阶子式，且$\operatorname{Fitt}_1 = (1, 2) = \mathbb{Z}$。由@prop:flt-projective，该模是秩为$1$的局部自由模，所以是平坦的。它甚至是自由模，以$(0, 1)$的类为基。
3. 不能。设$\mathfrak{m}_{\mathfrak{m}}$是$A_{\mathfrak{m}}$上的自由模，$A = k[x, y]$。它需要两个生成元，因为$\mathfrak{m}/\mathfrak{m}^2$的维数是$2$，所以秩为$2$。再在$(0)$处局部化，得到域$k(x, y)$，它作为自身的向量空间维数为$1$，矛盾。
:::

::: answer chk:flt-faithful
1. 不能。$\mathbb{Z}_{(2)}$的素理想是$(0)$和$(2)$。对每个奇素数$p$，该映射都漏掉$(p)$，而且$p\mathbb{Z}_{(2)} = \mathbb{Z}_{(2)}$。
2. $\operatorname{Spec} A_f$的像是$D(f)$。它恰好在$f$不属于任何素理想时，即$f$是单位时，等于$\operatorname{Spec} A$。
3. 对于$I = (2)$我们有$I\mathbb{Q} = \mathbb{Q}$，它收缩为$\mathbb{Z} \ne (2)$。
:::

::: answer chk:flt-going-down
1. 底环的维数是$1$，$\mathbb{Z}_{(p)}[x]_{(p, x)}$的维数是$2$。纤维环是$\mathbb{F}_p[x]_{(x)}$，维数为$1$，且$2 = 1 + 1$。
2. $B/\mathfrak{m}B$是域$B/\mathfrak{n}$，维数为$0$。所以$\dim B = \dim A$。
3. 不能。$\mathbb{Z}/2$的素理想$(0)$位于$(2)$之上，且$(0) \subset (2)$，但$\mathbb{Z}/2$没有素理想位于$(0)$之上。
:::

::: answer chk:flt-completion
1. 对$n \ge 1$，有$(2)^n = (2)$，所以$\hat{A} = A/(2) = \mathbb{F}_2$。它是$\mathbb{Z}/6$的直和因子，所以是平坦的。极大理想$(3)$不含$I$，且$3\mathbb{F}_2 = \mathbb{F}_2$。所以按第 2 条，$\hat{A}$不是忠实平坦的。
2. 不能。$x - 1$是$k[[x, y]]$中的单位，所以极大理想$(x - 1, y)$生成单位理想。在@prop:flt-completion的第 2 条中，$(x, y)$并不包含在每个极大理想里。
3. 平坦性涉及$\mathbb{Z}_p \otimes -$。包含映射$\mathbb{Z} \to \mathbb{Q}$给出单射映射$\mathbb{Z}_p \to \mathbb{Z}_p \otimes \mathbb{Q}$。完备化得到$\mathbb{Z}_p \to \hat{\mathbb{Q}} = 0$，它不是单射的。两个函子在$\mathbb{Q}$上不同，因为$\mathbb{Q}$不是有限生成的。
:::

::: answer chk:flt-families
1. 是的。多项式$x^2 - ty$在$t$中的次数为$1$，系数为$x^2$和$-y$，二者没有公共因子。所以它不可约，该环是整环。$k[t]$的非零元素都不是$x^2 - ty$的倍数，所以$k[t]$是单射。因此该环无挠，由@prop:flt-pid知它是平坦的。$t = 0$处的纤维是$k[x, y]/(x^2)$，它不是约化的。对于$t = c \neq 0$，纤维是$k[x, y]/(x^2 - cy) \cong k[x]$。
2. $n \neq 0$时环为$\mathbb{Z}[\frac1n]$，$n = 0$时为零环。两者都是平坦的，所以答案是所有$n$。它仅当$n = \pm 1$时忠实平坦。$n$的每个素因子都变成单位，而零环在$\mathbb{Z}$上不是忠实平坦的。
3. 该模是$\mathbb{Z}^{3 - 2} = \mathbb{Z}$。它是秩为$1$的自由模，所以是平坦的。
:::

## 练习题

::: solution exr:flt-rationals
设 $I = (n)$。对$n = 0$，无需证明。对$n \neq 0$，$I \otimes \mathbb{Q}$的每个元素都是 $n \otimes q$，因为 $na \otimes q' = n \otimes aq'$。若 $\mu_I(n \otimes q) = nq = 0$，则 $q = 0$。所以 $\mu_I$ 对每个理想都是单射，$\mathbb{Q}$ 是平坦的。

对$\mathbb{Z}/2$，取$I = (2) \cong \mathbb{Z}$。则$I \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$有非零元素$2 \otimes \bar 1$，且$\mu_I(2 \otimes \bar 1) = \bar 2 = 0$。单射$\mathbb{Z} \to \mathbb{Z}$，即 $n \mapsto 2n$，变成零映射$\mathbb{Z}/2 \to \mathbb{Z}/2$。
:::

::: solution exr:flt-summand
设$M = M_1 \oplus M_2$为平坦的，且$N' \to N$为单射的。张量积保持直和，因此$N' \otimes_A M \to N \otimes_A M$是两个映射$N' \otimes_A M_i \to N \otimes_A M_i$的直和。映射的直和仅在每个映射均为单射时才是单射的。所以$M_1$是平坦的。

平坦模的子模不必平坦。在@ex:flt-maximal-ideal中，$k[x, y]$的理想$(x, y)$是自由模$k[x, y]$的子模，但它不是平坦的。
:::

::: solution exr:flt-not-faithful
$\mathbb{Q}$是$\mathbb{Z}$的局部化，所以是平坦的。它不是忠实平坦的，因为$\mathbb{Z}/2 \neq 0$且$\mathbb{Z}/2 \otimes \mathbb{Q} = 0$。序列$\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$在第二个$\mathbb{Z}$处不精确。张量积后变成$\mathbb{Q} \xrightarrow{2} \mathbb{Q} \to 0$，它是精确的。

映射$\mathbb{Z} \to S^{-1}\mathbb{Z}$是平坦的，所以由@thm:flt-faithful，它忠实平坦当且仅当没有素数$p$满足$pS^{-1}\mathbb{Z} = S^{-1}\mathbb{Z}$。该等式恰好当$p$整除$S$的某个元素时成立。因此条件是$S \subseteq \{1, -1\}$，于是$S^{-1}\mathbb{Z} = \mathbb{Z}$。
:::

::: solution exr:flt-dedekind
1. 设$A$为一个整环，$M$是平坦的，且$a \ne 0$在$A$中。乘法$a : A \to A$是单射，所以张量后$a : M \to M$仍是单射。因此$am = 0$蕴含$m = 0$。
2. 设$(a/s)(x/u) = 0$在$M_{\mathfrak{m}}$中，且$a/s \neq 0$。存在一个$v \notin \mathfrak{m}$，满足$vax = 0$在$M$中。由于$va \neq 0$且$M$是无挠的，故$x = 0$。所以$M_{\mathfrak{m}}$是无挠的。环$A_{\mathfrak{m}}$是域或离散赋值环（@prop:dede-local），两者都是主理想整环。由A6，@thm:injf-flat-torsion-free，故$M_{\mathfrak{m}}$在$A_{\mathfrak{m}}$上是平坦的。
3. 由@prop:flt-local可知，在每个极大理想处都平坦的模是平坦的。结合第1部分，即证得该命题。模$\mathbb{Z}[\sqrt{-5}]/(3)$不为$0$，且$3$将其零化。它有挠元素，所以不平坦。
:::

::: solution exr:flt-xy-family
1. 我们有$B \cong k[x, y]$，其中$t = xy$。这是整环，且$k[t] \to k[x, y]$是单射，因为各幂$(xy)^n$是不同的单项式。所以$B$在主理想整环$k[t]$上无挠，因而平坦。

   对于基底，观察 $t^a x^i = x^{a + i}y^a$与$i \geq 0$，以及$t^a y^j = x^a y^{a + j}$与$j \ge 1$。前者是指数为$x$至少等于$y$的单项式，后者是其余的单项式，且每个单项式仅出现一次。因此，线性关系$\sum_i f_i(t)x^i + \sum_j g_j(t)y^j = 0$是不同单项式之间的关系。所以，所有$f_i$和$g_j$的所有系数都是$0$。
2. 是的，因为$B$是自由模且不为$0$。几何上，每条曲线$xy = c$都是非空的。
3. 若$i \geq j$，则$x^i \cdot y^j = t^j x^{i - j}$；若$i < j$，则$t^i y^{j - i}$。在$t = 0$处的纤维中，当$i, j \ge 1$时乘积为$0$，这在$k[x, y]/(xy)$中应当是成立的。
:::

::: solution exr:flt-axes
1. 在$B$中有关系$x \cdot y = 0$，系数$x \in A$，元素$y \in B$。若它是平凡的，则$y = \sum_j b_j y_j$，其中$b_j \in A$且$x b_j = 0$。由于$A$是整环，$b_j = 0$，故$y = 0$。但$y \neq 0$在$B$中。由@thm:flt-equational，$B$不平坦。
2. $I \otimes_A B$的每个元素都是$x \otimes b$，其中$b$唯一，因为$I \cong A$。它映到$xb$。写成$b = c + xf(x) + yg(y)$，其中$c \in k$。则$xb = cx + x^2f(x)$，而它等于$0$仅当$c = 0$且$f = 0$。所以核由$x \otimes yg(y)$组成，它同构于$yB$。
3. 对于$\mathfrak{p} \neq (x)$，元素$x$是$A_{\mathfrak{p}}$的单位。于是$xy = 0$在$B_{\mathfrak{p}}$中给出$y = 0$，所以$B_{\mathfrak{p}} = A_{\mathfrak{p}}$是平坦的。对于$\mathfrak{p} = (x)$，取$s \in k[x]$且$s(0) \neq 0$。则$sy = s(0)y \neq 0$，故$y \ne 0$在$B_{\mathfrak{p}}$中成立，而$xy = 0$。所以$B_{\mathfrak{p}}$在整环$A_{\mathfrak{p}}$上有挠，不平坦。答案是除$(x)$外的所有素理想。
:::

::: solution exr:flt-local
1. 映射$n \otimes m \mapsto n \otimes m/1$的逆映射是$n \otimes (m/s) \mapsto \frac1s n \otimes m$。该逆映射是良定义的。若$m/s = m'/s'$，则存在$u \notin \mathfrak{p}$使$us'm = usm'$，且
$$ \tfrac{1}{s}n \otimes m = \tfrac{1}{uss'}n \otimes us'm = \tfrac{1}{uss'}n \otimes usm' = \tfrac{1}{s'}n \otimes m' . $$
   这两个映射都与$N$的映射相容。设$M$在$A$上是平坦的，$N' \to N$是$A_{\mathfrak{p}}$-模的单射。则$N' \otimes_A M \to N \otimes_A M$是单射，而这正是$N' \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}} \to N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}}$。所以$M_{\mathfrak{p}}$在$A_{\mathfrak{p}}$上是平坦的。
2. $N \otimes_A M$在$\mathfrak{m}$处的局部化是$A_{\mathfrak{m}} \otimes_A N \otimes_A M \cong N_{\mathfrak{m}} \otimes_A M$。由第1部分，这是$N_{\mathfrak{m}} \otimes_{A_{\mathfrak{m}}} M_{\mathfrak{m}}$。现设所有$M_{\mathfrak{m}}$都平坦，设$N' \to N$是$A$-模的单射。则$N'_{\mathfrak{m}} \to N_{\mathfrak{m}}$是单射，与$M_{\mathfrak{m}}$张量后的映射也是单射。后者是$N' \otimes_A M \to N \otimes_A M$在$\mathfrak{m}$处的局部化。由@prop:lclz-exact-local，映射$N' \otimes_A M \to N \otimes_A M$是单射。所以$M$是平坦的。

第三部分是命题第二部分的特例，因此三部分等价。
:::

::: solution exr:flt-local-faithful
设$\mathfrak{m}$和$\mathfrak{n}$分别是$A$和$B$的极大理想。

1. 若$\varphi$是忠实平坦的，则由@thm:flt-faithful知$\mathfrak{m}B \neq B$。局部环$B$的真理想包含于$\mathfrak{n}$中。故$\varphi(\mathfrak{m}) \subseteq \mathfrak{m}B \subseteq \mathfrak{n}$，且$\varphi$是局部环。映射$\mathbb{Z}_{(p)} \to \mathbb{Q}$是局部环之间的平坦映射。它不是局部映射，因为$p$在$\mathbb{Z}_{(p)}$的极大理想中，而其像是单位。所以它不是忠实平坦的。
2. 由@cor:flt-local-faithful，$\varphi$是忠实平坦的，故@eq:flt-contract成立。取$I = 0$时，它表明$\varphi$是单射。所以$A$同构于$B$的一个子环；若$B$是整环，则它也是整环。设$B$是诺特的，$I_1 \subseteq I_2 \subseteq \cdots$是$A$中的理想链。理想链$I_1B \subseteq I_2B \subseteq \cdots$变为常链。由于$I_n = \varphi^{-1}(I_nB)$，原链也变为常链。
:::

::: solution exr:flt-not-projective
1. 每个$a \in A$都满足$a^2 = a$，因为这在$\mathbb{F}_2$中成立。对$a, b \in A$，令$e = a + b + ab$。则$ae = a + ab + ab = a$且$be = b$，所以$(a, b) = (e)$。由归纳法，每个有限生成的理想都是$J = (e)$，且$e^2 = e$。于是$A = eA \oplus (1 - e)A$，所以$J$是$A$的直和项。因此对任意模$M$，$J \otimes_A M \to A \otimes_A M$都是单射。由@thm:flt-ideal-criterion，每个$A$-模都平坦。
2. 设$A/I$是投射的。则$A \to A/I$分裂，$I$是$A$的直和项。投影$A \to I$是满射，所以$I$由$1$的像$e$生成。序列$e$只有有限个1。在$e$为$0$之处，$e$的每个倍数都是$0$。于是在$e$为$0$之处只有一个1的序列属于$I$而不属于$(e)$。这是矛盾。
:::

::: solution exr:flt-cusp
1. 该扩张是整的，因为$x$是$T^2 - x^2$的根，且两个环都是整环。由@cor:intx-dimension，$\dim A = \dim k[x] = 1$。设$\mathfrak{p}_0 \subseteq \mathfrak{p}_1$是$A$的素理想，$\mathfrak{q}_1$是$B$中位于$\mathfrak{p}_1$之上的素理想。若$\mathfrak{p}_0 = \mathfrak{p}_1$，取$\mathfrak{q}_0 = \mathfrak{q}_1$。否则$\mathfrak{p}_0 = (0)$，且$\mathfrak{q}_0 = (0)$位于其上方。
2. $\mathfrak{p}$由$A$中常数项为$0$的元素构成，所以$\mathfrak{p} = (x^2, x^3)A$且$\mathfrak{p}B = x^2B$。纤维环$k[x]/(x^2)$的基为$1, x$。设$B$在$A$上是平坦的。则由@prop:flt-local，$B_{\mathfrak{p}}$在$A_{\mathfrak{p}}$上是平坦的。因为它有限生成（$B = A + Ax$），故由@thm:flt-local-free它是自由的。其秩为$B_{\mathfrak{p}}/\mathfrak{p}B_{\mathfrak{p}} = B/\mathfrak{p}B$的维数，即$2$。再在$(0)$处局部化。$A$的分式域含$x = x^3/x^2$，所以是$k(x)$。于是$B$变为$k(x)$，秩为$1$。矛盾。
:::

::: solution exr:flt-ideal-criterion
1. $n = 0$时无须证明。对$n \ge 1$，设$K_1 = K \cap A^{n - 1}$为$K$中最后坐标为$0$的元素，并设$I$为$K$中各末坐标组成的理想。序列$0 \to K_1 \to K \to I \to 0$正合，故$K_1 \otimes_A M \to K \otimes_A M \to I \otimes_A M \to 0$正合。设$z \in K \otimes_A M$在$M^n$中映到$0$。它在$I \otimes_A M$中的像映到$0$，即$M$中的末坐标。由于$\mu_I$是单射，该像为$0$。所以$z$来自某个$z_1 \in K_1 \otimes_A M$。$z_1$在$M^{n - 1} \subseteq M^n$中的像是$z$的像，即$0$。由归纳法，$z_1 = 0$，故$z = 0$。
2. 设$K \subseteq L \subseteq A^n$。则$N' \otimes_A M$模$K \otimes_A M$的像等于$L \otimes_A M$，$N \otimes_A M$模$K \otimes_A M$的像等于$M^n$。设$z \in N' \otimes_A M$在$N \otimes_A M$中映到$0$，并将其提升到$w \in L \otimes_A M$。$w$在$M^n$中的像是某个$v \in K \otimes_A M$的像。设$v'$是$v$在$L \otimes_A M$中的像。则$w - v'$在$M^n$中映到$0$。由第1部分对$L$的结论，$w = v'$。所以$z = 0$。
3. 设$N' \subseteq N$为任意模，令$z = \sum_i n_i \otimes m_i \in N' \otimes_A M$在$N \otimes_A M$中映到$0$。张量积是以数对为生成元的自由阿贝尔群模去双线性关系。所以$\sum_i n_i \otimes m_i = 0$在$N \otimes_A M$中成立只用到有限多个关系，它们只含$N$中有限多个元素。设$N_0$为$N$中由这些元素和$n_i$生成的子模，$N_0' \subseteq N_0$为由$n_i$生成的子模。$z_0 = \sum_i n_i \otimes m_i$是$N_0' \otimes_A M$中的元素，在$N_0 \otimes_A M$中映到$0$。由第2部分，$z_0 = 0$。映射$N_0' \otimes_A M \to N' \otimes_A M$把$z_0$映到$z$，故$z = 0$。
:::

::: solution exr:flt-equational
1. 对$m = 1$，第3部分就是第2部分。设$m \geq 2$且$Px = 0$。设$p$为$P$的第一行，$P'$为其余各行组成的矩阵。关系$px = 0$是平凡的，所以$x = B_1 y_1$，其中$pB_1 = 0$。则$(P'B_1)y_1 = P'x = 0$，且$P'B_1$$m - 1$行。由归纳法，$y_1 = B_2 y$，其中$P'B_1B_2 = 0$。令$B = B_1B_2$。则$x = By$，$pB = (pB_1)B_2 = 0$且$P'B = 0$，所以$PB = 0$。
2. 设$N$的生成元为$e_1, \dots, e_n$，矩阵$P$的行生成这些生成元之间的关系。设$f : N \to M$为线性的，$x$是$f(e_i)$的列。则$Px = 0$，因此$x = By$，其中$PB = 0$，$y \in M^q$。矩阵$B$的行满足$N$的关系，所以$e_i \mapsto (b_{i1}, \dots, b_{iq})$定义了一个线性映射$g : N \to A^q$。令$h : A^q \to M$把第$j$个基向量映到$y_j$。则$hg(e_i) = \sum_j b_{ij}y_j = x_i = f(e_i)$，所以$f = hg$。
3. 将$\sum_i a_i x_i = 0$代入$M$，令$N$在$A^n$对由$(a_1, \dots, a_n)$生成的子模意义下成立。它有限呈现，且$e_i \mapsto x_i$定义了一个线性映射$N \to M$。将其写作$N \xrightarrow{g} A^q \xrightarrow{h} M$。令$g(e_i) = (b_{i1}, \dots, b_{iq})$，并令$y_j$为$j$-维基底向量在$h$下的像。则$x_i = \sum_j b_{ij}y_j$。对$\sum_i a_i e_i = 0$应用$g$得$\sum_i a_ib_{ij} = 0$对所有$j$成立。因此该关系是平凡的，且$M$是平展的（由@thm:flt-equational）。
:::

::: solution exr:flt-going-down
1. 环$D = A_{\mathfrak{p}}/\mathfrak{p}'A_{\mathfrak{p}}$是整环$A/\mathfrak{p}'$的局部化。因此它是整环，分式域为$k(\mathfrak{p}')$，且$D \to k(\mathfrak{p}')$是单射。由@prop:flt-base-change的第3部分，$B_{\mathfrak{q}}$是$A_{\mathfrak{p}}$上的平坦模。所以$B_{\mathfrak{q}}/\mathfrak{p}'B_{\mathfrak{q}} \to B_{\mathfrak{q}} \otimes_A k(\mathfrak{p}')$是单射。左端不是$0$，因为$\mathfrak{p}'B_{\mathfrak{q}} \subseteq \mathfrak{q}B_{\mathfrak{q}} \neq B_{\mathfrak{q}}$。所以右端，即$A \to B_{\mathfrak{q}}$在$\mathfrak{p}'$上的纤维环，不是$0$。它有一个素理想，由@thm:lclz-fibre可得到$B_{\mathfrak{q}}$上在$\mathfrak{p}'$之上的一个素理想。由@thm:lclz-prime-correspondence知，这个素理想是$\mathfrak{q}'B_{\mathfrak{q}}$，其中$\mathfrak{q}' \subseteq \mathfrak{q}$是$B$的素理想，且$\mathfrak{q}'$位于$\mathfrak{p}'$之上。
2. 设$\mathfrak{p}_1$是$A$中位于$\mathfrak{q}$之下的素理想。则$\mathfrak{p} \subseteq \mathfrak{p}_1$，因为$\mathfrak{p}B \subseteq \mathfrak{q}$。由向下定理，存在素理想$\mathfrak{q}' \subseteq \mathfrak{q}$位于$\mathfrak{p}$之下。它包含$\mathfrak{p}B$，而$\mathfrak{q}$是具有这一性质的最小者，所以$\mathfrak{q}' = \mathfrak{q}$。因此$\mathfrak{q}$位于$\mathfrak{p}$之上。

   对$k[x, y] \to k[x, u]$，当$y \mapsto xu$且$\mathfrak{p} = (y)$时，扩张理想是$(xu)$。它的极小素理想是$(x)$和$(u)$。素理想$(x)$包含$x$和$xu$，所以它位于$(x, y)$之上，而不位于$(y)$之上。
:::

::: solution exr:flt-blow-up
1. 设$\mathfrak{q} = (x, u)$，它位于$\mathfrak{p} = (x, y)$之上。如果$\varphi$是平坦的，那么$A_{\mathfrak{p}} \to B_{\mathfrak{q}}$将是诺特局部环的平坦局部同态。这两个环的维数都是$2$。纤维环$B_{\mathfrak{q}}/\mathfrak{p}B_{\mathfrak{q}} = B_{\mathfrak{q}}/xB_{\mathfrak{q}} \cong k[u]_{(u)}$的维数为$1$。但$2 \ne 2 + 1$与@prop:flt-dimension-formula矛盾。
2. 设$x \notin \mathfrak{q}$。则$x \notin \mathfrak{p}$。把$x$取逆后，映射$k[x, y]_x \to k[x, u]_x$是同构，其逆映射是$u \mapsto y/x$。因此$A_{\mathfrak{p}} \to B_{\mathfrak{q}}$是同构，并且是平坦的。

   设$x \in \mathfrak{q}$。则$\mathfrak{q}$也包含$xu$，所以$\mathfrak{p} \supseteq (x, y)$。这个理想是极大的，因此$\mathfrak{p} = (x, y)$且$\dim A_{\mathfrak{p}} = 2$。纤维环是$B_{\mathfrak{q}}/xB_{\mathfrak{q}}$，并且$x$不是整环$B_{\mathfrak{q}}$中的零因子。由@prop:hsam-hypersurface知其维数为$\dim B_{\mathfrak{q}} - 1$。如果该映射是平坦的，@eq:flt-dimension将给出$\dim B_{\mathfrak{q}} = 2 + \dim B_{\mathfrak{q}} - 1$，这是不成立的。
:::

::: solution exr:flt-serre
1. 设$s \ge 1$。常数项非零的多项式是$\mathbb{C}[x_1, \dots, x_n]$中理想$(x_1, \dots, x_n)$的$s$次幂模的单位。所以$A/\mathfrak{m}^s$是多项式环对次数至少为$s$的项取商所得的环，以次数小于$s$的单项式为基。

   设$h \in H$。则$h = g + r$，其中多项式$g$的次数小于$s$，级数$r$的各项次数至少为$s$。把$r$的每一项分配给一个整除它的$s$次单项式。则$r = \sum_{\alpha} x^\alpha r_\alpha$以次数为$s$的单项式$x^\alpha$为基。每个$x^\alpha r_\alpha$是绝对收敛级数的一部分，所以$r_\alpha$在$0$附近收敛。因此$r \in \mathfrak{n}^s$。反过来，$\mathfrak{n}^s$的每个元素都只含次数至少为$s$的项。因此$H/\mathfrak{n}^s$有相同的基，且$A/\mathfrak{m}^s \to H/\mathfrak{n}^s$是同构。对$s$取的逆向极限一致。它们是多项式环在变量理想的完备化，由@prop:acmp-power-series知该完备化为$C$。
2. 设$N' \to N$是$A$-模的单射映射，并设$K$是$H \otimes_A N' \to H \otimes_A N$的核。由于$C$在$H$上是平坦的，模$C \otimes_H K$是$C \otimes_H (H \otimes_A N') \to C \otimes_H (H \otimes_A N)$的核。由@eq:flt-cancel知，这个核是映射$C \otimes_A N' \to C \otimes_A N$的核；因为$C$在$A$上是平坦的，所以该映射是单射。因此$C \otimes_H K = 0$。由于$C$在$H$上是忠实平坦的，$K = 0$。所以$H$在$A$上是平坦的。
3. $A$和$H$是诺特局部环，由@prop:flt-completion知其完备化为$C$。$C$在$A$上是平坦的，并且是$H$上的忠实平坦模。由第2部分，$H$在$A$上是平坦的。同态$A \to H$是局部同态，因为$\mathfrak{m}H = \mathfrak{n}$。由@cor:flt-local-faithful知它是忠实平坦的。

   设$I$是由$f_1, \dots, f_m$在$A$中生成的理想。由@eq:flt-contract知$f \in IH \cap A = I$。所以$f = \sum_i (g_i/g)f_i$，其中多项式$g_i$和公分母$g$满足$g(0) \neq 0$。因此$gf = \sum_i g_if_i$属于多项式环。
:::

::: solution exr:flt-local-criterion
所有张量积均在$A$上进行。

1. 设$0 \to X' \to Y' \to N \to 0$是正合序列，并设$P \subseteq Y' \times F$是在$N$中有相同像的数对构成的模。投影$P \to F$是满射，其核为$X'$；$P \to Y'$也是满射，其核为$X$。由于$F$是自由模，第一个投影分裂，所以$P \cong X' \oplus F$，且$X' \otimes M \to P \otimes M$是单射。

   设$z \in X' \otimes M$在$Y' \otimes M$中映到$0$，并设$z_P$是它在$P \otimes M$中的像。序列$X \otimes M \to P \otimes M \to Y' \otimes M$是正合的，所以$z_P$是某个$w \in X \otimes M$的像。复合映射$X' \to P \to F$等于$0$，所以$z_P$在$F \otimes M$中映到$0$。复合映射$X \to P \to F$是包含映射，所以$w$在$F \otimes M$中映到$0$。由假设$w = 0$。因此$z_P = 0$且$z = 0$。所以$N$是好的。

   对于$N = A/\mathfrak{m}$使用$0 \to \mathfrak{m} \to A \to A/\mathfrak{m} \to 0$。假设$\mu_{\mathfrak{m}}$是单射的。
2. 取自由模$F$，并取满射$F \to N$，其核为$X$。设$X_1$是$N_1$在$F$中的原像。则$X \subseteq X_1 \subseteq F$，其中$X_1/X \cong N_1$且$F/X_1 \cong N/N_1$。由于这些是好的，$X \otimes M \to X_1 \otimes M$和$X_1 \otimes M \to F \otimes M$是单射。因此复合映射是单射，由第1部分知$N$是好的。零模是好的。有限长度的模有合成列，其因子是$A/\mathfrak{m}$，所以对长度归纳可知它是好的。
3. 设$n \ge 1$和$I_n = I \cap \mathfrak{m}^n$。映射$I/I_n \to A/\mathfrak{m}^n$是单射，其余核$A/(I + \mathfrak{m}^n)$的长度有限。由第2部分，$(I/I_n) \otimes M \to (A/\mathfrak{m}^n) \otimes M = M/\mathfrak{m}^nM$是单射。$z$在$(I/I_n) \otimes M$中的像映到$\mu_I(z) = 0$的类。所以它是$0$；由右正合性，$z$位于$I_n \otimes M$在$I \otimes M$中的像内。

   由@thm:acmp-artin-rees知，存在$c$，使对所有$n \ge c$都有$I_n = \mathfrak{m}^{n - c}I_c \subseteq \mathfrak{m}^{n - c}I$。所以对所有$n \geq c$都有$z \in \mathfrak{m}^{n - c}(I \otimes M) \subseteq \mathfrak{n}^{n - c}(I \otimes M)$。这里$B$通过$M$作用在$I \otimes M$上。$B$-模$I \otimes M$是有限生成的，因为它由$I$的生成元与$M$的生成元之积生成。由@thm:acmp-krull-intersection知，$\mathfrak{n}^j(I \otimes M)$的交集为$0$。所以$z = 0$，且对每个理想$I$，$\mu_I$是单射。由@thm:flt-ideal-criterion知$M$是$A$上的平坦模。
:::

::: solution exr:flt-compute
在$(0, 0)$上，方程是$x = 0$和$xu = 0$，纤维是直线$x = 0$，维度为$1$。在$(1, 0)$上，它们是$x = 1$、$xu = 0$，对应单点$(1, 0)$。在$(1, 2)$上，它们是$x = 1$、$xu = 2$，对应单点$(1, 2)$。两者维度均为$0$。

对于$(x, u) \mapsto (x^2, u^2)$，在$(a, b)$上的方程是$x^2 = a$和$u^2 = b$。所以三个纤维都是有限且非空的，维数为$0$。环$k[x, u]$是$k[x^2, u^2]$上的自由模，基为$1, x, u, xu$，所以这个映射是平坦的。由@eq:flt-height知，它在闭点处的所有纤维维数均为$2 - 2 = 0$。第一个映射不是平坦的，其纤维维数发生跳跃。
:::

::: solution exr:flt-lean
引理`Module.free_of_flat_of_isLocalRing`只要求模是有限生成的。Lean 发现有限呈现的模必是有限生成的。

```lean
import Mathlib

example (A M : Type*) [CommRing A] [IsLocalRing A] [AddCommGroup M] [Module A M]
    [Module.FinitePresentation A M] [Module.Flat A M] : Module.Free A M := by
  exact Module.free_of_flat_of_isLocalRing
```
:::
