---
title: Sinai定理
---

因子的熵不超过系统的熵。Sinai定理是伯努利移位的逆定理。

::: theorem thm:orn-sinai (萨因AI)
设$(X, \mathcal{B}, \mu, T)$是可逆的遍历系统，无论空间是否标准。设$p$是有限集$B$上的分布。

1. 若$X$的有限划分$\xi$满足$h_\mu(T, \xi) \ge H(p)$，则$p$的移位是$X$的因子。
2. 若$h_\mu(T) > H(p)$，则存在这样的划分。
:::

第1部分的证明依赖于@lem:orn-approximation，本卷对此不予证明。第2部分是把$h_\mu(T)$定义为有限划分的上确界（@def:kse-entropy）。若$h_\mu(T) = H(p)$，上确界一定能达到。Krieger定理说，标准空间上无原子的有限熵可逆遍历系统有一个有限的生成元@krieger1970。再由@thm:kse-kolmogorov-sinai得到这个划分。本卷只包含Krieger定理的一部分，见@exr:kse-krieger。

## 我们从某处引用的引理

以下命题我们不证明。

::: lemma lem:orn-approximation (用有限码逼近；命题陈述)
设$A$和$B$是有限集。设$q$是$B$上满足$H(q) > 0$的分布，设$\nu$是$A^{\mathbb{Z}}$上移位的一个遍历测度，满足$h_\nu(\sigma) = H(q)$。设$\lambda \in J_e(\nu, q^{\mathbb{Z}})$，设$U$是$\lambda$在$J(\nu, q^{\mathbb{Z}})$中的邻域，设$\varepsilon > 0$。则存在$\lambda' \in U \cap J_e(\nu, q^{\mathbb{Z}})$，一个数$n$，以及一个函数$f : A^{2n+1} \to B$，使得
$$ \lambda' \{ (x, y) : y_0 \ne f(x_{-n}, \dots, x_n) \} < \varepsilon . $$ {#eq:orn-approximation}
:::

这个引理说明，在每个遍历联合的邻域内，存在一个几乎位于图上的联合。Burton、Keane 和 Serafin 在他们定理2的证明中证明了这一点 [@burtonkeaneserafin2000，第3和第4节]。他们指出，由$y_0$构成的划分与由$x$的有限个坐标构成的划分相差甚微，而这样的划分可得到函数$f$。他们的定理1要求$h_\nu(\sigma)$小于符号数的对数。如果$q$是均匀的，例如公平硬币的情况，我们向$B$添加一个$q$未使用的符号。熵的假设是必要的。如果$H(q)$大于$h_\nu(\sigma)$，则不存在以$x$为上层的图联合。原文使用了本书未完全涵盖的三个工具：有限生成元、伯努利测度的有限确定性，以及在公共因子上独立的联合。

## 从近似到编码

::: proof
我们从@lem:orn-approximation证明@thm:orn-sinai的第一部分。

*第一步：平移。* 设$A$为$\xi$的单元格集合。映射$x \mapsto (\text{cell of } T^i x)_{i \in \mathbb{Z}}$是从$X$到$A^{\mathbb{Z}}$的因子映射，具有测度$\nu$的遍历性。其熵为$h = h_\mu(T, \xi) \ge H(p)$。因子的因子仍是因子，因此只需找出$p$的平移作为$(A^{\mathbb{Z}}, \nu, \sigma)$的因子。若$H(p) = 0$，则$p$位于一个符号上，无需进一步操作。所以设$H(p) > 0$。

*步骤2：等熵。* 在有限集$R$上存在一个规律$r$，满足$H(r) = h - H(p)$。事实上，在含$m$个元素的集合上，规律$(1 - s)\delta + s \cdot \text{uniform}$（$0 \le s \le 1$）的熵连续地从$0$变化到$\log m$。若$h = H(p)$，则集合$R$只有一个元素。设$q = p \times r$。其熵为$h$。如果忽略每个符号的第二部分，就得到从$q$的移位到$p$的移位的因子映射。因此只需找到$q$的移位作为$\nu$的因子。从现在起，$B$是$q$的字母表。

*第3步：右空间。* 设 $J = J(\nu, q^{\mathbb{Z}})$ 和 $J_e = J_e(\nu, q^{\mathbb{Z}})$。由 @prop:orn-ergodic-joinings 的第3部分可知，$J_e$ 包含 $\nu \times q^{\mathbb{Z}}$。由第2部分可知，存在 $J$ 中的开集 $U_1, U_2, \dots$，满足 $J_e = \bigcap_j U_j$。设 $K$ 为 $J_e$ 在 $J$ 中的闭包。它是一个非空紧致度量空间，因此是完备的。

*第4步：开集与稠密集。* 对于$m \ge 1$，设$V_m$为满足存在$n$和$f$使得$\lambda \{ y_0 \ne f(x_{-n}, \dots, x_n) \} < \frac1m$成立的所有$\lambda \in J$的集合。对于固定的$n$和$f$，括号内的集合是开且闭的，因此其测度在$\lambda$上连续。故$V_m$是若干开集的并。由@lem:orn-approximation知$V_m \cap J_e$在$J_e$中稠密，因而$V_m \cap K$在$K$中稠密。集合$U_j \cap K$也在$K$中稠密，因为它们包含$J_e$。

*第5步：一个公共点。* 由@cor:baire-category可知，存在一个$\lambda \in K$，它位于所有$U_j$和所有$V_m$之中。因此$\lambda$是一个遍历连接，对于每个$k$，都存在$n_k$和$f_k$满足$\lambda \{ y_0 \ne f_k(x_{-n_k}, \dots, x_{n_k}) \} < 2^{-k}$。

*第6步：一个图。* 这些数的和是有限的。由博雷尔-坎特利引理可知，对$\lambda$-几乎所有的$(x, y)$，符号$f_k(x_{-n_k}, \dots, x_{n_k})$等于$y_0$，对所有足够大的$k$成立。设$f(x)$为这些符号的极限（如果存在），否则为某个固定符号。这是一个定义在$A^{\mathbb{Z}}$上的可测函数，且在$y_0 = f(x)$上几乎必然成立。由于$\lambda$是不变的，因此对每个$i$，有$y_i = f(\sigma^i x)$几乎必然成立，从而对所有$i$都成立。令$\varphi(x)_i = f(\sigma^i x)$。则$\varphi \sigma = \sigma \varphi$，且$y = \varphi(x)$几乎必然成立。所以$\varphi_*\nu = q^{\mathbb{Z}}$，而$\varphi$是一个因子映射。
:::

码$\varphi$是滑动块码的极限，就像梅舍林码一样。但证明并未给出其具体规则。

::: example ex:orn-cat (猫映射内的硬币)
环面映射$T(x, y) = (2x + y, x + y)$是可逆且遍历的，由@ex:kse-cat知其熵为$\log \frac{3 + \sqrt5}{2}$。这等于$1.388$比特。因此，($(\frac12, \frac12)$) 的移位是一个因子：存在环面上的集合$E$，其测度为$\frac12$，使得事件$T^{-n}E$（$n \in \mathbb{Z}$）相互独立。
:::

::: check chk:orn-sinai
1. 对于哪些定律 $(r, 1 - r)$，平移是 $(\frac12, \frac12)$ 由 @thm:orn-sinai 引起的平移的因数？
2. 第4步为何要用到字母表是有限的这一条件？
3. 圆的旋转具有熵 $0$。哪些伯努利移位是它的因子？
:::
