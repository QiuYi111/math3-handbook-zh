---
title: 标架、群与算子
---

在正交标架中，联络矩阵是反对称的，所以它的元素比克里斯托费尔符号少。

## 嘉当第一方程

设$e_1, \dots, e_n$是开集$U$上的正交标架，$\theta^1, \dots, \theta^n$是它的对偶$1$-形式，即当$i = j$时$\theta^i(e_j) = 1$，否则为$0$。

::: theorem thm:lcc-cartan-first (第一结构方程)
列维-奇维塔联络在标架$(e_i)$下的联络形式，是$U$上满足下式的唯一一组$1$-形式$\omega^i_j$：
$$ d\theta^i = -\omega^i_j \wedge \theta^j , \qquad \omega^i_j = -\omega^j_i . $$ {#eq:lcc-cartan-first}
:::

::: proof
$U$上$1$-形式的矩阵$\omega$通过@eq:lcc-connection-forms对应于$TU$上的联络。由@prop:lcc-metric，该联络是度量联络当且仅当$\omega$是反对称的。对于挠率，@eq:lcc-local-formula给出$\theta^i(\nabla_X Y) = X(\theta^i(Y)) + \omega^i_j(X) \, \theta^j(Y)$。所以
$$ \theta^i(T(X, Y)) = X(\theta^i(Y)) - Y(\theta^i(X)) - \theta^i([X, Y]) + (\omega^i_j \wedge \theta^j)(X, Y) = (d\theta^i + \omega^i_j \wedge \theta^j)(X, Y) $$
由@eq:dfm-invariant-formula可知。因此@eq:lcc-cartan-first说明该联络是度量的且无扭率。由@thm:lcc-levi-civita可知，这样的联络恰好存在一个。
:::

::: example ex:lcc-warped-frame (带活动标架的旋转度量)
对于$g = dr^2 + f(r)^2 d\theta^2$，取$\theta^1 = dr$和$\theta^2 = f \, d\theta$。于是有$d\theta^1 = 0$和$d\theta^2 = f' \, dr \wedge d\theta$。猜测满足方程的斜对称形式。取$\omega^2_1 = f' \, d\theta = -\omega^1_2$可行：$-\omega^2_1 \wedge \theta^1 = -f' \, d\theta \wedge dr = d\theta^2$，且$-\omega^1_2 \wedge \theta^2 = f' f \, d\theta \wedge d\theta = 0$。曲率为$\Omega^2_1 = d\omega^2_1 = f'' \, dr \wedge d\theta = \frac{f''}{f} \, \theta^1 \wedge \theta^2$。对于$f = \sin r$，因子是$-1$，如@eq:lcc-sphere-curvature所示。对于$f = \sinh r$，因子是$+1$；对于$f = r$，因子是$0$。
:::

## 李群

::: proposition prop:lcc-biinvariant (双不变度量)
设$G$是带有双不变度量的李群。对于左不变向量场，有$\nabla_X Y = \frac{1}{2} [X, Y]$。
:::

::: proof
对于左不变向量场$X$、$Y$、$Z$，函数$\langle Y, Z \rangle$是常数，所以@eq:lcc-koszul的前三项为零。$\exp(tZ)$的共轭是固定单位元的等距变换。它的导数$\operatorname{Ad}(\exp tZ)$保持李代数的内积。在$t = 0$处的导数是$\langle [Z, X], Y \rangle + \langle X, [Z, Y] \rangle = 0$。所以$\langle [Z, X], Y \rangle = \langle [Y, Z], X \rangle$，于是@eq:lcc-koszul的最后两项相互抵消。
:::

对于左不变向量场，@eq:lcc-curvature以及雅可比恒等式给出$R(X, Y) Z = -\frac{1}{4} [[X, Y], Z]$（@exr:lcc-lie-group）。

## 黑塞矩阵

设$f$是黎曼流形上的光滑函数。梯度满足$\langle \operatorname{grad} f, Y \rangle = Yf$（@def:tlie-gradient）。

::: definition def:lcc-hessian (黑塞矩阵)
函数$f$在黎曼流形上的**黑塞矩阵**是一个双线性形式
$$ \operatorname{Hess} f(X, Y) = \langle \nabla_X \operatorname{grad} f, Y \rangle = X(Yf) - (\nabla_X Y) f . $$ {#eq:lcc-hessian}
:::

两个表达式一致，因为$\nabla$是度量联络。第二个表达式表明这个形式是对称的：对于$(X, Y)$和$(Y, X)$，差值为$[X, Y] f - (\nabla_X Y - \nabla_Y X) f = -T(X, Y) f = 0$。在坐标卡中
$$ \operatorname{Hess} f(\partial_i, \partial_j) = \partial_i \partial_j f - \Gamma^k_{ij} \, \partial_k f . $$ {#eq:lcc-hessian-chart}
在$f$的临界点处，第二项为$0$，此时黑塞矩阵与度量无关。@fig:lcc-hessian显示了四个临界点。

::: figure fig:lcc-hessian {fig=g8-lcc-hessian width=1.0}
直立环面上的高度函数，其两个圆的半径为$2$和$1$。（a）四个临界点，高度分别为$3$、$1$、$-1$和$-3$。（b）每个临界点附近的高度，用黑塞矩阵的一半的图像表示。在顶部，特征值为$-1$和$-\frac{1}{3}$；在两个鞍点，特征值为$-1$和$1$；在底部，特征值为$1$和$\frac{1}{3}$。
:::

## 散度

::: proposition prop:lcc-divergence (散度)
设$X$是黎曼流形$M$上的一个向量场。

1. 若$M$有定向，则$\operatorname{div} X$为@def:stk-divergence上的线性映射$v \mapsto \nabla_v X$的迹。在每一坐标图中，以$G = \det(g_{ij})$为基准，
$$ \operatorname{tr} \nabla X = \frac{1}{\sqrt{G}} \, \partial_i \big( \sqrt{G} \, X^i \big) . $$ {#eq:lcc-divergence}
2. 把$\operatorname{div} X = \operatorname{tr} \nabla X$作为每个$M$上的定义。若$X$具有紧支集，则对第1.8节中的密度$dV_g$有$\int_M \operatorname{div} X \, dV_g = 0$，即使$M$不可定向也成立。
:::

::: proof
对于1，@eq:lcc-nabla-chart给出$\operatorname{tr} \nabla X = \partial_i X^i + \Gamma^i_{ij} X^j$。在@eq:lcc-christoffel中取$k = i$，两项相消，并且由行列式的求导公式可得$\Gamma^i_{ij} = \frac{1}{2} g^{il} \, \partial_j g_{il} = \frac{1}{2} \, \partial_j \log G$。这正是@eq:lcc-divergence。在定向坐标卡中$dV_g = \sqrt{G} \, dx^1 \wedge \dots \wedge dx^n$。由@thm:dfm-cartan，有$\mathcal{L}_X dV_g = d(i_X dV_g) = \partial_i(\sqrt{G} \, X^i) \, dx^1 \wedge \dots \wedge dx^n$，这等于同一函数乘以$dV_g$。

对于2，用有限多个坐标域覆盖$X$的支集，并取单位分解中的函数$\chi_\alpha$，使得在支集上$\sum_\alpha \chi_\alpha = 1$（@thm:pou-partition-exists）。则$\operatorname{div} X = \sum_\alpha \operatorname{div}(\chi_\alpha X)$，且每个向量场$\chi_\alpha X$在某个坐标卡中具有紧支集。在那里，密度为$\sqrt{G} \, dx^1 \cdots dx^n$。所以$\operatorname{div}(\chi_\alpha X)$的积分等于$\partial_i(\sqrt{G} \, \chi_\alpha X^i)$在$\mathbb{R}^n$上的积分。其值为$0$，只要先对$x^i$积分第$i$项，便可看出。
:::

所以$\Delta f = \operatorname{div} \operatorname{grad} f$是黑塞矩阵的迹，并且在每个紧致$M$上$\int_M \Delta f \, dV_g = 0$成立。

## 基灵向量场

::: proposition prop:lcc-killing (基灵方程)
向量场$X$是基灵向量场，当且仅当$\nabla X$是反对称的，即
$$ \langle \nabla_Y X, Z \rangle + \langle Y, \nabla_Z X \rangle = 0 \qquad \text{for all } Y, Z . $$ {#eq:lcc-killing}
:::

::: proof
乘积法则给出$(\mathcal{L}_X g)(Y, Z) = X \langle Y, Z \rangle - \langle [X, Y], Z \rangle - \langle Y, [X, Z] \rangle$。对第一项使用度量法则，并利用$\nabla_X Y - [X, Y] = \nabla_Y X$。所得结果就是@eq:lcc-killing的左边。基灵向量场是满足$\mathcal{L}_X g = 0$（@def:tlie-killing）的向量场。
:::

基灵向量场的散度为$0$，因为反对称映射的迹为$0$。

::: check chk:lcc-frames
1. 求半平面的$\omega^2_1$，其中$\theta^1 = dx/y$，$\theta^2 = dy/y$。
2. 对度量$dr^2 + r^2 d\theta^2$，按@eq:lcc-hessian-chart计算$f = r^2/2$的黑塞矩阵。
3. 为何紧致黎曼流形上不存在具有$\Delta f = 1$的函数？
:::
