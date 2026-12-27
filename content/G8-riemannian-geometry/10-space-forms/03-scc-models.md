---
title: 模型
---

## 等距变换与子空间

由@prop:rmet-models-symmetric可知，群$O(n+1)$、等距映射$x \mapsto Ax + b$（其中$A \in O(n)$）以及$O^+(n, 1)$分别作用于$S^n$、$\mathbb{R}^n$和$\mathbb{H}^n$，并且能把某点处的任一正交基映到另一点处的任一正交基。由@thm:rgeo-isometry-rigidity可知，这些都是全部等距变换。这里，$O^+(n, 1)$是$\mathbb{R}^{n,1}$中保持洛伦兹积以及$\mathbb{H}^n$这一叶的线性映射构成的群。我们把分别在$\mathbb{R}^{n+1}$、$\mathbb{R}^n$或$\mathbb{R}^{n,1}$中的曲率为$1$、$0$或$-1$的模型空间记作$M$。

::: proposition prop:scc-subspaces (全测地子空间)
设$1 \le m \le n$。$M$中维数为$m$的完备连通全测地子流形有：

- 球面$S^n \cap U$，其中$U \subseteq \mathbb{R}^{n+1}$是维数为$m + 1$的线性子空间；
- $\mathbb{R}^n$的维数为$m$的仿射子空间；
- 非空集合$\mathbb{H}^n \cap U$，其中$U \subseteq \mathbb{R}^{n,1}$是维数为$m + 1$的线性子空间。

每一个都与维度为$m$的模型等距。对于$p \in M$和一个维度为$m$的子空间$T \subseteq T_pM$，存在唯一一个通过$p$且切空间为$T$的此类对象。
:::

::: proof
设$N = M \cap U$是列表中的一个集合，且$p \in N$。当$\mathbb{H}^n$时，子空间$U$包含类时向量$p$，因此该乘积在$U^\perp$上正定，且$\mathbb{R}^{n,1} = U \oplus U^\perp$。于是存在一个线性映射$s$（当$\mathbb{R}^n$时为仿射映射），它在$U$上为$1$，在正交方向上为$-1$。它是$M$的等距变换，因为它保持该乘积并固定$p$。它的不动点正是$N$中的点。$U$的一组正交基给出从$N$到维数为$m \ge 1$的模型的等距映射，因此$N$连通。由@prop:rgeo-fixed-set知$N$是全测地且闭的，由@prop:hori-submanifold知它完备。

现在设$N$是任意维数为$m$的完备连通全测地子流形，设$p \in N$和$T = T_pN$。它的测地线也是$M$的测地线，因此$N$上的$\exp_p$是$\exp_p$在$T$上的限制。由@thm:hori-hopf-rinow得$N = \exp_p(T)$。所以$N$由$p$和$T$决定。列表中满足$U = \mathbb{R}p \oplus T$的集合，或当$\mathbb{R}^n$时满足$U = p + T$的集合，具有相同的$p$和$T$。因此它就是$N$。
:::

维数$0$时得到点。当$m = 1$时，我们得到大圆、直线和双曲直线，如@prop:rgeo-model-geodesics所示。当$m = n - 1$时，我们称这些子空间为*超平面*。

## 三角形

设$\mathrm{cs}_k$是$\mathrm{sn}_k$（@eq:rmet-sn）的导数，即$\cos \sqrt{k}\,r$、$1$和$\cosh \sqrt{-k}\,r$。那么$\mathrm{cs}_k^2 + k\,\mathrm{sn}_k^2 = 1$和$\mathrm{cs}_k(r) = 1 - 2k\,\mathrm{sn}_k(\frac{r}{2})^2$。在$M_k^2$中，一个三角形的三个顶点不在同一条测地线上，且它的边是最短测地线。因此当$k > 0$时，每条边都小于$\pi/\sqrt{k}$。边$a$对着角$\alpha$，依此类推。

::: proposition prop:scc-cosine (两条余弦定理)
对于$M_k^2$中的每个三角形，以及每个$k \in \mathbb{R}$
$$ \mathrm{sn}_k\big(\tfrac{c}{2}\big)^2 = \mathrm{sn}_k\big(\tfrac{a - b}{2}\big)^2 + \mathrm{sn}_k(a)\,\mathrm{sn}_k(b) \sin^2 \tfrac{\gamma}{2} , $$ {#eq:scc-side-law}
$$ \cos \gamma = -\cos\alpha \cos\beta + \sin\alpha \sin\beta \ \mathrm{cs}_k(c) . $$ {#eq:scc-angle-law}
当$k \ne 0$时，第一个余弦定理等价于$\mathrm{cs}_k(c) = \mathrm{cs}_k(a)\,\mathrm{cs}_k(b) + k\,\mathrm{sn}_k(a)\,\mathrm{sn}_k(b)\cos\gamma$。
:::

::: proof
这个等价关系来自$\mathrm{cs}_k(a - b) = \mathrm{cs}_k(a)\,\mathrm{cs}_k(b) + k\,\mathrm{sn}_k(a)\,\mathrm{sn}_k(b)$、$\mathrm{cs}_k(r) = 1 - 2k\,\mathrm{sn}_k(\frac{r}{2})^2$和$\cos\gamma = 1 - 2\sin^2\frac{\gamma}{2}$。

*第一定律。* 对于$k = 0$，它是$c^2 = (a - b)^2 + 4ab\sin^2\frac{\gamma}{2} = a^2 + b^2 - 2ab\cos\gamma$除以$4$。对于$k = 1$，设$p$为角$\gamma$的顶点，并设$u$、$v$为该顶点处两边的方向。由@eq:rgeo-models可知，另外两个顶点是$\cos a\,p + \sin a\,u$和$\cos b\,p + \sin b\,v$，它们的乘积是$\cos c = \cos a\cos b + \sin a\sin b\cos\gamma$。对于$k = -1$，双曲面以同样的方式给出该定律（@exr:scc-hyperboloid）。对于其他$k$，将度量乘以$1/|k|$。长度除以$\sqrt{|k|}$，角度不变，而@eq:scc-side-law中的每一项都除以$|k|$。

*第二定律。* 对于$k = 0$，它说明$\cos\gamma = -\cos(\alpha + \beta)$，这成立是因为$\alpha + \beta + \gamma = \pi$。设$k \ne 0$，并用$A$、$B$、$C$表示$a$、$b$、$c$的$\mathrm{cs}_k$，用$s_a$、$s_b$、$s_c$表示$\mathrm{sn}_k$。由第一定律
$$ \cos\alpha = \frac{A - BC}{k\,s_b s_c} , \qquad \cos\beta = \frac{B - AC}{k\,s_a s_c} , \qquad \cos\gamma = \frac{C - AB}{k\,s_a s_b} . $$
由于$k\,s_a^2 = 1 - A^2$，我们得到$k^2 s_a^2 s_b^2 \sin^2\gamma = (1 - A^2)(1 - B^2) - (C - AB)^2 = \Delta$，其中$\Delta = 1 - A^2 - B^2 - C^2 + 2ABC$，它在三个字母之间是对称的。三角形的角的正弦为正，所以$\sin\alpha\sin\beta = \Delta / (k^2 s_a s_b s_c^2)$。两边同时展开可得$\Delta C - (A - BC)(B - AC) = (1 - C^2)(C - AB)$。因此
$$ \sin\alpha\sin\beta\,C - \cos\alpha\cos\beta = \frac{(1 - C^2)(C - AB)}{k^2 s_a s_b s_c^2} = \frac{C - AB}{k\,s_a s_b} = \cos\gamma . $$
:::

在程序中，当取$a - b$时，第一定律对很小的三角形也能保持精度，如@eq:chad-half所示。在平面中，第二定律只说明三个角之和为$\pi$。第一定律也是@eq:rtop-half。上述证明使本章不依赖于第 9 章。对于$k \ne 0$，三个角决定三条边，因此不存在相似三角形。

由@thm:lgb-angle-sum可知，三角形的内角和为$\pi + k \cdot \text{area}$（@fig:scc-models）。

::: figure fig:scc-models {fig=g8-scc-models width=1.0}
三个面积为$1$的等边三角形，分别位于$S^2$、$\mathbb{R}^2$和$\mathbb{H}^2$中。每个三角形都是以其中心为中心的投影中绘制的；在这种投影中，中心处的角度和到中心的距离都保持真实。这些角分别为$79.1°$、$60°$和$40.9°$。角之和减去$\pi$分别为$1$、$0$和$-1$：它等于$k$乘以面积。
:::

::: example ex:scc-regular (正多边形)
设$M_k^2$、$k \ne 0$中一个有$N$条边的正多边形，其内角为$\theta$，外接圆半径为$R$，内切圆半径为$r$，边长为$s$。中心、一个顶点和一条边的中点构成一个三角形，三个角分别为$\frac{\pi}{N}$、$\frac{\theta}{2}$和$\frac{\pi}{2}$。三倍于@eq:scc-angle-law：
$$ \mathrm{cs}_k(R) = \cot\frac{\pi}{N}\cot\frac{\theta}{2} , \qquad \mathrm{cs}_k(r) = \frac{\cos\frac{\theta}{2}}{\sin\frac{\pi}{N}} , \qquad \mathrm{cs}_k\big(\tfrac{s}{2}\big) = \frac{\cos\frac{\pi}{N}}{\sin\frac{\theta}{2}} . $$ {#eq:scc-regular}
设$k = -1$和$0 < \theta < \pi - \frac{2\pi}{N}$。则$\cot\frac{\pi}{N}\cot\frac{\theta}{2} > 1$，因此存在一个$R$，其值为$\cosh R$。取$N$个点到某一点的距离都为$R$，方向等间距分布。这些点构成一个正多边形，由同一公式可知其内角为$\theta$。对于$N = 8$和$\theta = \frac{\pi}{4}$，得到$\cosh R = (1 + \sqrt{2})^2$，所以$R = 2.44845$。又因$\cosh r = \cosh\frac{s}{2} = 1 + \sqrt{2}$，故$s = 2r = 3.05714$。由@thm:lgb-angle-sum可知面积为$6\pi - 8 \cdot \frac{\pi}{4} = 4\pi$。
:::

::: check chk:scc-models
1. $\mathbb{H}^3$中有多少张超平面包含给定的一条双曲直线？
2. 在$k = 1$的第一定律中代入$\gamma = \frac{\pi}{2}$。你会得到哪个公式？
3. $\mathbb{H}^2$中一个等边三角形的角为$\frac{\pi}{4}$。求其边长的$\cosh$。
:::
