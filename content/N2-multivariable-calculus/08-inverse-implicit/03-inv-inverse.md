---
title: 反函数定理
---

现在可以证明：若雅可比矩阵可逆，则局部存在反函数。证明的思路可用一句话概括。要在$\mathbf{a}$附近解$\mathbf{f}(\mathbf{x}) = \mathbf{y}$，就把$\mathbf{f}$换成它的线性近似，解线性方程，再修正误差。记$A = D\mathbf{f}(\mathbf{a})$，则方程$\mathbf{f}(\mathbf{x}) = \mathbf{y}$与下式等价：
$$ \mathbf{x} = \mathbf{x} + A^{-1}\big(\mathbf{y} - \mathbf{f}(\mathbf{x})\big) , $$
因为$A^{-1}$可逆，所以方程的解就是映射$\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) = \mathbf{x} + A^{-1}(\mathbf{y} - \mathbf{f}(\mathbf{x}))$的不动点。它的雅可比矩阵是$I - A^{-1} D\mathbf{f}(\mathbf{x})$，在$\mathbf{x} = \mathbf{a}$处为零矩阵。在$\mathbf{a}$附近，该矩阵很小，因此$\boldsymbol{\varphi}_{\mathbf{y}}$是压缩映射。

## 定理

::: theorem thm:inverse-function (反函数定理)
设$U \subseteq \mathbb{R}^n$为开集，设$\mathbf{f} \colon U \to \mathbb{R}^n$属于$C^1$类，且$\mathbf{a} \in U$与$D\mathbf{f}(\mathbf{a})$可逆。则存在一个开集$V \subseteq U$，使得$\mathbf{a} \in V$成立，以及一个开集$W$，使得$\mathbf{f}(\mathbf{a}) \in W$成立，使得：

1. 映射$\mathbf{f}$将$V$一一对应地映到$W$；
2. $\mathbf{g} \colon W \to V$是$\mathbf{f}$在$V$上的反函数，属于$C^1$类，且
$$ D\mathbf{g}(\mathbf{y}) = D\mathbf{f}\big(\mathbf{g}(\mathbf{y})\big)^{-1} \quad \text{for all } \mathbf{y} \in W . $$ {#eq:inv-ift-derivative}

所以$\mathbf{f}$在$\mathbf{a}$（@def:local-diffeomorphism）处是局部微分同胚。
:::

::: proof
设$A = D\mathbf{f}(\mathbf{a})$，$\mathbf{b} = \mathbf{f}(\mathbf{a})$。我们分五步证明这个定理。

*第一步：在一个球上，$D\mathbf{f}$与$A$保持接近。* $D\mathbf{f}(\mathbf{x})$的各元素是$\mathbf{f}$的偏导数，且偏导数连续。由@prop:operator-norm-bound，$\lVert D\mathbf{f}(\mathbf{x}) - A \rVert$不超过$D\mathbf{f}(\mathbf{x}) - A$各元素平方和的平方根，当$\mathbf{x} \to \mathbf{a}$时它趋于$0$。因为$U$是开集，可选$r > 0$，使闭球$\bar B = \bar B(\mathbf{a}, r)$包含在$U$中，并且
$$ \lVert A^{-1} \rVert \, \lVert D\mathbf{f}(\mathbf{x}) - A \rVert \le \tfrac12 \quad \text{for all } \mathbf{x} \in \bar B . $$ {#eq:inv-ift-ball}

*第二步：用压缩映射求解。* 给定$\mathbb{R}^n$中的$\mathbf{y}$，在$U$上定义$\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) = \mathbf{x} + A^{-1}(\mathbf{y} - \mathbf{f}(\mathbf{x}))$。它的雅可比矩阵为$I - A^{-1}D\mathbf{f}(\mathbf{x}) = A^{-1}\big(A - D\mathbf{f}(\mathbf{x})\big)$，所以由@eq:inv-ift-ball和@prop:rn-operator-norm-rules，
$$ \lVert D\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) \rVert \le \lVert A^{-1} \rVert \, \lVert A - D\mathbf{f}(\mathbf{x}) \rVert \le \tfrac12 \quad \text{for } \mathbf{x} \in \bar B . $$
中心移动了$\boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) - \mathbf{a} = A^{-1}(\mathbf{y} - \mathbf{b})$。设
$$ W = \{ \mathbf{y} \in \mathbb{R}^n : \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert < r/2 \} . $$
函数$\mathbf{y} \mapsto \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert$连续，所以$W$是开集（@prop:top-preimages），且$W$包含$\mathbf{b}$。对$W$中的$\mathbf{y}$，条件$L = \tfrac12$下可用@prop:inv-derivative-contraction：映射$\boldsymbol{\varphi}_{\mathbf{y}}$在$\bar B$中恰有一个不动点$\mathbf{x}$。因此，对$W$中的每个$\mathbf{y}$，方程$\mathbf{f}(\mathbf{x}) = \mathbf{y}$在$\bar B$中恰有一个解$\mathbf{x}$。该解位于开球$B(\mathbf{a}, r)$内，因为
$$ \lVert \mathbf{x} - \mathbf{a} \rVert \le \lVert \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{x}) - \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) \rVert + \lVert \boldsymbol{\varphi}_{\mathbf{y}}(\mathbf{a}) - \mathbf{a} \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{a} \rVert + \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert , $$
所以 $\lVert \mathbf{x} - \mathbf{a} \rVert \le 2 \lVert A^{-1}(\mathbf{y} - \mathbf{b}) \rVert < r$。

令$V = B(\mathbf{a}, r) \cap \mathbf{f}^{-1}(W)$，即在$W$中满足$\mathbf{f}(\mathbf{x})$的点$\mathbf{x}$的开球内点的集合。映射$\mathbf{f}$连续，所以$V$是开集，且$\mathbf{a}$在$V$中。对$W$中的每个$\mathbf{y}$，存在$B(\mathbf{a}, r)$中满足$\mathbf{f}(\mathbf{x})$的点$\mathbf{x}$，且该点在$V$中。所以$\mathbf{f}$把$V$满射到$W$上。若$\mathbf{f}(\mathbf{x}) = \mathbf{f}(\mathbf{x}') = \mathbf{y}$，其中$\mathbf{x}, \mathbf{x}'$在$V$中，则这两点都是$\boldsymbol{\varphi}_{\mathbf{y}}$在$\bar B$中的不动点，所以$\mathbf{x} = \mathbf{x}'$。这就证明了第1部分。令$\mathbf{g} \colon W \to V$为反函数。

*第三步：反函数是利普希茨的。* 对$\bar B$中的$\mathbf{x}, \mathbf{x}'$，$\boldsymbol{\varphi}_{\mathbf{y}}$的压缩上界（其中$\mathbf{y}$被消去）为
$$ \big\lVert \mathbf{x} - \mathbf{x}' - A^{-1}\big(\mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}')\big) \big\rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{x}' \rVert . $$
由三角不等式，$\lVert \mathbf{x} - \mathbf{x}' \rVert \le \tfrac12 \lVert \mathbf{x} - \mathbf{x}' \rVert + \lVert A^{-1} \rVert \, \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert$，所以
$$ \lVert \mathbf{x} - \mathbf{x}' \rVert \le 2 \lVert A^{-1} \rVert \, \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert . $$ {#eq:inv-ift-lipschitz}
令$\mathbf{x} = \mathbf{g}(\mathbf{y})$，$\mathbf{x}' = \mathbf{g}(\mathbf{y}')$，则上式成为$\lVert \mathbf{g}(\mathbf{y}) - \mathbf{g}(\mathbf{y}') \rVert \le 2\lVert A^{-1} \rVert \, \lVert \mathbf{y} - \mathbf{y}' \rVert$。所以$\mathbf{g}$连续。

*第四步：反函数可微。* 首先，对$\bar B$中的每个$\mathbf{x}$，$D\mathbf{f}(\mathbf{x})$都可逆。事实上，若$D\mathbf{f}(\mathbf{x})\mathbf{h} = \mathbf{0}$，则$\mathbf{h} = A^{-1}\big(A - D\mathbf{f}(\mathbf{x})\big)\mathbf{h}$，由@eq:inv-ift-ball得$\lVert \mathbf{h} \rVert \le \tfrac12 \lVert \mathbf{h} \rVert$，所以$\mathbf{h} = \mathbf{0}$。由@thm:invertible-matrix，该矩阵可逆。

现在固定$W$中的$\mathbf{y}$，设$\mathbf{x} = \mathbf{g}(\mathbf{y})$，$M = D\mathbf{f}(\mathbf{x})$。对$W$中满足$\mathbf{y} + \mathbf{k}$的$\mathbf{k} \ne \mathbf{0}$，令$\mathbf{h} = \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{x}$。那么$\mathbf{h} \ne \mathbf{0}$，因为$\mathbf{g}$是一一映射，且$\mathbf{f}(\mathbf{x} + \mathbf{h}) = \mathbf{y} + \mathbf{k}$。由于$\mathbf{f}$在$\mathbf{x}$处可微，
$$ \mathbf{k} = \mathbf{f}(\mathbf{x} + \mathbf{h}) - \mathbf{f}(\mathbf{x}) = M\mathbf{h} + \lVert \mathbf{h} \rVert \, \boldsymbol{\varepsilon}(\mathbf{h}) , $$
其中 $\boldsymbol{\varepsilon}(\mathbf{h}) \to \mathbf{0}$ 等于 $\mathbf{h} \to \mathbf{0}$（@def:total-derivative）。乘以 $M^{-1}$：
$$ \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{g}(\mathbf{y}) - M^{-1}\mathbf{k} = \mathbf{h} - M^{-1}\mathbf{k} = -\lVert \mathbf{h} \rVert \, M^{-1}\boldsymbol{\varepsilon}(\mathbf{h}) . $$
第三步得$\lVert \mathbf{h} \rVert \le 2\lVert A^{-1} \rVert \, \lVert \mathbf{k} \rVert$。所以
$$ \frac{\lVert \mathbf{g}(\mathbf{y} + \mathbf{k}) - \mathbf{g}(\mathbf{y}) - M^{-1}\mathbf{k} \rVert}{\lVert \mathbf{k} \rVert} \le 2 \lVert A^{-1} \rVert \, \lVert M^{-1} \rVert \, \lVert \boldsymbol{\varepsilon}(\mathbf{h}) \rVert . $$
当$\mathbf{k} \to \mathbf{0}$时，由第三步也有$\mathbf{h} \to \mathbf{0}$，右边的式子趋于$0$。所以$\mathbf{g}$在$\mathbf{y}$处可微，且$D\mathbf{g}(\mathbf{y}) = M^{-1} = D\mathbf{f}(\mathbf{g}(\mathbf{y}))^{-1}$。这就是@eq:inv-ift-derivative。

*第五步：反函数属于$C^1$类。* 由伴随矩阵求逆的公式（@prop:adjugate），$M^{-1}$的每个元素都是$M$元素的多项式除以$\det M$。$D\mathbf{f}(\mathbf{g}(\mathbf{y}))$的元素是$\mathbf{y}$的连续函数：它们由$\mathbf{f}$的连续偏导数与连续映射$\mathbf{g}$复合而成。在$W$上行列式不为零。所以，作为$\mathbf{g}$的偏导数，$D\mathbf{g}(\mathbf{y})$的元素在$W$上连续，从而$\mathbf{g}$属于$C^1$类（@def:class-c1-rn）。
:::

::: lean thm:inverse-function
:::

证明比定理所陈述的更丰富。它给出了$W$关于@eq:inv-ift-ball个数$r$的大小。它还提供了一种计算$\mathbf{g}(\mathbf{y})$的方法：从$\mathbf{a}$开始迭代$\boldsymbol{\varphi}_{\mathbf{y}}$，每一步至少将误差减半。该方法在所有步骤中都使用同一个矩阵$A^{-1}$。在@sec:inv-newton中的牛顿法则在每一步更新矩阵，并且收敛得更快。

$\mathbf{f}$属于$C^1$类这一条件不可缺少。在@exr:inv-not-c1中，这个一元函数处处可微，满足$f'(0) = 1$，但在$0$附近的任何区间上都不是单射。它的导数在$0$处不连续，所以第一步不成立。

::: remark rem:inv-ck (更光滑的映射，反函数也更光滑)
若$\mathbf{f}$在某个$k \ge 1$处属于类$C^k$，则局部反函数$\mathbf{g}$也属于类$C^k$。对于$k = 1$，这就是该定理。假设它对$k - 1 \ge 1$成立，设$\mathbf{f}$属于类$C^k$，则$\mathbf{g}$属于类$C^{k-1}$。由@eq:inv-ift-derivative知，$D\mathbf{g}$是三个映射的复合。第一个是$\mathbf{g}$，属于类$C^{k-1}$。第二个是映射$\mathbf{x} \mapsto D\mathbf{f}(\mathbf{x})$，其分量属于类$C^{k-1}$。第三个是反演$M \mapsto M^{-1}$，其分量是$M$分量的多项式商，属于类$C^\infty$，其中$\det M \ne 0$。由@prop:hder-ck-rules知，$D\mathbf{g}$的分量属于类$C^{k-1}$，因此$\mathbf{g}$属于类$C^k$（@def:class-ck-rn）。同样的论证适用于$k = \infty$。
:::

## 平方映射的具体数字

::: example ex:inv-square-numbers (一点的附近的平方根)
取点$\mathbf{a} = (1, 0.5)$处关于@ex:inv-square-map的平方映射$\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$，其中包含$\mathbf{b} = \mathbf{f}(\mathbf{a}) = (0.75, 1)$和
$$ A = D\mathbf{f}(\mathbf{a}) = \begin{bmatrix} 2 & -1 \\ 1 & 2 \end{bmatrix}, \qquad \det A = 5, \qquad A^{-1} = \frac15 \begin{bmatrix} 2 & 1 \\ -1 & 2 \end{bmatrix} . $$
由定理可知，在$\mathbf{b}$附近存在局部反函数$\mathbf{g}$，且$D\mathbf{g}(\mathbf{b}) = A^{-1}$。线性近似给出$\mathbf{f}(\mathbf{x}) = (0.8, 1.1)$的解为
$$ \mathbf{g}(0.8, 1.1) \approx \mathbf{a} + A^{-1} \begin{bmatrix} 0.05 \\ 0.1 \end{bmatrix} = (1, 0.5) + (0.04, 0.03) = (1.04, 0.53) . $$
确实，$\mathbf{f}(1.04, 0.53) = (0.8007, 1.1024)$；真正的解是$(1.0393, 0.5292)$，即复数$0.8 + 1.1i$的平方根，并取正实部。

$W$在证明中有多大？矩阵$A$是$\sqrt5$倍的旋转，因此$\lVert A\mathbf{h} \rVert = \sqrt5 \lVert \mathbf{h} \rVert$和$\lVert A^{-1} \rVert = 1/\sqrt5$。结合$(s, t) = \mathbf{x} - \mathbf{a}$，矩阵$D\mathbf{f}(\mathbf{x}) - A$是$\begin{bmatrix} 2s & -2t \\ 2t & 2s \end{bmatrix}$，即$2\lVert (s, t) \rVert$倍的旋转。所以@eq:inv-ift-ball要求$2\lVert \mathbf{x} - \mathbf{a} \rVert/\sqrt5 \le \tfrac12$，而$r = \sqrt5/4 \approx 0.559$成立。则$W$是所有$\mathbf{y}$满足$\lVert \mathbf{y} - \mathbf{b} \rVert/\sqrt5 < r/2$的集合，即以$\mathbf{b}$为中心、半径为$5/8$的圆盘。半径$r$是点$\mathbf{a}$到原点距离$\lVert \mathbf{a} \rVert \approx 1.118$的一半，其中$\det D\mathbf{f} = 0$。
:::

::: check chk:inv-inverse
1. 证明$\mathbf{f}(x, y) = (x + y^2, \ y + x^2)$在$\mathbf{f}(0, 0) = (0, 0)$附近有局部反函数$\mathbf{g}$，并求出$D\mathbf{g}(0, 0)$。再用它来估计$\mathbf{f}(x, y) = (0.01, 0.02)$在原点附近的解。
2. 在证明的第二步中，为什么需要解$\mathbf{x}$落在开球$B(\mathbf{a}, r)$内，而不仅仅是闭球内？
:::
