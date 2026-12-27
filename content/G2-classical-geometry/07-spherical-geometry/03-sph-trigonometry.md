---
title: 球面三角学
---

球面上的三角形有三条边和三个角。天文学家需要建立连接它们的定律，以计算恒星的位置。我们用点积和叉积来证明这些定律。

## 三角形及其角度

::: definition def:sph-triangle (球面三角形)
**球面三角形**$ABC$由$S^2$上的三个不共大圆的点$A$、$B$、$C$给出。它的边是弧$BC$、$CA$、$AB$，长度分别为
$$a = d(B, C), \quad b = d(C, A), \quad c = d(A, B).$$
它在$C$处的角，是弧$CA$和弧$CB$在$C$处的切向量之间的夹角。我们也用$A$、$B$、$C$表示这些角。
:::

::: lean def:sph-triangle
:::

三个顶点线性无关，所以其中任意两个都不相等，也不互为对径点，所有边和角都在$(0, \pi)$内。

弧$CA$在$C$处的切向量，是沿着$A - \langle A, C \rangle C$方向的单位向量$t_A$。如同@sec:sph-great-circles中一样，
$$A = \cos b \, C + \sin b \, t_A, \qquad B = \cos a \, C + \sin a \, t_B,$$
其中$t_B$是弧$CB$的切向量，且$\cos C = \langle t_A, t_B \rangle$。映射$v \mapsto C \times v$把垂直于$C$的平面旋转一个直角，并把$t_A$映到$C \times A$的倍数。所以$C$处的角也是两条边所在平面的法向量$C \times A$与$C \times B$之间的夹角。

::: theorem thm:sph-law-cosines (余弦定理)
在一个球面三角形中，
$$\cos c = \cos a \cos b + \sin a \sin b \cos C.$$
:::

::: proof
把上面两个关于$A$和$B$的公式作内积。由于$t_A$和$t_B$都与$C$正交，
$$\cos c = \langle A, B \rangle = \cos a \cos b + \sin a \sin b \, \langle t_A, t_B \rangle = \cos a \cos b + \sin a \sin b \cos C.$$
:::

::: lean thm:sph-law-cosines
:::

余弦定理可由两边及其夹角求出第三边，也可由三边求出每个角。

## 极三角形

三角形的各条边所对应的极点，构成另一个三角形，如@fig:sph-polar所示。

::: definition def:sph-polar-triangle (极三角形)
设$ABC$是一个球面三角形。设$A'$是垂直于$B$和$C$、且满足$\langle A', A \rangle > 0$的单位向量，用同样的方式定义$B'$和$C'$。三角形$A'B'C'$是$ABC$的**极三角形**。
:::

::: lean def:sph-polar-triangle
:::

所以$A'$是大圆$BC$的极点，且与$A$在同一侧。若$\det(A, B, C) > 0$，则$A' = (B \times C)/|B \times C|$；把字母循环移位，就得到$B'$和$C'$。

::: figure fig:sph-polar {fig=g2-sph-polar width=0.5}
三角形$ABC$及其极三角形$A'B'C'$。顶点$A'$是边$BC$在$A$一侧的极点。作图程序会检验$A'B'C'$的边是$\pi - A$、$\pi - B$和$\pi - C$。
:::

::: proposition prop:sph-polar-duality (极对偶) {lean="none: this library has not stated it yet"}
设$A'B'C'$是$ABC$的极三角形，其边为$a'$、$b'$、$c'$，角为$A'$、$B'$、$C'$。

1. $A'B'C'$是一个球面三角形，其极三角形是$ABC$。
2. 两个三角形中，每个三角形的边都等于$\pi$减去另一个三角形的角：
$$a' = \pi - A, \quad b' = \pi - B, \quad c' = \pi - C, \qquad a = \pi - A', \quad b = \pi - B', \quad c = \pi - C'.$$
:::

::: proof
(1) 设$M$是以$A'$、$B'$、$C'$为行的矩阵，$N$是以$A$、$B$、$C$为列的矩阵。乘积$MN$的对角线元素为$\langle A', A \rangle$、$\langle B', B \rangle$、$\langle C', C \rangle$，都为正，其余元素为$0$。所以$M$可逆，且$A'$、$B'$、$C'$线性无关。又因为$A \perp B', C'$和$\langle A, A' \rangle > 0$，所以$A$是$A'B'C'$的极三角形的第一个顶点。

(2) 设$t_B$和$t_C$是弧$AB$和$AC$在$A$处的切向量，位于与$A$正交的平面$P$内。点$B'$与$A$和$C$都正交，所以它在$P$内，并且与$t_C$正交。由$B = \cos c \, A + \sin c \, t_B$得到$\langle B', t_B \rangle > 0$。同理，$C' \in P$、$C' \perp t_B$和$\langle C', t_C \rangle > 0$。

在$P$中取坐标，使$t_B = (1, 0)$，$t_C = (\cos A, \sin A)$。与$t_C$正交的单位向量是$\pm(\sin A, -\cos A)$，条件$\langle B', t_B \rangle > 0$给出$B' = (\sin A, -\cos A)$。同理，$C' = (0, 1)$。所以$\cos a' = \langle B', C' \rangle = -\cos A$，且$a' = \pi - A$。其余两条边同理可得。由(1)，$A'B'C'$的极三角形是$ABC$，所以对$A'B'C'$用同样的论证，得到$a = \pi - A'$、$b = \pi - B'$和$c = \pi - C'$。
:::

极三角形把关于边的命题变成关于角的命题。

::: theorem thm:sph-dual-law-cosines (余弦定理的对偶形式) {lean="none: the proof needs polar duality, which this library has not stated yet"}
在一个球面三角形中，
$$\cos C = -\cos A \cos B + \sin A \sin B \cos c.$$
:::

::: proof
把@thm:sph-law-cosines应用于极三角形：$\cos c' = \cos a' \cos b' + \sin a' \sin b' \cos C'$。由@prop:sph-polar-duality，$c' = \pi - C$，$a' = \pi - A$，$b' = \pi - B$，$C' = \pi - c$。因为$\cos(\pi - x) = -\cos x$和$\sin(\pi - x) = \sin x$，所以这就是$-\cos C = \cos A \cos B - \sin A \sin B \cos c$。
:::

对偶定理由三个角给出每条边，所以在球面上，角决定三角形的大小（@cor:sph-no-similar）。

## 正弦定理

::: theorem thm:sph-law-sines (正弦定理) {lean="none: this library has not stated it yet"}
在一个球面三角形中，
$$\frac{\sin A}{\sin a} = \frac{\sin B}{\sin b} = \frac{\sin C}{\sin c}.$$
:::

::: proof
由@thm:sph-law-cosines，$\sin a \sin b \cos C = \cos c - \cos a \cos b$。所以
$$\sin^2 a \sin^2 b \sin^2 C = (1 - \cos^2 a)(1 - \cos^2 b) - (\cos c - \cos a \cos b)^2 = \Delta,$$
其中
$$\Delta = 1 - \cos^2 a - \cos^2 b - \cos^2 c + 2 \cos a \cos b \cos c.$$
于是$\sin^2 C / \sin^2 c = \Delta / (\sin^2 a \sin^2 b \sin^2 c)$。把$a$、$b$、$c$任意排列，右边都不变，所以三个商$\sin^2 A / \sin^2 a$、$\sin^2 B / \sin^2 b$、$\sin^2 C / \sin^2 c$相等。所有正弦都为正，所以可以开平方。
:::

数$\Delta$是$A$、$B$、$C$的两两内积所成矩阵的行列式，所以$\Delta = \det(A, B, C)^2$（@exr:sph-law-sines）。

## 小三角形

球面的一小部分看起来是平的，平面定律是球面定律的极限。

::: proposition prop:sph-small-triangles (小三角形) {lean="none: this library has not stated it yet"}
在半径为$R$的球面上，设一个三角形三边长为$a$、$b$、$c$，$C$是$c$所对的角。当$a$、$b$和$C$固定时，
$$c^2 = a^2 + b^2 - 2ab \cos C + O(1/R^2) \quad \text{as } R \to \infty.$$
:::

::: proof
在单位球面上，边长为 $a/R$、$b/R$、$c/R$，因此 @thm:sph-law-cosines给出
$$\cos \frac{c}{R} = \cos \frac{a}{R} \cos \frac{b}{R} + \sin \frac{a}{R} \sin \frac{b}{R} \cos C.$$
由三角不等式可知，$c \le a + b$，因此$c$有界。对小的$x$使用$\cos x = 1 - x^2/2 + O(x^4)$和$\sin x = x + O(x^3)$。左边是$1 - c^2/(2R^2) + O(R^{-4})$，右边是$1 - (a^2 + b^2)/(2R^2) + ab \cos C / R^2 + O(R^{-4})$。减去$1$，再乘以$-2R^2$。
:::

::: check chk:sph-trigonometry
1. 等边球面三角形的边长为$a = \pi/3$。用余弦定理求$\cos A$。
2. 一个三角形的极三角形的角为$\pi/2$、$\pi/2$、$\pi/3$。这个三角形的边是什么？
3. 一个球面三角形的角为$A = B = \pi/2$。使用对偶余弦定理求出边$a$和$b$。
:::
