---
title: 练习
---

::: exercise exr:qcoh-z60 {level=1}
求$\mathbb{Z}/60$对应的层在$\operatorname{Spec}\mathbb{Z}$的所有点处的秩。再求所有具有$60$个元素、且在$(2)$处的层秩为$2$的阿贝尔群。有限阿贝尔群是否由其元素个数和层在各点的秩唯一确定？
:::

::: exercise exr:qcoh-cubics {level=1}
给出$\mathcal{O}(3)$在$\mathbb{P}^2_{\mathbb{Z}}$上的截面的一个基。对域$k$，求$\mathcal{O}(3)$在$\mathbb{P}^2_k$上且在$(1 : 0 : 0)$处为零的截面空间的维数。
:::

::: exercise exr:qcoh-cross-support {level=1}
设$A = k[x, y]$，$M = A/(xy)$，$N = A/(x) \oplus A/(y)$。求$\widetilde{M}$和$\widetilde{N}$的支撑与零化子，以及所有点处的秩。这两个层同构吗？
:::

::: exercise exr:qcoh-pullback-z12 {level=1}
设$\mathcal{F}$是$\mathbb{Z}/12$在$\operatorname{Spec}\mathbb{Z}$上的层。求其分别在$\operatorname{Spec}\mathbb{F}_2$、$\operatorname{Spec}\mathbb{Z}/4$、$\operatorname{Spec}\mathbb{Z}[1/2]$和$\operatorname{Spec}\mathbb{Q}$上的拉回。
:::

::: exercise exr:qcoh-zero-fibres {level=2}
1. 设$M$是有限生成的$A$-模。证明$\widetilde{M} = 0$当且仅当$\widetilde{M}$的所有纤维都是$0$。
2. 证明$\mathbb{Z}$-模$\mathbb{Q}/\mathbb{Z}$对应的层的所有纤维都是$0$。
:::

::: exercise exr:qcoh-twists {level=2}
设$A \ne 0$为一个环，设$\mathcal{O}(d)$和$\mathcal{O}(e)$为定义在$\mathbb{P}^n_A$上的层，且满足$n \ge 1$。

1. 证明$\mathcal{H}om(\mathcal{O}(d), \mathcal{O}(e)) \cong \mathcal{O}(e - d)$。
2. 证明$\mathcal{O}(d) \cong \mathcal{O}(e)$仅当$d = e$时成立。
3. 对于哪些$d$和$e$，映射$\Gamma(\mathcal{O}(d)) \otimes_A \Gamma(\mathcal{O}(e)) \to \Gamma(\mathcal{O}(d + e))$是满射？
:::

::: exercise exr:qcoh-square-map {level=2}
设$k$是一个域，$f : \mathbb{A}^1_k \to \mathbb{A}^1_k$是映射$x \mapsto x^2$。设$t$为目标空间的坐标。

1. 证明$f_\ast\mathcal{O}$是秩为$2$的自由模。求乘以$x$在其上的矩阵。
2. 求点$x = 0$和$x = 1$处摩天大楼层的直接像。
3. 设$\mathcal{F}$在源上是秩为$r$的局部自由层。证明$f_\ast\mathcal{F}$是秩为$2r$的局部自由层。
:::

::: exercise exr:qcoh-extension-by-zero {level=2}
设 $X = \mathbb{A}^1_k$，设 $U$是 $X$的一个开集，满足 $U \ne \varnothing$ 和 $U \ne X$。对于开集 $V$，若 $V \subseteq U$则定义 $\mathcal{J}(V) = \mathcal{O}_X(V)$，否则定义 $\mathcal{J}(V) = 0$。

1. 证明$\mathcal{J}$是理想层，并求它的茎。
2. 证明 $\mathcal{J}$ 不是准相干的。
3. 证明：对每个闭子方案$Z$，若其点集为$X \setminus U$，则$\mathcal{J} \subseteq \mathcal{I}_Z$。
:::

::: exercise exr:qcoh-onto-iso {level=2}
1. 设$\varphi : \mathcal{E} \to \mathcal{F}$是某方案上两个同秩$r$的有限秩局部自由层之间的满同态。证明$\varphi$是同构。
2. 证明把“满射”换成“单射”时此命题不成立，对无限秩的自由层也不成立。
:::

::: exercise exr:qcoh-lean {level=2 lean=true}
说明并用 Lean 证明：两个$R$-模的直和$M \oplus N$对应的层，是这两个层各自的直和。
:::

::: lean exr:qcoh-lean
:::

::: exercise exr:qcoh-random-strata {level=2 compute=true}
取一个$n$行$m$列的矩阵，其元素形如$a + bx + cy$，其中$a, b, c \in \mathbb{F}_p$。

1. 考虑所有$p^{3mn}$个这样的矩阵。证明余核秩为$r$的$\mathbb{F}_p^2$中点的平均个数为$p^2 N_{n - r}/p^{mn}$。这里$N_s$是$n$行$m$列、秩为$s$的$\mathbb{F}_p$上矩阵的个数。
2. 对$n = m = 2$和$p = 3, 5, 7$计算平均值。
3. 编写一个程序，随机取$2000$个这类矩阵，按@alg:qcoh-rank求出分层，并比较平均值。
:::

::: exercise exr:qcoh-hom {level=3}
设$\mathcal{F}$和$\mathcal{G}$是方案$X$上的准相干层。

1. 设$\mathcal{F}$具有有限表示。证明$\mathcal{H}om(\mathcal{F}, \mathcal{G})$是准相干的。
2. 设$X$是局部诺特概形，且$\mathcal{F}$和$\mathcal{G}$是相干层。证明$\mathcal{H}om(\mathcal{F}, \mathcal{G})$是相干层。
3. 设 $X = \operatorname{Spec}\mathbb{Z}$ 和 $\mathcal{F} = \mathcal{O}_X^{(\mathbb{N})}$。证明 $\mathcal{H}om(\mathcal{F}, \mathcal{O}_X)$ 不是准相干的。
:::

::: exercise exr:qcoh-projection-formula {level=3}
设$f : X \to Y$是环化空间的态射，$\mathcal{F}$是$\mathcal{O}_X$-模，$\mathcal{E}$是$Y$上有限秩的局部自由层。

1. 构造一个态射$f_\ast\mathcal{F} \otimes \mathcal{E} \to f_\ast(\mathcal{F} \otimes f^\ast\mathcal{E})$，并证明它是同构。
2. 设$f : \mathbb{P}^n_A \to \operatorname{Spec} A$。求有限生成自由$A$-模$P$对应的$\Gamma(\mathbb{P}^n_A, f^\ast\widetilde{P})$。
3. 设$f$是去心平面到平面的包含映射。证明第1部分对$\mathcal{F} = \mathcal{O}$和原点处的摩天大楼层$\mathcal{E} = \kappa(0)$不成立。
:::

::: exercise exr:qcoh-infinite-union {level=3}
设$X$是概形$X_n = \operatorname{Spec}\mathbb{Z}$（$n \in \mathbb{N}$）的不交并，且$f : X \to \operatorname{Spec}\mathbb{Z}$在每个$X_n$上是恒等态射。

1. 证明 $f_\ast\mathcal{O}_X$ 不是准相干的。
2. @thm:qcoh-direct-image的哪一个假设不成立，哪一个成立？
3. 设$\mathcal{F}$是$X$上的层，它在每个$X_n$上等于$\mathbb{Z}/2$对应的层。$f_\ast\mathcal{F}$是准相干的吗？
:::

::: exercise exr:qcoh-large-degrees {level=3}
设$A$是一个环，$S = A[x_0, \dots, x_n]$，且$M$是$S$上的分次模。对$e \in \mathbb{Z}$，令$M_{\ge e} = \bigoplus_{d \ge e} M_d$。

1. 证明$M_{\ge e}$是一个子模，并且它在$\mathbb{P}^n_A$上给出与$M$相同的层。
2. 设$M$是有限生成的。证明$\widetilde{M} = 0$当且仅当对所有充分大的$d$，都有$M_d = 0$。
3. 找出$k[x_0, x_1]$中两个不同的齐次理想，它们定义具有一个点的同一闭子概形。并证明去掉“有限生成”后，第2部分不成立。
:::

::: exercise exr:qcoh-many-extensions {level=3}
设$X = \mathbb{A}^2_k$，$U$是不含原点的平面。

1. 证明层$\mathcal{O}_U$有无穷多个延拓为$X$上的相干层，且两两不同构。
2. 设$\mathcal{E}$在$X$上是有限秩的局部自由层，且具有包含映射$j : U \to X$。证明$\mathcal{E} \cong j_\ast(\mathcal{E}|_U)$。由此可得，一个在$U$上的层至多有一个延拓为有限秩的局部自由层。
:::

::: exercise exr:qcoh-curve-splitting {level=3}
设$X$是维数为$1$的正规整诺特概形，$\mathcal{F}$是$X$上的相干层。

1. 证明：对仿射开集$U$，模$\Gamma(U, \mathcal{F})$的挠元构成相干子模$\mathcal{T}$，且$\mathcal{F}/\mathcal{T}$是局部自由的。
2. 证明$\mathcal{T}$是有限个闭点$z$处的层$i_{z\ast}T_z$的直和。其中$T_z = \mathcal{T}_z$，且$i_z : \{z\} \to X$是包含映射。
3. 证明$\mathcal{F} \cong \mathcal{T} \oplus \mathcal{F}/\mathcal{T}$。
4. 证明第1部分的最后一个结论对尖点$\operatorname{Spec} k[t^2, t^3]$不成立。
:::

::: exercise exr:qcoh-line-bundles-sum {level=4 source=hazewinkelmartin1982}
设$k$是一个域，$\mathcal{E}$是$\mathbb{P}^1_k$上秩为$r$的局部自由层。证明$\mathcal{E} \cong \mathcal{O}(m_1) \oplus \dots \oplus \mathcal{O}(m_r)$，且$m_i$在忽略次序后唯一。设$t = x_1/x_0$，$s = 1/t$，$M_0 = \Gamma(U_0, \mathcal{E})$，$M_1 = \Gamma(U_1, \mathcal{E})$。两者都是$L = \Gamma(U_0 \cap U_1, \mathcal{E})$的子模。

1. 证明$M_0$对$k[t]$是自由的，且$M_1$对$k[s]$是自由的，两者秩均为$r$。
2. 对于$e \in M_0$、$e \ne 0$，证明存在最小的整数$\delta(e)$，使得$s^{\delta(e)}e \in M_1$成立。
3. 证明存在一组基$e_1, \dots, e_r$，使得$M_0$的$d_i = \delta(e_i)$之和最小。利用将$e_i$表示为$M_1$中一组基的矩阵的行列式。
4. 证明对于这样的基，元素$s^{d_i}e_i$在$M_1/sM_1$中线性无关。推得它们构成$M_1$的一个基。
5. 完成证明。对于唯一性，使用所有 $j$ 的 $\Gamma(\mathbb{P}^1_k, \mathcal{E}(j))$ 的维数。
:::

## 谈一谈

1. “模是空间上的一族向量空间。”这句话哪些地方是对的？这族纤维遗忘了什么？用$\mathbb{Z}/4$和$k[\varepsilon]/(\varepsilon)$。
2. 在仿射概形上，整体截面决定了层。在$\mathbb{P}^n$上却不是这样。向朋友解释扭（twist）如何弥补这一点。
3. 本章哪些证明用到了“有限个开集就足够”？换成无穷多个会出什么问题？

项目：对所有素数$p < 50$取矩阵@ex:qcoh-strata模$\mathbb{F}_p$。统计每一层中的点数，猜测依赖于$p$模$3$的公式，并证明这些公式。然后选择你自己的线性形式矩阵，将所得图像与曲线$\det\Phi = 0$进行比较。
