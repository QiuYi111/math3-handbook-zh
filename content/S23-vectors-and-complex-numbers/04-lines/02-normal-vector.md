---
title: 法向量
---

木匠用铅垂线检查搁板是否水平。搁板与铅垂线的绳子垂直时，就是水平的，因为绳子竖直下垂。所以，木匠用一个穿过搁板、垂直于搁板的向量来确定搁板的方向，而不是沿着搁板的向量。同样，平面内的一条直线由直线上的一点和一个垂直于它的向量确定。这样，熟悉的方程$3x + 4y = 12$就有了向量意义。

## 已知法向量的直线方程

非零向量$\mathbf{n}$垂直于一条直线，是指它垂直于该直线的方向向量$\mathbf{d}$，即$\mathbf{n} \cdot \mathbf{d} = 0$。这样的向量叫作这条直线的法向量，简称为法向量。根据第三章，两个向量垂直当且仅当它们的点积为$0$。每条直线都有法向量：若$\mathbf{d} = (d_1, d_2)$，则$\mathbf{n} = (-d_2, d_1)$不是$\mathbf{0}$，且
$$ \mathbf{n} \cdot \mathbf{d} = -d_2 d_1 + d_1 d_2 = 0. $$
向量$(-d_2, d_1)$是$\mathbf{d}$逆时针旋转四分之一圈得到的。

::: proposition prop:line-normal-equation (直线的法式方程)
设$\ell$是过点$A$且法向量为$\mathbf{n} = (n_1, n_2)$的直线。点$P$在$\ell$上，当且仅当
$$ \mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0. $$ {#eq:line-normal}
用分量表示，设$\mathbf{p} = (x, y)$，$c = \mathbf{n} \cdot \mathbf{a}$，这就是方程$n_1 x + n_2 y = c$。反过来，对每个非零向量$\mathbf{n}$和每个数$c$，满足$n_1 x + n_2 y = c$的点$(x, y)$组成一条直线，它的法向量为$\mathbf{n}$。
:::

::: proof
先证明一个关于满足$\mathbf{n} \cdot \mathbf{w} = 0$的向量$\mathbf{w}$的事实：它们都是$\mathbf{m} = (-n_2, n_1)$的倍数。若$n_1 \ne 0$，取$k = w_2 / n_1$。由$n_1 w_1 + n_2 w_2 = 0$得$w_1 = -n_2 w_2 / n_1 = -k n_2$，所以$\mathbf{w} = k\mathbf{m}$。若$n_1 = 0$，则$n_2 \ne 0$，所以$w_2 = 0$，且$\mathbf{w} = k\mathbf{m}$，其中$k = -w_1 / n_2$。

设$\mathbf{d}$为$\ell$的方向向量。由于$\mathbf{n} \cdot \mathbf{d} = 0$，由上面的结论，$\mathbf{d} = k\mathbf{m}$，其中$k \ne 0$，所以$\mathbf{m}$也是$\ell$的方向向量。若$P$在$\ell$上，则存在$t$，使$\mathbf{p} - \mathbf{a} = t\mathbf{m}$，且$\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = t\,\mathbf{n} \cdot \mathbf{m} = 0$。若$\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0$，由上面的结论，存在$t$，使$\mathbf{p} - \mathbf{a} = t\mathbf{m}$，所以$P$在$\ell$上。用分量表示，$\mathbf{n} \cdot \mathbf{p} = n_1 x + n_2 y$，所以@eq:line-normal就是$n_1 x + n_2 y = \mathbf{n} \cdot \mathbf{a} = c$。

反过来，找出一点$A$满足$n_1 a_1 + n_2 a_2 = c$。若$n_1 \ne 0$，取$A = (c / n_1, 0)$；若$n_1 = 0$，取$A = (0, c / n_2)$。于是$n_1 x + n_2 y = c$化为$\mathbf{n} \cdot \mathbf{p} = \mathbf{n} \cdot \mathbf{a}$，也就是@eq:line-normal。由第一部分，这些点组成过$A$且方向为$\mathbf{m}$的直线，$\mathbf{n}$是它的法向量。
:::

::: lean prop:line-normal-equation
:::

@fig:line-normal说明了@eq:line-normal的含义。直线上的点$P$给出沿直线方向的箭头$\overrightarrow{AP}$，它垂直于$\mathbf{n}$。直线外的点$Q$给出的箭头$\overrightarrow{AQ}$不垂直于$\mathbf{n}$。

::: figure fig:line-normal {fig=s23-line-normal width=0.55}
一条过$A$且法向量为$\mathbf{n}$的直线。对于直线上的点$P$，$\overrightarrow{AP}$垂直于$\mathbf{n}$。对于直线外的点$Q$，$\overrightarrow{AQ}$不垂直。
:::

所以，直线方程中$x$和$y$前面的数，是法向量的分量。法向量可以直接读出，再走一步就能得到方向向量。

::: example ex:line-normal-equation
方程$3x + 4y = 12$描述一条法向量为$\mathbf{n} = (3, 4)$的直线。一个方向向量是$\mathbf{d} = (-4, 3)$，因为$\mathbf{n} \cdot \mathbf{d} = -12 + 12 = 0$。找一个点：令$y = 0$，则$x = 4$。所以这条直线的向量方程是$\mathbf{r} = (4, 0) + t(-4, 3)$。@fig:line-normal-equation画出了这条直线，以及$\mathbf{n}$和$\mathbf{d}$。

反过来，取$\mathbf{r} = (1, 1) + t(2, 1)$中的船的直线。一个法向量是$(-1, 2)$，或者它的倍数$\mathbf{n} = (1, -2)$。于是$c = \mathbf{n} \cdot \mathbf{a} = 1 - 2 = -1$，直线方程是$x - 2y = -1$，如@ex:line-ship所示。
:::

::: figure fig:line-normal-equation {fig=s23-line-normal-equation width=0.5}
直线$3x + 4y = 12$与坐标轴交于$(4, 0)$和$(0, 3)$。在点$(2, 1.5)$处，我们画出法向量$\mathbf{n} = (3, 4)$和方向向量$\mathbf{d} = (-4, 3)$，两者都画短了。
:::

::: pitfall pit:line-normal-not-direction (方程中的数给出一个法向量)
对于直线$3x + 4y = 12$，向量$(3, 4)$垂直于该直线，而不是沿直线方向。这条直线每向左移动4个单位，就向上移动3个单位，沿着$(-4, 3)$。如果以$(3, 4)$作为方向，就会得到一条垂直于上述直线的直线。通过斜率验证：$3x + 4y = 12$的斜率为$-\tfrac{3}{4}$，而$(-4, 3)$具有这个斜率。
:::

## 平行线与垂直线

两条直线的方向向量平行时，两直线平行；方向向量垂直时，两直线垂直。用法向量判断，方法相同，因为法向量就是方向向量旋转四分之一圈得到的。例如，$3x + 4y = 12$和$6x + 8y = 5$平行，因为$(6, 8) = 2(3, 4)$。直线$3x + 4y = 12$和$4x - 3y = 1$垂直，因为$(3, 4) \cdot (4, -3) = 0$。

## 两条直线之间的夹角

两条相交的直线在交点处形成四个角：两个相等的角$\theta$和两个相等的角$180^\circ - \theta$。两条直线之间的夹角是指不超过$90^\circ$的那个角。第三章中两个向量之间的夹角可能超过$90^\circ$，因此我们必须小心。

::: proposition prop:line-angle (两条直线间的夹角)
设两条直线的方向向量为$\mathbf{d}$和$\mathbf{e}$。两直线之间的夹角是$\theta$，其中$0^\circ \le \theta \le 90^\circ$，且
$$ \cos\theta = \frac{|\mathbf{d} \cdot \mathbf{e}|}{\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert}. $$ {#eq:line-angle}
特别地，两直线垂直当且仅当$\mathbf{d} \cdot \mathbf{e} = 0$。
:::

::: proof
设$\varphi$是向量$\mathbf{d}$和$\mathbf{e}$之间的夹角，由第3章知$\cos\varphi = \mathbf{d} \cdot \mathbf{e} / (\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert)$。从交点出发，$\mathbf{d}$和$\mathbf{e}$的箭头分别沿两条直线，所以$\varphi$是两直线之间的夹角之一。若$\mathbf{d} \cdot \mathbf{e} \ge 0$，则$\varphi \le 90^\circ$，所以$\theta = \varphi$且$\cos\theta = |\mathbf{d} \cdot \mathbf{e}| / (\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert)$。若$\mathbf{d} \cdot \mathbf{e} < 0$，则$\theta = 180^\circ - \varphi$，且$\cos\theta = -\cos\varphi$，这同样等于@eq:line-angle。两直线垂直当$\theta = 90^\circ$，即当$\cos\theta = 0$时，也就是当$\mathbf{d} \cdot \mathbf{e} = 0$时。
:::

::: lean prop:line-angle
:::

@fig:line-angle给出了两种情况。由$\mathbf{d} = (3, 1)$和$\mathbf{e} = (-2, 3)$得到$\mathbf{d} \cdot \mathbf{e} = -6 + 3 = -3$，因此两向量间的夹角大于$90^\circ$。公式@eq:line-angle给出$\cos\theta = 3 / (\sqrt{10}\,\sqrt{13}) = 3 / \sqrt{130}$，因此$\theta \approx 74.7^\circ$。这也是第二条直线的另一个方向向量$\mathbf{d}$与$-\mathbf{e}$之间的夹角。

::: figure fig:line-angle {fig=s23-line-angle width=0.7}
两条直线之间的夹角。（a）方向向量$\mathbf{d}$和$\mathbf{e}$所成的角约为$105.3^\circ$。（b）改用$-\mathbf{e}$代替$\mathbf{e}$时，夹角约为$74.7^\circ$，这就是两条直线之间的夹角。
:::

::: pitfall pit:line-angle-acute (两条直线间的夹角最多为直角。)
两个向量间角度的公式（不带绝对值）可能得出大于$90^\circ$的角度。这是两个选定方向向量之间的角度，而不是两条直线之间的角度。如果你得到一个角度$\varphi > 90^\circ$，则两条直线之间的角度是$180^\circ - \varphi$。
:::

::: check chk:normal-vector
1. 给出直线$5x - 2y = 7$的一个法向量和一个方向向量。
2. 将直线$\mathbf{r} = (2, -1) + t(1, 3)$写成方程$n_1 x + n_2 y = c$。
3. 直线$\mathbf{r} = (0, 0) + t(2, 3)$和$3x - 2y = 4$是平行、垂直还是既不平行也不垂直？
4. 求直线$y = x$与$y = 0$之间的夹角，其中包含@eq:line-angle。
:::
