---
title: 直线上的势阱
---

设 $H_V = -\frac{d^2}{dx^2} + V$ 是 $L^2(\mathbb{R})$ 上的算子，其中 $V = -c \operatorname{sech}^2 x$ 且 $c > 0$。势能有界且为实值，因此由 @prop:sadj-sum-product 的第3部分，$H_V$ 在 $H^2(\mathbb{R})$ 上自伴。记 $s = \operatorname{sech} x$，$t = \tanh x$，于是有 $s' = -st$、$t' = s^2$ 和 $t^2 = 1 - s^2$。那么
$$ s'' = s - 2s^3 , \qquad (s^2)'' = 4s^2 - 6s^4 , \qquad (st)'' = st - 6s^3 t . $$ {#eq:essp-sech-derivatives}
对于$c = 2$，第一个恒等式给出$-s'' - 2s^2 \cdot s = -s$，所以$\operatorname{sech} x$是特征函数，对应的特征值为$-1$，如@ex:ston-sech-well所示。对于$c = 6$，另外两个恒等式给出$H_V s^2 = -4 s^2$和$H_V (st) = -st$。因此深势阱的特征值为$-4$和$-1$，分别对应偶函数和奇函数。

这些函数按 $e^{-|x|}$ 和 $e^{-2|x|}$ 衰减，因此属于 $H^2(\mathbb{R})$。当 $E = k^2 > 0$ 时，方程 $H_V u = E u$ 也有解：当 $c = 2$ 时，$(\tanh x - ik) e^{ikx}$ 是解（@exr:essp-sech-one），但它们不衰减，不是特征函数。自由算子 $H_0 = -\frac{d^2}{dx^2}$ 的谱为 $[0, \infty)$，没有特征值（@prop:spub-laplacian）。因此看起来，势阱在 $0$ 以下增加了特征值，并保留了 $[0, \infty)$。

有两个问题。$[0, \infty)$ 是否仍在谱中？为什么扰动可以增加点，却不能去掉半直线？$0$ 以下还有别的特征值吗？本章对所有在无穷远处衰减的势回答第一个问题。谱中不能移动的部分是本质谱，Weyl 定理说明 $H_0$ 和 $H_V$ 的本质谱相同。@exr:essp-sech-family 对势阱 $-n(n + 1) \operatorname{sech}^2 x$ 回答第二个问题。

::: check chk:essp-opening
1. 证明 $\lVert \operatorname{sech} \rVert^2 = 2$ 和 $\lVert \operatorname{sech}^2 \rVert^2 = \frac43$。
2. 为什么势阱 $-6 \operatorname{sech}^2 x$ 的两个特征函数正交？给出两个理由。
:::
