---
title: 类型与对偶性
---

空间$S^2$和$\mathbb{H}^2$具有相同的代数，仅有一个符号改变。这是普遍规律。

对于李代数$\mathfrak{g}$，其凯利形式为$B(X, Y) = \operatorname{tr}(\operatorname{ad} X \operatorname{ad} Y)$。它具有对称性。每个$\mathfrak{g}$的自同构$\alpha$都保持它，因为$\operatorname{ad}(\alpha X) = \alpha \operatorname{ad} X \, \alpha^{-1}$。此外
$$ B([X, Y], Z) = B(X, [Y, Z]) . $$ {#eq:rsym-invariant}

若$U \in \mathfrak{k}$且$[U, \mathfrak{p}] = 0$可推出$U = 0$，就称对$(G, K)$是*有效的*。@prop:rsym-converse的对是有效的：若$[U, \mathfrak{p}] = 0$，则$\exp(tU)$固定$o$，且在$\mathfrak{p}$上的导数为$\mathrm{Ad}(\exp tU) = 1$，所以它是$M$上的恒等映射，于是$U = 0$。

::: lemma lem:rsym-killing (对的 Killing 型)
设$(G, K)$是有效对称对。那么$B(\mathfrak{k}, \mathfrak{p}) = 0$，且对$U \in \mathfrak{k}$、$U \ne 0$有$B(U, U) < 0$。对$M = G/K$上每个$G$保持不变的度量，
$$ \operatorname{Ric}(X, Y) = -\tfrac{1}{2} B(X, Y) \qquad (X, Y \in \mathfrak{p}) . $$ {#eq:rsym-ricci}
:::

::: proof
映射$\theta$保持$B$，所以对$U \in \mathfrak{k}$和$X \in \mathfrak{p}$有$B(U, X) = B(U, -X) = 0$。在紧群$K$上取平均，可知$\mathfrak{g}$上有一个内积被$\mathrm{Ad}(K)$保持。对$U \in \mathfrak{k}$，映射$\operatorname{ad} U$关于它是斜对称的。所以$B(U, U) = \operatorname{tr}(\operatorname{ad} U)^2 = -|\operatorname{ad} U|^2 \le 0$。若这等于$0$，则$\operatorname{ad} U = 0$且$U = 0$。

由@eq:rsym-curvature，$R(X, Y)Y = -[[X, Y], Y] = -(\operatorname{ad} Y)^2 X$。所以$\operatorname{Ric}(Y, Y) = -\operatorname{tr} \big( (\operatorname{ad} Y)^2|_{\mathfrak{p}} \big)$。映射$\operatorname{ad} Y$交换$\mathfrak{k}$和$\mathfrak{p}$。由于$\operatorname{tr}(ST) = \operatorname{tr}(TS)$，该平方在$\mathfrak{k}$上和在$\mathfrak{p}$上的迹相同。所以$B(Y, Y) = -2\operatorname{Ric}(Y, Y)$。这两个型都是对称的。
:::

::: definition def:rsym-types (类型)
一个对称空间若$\operatorname{Ric}$是正定的，则称为*紧类型*；若$\operatorname{Ric}$是负定的，则称为*非紧类型*；若$R = 0$则称为*平直类型*。
:::

::: theorem thm:rsym-types (曲率的符号)
设$(G, K)$为一个有效对称对，且$M = G/K$具有$G$保持的度量。

1. 若$M$为紧致型，则所有截曲率为$\ge 0$，$M$为紧致的，且$\pi_1(M)$为有限的。
2. 若$M$为非紧类型，则所有截曲率均为$\le 0$，且$\exp_o \colon T_oM \to M$是微分同胚。因此$M$是哈达玛流形。

在两种情况下，平面$X, Y \in \mathfrak{p}$的曲率$0$恰好当$[X, Y] = 0$。
:::

*计划：* 将 $\mathfrak{p}$拆分为若干部分，在这些部分上度量是 $B$的倍数，并证明这些部分可交换。

::: proof
*曲率的符号。* 设$B(X, Y) = \langle AX, Y \rangle$在$\mathfrak{p}$上具有对称映射$A$。由@eq:rsym-ricci可知，$A$的特征值$\lambda_1, \lambda_2, \dots$在紧型情形下全为负，在非紧型情形下全为正。设$\mathfrak{p}_i$为特征子空间。对于$U \in \mathfrak{k}$，映射$\operatorname{ad} U$在$\mathfrak{p}$上关于度量及$B$是反对称的。因此它与$A$可交换，并保持每一个$\mathfrak{p}_i$。设$X \in \mathfrak{p}_i$和$Y \in \mathfrak{p}_j$满足$i \ne j$，且$U = [X, Y]$。则$B(U, U) = B(X, [Y, U]) = 0$，因为$[Y, U] \in \mathfrak{p}_j$在$\mathfrak{p}_i$上对于$B$正交。所以$U = 0$由@lem:rsym-killing得出。

现在将 $X = \sum X_i$ 和 $Y = \sum Y_i$ 与 $X_i, Y_i \in \mathfrak{p}_i$ 相乘，再结合 $U_i = [X_i, Y_i]$。则得 $[X, Y] = \sum U_i$，且对 $i \ne j$ 有 $[U_i, Y_j] = 0$，这是雅可比恒等式的结果。所以
$$ \langle R(X, Y)Y, X \rangle = -\sum_i \langle [U_i, Y_i], X_i \rangle = -\sum_i \frac{B([U_i, Y_i], X_i)}{\lambda_i} = \sum_i \frac{B(U_i, U_i)}{\lambda_i} . $$ {#eq:rsym-norm}
由于$B(U_i, U_i) \le 0$，这在紧致型下为$\ge 0$，在非紧致型下为$\le 0$。仅当所有$U_i$都等于$0$时，它才为$0$，此时$[X, Y] = 0$。反之，$[X, Y] = 0$由@eq:rsym-curvature给出曲率$0$。

第一部分：空间是齐次的，因此$\operatorname{Ric} \ge c > 0$有一个常数$c$。由@thm:svar-bonnet-myers可知，$M$是紧集，且由@cor:svar-finite-group可知，$\pi_1(M)$是有限的。

*第二部分.* 由@thm:chad-cartan-hadamard$\exp_o$构成一个覆盖。因此只需$\exp_o(X) = o$给出$X = 0$即可。我们有$\exp_o(X) = \exp(X)o$，所以$k = \exp X \in K$和$\sigma(k) = k$。这意味着$\exp(-X) = \exp(X)$，所以$\exp(2X) = e$和$e^{2\operatorname{ad} X} = 1$。形式$-B(U, \theta V)$是$\mathfrak{g}$上的一个内积，因为$B$在$\mathfrak{k}$上为负，在$\mathfrak{p}$上为正。对于它$\operatorname{ad} X$是对称的，因为@eq:rsym-invariant推出$-B([X, U], \theta V) = B(U, [X, \theta V]) = -B(U, \theta[X, V])$。一个对称映射具有$e^{2\operatorname{ad} X} = 1$是$0$。所以$B(X, X) = 0$和$X = 0$。
:::

若度量在$\langle \, , \rangle = \mp B$上为$\mathfrak{p}$，则@eq:rsym-norm指出，在正交规范基$X, Y$下，$K(X, Y) = \pm |[X, Y]|^2$成立，其中$-B$的范数在$\mathfrak{k}$上定义。

## 对偶对

在复李代数 $\mathfrak{g} \otimes \mathbb{C}$中考虑实子空间 $\mathfrak{g}^* = \mathfrak{k} \oplus i\mathfrak{p}$。由 @eq:rsym-brackets可知，它在括号运算下封闭。特别地，$[iX, iY] = -[X, Y] \in \mathfrak{k}$对 $X, Y \in \mathfrak{p}$成立。

::: definition def:rsym-dual (对偶对)
对称对$(G, K)$和$(G^*, K^*)$是*对偶*的，如果存在一个从$\mathfrak{g}^*$到$G^*$的李代数的同构，将$\mathfrak{k}$映射到$\mathfrak{k}^*$，并将$i\mathfrak{p}$映射到$\mathfrak{p}^*$。这种关系称为**对称空间的对偶性**。
:::

::: proposition prop:rsym-dual (双曲的曲率)
设$(G, K)$与$(G^*, K^*)$为对偶，且$K^*$相连。将$\mathfrak{p}$的内积传递到$\mathfrak{p}^* = i\mathfrak{p}$上，通过$X \mapsto iX$。这在$G^*/K^*$上给出一个度量，且$G^*$保持该度量。
$$ R^*(iX, iY)iZ = -i \, R(X, Y)Z , \qquad \langle R^*(iX, iY)iY, iX \rangle = -\langle R(X, Y)Y, X \rangle . $$
对偶性会交换紧致类型与非紧致类型。
:::

::: proof
对于$U \in \mathfrak{k}$，映射$\operatorname{ad} U$在$\mathfrak{p}$上是斜对称的，因此它在$i\mathfrak{p}$上也是斜对称的。故$\mathrm{Ad}(\exp U)$保持内积，且这些元素生成连通群$K^*$（@lem:lgp-generated）。由@eq:rsym-curvature得$R^*(iX, iY)iZ = -[[iX, iY], iZ] = i[[X, Y], Z] = -iR(X, Y)Z$。
:::

::: example ex:rsym-sphere-dual (球面与双曲空间)
对于$S^n = \mathrm{SO}(n + 1)/\mathrm{SO}(n)$，$\mathfrak{p}$的元素与$X = \begin{pmatrix} 0 & -v^{\mathsf{T}} \\ v & 0 \end{pmatrix}$关于$v \in \mathbb{R}^n$共轭。由$\operatorname{diag}(i, 1, \dots, 1)$进行共轭将$iX$映射到$\begin{pmatrix} 0 & v^{\mathsf{T}} \\ v & 0 \end{pmatrix}$，并保持$\mathfrak{k}$。它们属于保持$-x_0^2 + x_1^2 + \dots + x_n^2$的群的李代数$\mathfrak{so}(1, n)$。因此，$S^n$的对偶是$\mathbb{H}^n$。曲线$\exp(tX)o$在$|v| = 1$下是$(\cos t, v\sin t)$和$(\cosh t, v\sinh t)$，如@fig:rsym-duality所示。
:::

::: figure fig:rsym-duality {fig=g8-rsym-duality width=1.0}
对点$o$的对偶空间作为轨道：(a) 在$\mathrm{SO}(3)$作用下的球面，(b) 在$\mathrm{SO}(1, 2)$的分量作用下的双曲面。蓝色曲线是测地线$\exp(tX)o$，每隔$0.5$单位长度标一个点。圆圈是公共群$K = \mathrm{SO}(2)$的轨道，半径为$\sin r$和$\sinh r$。
:::

::: pitfall pit:rsym-dual-spaces (对偶对不是对偶空间)
$S^n$与$\mathbb{R}P^n$这对的李代数相同，因此$\mathbb{H}^n$同时是它们的对偶。李代数仅在覆叠意义下确定一个空间。在本章的例子中，具有李代数$\mathfrak{g}^*$的群是矩阵群。一般情况下，由李的一个定理可知其存在，但本书无需涉及。
:::

## 分解

::: proposition prop:rsym-splitting (三个因子)
每个单连通对称空间$M$都等距于一个乘积$M_0 \times M_+ \times M_-$。这里$M_0$是某个$\mathbb{R}^k$，其中$k \ge 0$。因子$M_+$是单连通紧型对称空间或一个点，而$M_-$是非紧型对称空间或一个点。
:::

::: proof
设 $\dim M \ge 1$，并将 $M = G/K$ 用有效对 @prop:rsym-converse 表示。设 $T_oM = V_0 \oplus V_+ \oplus V_-$ 为 $\operatorname{Ric}$ 的零、正、负特征值对应的特征子空间之和。如同证明 @thm:rsym-types 中所述，这三个子空间互相可交换，且 $\operatorname{ad} \mathfrak{k}$ 保持每一个子空间。对于 $X, Y \in V_0$ 和 $U = [X, Y]$，由 $\operatorname{Ric}(X, \cdot) = 0$ 得到 $B(U, U) = B(X, [Y, U]) = 0$，因此 $U = 0$。故对于具有部分 $X_a, Y_a, Z_a \in V_a$ 的向量
$$ R(X, Y)Z = R(X_+, Y_+)Z_+ + R(X_-, Y_-)Z_- , $$ {#eq:rsym-split}
取值于$V_+$和$V_-$。

*各因子。* 设$a \in \{0, +, -\}$，并设$\iota_a$在$1$上取值为$V_a$，在另外两个因子上取值为$-1$。由@eq:rsym-split可知它保持曲率。由@thm:rsym-global可知存在$M$的等距映射$\Phi_a$到$\Phi_a(o) = o$，其导数为$\iota_a$。设$N_a$为$o$的不动点集合中经过该点的连通分支。由@prop:rgeo-fixed-set可知$N_a$是闭的全测地子流形，且$T_oN_a = V_a$。因此$N_a$是完备的，它的曲率张量是$R$的限制。该张量是平行的，所以$N_a$是局部对称的。

*乘积。* 设$M_a$是$N_a$的万有覆叠，其度量使它成为局部等距映射。乘积$M_0 \times M_+ \times M_-$完备、单连通且局部对称。在$o$上方的点处，曲率是@eq:rsym-split。因此由@thm:rsym-global可知它与$M$等距。同一定理还表明，每个$M_a$都是对称空间，且平坦空间$M_0$就是$\mathbb{R}^k$。$M_\pm$的里奇曲率在一点处定号，因此处处定号。
:::

德·拉姆定理将每个完备单连通流形分解为非乘积因子@kobayashinomizu1963。本书不证明也不使用该定理。

::: check chk:rsym-duality
1. $S^2 \times \mathbb{H}^2$是什么类型？它的因数在@prop:rsym-splitting中是什么？
2. 一个平坦空间的对偶是什么？
3. 为什么$(\mathrm{U}(n + 1), \mathrm{U}(1) \times \mathrm{U}(n))$这个对$\mathbb{C}P^n$的对称对不是有效的？
:::
