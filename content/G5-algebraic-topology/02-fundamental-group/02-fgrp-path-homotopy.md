---
title: 路径同伦
---

本节定义了保持端点固定的路径变形。它构建了路径的乘积与反向路径，并证明了这些运算在变形意义下满足群的法则。每一条法则都源于路径上速度的变化。

## 固定端点的同伦

::: definition def:fgrp-path-homotopy (定义)
设$f$和$g$是$X$中从$x_0$到$x_1$的路径。从$f$到$g$的**路径同伦**是一个映射$H \colon I \times I \to X$，满足
$$ H(s, 0) = f(s) , \quad H(s, 1) = g(s) , \quad H(0, t) = x_0 , \quad H(1, t) = x_1 $$
对所有 $s, t \in I$成立。当存在一个时，$f$与$g$是路径同伦的，记作 $f \simeq_p g$。
:::

路径同伦是@def:htpy-rel意义下相对于$\{ 0, 1 \}$的同伦。所以由该定义后面的说明，$\simeq_p$是从$x_0$到$x_1$的路径上的等价关系。$f$所在的类称为它的路径类$[f]$。@fig:fgrp-path-homotopy把$H$画成一个正方形：底边是$f$，顶边是$g$，而$H$把左边映到$x_0$，右边映到$x_1$。每条水平线$t = \text{const}$都是从$x_0$到$x_1$的路径。

::: figure fig:fgrp-path-homotopy {fig=g5-fgrp-path-homotopy width=0.9}
路径同伦。（a）正方形$I \times I$及它的四条边：底边是$f$，顶边是$g$，左边和右边上分别是$x_0$处和$x_1$处的常值路径。（b）平面去掉一个圆盘后的像：路径$H(\cdot, t)$从$f$滑向$g$，两端固定，不穿过孔洞。
:::

定义在凸集上的路径给出第一个例子。设$C \subseteq \mathbb{R}^n$是凸集，$f$和$g$是$C$中从$x_0$到$x_1$的路径。它们在$0$和$1$处相等，所以由@prop:htpy-convex，直线同伦$H(s, t) = (1 - t) f(s) + t g(s)$是路径同伦。$C$中端点相同的任意两条路径都路径同伦。

## 乘积与反向

设$f$是从$x_0$到$x_1$的路径，$g$是从$x_1$到$x_2$的路径。它们的乘积是从$x_0$到$x_2$的路径
$$ (f \cdot g)(s) = \begin{cases} f(2s) & 0 \le s \le \tfrac12 , \\ g(2s - 1) & \tfrac12 \le s \le 1 . \end{cases} $$ {#eq:fgrp-product}
它运行$f$，然后运行$g$，每段速度均为双倍。在$s = \tfrac12$处，两个公式都给出$x_1$，因此$f \cdot g$由粘贴引理（@thm:tmap-pasting）保证是连续的。$f$的逆路径是路径$\bar{f}(s) = f(1 - s)$，从$x_1$到$x_0$。

::: lemma lem:fgrp-product-classes (路径类相乘)
如果$f \simeq_p f'$和$g \simeq_p g'$，并且$f(1) = g(0)$，那么$f \cdot g \simeq_p f' \cdot g'$和$\bar{f} \simeq_p \bar{f'}$。
:::

::: proof
设$F$是从$f$到$f'$的路径同伦，$G$是从$g$到$g'$的路径同伦。对$s \le \tfrac12$令$H(s, t) = F(2s, t)$，对$s \ge \tfrac12$令$H(s, t) = G(2s - 1, t)$。在$s = \tfrac12$处两者都给出$f(1) = g(0)$，因为$F$和$G$固定端点。所以由粘贴引理，$H$连续，并且是从$f \cdot g$到$f' \cdot g'$的路径同伦。映射$(s, t) \mapsto F(1 - s, t)$是从$\bar{f}$到$\bar{f'}$的路径同伦。
:::

所以路径类的乘积$[f] [g] = [f \cdot g]$和逆$[f]^{-1} = [\bar{f}]$是良定义的。

## 重参数化法则

以另一速度运行的路径$f$是$f \circ \varphi$，其中$\varphi \colon I \to I$是一个映射，满足$\varphi(0) = 0$和$\varphi(1) = 1$。它不改变路径类。

::: lemma lem:fgrp-reparametrize (速度变化)
设$f$为一条路径，$\varphi \colon I \to I$为一个映射，满足$\varphi(0) = 0$和$\varphi(1) = 1$。则$f \circ \varphi \simeq_p f$。
:::

::: proof
区间$I$是凸的，且$\varphi$在$0$和$1$处与$\mathrm{id}_I$一致。由@prop:htpy-convex可知，映射$(s, t) \mapsto (1 - t) \varphi(s) + t s$是从$\varphi$到$\mathrm{id}_I$相对于$\{ 0, 1 \}$的同伦。与$f$复合后，它是从$f \circ \varphi$到$f$的路径同伦。
:::

::: proposition prop:fgrp-path-laws (路径的法则)
设$f$是从$x$到$y$的路径，$g$是从$y$到$z$的路径，$h$是从$z$到$u$的路径。则

1. $(f \cdot g) \cdot h \simeq_p f \cdot (g \cdot h)$;
2. $c_x \cdot f \simeq_p f \simeq_p f \cdot c_y$;
3. $f \cdot \bar{f} \simeq_p c_x$ 和 $\bar{f} \cdot f \simeq_p c_y$。
:::

::: proof
1. 设$\varphi$为映射：在$[0, \tfrac14]$、$[\tfrac14, \tfrac12]$和$[\tfrac12, 1]$上都是线性的，且$\varphi(0) = 0$、$\varphi(\tfrac14) = \tfrac12$、$\varphi(\tfrac12) = \tfrac34$和$\varphi(1) = 1$。在$[0, \tfrac14]$上，$(f \cdot g) \cdot h$和$(f \cdot (g \cdot h)) \circ \varphi$都是$f(4s)$。在$[\tfrac14, \tfrac12]$上，二者都是$g(4s - 1)$；在$[\tfrac12, 1]$上，二者都是$h(2s - 1)$。所以$(f \cdot g) \cdot h = (f \cdot (g \cdot h)) \circ \varphi$，因此可以应用@lem:fgrp-reparametrize。
2. 设 $\varphi(s) = \max(0, 2s - 1)$。则 $c_x \cdot f = f \circ \varphi$。设 $\psi(s) = \min(2s, 1)$。则 $f \cdot c_y = f \circ \psi$。
3. 令
$$ H(s, t) = \begin{cases} f(2s(1 - t)) & 0 \le s \le \tfrac12 , \\ f((2 - 2s)(1 - t)) & \tfrac12 \le s \le 1 . \end{cases} $$
在$s = \tfrac12$处两者都给出$f(1 - t)$，所以$H$是连续的。我们有$H(s, 0) = (f \cdot \bar{f})(s)$、$H(s, 1) = x$和$H(0, t) = H(1, t) = x$。因此$H$是从$f \cdot \bar{f}$到$c_x$的路径同伦。在时间$t$时，路径沿$f$走到$f(1 - t)$再返回。第二个结论是$\bar{f}$的第一个结论，因为$\bar{f}$的反向是$f$。
:::

@fig:fgrp-associativity在正方形中画出第一部分的同伦图。底边在$\tfrac14$和$\tfrac12$处分割，顶边在$\tfrac12$和$\tfrac34$处分割。在连接分割点的线段上，同伦经过$f$、$g$或$h$的同一位置，因此正方形被分成三部分，每部分对应一条路径。

::: figure fig:fgrp-associativity {fig=g5-fgrp-associativity width=0.75}
从底部的$(f \cdot g) \cdot h$到顶部的$f \cdot (g \cdot h)$的同伦。斜线段将分点$\tfrac14$和$\tfrac12$连接到$\tfrac12$和$\tfrac34$。每条水平线依次经过$f$、$g$和$h$，其速度由正方形的三部分给出。
:::

这三条法则说明，路径类的复合就像范畴中箭头的复合，其中每个箭头都是可逆的；这就是F6意义下的群胚。第2.3节选出同一点的环路，它们的乘积总有定义。

::: check chk:fgrp-path-homotopy
1. 设$f(s) = (\cos \pi s, \sin \pi s)$和$g(s) = (\cos \pi s, -\sin \pi s)$，是从$(1, 0)$到$(-1, 0)$的两条路径。它们在$\mathbb{R}^2$中是路径同伦的吗？直线同伦是否保持在$\mathbb{R}^2 \setminus \{ 0 \}$内？
2. $(f \cdot g) \cdot h$是否等于$f \cdot (g \cdot h)$作为映射？$(f \cdot g) \cdot h$在时间$s = \tfrac12$时处于何处？
3. 将$f \cdot c_y$写成$f \circ \psi$，并在$[0, \tfrac12]$和$[\tfrac12, 1]$上检验公式$\psi$。
:::
