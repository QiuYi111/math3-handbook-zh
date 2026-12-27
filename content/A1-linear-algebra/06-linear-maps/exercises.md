---
title: 练习
---

::: exercise exr:which-linear {level=1}
下列映射哪些是线性的？对每个不是线性的映射，找出违反两条规则之一的向量。

1. $T(x, y) = (x + y,\ xy)$，定义在$\mathbb{R}^2$上
2. 从$\mathbb{R}^3$到$\mathbb{R}^2$的映射$T(x, y, z) = (2x - z,\ 0)$
3. 从$\mathcal{P}_2$到$\mathbb{R}$的映射$p \mapsto p(0) + p(1)$
4. 从$\mathcal{P}_1$到$\mathcal{P}_2$的映射$p \mapsto p^2$
5. $A \mapsto BA$，定义在$\mathbb{R}^{2 \times 2}$上，其中矩阵$B$固定
6. $A \mapsto A^{\mathsf T}A$，定义在$\mathbb{R}^{2 \times 2}$上
:::

::: exercise exr:standard-matrices {level=1}
求每个线性映射的标准矩阵。

1. 把平面逆时针旋转角$\theta$。
2. 将平面投影到直线$y = x$上：把$\mathbf{v}$映到该直线上离它最近的点。
3. $(x, y, z) \mapsto (x - y,\ 2z)$是从$\mathbb{R}^3$到$\mathbb{R}^2$的映射。
4. 这是$\mathbb{R}^3$到自身的映射$(x, y, z) \mapsto (z, x, y)$。它的三次方是什么？
:::

::: exercise exr:matrix-in-bases {level=1}
设$T \colon \mathcal{P}_2 \to \mathbb{R}^2$把$p$映为$(p(0), p(1))$。

1. 求$T$在$\mathcal{P}_2$的基$1, x, x^2$和$\mathbb{R}^2$的标准基下的矩阵。
2. 求它在$\mathcal{P}_2$的基$1, x, x(x - 1)$和$\mathbb{R}^2$的标准基下的矩阵。
3. 从第二个矩阵读出$T$的核，并检验秩–零度定理。
:::

::: exercise exr:kernels-images {level=2}
求每个映射的核与像及其维数。在每种情况下验证秩-零度定理。

1. 在$\mathcal{P}_4$上定义$D^2$，即二阶导数。
2. $\mathbb{R}^{3 \times 3}$上的迹。
3. 在$\mathbb{R}^{n \times n}$上定义$A \mapsto A - A^{\mathsf T}$。
4. 在$\mathbb{R}^{2 \times 2}$上定义$X \mapsto MX$，其中$M = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$。
:::

::: exercise exr:shift-polynomial {level=2}
设$S \colon \mathcal{P}_2 \to \mathcal{P}_2$把$p(x)$映为$p(x + 1)$。

1. 证明$S$是线性的，并求它在基$1, x, x^2$下的矩阵。
2. 证明$S$可逆，并求$S^{-1}$的矩阵。
3. 求导数$D$在基$1,\ x + 1,\ (x + 1)^2$下的矩阵。把它与基$1, x, x^2$下的矩阵比较，并用$DS = SD$解释结果。
:::

::: exercise exr:x-derivative {level=2}
设$T \colon \mathcal{P}_3 \to \mathcal{P}_3$把$p$映为$xp'$。

1. 求$T$在基$1, x, x^2, x^3$下的矩阵。
2. 求$T$的核与像。
3. 对哪些数$c$，$T - cI$是同构？
:::

::: exercise exr:projection-change {level=2}
设$T$是平面到直线$y = 2x$的投影。

1. 求$T$在基$(1, 2)$、$(-2, 1)$下的矩阵。
2. 使用@thm:change-of-basis求其标准矩阵$A$。
3. 验证$A^2 = A$，并用图说明。
:::

::: exercise exr:sequence-shifts {level=2}
设$L$和$R$分别为所有@ex:linear-map-examples序列空间上的左移和右移。

1. 证明$LR = I$，但$RL \neq I$。
2. 求$L$、$R$和$RL$的核与像。
3. 为什么不存在满足$ST = I$和$TS \neq I$的有限维空间上的算子$S$和$T$？
:::

::: exercise exr:isomorphism-basis {level=2}
设$T \colon V \to W$是同构映射，设$\mathbf{v}_1, \dots, \mathbf{v}_k$是$V$中的向量。证明：

1. 如果$\mathbf{v}_i$线性无关，那么$T\mathbf{v}_i$也线性无关；
2. 如果$\mathbf{v}_i$张成$V$，则$T\mathbf{v}_i$张成$W$。
3. 对$V$的每个有限维子空间$U$，由$T\mathbf{u}$构成的集合$T(U)$是$W$的子空间，且$\dim T(U) = \dim U$。
:::

::: exercise exr:affine-moves {level=2}
使用齐次坐标下的$3 \times 3$矩阵。

1. 求关于直线$y = 1$的反射矩阵。
2. 求绕点$(1, 2)$逆时针旋转$90^\circ$的矩阵。
3. 证明：以一点为旋转中心，旋转$\theta$，再以另一点为旋转中心，旋转$-\theta$，其结果是平移。
:::

::: exercise exr:rank-nullity-second-proof {level=3}
下面是@thm:rank-nullity-maps的第二个证明。设$\mathbf{w}_1, \dots, \mathbf{w}_r$是$\operatorname{im} T$的一个基，选取$\mathbf{u}_i$使$T\mathbf{u}_i = \mathbf{w}_i$，再设$\mathbf{k}_1, \dots, \mathbf{k}_q$是$\ker T$的一个基。证明$\mathbf{u}_1, \dots, \mathbf{u}_r, \mathbf{k}_1, \dots, \mathbf{k}_q$是$V$的一个基。为什么这个证明需要先知道$\operatorname{im} T$是有限维的？
:::

::: exercise exr:kernel-equals-image {level=3}
1. 证明不存在满足$\ker T = \operatorname{im} T$的线性映射$T \colon \mathbb{R}^3 \to \mathbb{R}^3$。
2. 找出一个线性映射 $T \colon \mathbb{R}^4 \to \mathbb{R}^4$ 满足 $\ker T = \operatorname{im} T$。
3. 证明$\ker T = \operatorname{im} T$蕴含$T^2 = 0$，且$T^2 = 0$蕴含$\operatorname{im} T \subseteq \ker T$。
:::

::: exercise exr:product-rank {level=3 lean=true}
设$T \colon V \to W$和$S \colon W \to U$为线性映射，$V$为有限维空间。

1. 证明$\operatorname{rank}(ST) \le \operatorname{rank} S$和$\operatorname{rank}(ST) \le \operatorname{rank} T$。
2. 由此推出矩阵情形的$\operatorname{rank}(AB) \le \min(\operatorname{rank} A, \operatorname{rank} B)$。
3. 求秩为 1 的$2 \times 2$矩阵$A$和$B$，使$AB = 0$。
:::

::: exercise exr:st-and-ts {level=3 lean=true}
设$T \colon V \to W$和$S \colon W \to V$都是线性映射。假设对某个数$\lambda \neq 0$和非零向量$\mathbf{v} \neq \mathbf{0}$，有$ST\mathbf{v} = \lambda\mathbf{v}$。

1. 证明$T\mathbf{v} \neq \mathbf{0}$和$TS(T\mathbf{v}) = \lambda\,T\mathbf{v}$。
2. 以$V = \mathbb{R}^2$和$W = \mathbb{R}$为例，说明命题对$\lambda = 0$不成立。

第八章将这样的$\lambda$称为特征值。该习题表明$ST$和$TS$具有相同的非零特征值。
:::

::: exercise exr:space-of-maps {level=3}
设$V$和$W$分别有基$\mathcal{B}$（含$n$个向量）和基$\mathcal{C}$（含$m$个向量）。

1. 证明$T \mapsto [T]_{\mathcal{C}\mathcal{B}}$是$\mathcal{L}(V, W)$到$\mathbb{R}^{m \times n}$的同构。
2. 由此推出$\dim \mathcal{L}(V, W) = mn$。
3. 说明只有一个元素为 1、其余元素全为 0 的矩阵对应哪些线性映射。
:::

::: exercise exr:rank-normal-form {level=3}
设$T \colon V \to W$为秩为$r$的线性映射，满足$\dim V = n$和$\dim W = m$。

1. 求$V$的基$\mathcal{B}$和$W$的基$\mathcal{C}$，使$[T]_{\mathcal{C}\mathcal{B}}$在位置$(1, 1), \dots, (r, r)$处的元素为$1$，其余位置为$0$。利用@thm:rank-nullity-maps的证明。
2. 由此推出：两个$m \times n$矩阵$A$和$B$的秩相同，当且仅当存在可逆矩阵$P$和$Q$，使$B = Q^{-1}AP$。
:::

::: exercise exr:hermite-interpolation {level=3}
设$H \colon \mathcal{P}_3 \to \mathbb{R}^4$把$p$映为$(p(0), p'(0), p(1), p'(1))$。

1. 证明$H$是同构映射。只需说明其核为$\{\mathbf{0}\}$。
2. 求多项式$p$，已知$Hp = (1, 0, 0, 0)$。
3. 该结果对必须经过两个给定点且在这些点处具有指定切线斜率的曲线具有意义，例如在字体设计和汽车车身设计中。
:::

::: exercise exr:sylvester-rank {level=4 lean=true source=hornjohnson2013}
设$A$是$m \times n$矩阵，$B$是$n \times p$矩阵。证明[Sylvester's rank inequality]{.idx}
$$ \operatorname{rank} A + \operatorname{rank} B - n \le \operatorname{rank}(AB) . $$
将@thm:rank-nullity-maps用于$A$在子空间$C(B)$上的映射，其像为$C(AB)$。由此推出$AB = 0$蕴含$\operatorname{rank} A + \operatorname{rank} B \le n$，并对每个$r \le n$求出满足$AB = 0$且取等号的矩阵。
:::

::: exercise exr:rodrigues-rotation {level=4 compute=true source=foley1990}
设$\mathbf{k}$为$\mathbb{R}^3$的单位向量，设$K$为$\mathbf{v} \mapsto \mathbf{k} \times \mathbf{v}$在@ex:standard-matrix上的矩阵。

1. 写成$\mathbf{v} = (\mathbf{k} \cdot \mathbf{v})\mathbf{k} + \mathbf{v}_\perp$，其中$\mathbf{v}_\perp$与$\mathbf{k}$正交。证明绕轴$\mathbf{k}$旋转角$t$会把$\mathbf{v}$映到
$$ (\cos t)\,\mathbf{v} + (\sin t)\,\mathbf{k} \times \mathbf{v} + (1 - \cos t)(\mathbf{k} \cdot \mathbf{v})\,\mathbf{k} . $$
2. 由此推出罗德里格斯公式，即其矩阵的公式$R = (\cos t)I + (\sin t)K + (1 - \cos t)\,\mathbf{k}\mathbf{k}^{\mathsf T}$。
3. 计算绕通过点$(1, 1, 1)$的轴旋转$120^\circ$的矩阵$R$，并证明它把$\mathbf{e}_1$映到$\mathbf{e}_2$，把$\mathbf{e}_2$映到$\mathbf{e}_3$，把$\mathbf{e}_3$映到$\mathbf{e}_1$。
4. 编写一个程序，返回绕通过点$\mathbf{c}$、方向为$\mathbf{k}$的直线旋转$t$的$4 \times 4$矩阵。测试程序：直线上的点不能移动；取$t = 120^\circ$时，把这个矩阵连续作用三次必须得到单位矩阵。
:::

## 讨论

- 向朋友解释：为什么导数是一个线性映射，为什么积分常数是它的核。微积分中哪两条法则就是线性性的两条法则？
- 与同伴讨论：矩阵是什么？是一张数字表，还是用两组基写出的线性映射？换基时，什么会变，什么不变？
- 用图说明：为什么平面上的平移不是线性的，而多用一个坐标就能使它变成线性的？
- 一个小项目：编写一个程序，从多个摄像机位置绘制一个透视立方体，使用矩阵@sec:graphics，并打印出图像。找出各边的消失点。
