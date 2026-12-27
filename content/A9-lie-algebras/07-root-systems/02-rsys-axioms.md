---
title: 公理
---

设$E$为欧几里得空间。我们首先用公式描述反射，然后描述它们所保持的集合。

## 反射

设$\alpha \in E$，且$\alpha \neq 0$。关于垂直于$\alpha$的超平面的反射是如下映射：
$$ s_\alpha(v) = v - \langle v, \alpha \rangle\alpha = v - \frac{2(v, \alpha)}{(\alpha, \alpha)}\alpha . $$ {#eq:rsys-reflection}
在$E$的标准正交基下，其矩阵是法向量为$\alpha$的 Householder 反射（@def:householder-reflection）。所以由@prop:orth-householder，$s_\alpha$是线性的，且$s_\alpha^2 = 1$、$s_\alpha(\alpha) = -\alpha$，并且当$v$与$\alpha$正交时$s_\alpha(v) = v$。它保持内积：$(s_\alpha v, s_\alpha w) = (v, w)$。此外，对每个实数$c \neq 0$，有$s_{c\alpha} = s_\alpha$。

## 根系

::: definition def:rsys-root-system (根系)
欧氏空间$E$中的**根系**是$E$的一个子集$\Phi$，具有以下性质。它的元素称为根。

- $\Phi$是有限且非空的，它张成$E$，且不包含$0$。
- （R2）若$\alpha \in \Phi$，$c\alpha \in \Phi$，其中$c \in \mathbb{R}$，则$c = \pm1$。
- （R3）如果$\alpha \in \Phi$，那么$s_\alpha(\Phi) = \Phi$。
- （R4）如果$\alpha, \beta \in \Phi$，那么$\langle\beta, \alpha\rangle \in \mathbb{Z}$。
:::

::: lean def:rsys-root-system
:::

由（R3），当$\alpha$为根时，$-\alpha = s_\alpha(\alpha)$也为根。因此，$\Phi$中$\alpha$的倍数恰好是$\alpha$和$-\alpha$。对于（R3），只需检查$s_\alpha(\Phi) \subseteq \Phi$即可，因为$s_\alpha$是单射且$\Phi$是有限的。

::: definition def:rsys-rank (秩)
**根系的秩** $\Phi$ 在 $E$ 中是 $E$ 的维数。
:::

::: lean def:rsys-rank
:::

秩为$1$的根系是某个$\alpha \neq 0$对应的$\{\alpha, -\alpha\}$，由（R2）可知；每个这样的集合都是根系。它的名称是$A_1$。

四条公理中，有三条排除了几何学家可能想保留的东西。

- 如果$\Phi$不能张成$E$，我们可以用$\Phi$的张成来代替$E$。因此，第一个公理使秩具有意义，且不造成额外代价。
- （R2）是*约化*条件。没有它，会出现另一族不可约系统（我们不证明没有其他的）：$\mathbb{R}^n$中的向量$\pm\varepsilon_i$、$\pm2\varepsilon_i$和$\pm\varepsilon_i \pm \varepsilon_j$，书里称为$BC_n$。它满足其余公理。当$n = 1$时，它是$\pm\varepsilon_1, \pm2\varepsilon_1$。
- （R4）是*晶体*条件。没有它，每个正$2m$边形的顶点向量（其中$m \geq 2$）都会被允许，第7.1节的十边形也会被允许。

我们在证明中提及（R2）和（R4）的出现。

::: example ex:rsys-four (这四幅图满足公理)
对$m \in \{2, 3, 4, 6\}$，设$R_m \subseteq \mathbb{R}^2$为$2m$个向量$\beta_k$的集合，其中$k = 0, \dots, 2m - 1$，且$\beta_k$的方向为$k \cdot 180^\circ/m$。对$m = 2$和$m = 3$，所有长度都是$1$。对$m = 4$和$m = 6$，$\beta_k$的长度在$k$为偶数时是$1$；在$k$为奇数时，若$m = 4$则长度是$\sqrt2$，若$m = 6$则长度是$\sqrt3$。这就是图（a）、（b）、（c）、（d）。

（R1）和（R2）由方向即可看出。对（R3），关于$\alpha$（方向为$\psi$）的反射$s_\alpha$把方向$\varphi$映到方向$2\psi - \varphi + 180^\circ$。因此$s_{\beta_k}$把方向$\beta_j$映到方向$\beta_i$，其中$i = 2k - j + m$，可差一个$2m$的倍数。若$m$为偶数，则$i$和$j$同为偶数或同为奇数，所以长度相等。若$m = 3$，则所有长度相等。所以$s_{\beta_k}(\beta_j) = \beta_i$。

对于（R4），$\langle\beta, \alpha\rangle = 2\cos\theta$乘以$\beta$的长度除以$\alpha$的长度。长度相等的向量，其夹角是$90^\circ$的倍数，对于$m = 2, 4$而言是$60^\circ$的倍数，对于$m = 3, 6$而言，且$2\cos\theta$为整数。对于$m = 4$且长度不同的情形，$2\cos\theta = \pm\sqrt2$，整数为$\pm\sqrt2 \cdot \sqrt2 = \pm2$和$\pm\sqrt2/\sqrt2 = \pm1$。对于$m = 6$且长度不同的情形，$2\cos\theta$是$0$或$\pm\sqrt3$，整数为$0$、$\pm3$和$\pm1$。
:::

在$\mathbb{R}^2$中，集合$R_4$也是$\{\pm\varepsilon_1, \pm\varepsilon_2, \pm\varepsilon_1 \pm \varepsilon_2\}$。@fig:rsys-b2用它的四个镜面展示了这一点。

::: figure fig:rsys-b2 {fig=a9-rsys-b2 width=0.5}
根系$B_2$。四条短根指向正方形各边的中点，四条长根指向它的顶点。四条镜面线（虚线）每条都包含两条根。
:::

## 同构

::: definition def:rsys-isomorphism (根系的同构)
设$\Phi$和$\Phi'$是$E$和$E'$中的根系。从$\Phi$到$\Phi'$的同构是线性同构$f \colon E \to E'$，满足$f(\Phi) = \Phi'$和$\langle f(\beta), f(\alpha) \rangle = \langle\beta, \alpha\rangle$对所有$\alpha, \beta \in \Phi$成立。
:::

::: lean def:rsys-isomorphism
:::

映射$f$保持整数，但不一定保持长度。例如，$v \mapsto 2v$是$\Phi$到$2\Phi$的同构。在$A_1 \times A_1$中，我们甚至可以对两条直线分别进行不同的缩放。同构保持反射：$f(s_\alpha(\beta)) = f(\beta) - \langle\beta, \alpha\rangle f(\alpha) = s_{f(\alpha)}(f(\beta))$对根$\beta$成立，因此$f \circ s_\alpha = s_{f(\alpha)} \circ f$对$E$也成立，因为根张成$E$。

## 李代数的根

::: theorem thm:rsys-from-lie (从李代数出发的根系)
设$L$是定义在$\mathbb{C}$上的半单李代数，其最大对合子代数为$H$，记$\Phi$为其根集合。设$E \subseteq H^*$为$\Phi$在@thm:rtsp-euclidean内积下的实张成空间。则$\Phi$是$E$中的一个根系，其秩为$\dim_{\mathbb{C}} H$。
:::

::: proof
集合$\Phi$是有限的，因为$L$具有有限维数。它不为空，否则$L = H$将是阿贝尔的，而半单代数不可能是阿贝尔的。它不包含$0$，这是根的定义（@def:rtsp-root）所决定的，并且它张成$E$，这是$E$的定义所决定的。这即是（R1）。对于（R2），@thm:rtsp-dim-one说明只有当$c = \pm1$时，$c\alpha \in \Phi$与$c \in \mathbb{C}$才可能成立。@thm:rtsp-euclidean的第3部分说明对所有$\alpha, \beta \in \Phi$，都有$\langle\beta, \alpha\rangle \in \mathbb{Z}$和$s_\alpha(\beta) \in \Phi$。这即是（R4）和（R3）。由同一定理的第一部分可知，$\dim_{\mathbb{R}} E = \dim_{\mathbb{C}} H$。
:::

::: lean thm:rsys-from-lie
:::

由@eq:rtsp-cartan-integer可知，整数$\langle\beta, \alpha\rangle$是$\beta(h_\alpha)$。子代数$H$不唯一。由@thm:rtsp-conjugacy（我们未予证明）可知，$L$的一个自同构可将一种$H$映射到任何其他选择。自同构保持李形式，因此两种选择的根系是同构的。我们未使用这一事实。

## 对偶根系

::: definition def:rsys-dual (双重根系)
设$\Phi$为一个根系。$\alpha \in \Phi$的余根是向量$\alpha^\vee = 2\alpha/(\alpha, \alpha)$。集合$\Phi^\vee = \{\alpha^\vee : \alpha \in \Phi\}$是$\Phi$的**对偶根系**。
:::

::: lean def:rsys-dual
:::

所以 $\langle v, \alpha\rangle = (v, \alpha^\vee)$。在李代数的情况下，第六章中的余根是 $h_\alpha = 2t_\alpha/(\alpha, \alpha)$ 这个元素，属于 $H$。同构映射 $\lambda \mapsto t_\lambda$ 将 $H^*$ 映到 $H$，把 $\alpha^\vee$ 映为 $h_\alpha$，因此两种含义一致。

::: proposition prop:rsys-dual (对偶是一个根系)
设$\Phi$是$E$中的根系。则$\Phi^\vee$是$E$中秩相同的根系，且$s_{\alpha^\vee} = s_\alpha$，并且
$$ \langle\beta^\vee, \alpha^\vee\rangle = \langle\alpha, \beta\rangle \qquad \text{for } \alpha, \beta \in \Phi . $$ {#eq:rsys-dual-pairing}
此外，$(\alpha^\vee)^\vee = \alpha$，因此 $(\Phi^\vee)^\vee = \Phi$。
:::

::: proof
余根$\alpha^\vee$是$\alpha$的非零倍数，所以$s_{\alpha^\vee} = s_\alpha$，且$\Phi^\vee$是有限的，张成$E$，不包含$0$。若$\beta^\vee = c\alpha^\vee$，则$\beta$是$\alpha$的倍数，所以$\beta = \pm\alpha$和$c = \pm1$。这就得到了（R1）和（R2）。反射$s_\alpha$保持长度，所以
$$ s_\alpha(\beta^\vee) = \frac{2s_\alpha(\beta)}{(\beta, \beta)} = \frac{2s_\alpha(\beta)}{(s_\alpha\beta, s_\alpha\beta)} = (s_\alpha\beta)^\vee \in \Phi^\vee, $$
且（R3）成立。由$(\alpha^\vee, \alpha^\vee) = 4/(\alpha, \alpha)$得
$$ \langle\beta^\vee, \alpha^\vee\rangle = \frac{2(\beta^\vee, \alpha^\vee)}{(\alpha^\vee, \alpha^\vee)} = 2 \cdot \frac{4(\beta, \alpha)}{(\beta, \beta)(\alpha, \alpha)} \cdot \frac{(\alpha, \alpha)}{4} = \frac{2(\alpha, \beta)}{(\beta, \beta)} = \langle\alpha, \beta\rangle, $$
这是一个整数。最后 $(\alpha^\vee)^\vee = \tfrac{(\alpha, \alpha)}{4} \cdot 2\alpha^\vee = \alpha$。
:::

::: lean prop:rsys-dual
:::

长根有短共轭根。对于$B_2$，共轭根是$\pm2\varepsilon_i$和$\pm\varepsilon_1 \pm \varepsilon_2$，因此坐标轴上的四个根现在都是长根。这些是$\mathfrak{sp}_4$（@ex:rtsp-sp4）的根。映射$\alpha \mapsto \alpha^\vee$不是线性的：$\varepsilon_1 + \varepsilon_2$是$\varepsilon_1$与$\varepsilon_2$的和，但它的共轭根并不是它们共轭根的和。

::: check chk:rsys-axioms
1. 集合$\{\pm\varepsilon_1, \pm2\varepsilon_1\}$在$\mathbb{R}^1$中满足哪些公理？集合$\{\pm\varepsilon_1, \pm\varepsilon_2, \pm\tfrac12(\varepsilon_1 + \varepsilon_2)\}$在$\mathbb{R}^2$中满足哪些公理？
2. 每一个将$A_2$映射到自身的同构，是否是一个保持长度的映射？
3. 设$\Phi$为一个所有根的长度均为$\sqrt2$的根系。$\Phi^\vee$是什么？
:::
