---
title: 三种运动类型
---

球面的旋转固定一条轴。若矩阵$A$属于$\mathrm{O}^+(2,1)$且$\det A = 1$，它也固定一个向量。向量有三种类型，所以运动也有三种类型。本节对它们分类，并说明由迹可以判断类型。$\det A = -1$的矩阵（例如反射）会翻转定向，我们暂且不考虑。

::: lemma lem:hyb-fixed-vector (一个固定向量) {lean="none: this library has not stated it yet"}
设$A$位于$\mathrm{O}^+(2,1)$内且满足$\det A = 1$。则$A m = m$对某个$m \ne 0$成立。若$A \ne I$，由$A$固定的向量构成一条通过$0$的直线。
:::

::: proof
由于$A^{-1} = J A^{\mathsf{T}} J$，且这些矩阵是$3 \times 3$的，
$$\det(I - A) = \det A \, \det(A^{-1} - I) = \det(A^{\mathsf{T}} - I) = -\det(I - A).$$
所以$\det(I - A) = 0$。现在设固定向量构成平面$W$，$m$张成$W^{\perp}$，$v$不在$W$中。对$W$中的$w$，有$\langle A v - v, w \rangle = \langle A v, A w \rangle - \langle v, w \rangle = 0$，所以$A v = v + c m$。若$m$不在$W$中，取$v = m$：则$A m = (1 + c) m$，由$\det A = 1$得$c = 0$。若$m$在$W$中，则$m$是类光的，$\langle v, m \rangle \ne 0$，由$\langle A v, A v \rangle = \langle v, v \rangle$得$2 c \langle v, m \rangle = 0$。两种情形下都有$c = 0$和$A = I$。
:::

::: definition def:hyb-elliptic (椭圆等距变换)
设$A \ne I$位于$\mathrm{O}^+(2,1)$中且$\det A = 1$。等距变换$A$若其不动向量为类时向量，则称为**椭圆等距变换**。
:::

::: lean def:hyb-elliptic
:::

::: definition def:hyb-parabolic (抛物等距变换)
如@def:hyb-elliptic所述的等距变换$A$，若其不动向量是类光的，则称为**抛物等距变换**。
:::

::: lean def:hyb-parabolic
:::

::: definition def:hyb-translation (双曲平移)
如@def:hyb-elliptic所述的等距变换$A$，若其不动向量是类空的，则称为**双曲平移**。
:::

::: lean def:hyb-translation
:::

椭圆等距变换固定$\mathbf{H}^2$中的一个点，另外两类不固定任何点。固定$m$的平移把直线$L_m$（它的轴）映到自身。模型矩阵有：$R_\theta$，它固定$e_3$；$B_t$，它固定$e_2$，并把轴$x_2 = 0$移动$t$；以及
$$P_s = \begin{pmatrix} 1 - s^2/2 & -s & -s^2/2 \\ s & 1 & s \\ s^2/2 & s & 1 + s^2/2 \end{pmatrix}.$$
直接验证可知，$P_s$属于$\mathrm{O}^+(2,1)$，$P_s P_t = P_{s + t}$，并且$P_s$固定类光向量$(-1, 0, 1)$。

::: theorem thm:hyb-classification (按迹分类) {lean="none: the proof is long and is left to a later pass"}
设$A \ne I$属于$\mathrm{O}^+(2,1)$且$\det A = 1$。

1. $A$是椭圆型，当且仅当$\operatorname{tr} A < 3$。此时$A$在$\mathrm{O}^+(2,1)$中与$R_\theta$共轭，其中$\theta$属于$(0, 2\pi)$，且$\operatorname{tr} A = 1 + 2 \cos \theta$。
2. $A$是抛物型，当且仅当$\operatorname{tr} A = 3$。此时$A$与某个$s \ne 0$对应的$P_s$共轭。
3. $A$是平移，当且仅当$\operatorname{tr} A > 3$。此时$A$与$B_t$共轭，其中$t > 0$，且$\operatorname{tr} A = 1 + 2 \cosh t$。
:::

::: proof
共轭保持迹不变，而$1 + 2 \cos \theta$、$3$和$1 + 2 \cosh t$分别落在互不相交的集合$[-1, 3)$、$\{3\}$和$(3, \infty)$中。由@lem:hyb-fixed-vector，每个$A$都恰好属于一种类型。所以只需证明关于共轭的结论。我们证明椭圆型的情形，其余情形见@exr:hyb-classification-proof。把固定向量缩放成$\mathbf{H}^2$中的点$p$，并取$G$，使$G e_3 = p$（@lem:hyb-transitive）。那么$G^{-1} A G$固定$e_3$，所以它是$\operatorname{diag}(Q, 1)$，其中$\det Q = 1$。因此$Q$是旋转，旋转角为某个$\theta \ne 0$。
:::

@fig:hyb-types展示了这三类变换如何移动点。族$P_s$作用下的轨道称为极限圆，$B_t$作用下的轨道是到轴距离恒定的曲线。

::: figure fig:hyb-types {fig=g2-hyb-types width=0.95}
由中心投影$x \mapsto (x_1 / x_3, x_2 / x_3)$到单位圆盘得到的轨道。(a) 旋转$R_\theta$：以圆心为中心的圆。(b) 映射$P_s$：极限圆，它们都在$(-1, 0, 1)$的像处与边界相切。(c) 平移$B_t$：轴以及与轴等距的曲线，它们都在$(\pm 1, 0, 1)$的像处终止。
:::

::: check chk:hyb-classification
1. 求$B_t$在$t = \ln 2$时的迹。它是哪一种？
2. 计算关于法向量$e_1$和$e_2$的反射之积。它属于哪一类？固定哪个点？
3. 求$P_1$的迹，以及它固定的一个向量。
:::
