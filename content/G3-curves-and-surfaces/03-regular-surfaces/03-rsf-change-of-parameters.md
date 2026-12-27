---
title: 参数变换
---

曲面上的一点位于许多坐标邻域中。无论用哪种坐标图来看，曲面上的函数应当要么光滑，要么不光滑。这要求从一个坐标图到另一个坐标图的变换是光滑的。坐标图的逆$\mathbf{x}^{-1}$只在$S$的一部分上有定义，所以N2的链式法则不能直接用于它。办法是把$\mathbf{x}^{-1}$延拓为$\mathbb{R}^3$的一个开集上的光滑映射。

## 逆的光滑延拓

::: lemma lem:rsf-smooth-inverse (坐标图逆映射的延拓)
设$\mathbf{x} \colon U \to S$是正则曲面$S$的一个参数化，并设$\mathbf{q} \in U$和$\mathbf{p} = \mathbf{x}(\mathbf{q})$。那么存在$\mathbb{R}^3$的一个开集$W$，满足$\mathbf{p} \in W$和$W \cap S \subseteq \mathbf{x}(U)$，以及一个光滑映射$\mathbf{G} \colon W \to \mathbb{R}^2$，使得$\mathbf{G} = \mathbf{x}^{-1}$在$W \cap S$上成立。
:::

::: proof
设$\mathbf{n} = \mathbf{x}_u(\mathbf{q}) \times \mathbf{x}_v(\mathbf{q})$是一个固定向量，并定义
$$ \mathbf{F}(u, v, t) = \mathbf{x}(u, v) + t\,\mathbf{n} , \qquad (u, v) \in U , \ t \in \mathbb{R} . $$
映射$\mathbf{F}$是光滑的，它在$(\mathbf{q}, 0)$处的雅可比矩阵的三列分别是$\mathbf{x}_u(\mathbf{q})$、$\mathbf{x}_v(\mathbf{q})$和$\mathbf{n}$。前两列线性无关，第三列与它们都正交且不等于$\mathbf{0}$，所以这个矩阵可逆。由反函数定理，存在一个开集$U_1 \subseteq U$，满足$\mathbf{q} \in U_1$，一个开集$\varepsilon > 0$以及一个开集$W_1 \ni \mathbf{p}$，使得$\mathbf{F}$是从$U_1 \times (-\varepsilon, \varepsilon)$到$W_1$的微分同胚。

由条件2，$\mathbf{x}(U_1)$在$S$中是开集，所以$\mathbf{x}(U_1) = W_2 \cap S$对某个开集$W_2$成立。设$W = W_1 \cap W_2$，并令$\mathbf{G}$为$\mathbf{F}^{-1}$在$W$上的前两个坐标。它是光滑的。点$\mathbf{p}' \in W \cap S$位于$\mathbf{x}(U_1)$中，所以$\mathbf{p}' = \mathbf{x}(\mathbf{q}')$且$\mathbf{q}' \in U_1$。那么$\mathbf{F}(\mathbf{q}', 0) = \mathbf{p}'$且$(\mathbf{q}', 0)$在微分同胚的定义域内，所以$\mathbf{F}^{-1}(\mathbf{p}') = (\mathbf{q}', 0)$且$\mathbf{G}(\mathbf{p}') = \mathbf{q}' = \mathbf{x}^{-1}(\mathbf{p}')$。
:::

证明只在一处用了条件2：知道$S$中靠近$\mathbf{p}$的点来自靠近$\mathbf{q}$的参数。对于@sec:rsf-definition上的八字形曲线所生成的柱面，这一点不成立，所以该引理也不成立。

## 参数变换是光滑的

::: theorem thm:rsf-change-of-parameters (参数变换)
设$\mathbf{x} \colon U \to S$和$\mathbf{y} \colon V \to S$为正则曲面$S$的参数化，且$O = \mathbf{x}(U) \cap \mathbf{y}(V)$非空。则参数变换〔变更参数〕
$$ \mathbf{h} = \mathbf{x}^{-1} \circ \mathbf{y} \colon \mathbf{y}^{-1}(O) \to \mathbf{x}^{-1}(O) $$
是$\mathbb{R}^2$之间开集上的微分同胚。
:::

::: proof
集合$O$在$S$中是开集，且$\mathbf{y}$与$\mathbf{x}$连续，因此$\mathbf{y}^{-1}(O)$与$\mathbf{x}^{-1}(O)$在$\mathbb{R}^2$中是开集。映射$\mathbf{h}$是双射，其逆为$\mathbf{y}^{-1} \circ \mathbf{x}$。设$\mathbf{r} \in \mathbf{y}^{-1}(O)$和$\mathbf{p} = \mathbf{y}(\mathbf{r})$。取$W$与$\mathbf{G}$为@lem:rsf-smooth-inverse在$\mathbf{x}$处的邻域$\mathbf{x}^{-1}(\mathbf{p})$。由于$\mathbf{y}$连续，故当$\mathbf{r}'$在$\mathbf{r}$附近时，有$\mathbf{y}(\mathbf{r}') \in W$，进而得到$\mathbf{h}(\mathbf{r}') = \mathbf{G}(\mathbf{y}(\mathbf{r}'))$。这是若干光滑映射的复合，因此$\mathbf{h}$在$\mathbf{r}$附近是光滑的。将$\mathbf{x}$与$\mathbf{y}$互换后，同样可得$\mathbf{h}^{-1}$是光滑的。
:::

@fig:rsf-change展示了球面的两张坐标图，以及它们定义域之间的参数变换。由于$\mathbf{y} = \mathbf{x} \circ \mathbf{h}$，由链式法则得到
$$ \mathbf{y}_{\bar u} = \frac{\partial u}{\partial \bar u}\,\mathbf{x}_u + \frac{\partial v}{\partial \bar u}\,\mathbf{x}_v , \qquad \mathbf{y}_{\bar v} = \frac{\partial u}{\partial \bar v}\,\mathbf{x}_u + \frac{\partial v}{\partial \bar v}\,\mathbf{x}_v , \qquad \mathbf{y}_{\bar u} \times \mathbf{y}_{\bar v} = \det(D\mathbf{h})\,\mathbf{x}_u \times \mathbf{x}_v , $$ {#eq:rsf-change-normal}
其中$(u, v) = \mathbf{h}(\bar u, \bar v)$，如同N2中的@lem:surf-normal-reparametrization。

::: figure fig:rsf-change {fig=g3-rsf-change width=1.0}
球面的两张球极投影图，分别从北极（左区域）和南极（右区域）投影，以及两者之间的球面部分。同色的曲线对应相同的点：左侧是半径为$\rho$的圆，右侧是半径为$1/\rho$的圆。两张坐标图的像在球面去掉两极的部分重叠。参数变换把去掉原点的平面映到自身，公式为$\mathbf{h}(\bar u, \bar v) = (\bar u, \bar v)/(\bar u^2 + \bar v^2)$。
:::

同一个引理表明，如果映射的像落在我们已知是曲面的集合里，那么条件2自动成立。

::: proposition prop:rsf-injective-regular (一对一的正则映射到曲面上就是一张坐标图)
设$S$是正则曲面，$U \subseteq \mathbb{R}^2$是开集，且$\mathbf{x} \colon U \to \mathbb{R}^3$光滑、一对一，处处$d\mathbf{x}$也一对一。若$\mathbf{x}(U) \subseteq S$，则$\mathbf{x}(U)$在$S$中是开集，且$\mathbf{x}$是$S$的一个参数化。
:::

::: proof
设$\mathbf{q} \in U$和$\mathbf{p} = \mathbf{x}(\mathbf{q})$。在$\mathbf{p}$处取一张坐标图$\mathbf{y} \colon V \to S$，并取$W$和$\mathbf{G}$作为@lem:rsf-smooth-inverse处的局部坐标。在$\mathbf{q}$附近，映射$\mathbf{k} = \mathbf{G} \circ \mathbf{x}$是光滑的且$\mathbf{y} \circ \mathbf{k} = \mathbf{x}$。由链式法则，$d\mathbf{x} = d\mathbf{y} \circ d\mathbf{k}$；而$d\mathbf{x}$是一对一的，所以$2 \times 2$阶矩阵$D\mathbf{k}(\mathbf{q})$可逆。由反函数定理，$\mathbf{k}$将开集$U_1 \ni \mathbf{q}$微分同胚地映到开集$V_1$上。

然后 $\mathbf{x}(U_1) = \mathbf{y}(V_1)$，在 $S$中是开集，因为 $\mathbf{y}$是映射到 $S$的一个开集的同胚。所以 $\mathbf{x}(U)$是 $S$中若干开集的并集，因此是开集。在 $\mathbf{x}(U_1)$上，$\mathbf{x}$的逆是 $\mathbf{k}^{-1} \circ \mathbf{y}^{-1}$，因为 $\mathbf{x}$是一一对应的。这是连续的，所以 $\mathbf{x}^{-1}$在每一点附近都是连续的。
:::

## 光滑函数与映射

::: definition def:rsf-smooth-function (曲面上的光滑函数)
设$A$是正则曲面$S$的开集。如果对每张坐标图$\mathbf{x} \colon U \to S$，函数$f \circ \mathbf{x}$在开集$\mathbf{x}^{-1}(A)$上都光滑，就说函数$f \colon A \to \mathbb{R}$是**曲面上的光滑函数**。
:::

::: lean def:rsf-smooth-function
:::

由@thm:rsf-change-of-parameters可知，只需在每一点附近检查一张图：若$\mathbf{y}$是另一张图，则在该点附近$f \circ \mathbf{y} = (f \circ \mathbf{x}) \circ \mathbf{h}$，它是光滑映射的复合。若$f$是定义在$\mathbb{R}^3$的一个开集上的光滑函数$\tilde f$在$A$上的限制，则$f \circ \mathbf{x} = \tilde f \circ \mathbf{x}$是光滑的。因此，坐标函数$x$、$y$、$z$，高度函数，以及到$S$外一定点的距离，都是$S$上的光滑函数。反过来，@lem:rsf-smooth-inverse表明：一个光滑的$f$在每一点附近都是光滑函数$(f \circ \mathbf{x}) \circ \mathbf{G}$的限制。

::: definition def:rsf-smooth-map (曲面之间的光滑映射)
设$S_1$和$S_2$是正则曲面，$A$是$S_1$的开集。若$S_1$的每张坐标图$\mathbf{x}$和$S_2$的每张坐标图$\mathbf{y}$所给出的映射$\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$在有定义处都光滑，就说连续映射$\boldsymbol{\varphi} \colon A \to S_2$是**曲面间的光滑映射**。如果它把$A$双射到$S_2$的一个开集上，且它的逆也光滑，就称它**曲面微分同胚**。
:::

::: lean def:rsf-smooth-map
:::

映射$\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$是$\boldsymbol{\varphi}$的[局部表示]{.idx}。它定义在$\mathbb{R}^2$的一个开集上，因为$\boldsymbol{\varphi}$是连续的。同样，每点附近只需一对坐标图。与函数的情形一样，设$\boldsymbol{\Phi}$是把$\mathbb{R}^3$的一个开集映射到$\mathbb{R}^3$的光滑映射，并且把$S_1$映到$S_2$中。它在$S_1$上的限制是光滑的，因为在每一点$\mathbf{y}^{-1} \circ \boldsymbol{\Phi} \circ \mathbf{x} = \mathbf{G} \circ \boldsymbol{\Phi} \circ \mathbf{x}$附近成立。

::: example ex:rsf-diffeomorphisms (曲面的微分同胚)
兰兰的旋转$R$将$\mathbb{R}^3$映射到自身，本的反向映射$\mathbf{p} \mapsto -\mathbf{p}$以及每一次反射也都能将$S^2$映射到自身。所有这些都是线性映射的限制，其逆映射也是线性的，因此它们是$S^2$的微分同胚。线性映射$(x, y, z) \mapsto (x/a, y/b, z/c)$将@ex:rsf-quadrics的椭球面映射到$S^2$，其逆映射为$(x, y, z) \mapsto (ax, by, cz)$。因此，椭球面与球面是微分同胚的。图表$\mathbf{x} \colon U \to S$本身是平面曲面$U \times \{0\}$到$\mathbf{x}(U)$的微分同胚，依据@thm:rsf-change-of-parameters。
:::

::: check chk:rsf-change-of-parameters
1. 计算@fig:rsf-change的坐标变换：证明$\pi_{-\mathbf{n}} \circ \pi_{\mathbf{n}}^{-1}(u, v) = (u, v)/(u^2 + v^2)$。
2. 设$f(x, y, z) = z$定义在$S^2$上。写出$f$在球极坐标图中的表达式，并验证它是光滑的。
3. 为何光滑映射的定义要求$\boldsymbol{\varphi}$连续？
:::
