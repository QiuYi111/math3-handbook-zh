---
title: 本章小结
---

- 凸函数可能取值$+\infty$，而约束$x \in C$变为指示函数$\iota_C$。一个函数是凸函数，当且仅当它的上方图像是凸集，此时它的下水平集也是凸集（@def:cvxf-extended，@def:cvxf-indicator，@def:cvxf-epigraph，@def:cvxf-sublevel-set，@prop:cvxf-epigraph-convex）。范数、$\lVert Ax - b \rVert^2$、仿射函数的最大值、对数和指数函数以及$-\log \det X$都是凸函数（@def:cvxf-log-sum-exp，@prop:cvxf-log-sum-exp）。
- 非负和、仿射代换、上确界、部分最小化、透视以及合适的复合运算都保持凸性（@prop:cvxf-operations，@prop:cvxf-supremum，@prop:cvxf-partial-min，@prop:cvxf-perspective，@prop:cvxf-composition）。
- 一个可微函数$f$是凸函数，当且仅当它的切平面位于其图像下方，或它的梯度单调；一个$C^2$函数是凸函数，当且仅当它的海森矩阵半正定。凸函数的每个局部极小点都是全局极小点（@thm:cvxf-first-order，@prop:cvxf-monotone-gradient，@prop:cvxf-hessian-test，@prop:cvxf-minimizers）。
- 一个$\mu$-强凸、$L$-光滑的函数在每一点都介于两个二次函数之间；对于$C^2$函数，这意味着$\mu I \preceq \nabla^2 f \preceq L I$。比值$\kappa = L / \mu$决定了等高线的形状（@def:cvxf-strongly-convex，@def:cvxf-l-smooth，@thm:cvxf-descent-lemma，@prop:cvxf-strong-quadratic-bound，@prop:cvxf-hessian-bounds，@prop:cvxf-cocoercive）。
- 凸函数在其定义域的内部连续。它在定义域的每个内点都有次梯度，且$x$是最小值点，当且仅当$0 \in \partial f(x)$（@thm:cvxf-continuity，@def:cvxf-subgradient，@thm:cvxf-subgradient-exists，@prop:cvxf-subgradient-gradient，@prop:cvxf-optimality-subgradient，@prop:cvxf-subdifferential-rules）。
- 共轭$f^*$是凸的且闭的，芬切尔-杨不等式$f(x) + f^*(y) \ge \langle y, x \rangle$成立，且对闭的正常凸函数$f$，有$f^{**} = f$（@def:cvxf-conjugate，@prop:cvxf-fenchel-young-equality，@thm:cvxf-biconjugate）。
- 拟凸函数的下水平集是凸集，对数凹函数的对数是凹函数（@def:cvxf-quasiconvex，@prop:cvxf-quasiconvex-max，@def:cvxf-log-concave）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\operatorname{dom} f$ | 凸函数$f$的定义域，即满足$f < +\infty$的点 | @sec:cvxf-definition |
| $\iota_C$ | 集合 $C$、$0$ 上的指示函数，$C$ 和 $+\infty$ 上为 0 | @sec:cvxf-definition |
| $\operatorname{epi} f$ | 函数$f$的上方图像，即满足$f(x) \le s$的点$(x, s)$所成的集合 | @sec:cvxf-definition |
| $\operatorname{lse}$ | 对数和指数函数，$\operatorname{lse}(x) = \log (e^{x_1} + \dots + e^{x_n})$ | @sec:cvxf-definition |
| $A \preceq B$ | $B - A$ 是半正定的 | @sec:cvxf-strong-smooth |
| $\partial f(x)$ | 凸函数$f$在点$x$处的次微分，即其次梯度的集合 | @sec:cvxf-subgradients |
| $N_C(x)$ | 凸集 $C$ 在点 $x$ 处的法锥 | @sec:cvxf-subgradients |
| $f^*$ | 函数$f$的凸共轭，$f^*(y) = \sup_x (\langle y, x \rangle - f(x))$ | @sec:cvxf-conjugate |
| $f^{**}$ | 函数$f$的双共轭，即$f^*$的共轭 | @sec:cvxf-conjugate |
