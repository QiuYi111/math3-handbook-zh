---
title: 等周性
---

哪一个测度$\frac12$的邻域最小？答案给出了集中函数。对于球面和高斯空间，该函数是已知的。我们不加证明地陈述这两个定理；@exr:cms-two-point证明了第一个定理。

::: theorem thm:cms-sphere-isoperimetry (球面上的等周问题) {lean="none: not in Mathlib"}
设$n \ge 2$，设$u \in \mathbb{R}^n$为单位向量，设$A \subseteq S^{n-1}$为一个Borel集，且满足$0 < \sigma_{n-1}(A) < 1$，设$B = \{ \xi : \langle \xi, u \rangle \ge s \}$与$A$具有相同的测度。则$\sigma_{n-1}(A_t) \ge \sigma_{n-1}(B_t)$对任意$t > 0$成立。
:::

这里$s \in (-1, 1)$，而$B$在$s \ge 0$时是一个帽，在$s < 0$时是一个开帽的补集。保罗·莱维发现了这个定理，埃哈德·施密特给出了完整证明 [@schmidt1948; @levy1951]。在高斯空间中，最佳集合是半空间。

::: theorem thm:cms-gauss-isoperimetry (高斯等周不等式) {lean="none: not in Mathlib"}
设$A \subseteq \mathbb{R}^n$为博雷尔集，且对某个$a \in \mathbb{R}$有$\gamma^n(A) = \Phi(a)$。则对任意$t > 0$，都有$\gamma^n(A_t) \ge \Phi(a + t)$。
:::

这是**高斯等周不等式**，由博雷尔以及苏达科夫和齐雷尔森提出 [@borell1975; @sudakovtsirelson1974]。对于半空间$\{ x_1 \le a \}$，它取等号，因为其邻域是$\{ x_1 < a + t \}$。原始证明从高维空间中的@thm:cms-sphere-isoperimetry出发，并将球面投影到$\mathbb{R}^n$，如@thm:rvd-maxwell所示。@fig:cms-isoperimetry比较了测度为$\frac12$的三个集合。

::: figure fig:cms-isoperimetry {fig=p8-cms-isoperimetry width=1.0 panels=3}
平面上三个测度为$\gamma^2(A) = \frac12$的集合（深色）及其邻域$A_{1/2}$（浅色）。(a) 半平面$x_1 \le 0$：$\gamma^2(A_{1/2}) = \Phi(\frac12) = 0.691$。(b) 条带$\lvert x_1 \rvert \le 0.674$：$0.760$。(c) 两个半平面$\lvert x_1 \rvert \ge 0.674$：$0.861$。灰色线条是坐标轴，虚线圆的半径为$1$和$2$。
:::

这个名字来源于边界。对于边界光滑的集合，当$t$很小时，$A_t \setminus A$的测度大约是$t$倍的边界的加权大小。因此，在相同测度下，半空间具有最小的边界，就像平面中给定面积的圆盘一样。

## 测度为一半的集合

::: proposition prop:cms-half-measure (大集合的邻域) {lean="none: it needs the isoperimetric theorems"}
设 $t > 0$。

1. 若$A \subseteq \mathbb{R}^n$是博雷尔集且$\gamma^n(A) \ge \frac12$，则$\gamma^n(A_t) \ge \Phi(t) \ge 1 - \frac12 e^{-t^2/2}$。
2. 若$n \ge 2$，且$A \subseteq S^{n-1}$是博雷尔集满足$\sigma_{n-1}(A) \ge \frac12$，则$\sigma_{n-1}(A_t) \ge 1 - e^{-nt^2/4}$。
:::

::: proof
1. 若$\gamma^n(A) = 1$，则$A$是稠密的且$A_t = \mathbb{R}^n$。若不然，$\gamma^n(A) = \Phi(a)$与$a \ge 0$，因此$\gamma^n(A_t) \ge \Phi(a + t) \ge \Phi(t)$。对于第二个不等式，代入$x = t + y$：
$$ 1 - \Phi(t) = \frac1{\sqrt{2\pi}} \int_0^\infty e^{-(t + y)^2/2} \, dy \le e^{-t^2/2} \, \frac1{\sqrt{2\pi}} \int_0^\infty e^{-y^2/2} \, dy = \frac12 e^{-t^2/2} . $$

2. 对于$n \ge 2$，函数$r \mapsto \sigma_{n-1}(A \cap \{ \xi_1 \le r \})$是连续的，因为集合$\{ \xi_1 = r \}$的测度为$0$。所以$A$包含一个测度恰好为$\frac12$的集合，因此我们可以假设$\sigma_{n-1}(A) = \frac12$。由@thm:cms-sphere-isoperimetry可知，只需考虑半个集合$B = \{ \xi_1 \le 0 \}$。

满足$\xi_1 = \sin\varphi$和$0 \le \varphi \le \frac\pi2$的点，到$B$中最近点的夹角为$\varphi$，所以它到$B$的距离是$2 \sin\frac\varphi2$。如果这个距离至少为$t$，则$t \le \sqrt2$，且$\xi_1 = 2 \sin\frac\varphi2 \cos\frac\varphi2 \ge t \sqrt{1 - t^2/4}$，因为$\sin\varphi$在$[0, \frac\pi2]$上是递增的。因此对于$t \le \sqrt2$，$B_t$的补集位于满足$\varepsilon = t\sqrt{1 - t^2/4}$的帽中，且@prop:cms-cap给出
$$ 1 - \sigma_{n-1}(B_t) \le \exp\Big( -\frac{nt^2}2 \Big( 1 - \frac{t^2}4 \Big) \Big) \le e^{-nt^2/4} . $$
对于$t > \sqrt2$的补集是空集。
:::

因此高斯空间的集中函数是已知的：$\alpha(t) = 1 - \Phi(t)$在每一个维度中成立，对半空间取等号。由@prop:cms-equivalence可知，在$\mathbb{R}^n$上的每个$1$-Lipschitz 函数$f$都满足$\mathbb{P}(f(g) \ge Mf + t) \le 1 - \Phi(t)$。函数$f(x) = x_1$取等号。

## 与旋转的比较

@thm:cms-gauss也涉及集合的内容。设$\gamma^n(A) \ge \frac12$，设$f(x) = d(x, A)$，设$\kappa = \mathbb{E} f(g)$。在$A$上，函数$f$是$0$，因此下尾部分给出$\frac12 \le \mathbb{P}(f(g) - \kappa \le -\kappa) \le e^{-2\kappa^2/\pi^2}$。因此$\kappa \le \pi \sqrt{\frac12 \log 2} < 1.85$，且上尾部分给出
$$ 1 - \gamma^n(A_t) = \mathbb{P}(f(g) \ge t) \le \exp\Big( -\frac{2(t - 1.85)^2}{\pi^2} \Big) \qquad (t \ge 1.85) . $$ {#eq:cms-sets-from-rotation}
在$t = 4$处，这是$0.39$，而最佳可能值$1 - \Phi(4)$是$3.2 \cdot 10^{-5}$。旋转给出了正确的形式，即不带维数的高斯尾部，而本卷中的大多数应用只需要这种形式。

::: check chk:cms-isoperimetry
1. 计算 $\gamma^1(A_t)$，代入 $A = \{ \lvert x \rvert \ge a \}$，使用 $\gamma^1(A) = \frac12$ 和 $t = a$。
2. 对于$t = \sqrt2$、$A = \{ \xi_1 \le 0 \}$和$n \ge 2$，$\sigma_{n-1}(A_t)$是多少？
3. 为什么命题第2部分的界中含有因子$\frac14$而不是$\frac12$？
:::
