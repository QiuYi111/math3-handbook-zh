---
title: 第一个例子
---

本节用N5中的对象——平面的开集、球面、环面和函数的图像——构造最初的黎曼曲面。每一种情形我们都给出一个图册，并验证它的过渡映射是全纯的。

## 开集与图像

设$X$为黎曼曲面，$W \subseteq X$为连通开集。$X$的坐标图限制在各自与$W$的交集上，构成$W$上的全纯图册。有了这个图册，$W$是黎曼曲面，因为子空间$W$是豪斯多夫空间且有可数基。特别地，$\mathbb{C}$的每个区域都是只带一个坐标图（即包含映射）的黎曼曲面。单位圆盘$\mathbb{D} = \{ |z| < 1 \}$和上半平面$H = \{ \operatorname{Im} z > 0 \}$是两个例子。

设$f$在区域$D \subseteq \mathbb{C}$上全纯。它的图像$G = \{ (z, f(z)) : z \in D \} \subseteq \mathbb{C}^2$只有一个坐标图，即投影$(z, w) \mapsto z$，这是到$D$的同胚，其逆映射为$z \mapsto (z, f(z))$。第1.1节中的曲面$X = \{ w^2 = z \}$属于这一类，只是$z$与$w$的角色互换：它是$z = w^2$在$w$平面上的图像。第1.6节表明，光滑平面曲线在其每一点附近都是这样的图像。

## 黎曼球面

N5把扩充平面$\mathbb{C} \cup \{ \infty \}$变成一个紧度量空间，即黎曼球面（@def:hol-riemann-sphere，@prop:hol-sphere-compact）。$\infty$的一个邻域是一个圆盘的外部再加上$\infty$，而$w = 1/z$把它映到以$0$为中心的圆盘。

::: example ex:rsurf-sphere (黎曼球面)
设 $\mathbb{P}^1 = \mathbb{C} \cup \{ \infty \}$，带有坐标图
$$ \varphi_0 \colon \mathbb{C} \to \mathbb{C}, \ \varphi_0(z) = z , \qquad \varphi_1 \colon \mathbb{P}^1 \setminus \{ 0 \} \to \mathbb{C}, \ \varphi_1(z) = 1/z , \ \varphi_1(\infty) = 0 . $$ {#eq:rsurf-sphere-charts}
两者都是映射到$\mathbb{C}$的同胚，且在$\mathbb{C} \setminus \{ 0 \}$上的过渡映射$\varphi_1 \circ \varphi_0^{-1}(z) = 1/z$是全纯的。该空间是紧致度量空间，因此是豪斯多夫空间且具有可数基，同时也是连通的。所以$\mathbb{P}^1$是一个紧致黎曼面。
:::

黎曼球面也有G4的光滑结构，由两个球极投影给出。由@prop:smf-stereographic-transition，它们的过渡映射为$\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$，用复记号写就是$z \mapsto 1/\bar{z}$。它是光滑的，但不是全纯的。由N5的公式（@def:hol-stereographic），从北极出发的投影是坐标图$\varphi_N$，即$\varphi_0$；从南极出发的投影是$\overline{\varphi_1}$。因此复坐标图是$\varphi_N$和$\varphi_S$的共轭，两者给出的光滑结构相同。@fig:rsurf-sphere-charts画出了这两个坐标图。

::: figure fig:rsurf-sphere-charts {fig=g6-rsurf-sphere-charts width=0.9}
带两个坐标图的黎曼球面。(a) 坐标图$z$覆盖球面去掉北极$\infty$的部分，坐标图$w$覆盖球面去掉南极$0$的部分。(b) 过渡映射$w = 1/z$把圆$|z| = 2$映到圆$|w| = \frac{1}{2}$，反转它的方向，并把单位圆作为集合保持不变。
:::

## 环面

设$\Lambda = \mathbb{Z} \omega_1 + \mathbb{Z} \omega_2$为一个格（@def:ell-lattice），$\pi \colon \mathbb{C} \to \mathbb{C}/\Lambda$为到@def:ell-torus的复环面上的商映射。设$2 \varepsilon$为$\Lambda$中最短非零向量的长度。

::: example ex:rsurf-torus (复环面)
对$a \in \mathbb{C}$，圆盘$D(a, \varepsilon)$中任意两点之差都不是$\Lambda$中的向量，因为它们的距离小于$2 \varepsilon$。所以$\pi$在$D(a, \varepsilon)$上是单射。它连续，并且是开映射：若$D(z, r) \subseteq V$且$d([w], [z]) < r$，则存在$\omega \in \Lambda$使$w - \omega \in D(z, r)$，所以$[w] \in \pi(V)$。所以$\pi$把$D(a, \varepsilon)$同胚地映到开集$U_a$上，其逆$\varphi_a \colon U_a \to D(a, \varepsilon)$是复坐标图。

设$z \in \varphi_a(U_a \cap U_b)$。则对满足$z + \omega(z) \in D(b, \varepsilon)$的$\omega(z) \in \Lambda$有$\varphi_b \circ \varphi_a^{-1}(z) = z + \omega(z)$。函数$\omega(z) = \varphi_b(\varphi_a^{-1}(z)) - z$取值于离散集合$\Lambda$，因此是局部常值的。所以每个过渡映射在其定义域的每个连通分支上都是平移，并且是全纯的。环面是紧度量空间，是闭平行四边形的像，而且是连通的。所以$\mathbb{C}/\Lambda$是紧黎曼曲面。
:::

同一个圆盘说明$\pi$是覆叠映射（@def:covr-covering）。集合$\pi^{-1}(U_a)$是圆盘$D(a + \omega, \varepsilon)$的并集，其中$\omega \in \Lambda$。这些圆盘互不相交，因为它们的中心至少相距$2 \varepsilon$，而$\pi$把每个圆盘同胚地映到$U_a$上。在坐标图$\varphi_a$中，映射$\pi$是$D(a, \varepsilon)$上的恒等映射。@fig:rsurf-torus画出了平行四边形和环面。

::: figure fig:rsurf-torus {fig=g6-rsurf-torus width=0.9}
(a) 格由$\omega_1 = 1$和$\omega_2 = 0.3 + 0.9 i$生成，图中画出一个基本平行四边形以及一个坐标圆盘$D(a, \varepsilon)$，其半径是最短格向量长度的一半。(b) 环面，平行四边形的边两两粘合：标有一个记号的的边成为一个圆，标有两个记号的两条边成为另一个圆。
:::

相同的构造用于平移群$\mathbb{Z}$，得到圆柱面$\mathbb{C}/\mathbb{Z}$，其中平移为$z \mapsto z + n$，坐标图由半径为$\frac{1}{2}$的圆盘给出。

::: example ex:rsurf-cylinder (圆柱面就是去掉原点的平面。)
映射$E([z]) = e^{2 \pi i z}$在$\mathbb{C}/\mathbb{Z}$上是良定义的，因为$e^{2 \pi i (z + n)} = e^{2 \pi i z}$。它是一个双射到$\mathbb{C} \setminus \{ 0 \}$，因为$e^{2 \pi i z} = e^{2 \pi i w}$当且仅当$z - w \in \mathbb{Z}$，且$\exp$是映射到$\mathbb{C} \setminus \{ 0 \}$的。在圆柱体的每一幅坐标图中，$E$是函数$z \mapsto e^{2 \pi i z}$，该函数是全纯的，其导数为$2 \pi i e^{2 \pi i z} \neq 0$。函数$E$的局部逆由$\frac{1}{2 \pi i}$乘以$\log$的一个分支给出，该表达式同样是全纯的。
:::

圆柱面和去掉原点的平面是同一个黎曼曲面，这里所说的相同是指第1.5节中的双全纯映射意义下的相同。圆柱面不紧致，去掉原点的平面也不紧致。

::: check chk:rsurf-first-examples
1. 写出$\mathbb{P}^1$的坐标图$\varphi_1$与$\mathbb{P}^1 \setminus \{ 1 \}$上的坐标图$\psi(z) = 1/(z - 1)$之间的过渡映射，其中$\psi(\infty) = 0$。
2. 设$\Lambda = \mathbb{Z} + \mathbb{Z} i$。求$\varepsilon$，并在过渡映射$\varphi_b \circ \varphi_a^{-1}$有定义时，求出它在$z = 0.45$附近和$z = -0.45 + 0.2 i$附近的表达式（$a = 0$和$b = 0.9$）。
3. 证明 $\mathbb{C}/\mathbb{Z}$ 不是紧集。
:::
