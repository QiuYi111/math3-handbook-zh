---
title: 初步认识微分形式
---

梯度定理、格林定理、斯托克斯定理和高斯定理都说明：一个导数在某个区域上的积分等于该区域边界上的积分。这些导数各不相同：梯度、标量旋度、旋度和散度。这些积分也不同：沿曲线、在区域上、在曲面上以及在立体上。本章将这四个定理写成一个定理。
$$ \int_M d\omega = \int_{\partial M} \omega , $$
在微分形式的语言中（@fig:df-stokes-unified）。

::: figure fig:df-stokes-unified {fig=n2-stokes-unified width=1.0}
四维集合中的一个定理。从左到右：一条曲线及其两个端点，一个平面区域及其边界曲线，一个空间中的曲面及其边界，一个立体及其边界曲面。每个图下方都列出了在边界上积分的形式 $\omega$：一个函数、一个1-形式 $P \, dx + Q \, dy$、一个功形式和一个通量形式。导数 $d\omega$ 在集合上积分。
:::

一个度数为$k$的微分形式是我们在其上进行积分的集合，该集合的维数为$k$。度数为1的形式是表达式$P \, dx + Q \, dy + R \, dz$，例如第12章中的线积分。度数为2的形式通过楔积$dx \wedge dy = -dy \wedge dx$来测量小平行四边形，以有向面积表示。一个算子$d$，即外导数，将度数为$k$的形式转化为度数为$k + 1$的形式。在空间中，它分别对应梯度、旋度或散度，取决于其度数。规则$d(d\omega) = 0$包含了第15章中的两个恒等式$\operatorname{curl} \nabla f = \mathbf{0}$和$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$。

形式在光滑映射下的表现很好。用映射把形式拉回，就是把映射代入形式中，而第11章的变量替换公式就变成了“积分在拉回下不变”。借助拉回，我们定义了形式在立方体光滑像上的积分，并用一次计算证明了这类立方体上的斯托克斯定理。最后我们陈述庞加莱引理：在星形集合上，每个闭形式都是恰当的。该引理在带洞的集合上不成立，由此引出 G4 Manifolds 卷。

## 目标

学完本章后，你可以：

- 说明为什么向量微积分的四个定理形状相同，并说出每个定理中的形式和导数；
- 用 1-形式和$k$-形式进行计算，把它们作用在向量上，并沿曲线对一个 1-形式积分；
- 计算楔积并使用规则 $\beta \wedge \alpha = (-1)^{kl} \alpha \wedge \beta$；
- 计算外导数，证明$d \circ d = 0$，并将梯度、旋度和散度在$\mathbb{R}^3$中翻译为$d$。
- 计算拉回，将变量替换公式写为积分在拉回下的不变性；
- 对奇异立方体上的形式进行积分，计算立方体的边界，并证明立方体上的斯托克斯定理；
- 陈述庞加莱引理，并用角度形式说明一个闭形式不一定为恰当形式。

## 先决条件

从第4章到第6章，你需要全微分（@def:total-derivative）、链式法则（@thm:chain-rule-rn）以及混合偏导数的施瓦茨定理（@thm:schwarz）。从第10章和第11章，你需要盒子上的福比尼定理（@thm:fubini-box）和变量替换定理（@thm:change-of-variables）。

从第12章你需要线积分（@def:line-integral-vector），梯度定理（@thm:gradient-theorem），星形区域以及场的庞加莱引理（@def:star-shaped，@thm:poincare-lemma）。你还需要角度形式（@prop:angle-form-not-exact）。从第13章你需要格林公式（@thm:green-general），从第14章你需要通量积分（@def:flux-integral）。从第15章你需要斯托克斯定理和高斯定理（@thm:stokes-surface，@thm:gauss-general）以及规则$\operatorname{curl} \nabla f = \mathbf{0}$和$\operatorname{div} \operatorname{curl} \mathbf{F} = 0$（@prop:curl-grad-zero，@prop:div-curl-zero）。从A1你需要行列式作为有向体积（@def:determinant，@thm:det-volume）。
