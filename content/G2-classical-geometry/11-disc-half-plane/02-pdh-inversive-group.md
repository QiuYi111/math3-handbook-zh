---
title: 反演群
---

关于两条直线的两次反射给出一个旋转或一个平移（@prop:ipl-two-reflections）。本节中，我们探讨两次反演给出什么，并找出反演能生成的所有变换。

::: definition def:pdh-inversive-group (反演群) {lean="none: the definition uses inversions of the extended complex plane, which this library has not defined yet"}
**反演群**是由所有广义圆的反演生成的$\mathbb{C} \cup \{ \infty \}$上的双射全体构成的群，其中直线上的反演就是关于该直线的反射（@def:cos-generated）。
:::

该群包含平面内的每一个等距变换，因为每一个等距变换都是若干个反射的乘积（@thm:ipl-three-reflections）。它也包含每一个以$z \mapsto k z$为中心的位似变换$k > 0$，因为
$$\iota_{0,\sqrt{k}}(\iota_{0,1}(z)) = \frac{k}{\overline{1 / \overline{z}}} = k z.$$
所以它包含所有相似变换。

## 两次反演

由@sec:pdh-inversion的公式可知，每个反演都具有形式$z \mapsto M(\overline{z})$，其中
$$M(w) = \frac{a w + b}{c w + d}, \qquad \begin{pmatrix} a & b \\ c & d \end{pmatrix} = \begin{pmatrix} -B & -C \\ A & \overline{B} \end{pmatrix}.$$
这个矩阵的行列式是 $AC - |B|^2 < 0$。一个具有复数项且满足 $ad - bc \ne 0$ 的映射 $z \mapsto (az + b)/(cz + d)$ 是莫比乌斯映射。两个相差一个因子的矩阵对应相同的映射，且两个莫比乌斯映射的乘积等于对应矩阵乘积所确定的莫比乌斯映射。因此，莫比乌斯映射作用于 $\mathbb{C} \cup \{ \infty \}$，如同射影群 $\mathrm{PGL}_2(\mathbb{C})$ 作用于射影直线 $\mathbf{P}^1(\mathbb{C})$（@def:pmap-pgl），其中 $z$ 是点 $[z : 1]$，$\infty = [1 : 0]$ 是点。一个满足 $M$ 的映射 $z \mapsto M(\overline{z})$ 是反莫比乌斯映射。

::: theorem thm:pdh-inversive-mobius (反演群) {lean="none: the statement uses the inversive group, which this library has not defined yet"}
反演群由莫比乌斯变换和反莫比乌斯变换组成。莫比乌斯变换是偶数次反演的乘积，它们保持定向。
:::

::: proof
设$f(z) = M(\overline{z})$，$g(z) = N(\overline{z})$。记$\overline{N}$为矩阵元素取共轭后所得的莫比乌斯映射，于是$\overline{N(w)} = \overline{N}(\overline{w})$。那么
$$f(g(z)) = M\big(\overline{N(\overline{z})}\big) = M(\overline{N}(z)),$$
是一个莫比乌斯映射。同样，反莫比乌斯映射之后接一个莫比乌斯映射，得到的是反莫比乌斯映射，依此类推。所以，莫比乌斯映射和反莫比乌斯映射构成一个群：偶数个反演的乘积是莫比乌斯映射，奇数个反演的乘积是反莫比乌斯映射。

反过来，每个莫比乌斯映射都是若干反演的乘积。相似变换$z \mapsto a z + b$就是其中之一，如上文所示。映射$z \mapsto 1/z$是先做$\iota_{0,1}$，再接反射$z \mapsto \overline{z}$。若$c \ne 0$，
$$\frac{a z + b}{c z + d} = \frac{a}{c} - \frac{ad - bc}{c} \cdot \frac{1}{cz + d},$$
它是一个相似变换，然后是$w \mapsto 1/w$，然后再接一个相似变换。反莫比乌斯映射是反射$z \mapsto \overline{z}$之后接一个莫比乌斯映射。由@thm:pdh-inversion-angles可知，每个反演都改变定向，所以偶数个反演的乘积保持定向。
:::

群中每个映射都把广义圆映射为广义圆（@thm:pdh-inversion-circles），并保持角度（@thm:pdh-inversion-angles）。

::: example ex:pdh-two-inversions (两次同心反演)
先关于$|z| = 1$反演，再关于$|z| = 2$反演，得到$z \mapsto 4 z$。先关于$|z| = 1$反演，再关于直线$\operatorname{Re} z = 1/2$反演（这条直线的反射是$z \mapsto 1 - \overline{z}$），得到$z \mapsto 1 - 1/z = (z - 1)/z$。这个映射的矩阵的两行是$(1, -1)$和$(1, 0)$，迹为$1$。它的立方是$-I$，所以它的阶是$3$，并且它把$0$、$\infty$、$1$循环置换。
:::

## 三个点与交比

::: proposition prop:pdh-three-points (三个点确定一个莫比乌斯变换) {lean="none: the statement uses Möbius maps of the extended complex plane, which this library has not defined yet"}
对于$\mathbb{C} \cup \{ \infty \}$中两组互异的三点$(z_1, z_2, z_3)$和$(w_1, w_2, w_3)$，存在唯一的莫比乌斯映射$T$满足$T(z_i) = w_i$。四个互异的点共圆（在同一广义圆上），当且仅当它们的交比是实数。
:::

::: proof
第一个结论是域$\mathbb{C}$上的@thm:pmap-three-points。莫比乌斯映射保持交比（@thm:pmap-cross-ratio-invariant）。设$z_1, z_2, z_3, z_4$互异，设$T$是把$z_2$、$z_3$、$z_4$分别映到$1$、$0$、$\infty$的莫比乌斯映射。在坐标中，
$$(z_1, z_2; z_3, z_4) = (T z_1, 1; 0, \infty) = \frac{0 - T z_1}{0 - 1} = T z_1.$$
映射$T$把过$z_2$、$z_3$、$z_4$的广义圆映到过$1$、$0$、$\infty$的广义圆，后者是实轴加上$\infty$。所以$z_1$在前一个圆上，当且仅当$T z_1$是实数。
:::

反莫比乌斯映射把交比变为它的复共轭，因为$z \mapsto \overline{z}$就是这样做的。所以，反演保持实交比，从而也保持广义圆。

::: check chk:pdh-inversive-group
1. 将圆$|z - 1| = 1$的反演表示为$z \mapsto M(\overline{z})$，并给出$M$的矩阵。
2. 求将$0$、$1$、$\infty$映射到$1$、$i$、$-1$的莫比乌斯变换。
3. 点$1$、$i$、$-1$和$2i$共圆吗？
:::
