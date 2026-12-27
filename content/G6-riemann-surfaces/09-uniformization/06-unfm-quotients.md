---
title: 三个模型的商
---

一个不是单连通的黎曼面具有一个单连通的覆盖空间，而这属于三种模型之一。因此，每一个黎曼面都是由$\mathbb{P}^1$、$\mathbb{C}$或$\mathbb{D}$在自同构群作用下的商空间。

## 模型的覆盖

::: lemma lem:unfm-cover (黎曼面的覆盖) {lean="none: Mathlib has covering maps but does not lift a complex manifold structure along them"}
设$X$为一个黎曼面，$\pi \colon Y \to X$为覆盖映射，且$Y$连通。则$Y$恰好具有一个复结构，使得$\pi$是全纯的。在此复结构下，$Y$是一个黎曼面，$\pi$在局部上是双全纯的，且任意连续提升到$Y$的到$X$的全纯映射都是全纯的。
:::

::: proof
设$U_1, U_2, \dots$为可数多个均匀覆盖的坐标盘，覆盖$X$，带有坐标图$z_n$。在$U_n$的每一片$V$上取坐标图$z_n \circ \pi$。坐标图之间的变换是局部$z_m \circ z_n^{-1}$的，因此是全纯的。后两个结论成立，因为$\pi$在这些坐标图中局部是恒等映射。该结构是唯一的：若$\pi$对某结构是全纯的，则它是局部单射的，因此映射$z_n \circ \pi$是该结构的坐标图。

两个不同像的$Y$点有不相交的邻域，因为$X$是豪斯多夫空间，而像相同的两点位于不同的层中。还需找到可数基。每层有一个，因此只需层数可数即可。给定一层$V$最多与可数多个覆盖$U_m$的层相交，因为这些层在$V$中割出互不相交的开集。因此，从某一层出发，通过有限链（相邻层相交）所能到达的层是可数个。它们的并集是开集，其余层的并集也是开集。由于$Y$是连通的，不存在其他层。
:::

::: theorem thm:unfm-quotients (黎曼面作为商空间) {lean="none: the proof uses the uniformization theorem and the lifted structure on a covering, which Mathlib does not have"}
设$X$为一个黎曼面。
1. 存在一个全纯覆叠映射$\pi \colon M \to X$，其中$M$是$\mathbb{P}^1$、$\mathbb{C}$或$\mathbb{D}$之一。模型$M$由$X$确定。
2. 设$\Gamma$是$M$在$\pi \circ g = \pi$下的自同构群$g$。它通过覆叠空间作用，因此$\Gamma$中的任意$g \neq 1$均无不动点。映射$\pi$给出一个同胚$M/\Gamma \to X$，且$\Gamma \cong \pi_1(X)$。
3. 设$\pi' \colon M' \to X'$和$\Gamma'$属于另一个黎曼面$X'$。则$X$与$X'$双全纯等价，当且仅当存在某个$g \in \operatorname{Aut}(M)$，使得$M = M'$且$\Gamma' = g \Gamma g^{-1}$。
:::

::: proof
1. 一个表面局部是圆盘，所以$X$有一个单连通的覆盖空间（@thm:covr-universal）。由@lem:unfm-cover可知它是单连通的黎曼面，且由@thm:unfm-uniformization可知它与某个模型双全纯等价。由@thm:covr-universal可知，$X$的任意两个单连通覆盖空间都同构。这种同构是提升得到的，因此由@lem:unfm-cover可知它是双全纯的。所以$M$是确定的。
2. 一个deck变换是$\pi$的一个提升，因此它是全纯的，且$\Gamma$是deck群。所以$\Gamma \cong \pi_1(X)$由@thm:covr-deck-group得出。令$\pi(y) = \pi(y')$。由@cor:covr-simply-connected-lift可知，存在$\pi$的提升$g \colon M \to M$，且满足$g(y) = y'$。具有$y' \mapsto y$的提升是其逆，由@prop:covr-unique-lift可知。因此$\Gamma$在每一纤维上作用是传递的。覆盖映射$\pi$是开映射且满射，因此它给出一个同胚$M/\Gamma \to X$。令$V$为一个连通片，覆盖某个均匀覆盖集。若$gV$与$V$相交，则$g$固定$V$上的一个点，因为$\pi$在$V$上是单射，且$g = 1$由@prop:covr-unique-lift得出。因此该作用是一个覆叠空间作用。
3. 设$F \colon X \to X'$是双全纯的。由@cor:covr-simply-connected-lift可知，映射$F \circ \pi$和$F^{-1} \circ \pi'$有提升$g \colon M \to M'$和$g' \colon M' \to M$，若选择基点相匹配，则它们互为逆映射，且均为全纯映射。因此$M = M'$，且$g$是自同构，满足$\pi' \circ g = F \circ \pi$。所以$g \Gamma g^{-1} = \Gamma'$。反之，若$g \Gamma g^{-1} = \Gamma'$，则$g$将$\Gamma$的轨道映射到$\Gamma'$的轨道上。因此它给出一个双射$X \to X'$，在局部层中该映射是$\pi' \circ g \circ \pi^{-1}$，它是全纯的，其逆映射也是全纯的。
:::

::: definition def:unfm-hyperbolic-surface (双曲黎曼面)
一个**双曲黎曼面**是其单连通覆盖空间与$\mathbb{D}$共形等价的黎曼面。
:::

::: lean def:unfm-hyperbolic-surface
:::

## 列表

::: proposition prop:unfm-list (黎曼面列表) {lean="none: the proof uses that each Riemann surface is a quotient of its universal cover, which rests on the uniformization theorem that Mathlib does not have"}
设$X$为一个黎曼面。
1. 若$X$不是双曲的，则它与$\mathbb{P}^1$、与$\mathbb{C}$、与$\mathbb{C} \setminus \{ 0 \}$或与一个环面$\mathbb{C}/\Lambda$共形等价。
2. 若$X$是双曲的且$\pi_1(X)$是阿贝尔群，则$\pi_1(X)$是平凡群或无限循环群。
3. 若$X$是亏格为$g$的紧致黎曼面，则当$g = 0$时$X \cong \mathbb{P}^1$，当$g = 1$时$X$是环面$\mathbb{C}/\Lambda$，而当$g \geq 2$时$X$是双曲的。
4. 黎曼面$\mathbb{C} \setminus \{ 0, 1 \}$是双曲的。
:::

::: proof
我们使用$\pi \colon M \to X$和$\Gamma$来自@thm:unfm-quotients。

1. 若$M = \mathbb{P}^1$，则由@prop:unfm-models可知$\Gamma$是显然的，且$X \cong \mathbb{P}^1$。设$M = \mathbb{C}$。由同一命题可知，$\Gamma$由平移$z \mapsto z + b$构成。数集$b$是$\mathbb{C}$的一个子群。由于$\Gamma$通过覆叠空间作用，在$0$附近没有$b \neq 0$，所以该子群是离散的。它是$\{ 0 \}$，是一个群$\mathbb{Z} b$，或是一个格$\Lambda$（@exr:ell-period-group）。在第一种情形下，$X \cong \mathbb{C}$。在第二种情形下，$z \mapsto e^{2 \pi i z / b}$给出$X \cong \mathbb{C} \setminus \{ 0 \}$，如@ex:rsurf-cylinder所示。在第三种情形下，$X \cong \mathbb{C}/\Lambda$。
2. 取$H$代替$\mathbb{D}$。由@prop:conf-half-plane-automorphisms可知，$\Gamma$中的元素是$T(z) = \frac{az + b}{cz + d}$，且$ad - bc = 1$。设$T \in \Gamma$，$T \neq 1$。不动点满足$c z^2 + (d - a) z - b = 0$。该方程在$H$中无解，因此没有两个共轭解。所以$T$在$\mathbb{R} \cup \{ \infty \}$上有一个或两个不动点，在其他地方没有不动点。在$\operatorname{Aut}(H)$中作共轭后，它们是$\infty$，或$0$和$\infty$。每个$S \in \Gamma$都与$T$可交换，所以它置换$T$的不动点。

   若$T$只固定$\infty$，则$T(z) = z + b$，其中$b \neq 0$为实数，且$S(z) = \lambda z + \mu$，其中$\lambda > 0$。由$ST = TS$得$\lambda b = b$，所以$S$是（实轴上的）平移。若$T$固定$0$和$\infty$，则$T(z) = \kappa z$，其中$\kappa > 0$且$\kappa \neq 1$。若$S$交换$0$与$\infty$，则它会是$- \mu / z$，其中$\mu > 0$，并且固定$i \sqrt{\mu}$。所以$S(z) = \mu z$，其中$\mu > 0$。由第二种情形中的$\mu \mapsto \log \mu$，在两种情形下$\Gamma$都同构于$\mathbb{R}$的一个子群。由于$\Gamma$通过覆叠空间作用，它是离散的。所以它是$\mathbb{Z} b$（@exr:ell-period-group）。
3. 若$g = 0$，则$X$同胚于$S^2$，所以它是单连通且紧致的，且由@thm:unfm-uniformization得$X \cong \mathbb{P}^1$。若$g = 1$，则$\pi_1(X) \cong \mathbb{Z}^2$（@prop:svk-surfaces）。由第2部分知$X$不是双曲的，而在第1部分的列表中，只有环面具有这个群。若$g \geq 2$，则$\pi_1(X)$不可交换（@exr:svk-genus-onto-free），但第1部分中所有曲面的群都是可交换的。
4. 群$\pi_1(\mathbb{C} \setminus \{ 0, 1 \})$以两个生成元自由生成（@ex:svk-figure-eight），所以它不是可交换群。现在按第3部分的方法论证。
:::

所以大多数黎曼面是双曲的。@fig:unfm-quotient-list列出了这份列表。

::: figure fig:unfm-quotient-list {fig=g6-unfm-quotient-list width=1.0}
黎曼面按单连通覆叠空间分类。第一行：球面只覆盖它自己。第二行：平面覆盖它自己、穿孔平面和环面。第三行：圆盘覆盖它自己、圆环，以及许多其他情形，比如去掉两点的平面和每个亏格$g \geq 2$的紧致曲面。这里画的是亏格$2$。
:::

::: example ex:unfm-running (列表中的曲面)
球面$\mathbb{P}^1$是自己的覆叠空间，环面$\mathbb{C}/\Lambda$由$\mathbb{C}$覆盖。曲面$y^2 = x^5 - 1$的亏格为$2$，Klein四次曲线的亏格为$3$（@prop:brc-klein-automorphisms），所以两者都是$\mathbb{D}/\Gamma$。次数为$d$的Fermat曲线的亏格为$\frac{(d - 1)(d - 2)}{2}$（@prop:brc-plane-curve-genus）。所以它对$d = 1$和$d = 2$是$\mathbb{P}^1$，对$d = 3$是环面，对$d \geq 4$是双曲的。定理说明存在一个群$\Gamma$。它没有给出生成元。第10章从圆盘的密铺中找到这样的群。
:::

::: example ex:unfm-rings (圆环)
对$\lambda > 1$，设$\Gamma$为$H$上的映射$z \mapsto \lambda^n z$构成的群。设$\log$是$H$上的分支，满足$0 < \operatorname{Im} \log z < \pi$，并定义
$$ w = \exp \Big( \! - \frac{2 \pi i}{\log \lambda} \log z \Big) , \qquad |w| = \exp \Big( \frac{2 \pi \arg z}{\log \lambda} \Big) . $$ {#eq:unfm-ring}
两个点有相同的$w$，当且仅当它们的对数相差$\log \lambda$的整数倍，即它们属于同一个轨道。所以$H/\Gamma$是圆环$1 < |w| < R$，其中$R = e^{2 \pi^2 / \log \lambda}$。共轭的群，其生成元的迹相同或相差一个符号，即$\sqrt{\lambda} + 1/\sqrt{\lambda}$，所以$\lambda$由$\Gamma$决定。由@thm:unfm-quotients的第3部分，$R$不同的圆环不是双全纯的。映射$z \mapsto z + n$构成的群给出$w = e^{2 \pi i z}$和穿孔圆盘$0 < |w| < 1$。
:::

::: check chk:unfm-quotients
1. 哪个模型覆盖去掉三个点的$\mathbb{C}$？哪个模型覆盖去掉一个点的环面？
2. 为什么不存在满足$\pi_1(X) \cong \mathbb{Z}/2$的黎曼面？
3. 求圆环$1 < |w| < 2$的$\lambda$。
:::
