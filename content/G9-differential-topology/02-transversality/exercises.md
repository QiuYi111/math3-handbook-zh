---
title: 练习
---

::: exercise exr:trnv-line-plane {level=1}
设$\ell$为$\mathbb{R}^3$中由点$\mathbf{p} + t\mathbf{v}$构成的直线，其中$\mathbf{v} \neq \mathbf{0}$；设$E$为平面$\mathbf{a} \cdot \mathbf{x} = c$，其中$\mathbf{a} \neq \mathbf{0}$。证明：$\ell$和$E$横截，当且仅当$\ell$不在$E$中。位于$\mathbb{R}^3$中的两条直线何时横截？
:::

::: exercise exr:trnv-diagonal {level=1}
设$f \colon \mathbb{R} \to \mathbb{R}$光滑。证明：它的图像与$\mathbb{R} \times \mathbb{R}$的对角线横截，当且仅当在$f$的每个不动点$x$处$f'(x) \neq 1$。当$f(x) = x^2 + c$时，对哪些$c$成立？
:::

::: exercise exr:trnv-subspaces {level=1}
设$V$和$W$是$\mathbb{R}^n$的线性子空间。证明：它们横截，当且仅当$V + W = \mathbb{R}^n$。$\mathbf{p} + V$和$\mathbf{q} + W$何时横截？
:::

::: exercise exr:trnv-sphere-hyperboloid {level=1}
对于哪些$r > 0$，以$\mathbf{0}$为球心、半径为$r$的球面与双曲面$x^2 + y^2 - z^2 = 1$横截？描述每种$r$下的交集。
:::

::: exercise exr:trnv-lean-dimension {level=1 lean=true}
设$\mathbb{R}^n$的两个子空间$V$和$W$张成$\mathbb{R}^n$。用 Lean 证明$\dim(V \cap W) + n = \dim V + \dim W$。

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

example {n : ℕ} (V W : Submodule ℝ (Fin n → ℝ)) (h : V ⊔ W = ⊤) :
    Module.finrank ℝ ↥(V ⊓ W) + n = Module.finrank ℝ V + Module.finrank ℝ W := by
  sorry
```
:::

::: exercise exr:trnv-near-homotopic {level=2}
设$N \subset \mathbb{R}^K$为一个无边界的紧致子流形。

1. 证明：存在$\varepsilon > 0$，使得任意两个连续映射$f, g \colon X \to N$，只要对所有$x$都有$|f(x) - g(x)| < \varepsilon$，它们就同伦；并且所用的同伦在每个满足$f(x) = g(x)$的$x$处关于$t$保持不变。再证明：若$f$和$g$光滑，则该同伦光滑。
2. 证明$\varepsilon = 2$适用于$N = S^n$，且没有更大的数适用于$S^1$。
:::

::: exercise exr:trnv-composite {level=2}
设$g \colon N \to P$光滑，设$c$是$g$的正则值，且$Z = g^{-1}(c)$。证明$f \colon M \to N$与$Z$相交是横截的，当且仅当$c$是$g \circ f$的正则值。
:::

::: exercise exr:trnv-special-linear {level=2}
证明$SL(n, \mathbb{R})$与$n \times n$矩阵空间的每个线性子空间$V$都横截。求它与对角矩阵的交集维数，以及它与满足$A^{\mathsf T} = -A$的矩阵$A$的交集维数。当$n$取哪些值时第二个交集为空？
:::

::: exercise exr:trnv-sphere-off {level=2}
设$Z \subseteq N$是余维为$c$的闭子流形，且设$k < c$。证明每个连续映射$S^k \to N$都同伦于一个避开$Z$的映射。另设$k + 1 < c$。证明：若两个映射$S^k \to N \setminus Z$在$N$中同伦，则它们在$N \setminus Z$中同伦。
:::

::: exercise exr:trnv-sphere-null {level=2}
设 $k < n$。利用萨德定理证明每个连续映射 $S^k \to S^n$同伦于一个常值映射。
:::

::: exercise exr:trnv-compute-cubic {level=2 compute=true}
方程$y^3 + ay + b = 0$有三个实根还是一个实根，由$4a^3 + 27b^2$的符号决定。

1. 设$0 < c \leq 27/4$。求正方形$|a| \leq c$、$|b| \leq c$中有三个实根的部分。
2. 编写一个程序，从正方形中随机取$1000$个点对，分别取$c = 1/4$、$1$和$4$。根据每个点对的$y^3 + ay + b$在其临界点处的值计算根的个数。将结果与符号比较，并与第 1 部分比较。
3. 这些三次曲线描述的是@sec:trnv-generic中的哪个映射？为什么不含具有重根的点对？
:::

::: exercise exr:trnv-noncompact {level=3}
设$f \colon \mathbb{R} \to \mathbb{R}^2$，$f(x) = (x, 1/(1 + x^2))$，且设$Z$为$x$轴。构造光滑映射$g_n$，使它们不与$Z$横截，且$g_n \to f$，$g_n' \to f'$在$\mathbb{R}$上一致成立。然后找一个$\mathbb{R}$上的连续函数$\delta > 0$，使得$|g - f| < \delta$蕴含$g \pitchfork Z$。
:::

::: exercise exr:trnv-embeddings-open {level=3}
1. 设$\gamma(t) = (\cos t, \sin t)$，且设$g \colon \mathbb{R} \to \mathbb{R}^2$光滑，周期为$2\pi$，并对所有$t$都有$|g'(t) - \gamma'(t)| < 2/\pi$。证明$g$定义了一个圆的嵌入。
2. 证明$2/\pi$不能被更大的数所替代。
3. 设$M \subset \mathbb{R}^q$紧致，$f \colon M \to \mathbb{R}^K$为嵌入。证明存在$a > 0$满足$|f(x) - f(y)| \geq a |x - y|$，并存在$C$满足$|u(x) - u(y)| \leq C \, d_1(f, g) \, |x - y|$，对$u = g - f$及每个光滑映射$g$成立。由此推出@thm:trnv-stability的一个数$\delta$。
:::

::: exercise exr:trnv-symmetric-rank {level=3}
证明秩为$i$的对称$n \times n$矩阵在所有对称$n \times n$矩阵空间中构成一个余维为$\tfrac12 (n - i)(n - i + 1)$的子流形。在点$A$处，该子流形的切空间由所有对称$B$且满足$\mathbf{v}^{\mathsf T} B \mathbf{w} = 0$对所有$\mathbf{v}, \mathbf{w} \in \ker A$的矩阵组成。在一般位置下，具有一个或两个参数的矩阵族的核的维度是多少？
:::

::: exercise exr:trnv-distinct-values {level=3}
设$M$是无边紧流形。证明：在所有临界点处 Hessian 都可逆、且不同临界点处函数值不同的函数$M \to \mathbb{R}$在$C^\infty$拓扑中构成一个开稠密集。
:::

::: exercise exr:trnv-circle-maps {level=3}
证明：光滑映射$f \colon S^1 \to S^1$是稳定的，当且仅当$f''(x) \neq 0$对每个临界点$x$成立，并且不同临界点处的函数值互不相同。对到$S^1$的映射，可以使用@exr:trnv-distinct-values的方法，因为它只在局部改变$f$及其函数值。因此它的第一步就是关于$L_0(S^1, S^1)$的@thm:trnv-jet。
:::

::: exercise exr:trnv-triple-points {level=3}
设$S$为无边界的紧致曲面，设$f \colon S \to \mathbb{R}^3$为一个浸入。在$f$附近，对于任意距离$d_q$，存在一个浸入$g$，具有这些性质。当$g(S)$的两片表面相交时，它们以一定角度交叉。配对$(x, y)$与$x \neq y$以及$g(x) = g(y)$构成$S \times S$中的一个紧致子流形，其维数为$1$。在$\mathbb{R}^3$中，仅有有限个点有三个原像，没有点有四个原像。
:::

::: exercise exr:trnv-cusp-form {level=4 source=whitney1955}
设$\mathbf{0}$是$f(x, y) = (x, g(x, y))$在$g(\mathbf{0}) = 0$处的尖点。Malgrange[@golubitsky1973, 第四章]除法定理的一个特例说明如下：由于$g(0, y)$在$0$处有阶为$3$的零点，因此每个在$\mathbf{0}$附近光滑的函数$u$具有如下形式
$$ u = \alpha(f) \, y^2 + \beta(f) \, y + \gamma(f) $$
在$\mathbf{0} \in \mathbb{R}^2$附近有光滑函数$\alpha$、$\beta$、$\gamma$。利用这一点对$u = y^3$进行处理，以找到$f$为映射$(x, y^3 - xy)$的坐标系。
:::

## 谈谈它

- 你的朋友说：“切线太稀有了，我们可以忘了它。”设计一个实验，让一条直线移动，并证明它在移动过程中必然在某处成为切线。本章中哪个定理讲的是一条直线？哪个定理讲的是移动的直线？
- 画在纸上的结有交叉点，而空间中的结没有。用一个统一的维数计算来解释这两点。为什么画图可以避免三重点？
- 把一杯咖啡放在阳光下，观察杯底明亮的曲线。你在哪里看到一个折点，又在哪里看到一个尖点？移动杯子，尖点会消失吗？

*项目.* 用滑块选择两条闭合曲线，例如一个圆和一个移动的椭圆，并对滑块的多个位置使用@sec:trnv-computing中的程序。画出交叉点的个数，并标出答案为“无法判定”的位置。描述在这些位置处交叉点个数如何变化。
