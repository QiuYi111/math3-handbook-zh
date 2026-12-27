---
title: 导数作为线性映射
---

N1 把 $f$ 在 $a$ 处的导数定义为差商 $(f(a + h) - f(a))/h$ 的极限（@def:derivative）。在赋范空间中，我们不能除以向量 $h$，所以我们使用 @prop:linear-approximation 的等价形式：数 $f'(a)$ 给出线性映射 $h \mapsto f'(a) h$，并且
$$ f(a + h) = f(a) + f'(a) h + o(h) \qquad \text{as } h \to 0 . $$
这种形式对赋范空间之间的映射有意义。本章中，$X$、$Y$和$Z$是实赋范空间，$L(X, Y)$是有界线性映射$X \to Y$构成的赋范空间，配备算子范数（@def:nsp-operator-norm）。

## 定义

::: definition def:bder-frechet (弗雷歇导数)
设$U \subseteq X$为开集，设$f \colon U \to Y$，且设$a \in U$。映射$f$在$a$处可微，当且仅当存在有界线性映射$A \in L(X, Y)$，使得
$$ \lim_{h \to 0} \frac{\lVert f(a + h) - f(a) - A h \rVert}{\lVert h \rVert} = 0 . $$ {#eq:bder-frechet}
则$A$是$f$在$a$处的**弗雷歇导数**，记作$Df(a) = A$。若映射$f$在$U$的每一点都可微，则称它在$U$上可微。
:::

::: lean def:bder-frechet
:::

极限中$h \ne 0$在$X$中，且$a + h \in U$，而$U$包含以$a$为心的球。换句话说，余项$r(h) = f(a + h) - f(a) - A h$在$\lVert h \rVert < \delta$时满足$\lVert r(h) \rVert \le \varepsilon \lVert h \rVert$。因此，对每个$\varepsilon > 0$，余项的图像在$h = 0$附近位于斜率为$\varepsilon$的锥内；正弦函数的情形如@fig:bder-remainder所示。

::: figure fig:bder-remainder {fig=n3-bder-remainder width=0.6}
正弦函数在$a = 1$处的余项$r(h) = \sin(1 + h) - \sin 1 - h \cos 1$，以及$\varepsilon = 0.4$和$0.2$对应的锥 $|y| \le \varepsilon |h|$。余项在$h = 0.85$处离开较宽的锥，在$h = 0.44$和$h = -0.55$处离开较窄的锥。然而，无论锥多窄，它在$0$附近都包含图像。
:::

当$X = Y = \mathbb{R}$时，有界线性映射就是映射$h \mapsto c h$，而@eq:bder-frechet说明$f'(a) = c$。当$X = \mathbb{R}^n$和$Y = \mathbb{R}^m$时，每个线性映射都有界，且所有范数等价（@cor:nsp-finite-dim）。这时该定义就是N2的全导数，而$Df(a)$有雅可比矩阵。在无限维中，有两点变化。线性映射不一定有界，所以定义要求有界线性映射。另外，同一空间上的两个范数不一定等价。一个映射可能对一种范数可微，对另一种范数不可微，如@exr:bder-superposition-l1所示。等价范数给出相同的导数，因为它们只把@eq:bder-frechet中的商改变一个有界因子。

::: proposition prop:bder-unique (导数是唯一的)
设$f \colon U \to Y$在$a \in U$处可微。则@eq:bder-frechet中的映射$A$唯一，且$f$在$a$处连续。
:::

::: proof
设 $A$ 和 $B$ 都满足 @eq:bder-frechet。由三角不等式，
$$ \lVert (A - B) h \rVert \le \lVert f(a + h) - f(a) - A h \rVert + \lVert f(a + h) - f(a) - B h \rVert , $$
所以当$h \to 0$时，$\lVert (A - B) h \rVert / \lVert h \rVert \to 0$。固定$v \ne 0$，对小的$t > 0$令$h = t v$。对所有$t$，商都是$\lVert (A - B) v \rVert / \lVert v \rVert$，所以它等于$0$，从而$Av = Bv$。关于连续性，界$\lVert f(a + h) - f(a) \rVert \le \lVert A \rVert \, \lVert h \rVert + \lVert r(h) \rVert$随$h$趋于$0$。
:::

::: lean prop:bder-unique
:::

该证明利用了$U$是开集的事实：对小的$t$，点$a + tv$位于$U$内。同样的论证表明，有界线性映射$A$满足$\lVert A h \rVert / \lVert h \rVert \to 0$时为零。

## 线性映射与双线性映射

第一个例子的余数我们可以精确计算。在乘积$X \times Y$上使用范数$\lVert (x, y) \rVert = \max(\lVert x \rVert, \lVert y \rVert)$。映射$b \colon X \times Y \to Z$是有界的双线性映射，当它对每个变量都是线性的，并且存在一个常数$C$，使得$\lVert b(x, y) \rVert \le C \lVert x \rVert \, \lVert y \rVert$成立。

::: example ex:bder-linear-bilinear (线性映射与双线性映射)
1. 常数函数在每一点的导数为$0$。
2. 一个映射$A \in L(X, Y)$在每一点$a$处都有$DA(a) = A$，因为$A(a + h) - A a - A h = 0$。例如，积分$f \mapsto \int_0^1 f$在$C[0, 1]$上是其自身的导数。
3. 有界双线性映射$b$的导数为
$$ Db(x, y)(h, k) = b(h, y) + b(x, k) . $$ {#eq:bder-bilinear}
双线性性质给出$b(x + h, y + k) - b(x, y) - b(h, y) - b(x, k) = b(h, k)$和$\lVert b(h, k) \rVert \le C \lVert (h, k) \rVert^2$。@eq:bder-bilinear中的映射对$(h, k)$是线性的，且被$C (\lVert x \rVert + \lVert y \rVert) \, \lVert (h, k) \rVert$有界。
4. 有界双线性映射包括两个函数在$C[0, 1]$中的乘积$(f, g) \mapsto fg$（此时$C = 1$）、$\mathbb{R}^n$上的点积，以及从$L(Y, Z) \times L(X, Y)$到$L(X, Z)$的复合$(S, T) \mapsto ST$（此时$C = 1$由@thm:nsp-bounded-continuous给出）。
:::

对于函数的乘积，@eq:bder-bilinear是乘积法则$D(fg) = (Df) g + f (Dg)$的一种新形式。对于算子的复合，它说明$(S, T) \mapsto ST$的导数是$(H, K) \mapsto HT + SK$。因子里的顺序很重要，因为算子不一定可交换。

## 算子的逆

一个算子$A \in L(X, Y)$若是双射且其逆有界，则称为可逆。设$\operatorname{GL}(X, Y)$表示可逆算子的集合。当$X = Y = \mathbb{R}$时，这些是可逆数$a \ne 0$，且$a \mapsto 1/a$的导数为$h \mapsto -h/a^2$。同样的公式对算子也成立，只是因子要分列在两侧。

::: proposition prop:bder-inverse-operators (逆算子) {lean="none: this library has it only for operators from a space to itself, not between two spaces"}
设$X$和$Y$为巴拿赫空间，且设$A \in \operatorname{GL}(X, Y)$满足$\beta = \lVert A^{-1} \rVert$。

1. 每一个满足$\lVert B - A \rVert < 1/\beta$的$B \in L(X, Y)$都是可逆的，且$\lVert B^{-1} \rVert \le \beta / (1 - \beta \lVert B - A \rVert)$。因此$\operatorname{GL}(X, Y)$在$L(X, Y)$中是开集。
2. 映射$\operatorname{inv}(B) = B^{-1}$在$\operatorname{GL}(X, Y)$上于$A$处可微，且
$$ D \operatorname{inv}(A) H = -A^{-1} H A^{-1} \qquad \text{for } H \in L(X, Y) . $$ {#eq:bder-inverse-derivative}
3. 映射$\operatorname{inv}$是连续的。
:::

::: proof
1. 设 $T = A^{-1}(A - B) \in L(X)$。则 $B = A(I - T)$ 和 $\lVert T \rVert \le \beta \lVert A - B \rVert < 1$。由 @prop:cmap-neumann 知算子 $I - T$ 存在有界逆，其范数至多为 $1/(1 - \lVert T \rVert)$。因此 $B$ 具有有界逆 $(I - T)^{-1} A^{-1}$，其范数至多为 $\beta/(1 - \beta \lVert B - A \rVert)$。

2. 设 $\lVert H \rVert \le 1/(2\beta)$ 和 $B = A + H$。由第1部分可知，$B$ 可逆，其逆为 $\lVert B^{-1} \rVert \le 2\beta$。由 $B^{-1} - A^{-1} = B^{-1}(A - B) A^{-1} = -B^{-1} H A^{-1}$ 得到
$$ B^{-1} - A^{-1} + A^{-1} H A^{-1} = (A^{-1} - B^{-1}) H A^{-1} = B^{-1} H A^{-1} H A^{-1} . $$
右边的范数至多为$2\beta \cdot \beta^2 \lVert H \rVert^2$，即为$o(\lVert H \rVert)$。映射$H \mapsto -A^{-1} H A^{-1}$是线性的，其范数至多为$\beta^2$。

3. 第2部分中的界$\lVert B^{-1} - A^{-1} \rVert \le 2\beta^2 \lVert H \rVert$给出了在$A$处的连续性。第3部分也由第2部分和@prop:bder-unique得出。
:::

对于$X = Y = \mathbb{R}^n$，该命题指出可逆矩阵构成一个开集，且$B^{-1}$的元素依赖于$B$的元素，并且这种依赖是光滑的。克拉默法则用行列式给出相同结果，但行列式在无限维情况下不存在。

::: check chk:bder-frechet
1. 证明$f(x) = \lVert x \rVert^2$在$\mathbb{R}^n$中以欧几里得范数具有$Df(a) h = 2 a \cdot h$。
2. 设$X = C[0, 1]$，且设$\delta(f) = f(\tfrac12)$。求$D\delta(f)$。
3. 计算$A \mapsto A^{-1}$在$A = I$处沿方向$H$的导数，并与Neumann级数$(I + H)^{-1} = I - H + H^2 - \cdots$进行比较。
:::
