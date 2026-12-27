---
title: 内点法
---

第五章的单纯形法通过沿着可行域的边从一个顶点走到另一个顶点来求解饮食问题@eq:lpsx-diet。每次迭代都很便宜，但使用丹齐格规则时，迭代次数可能随问题规模呈指数增长（@prop:lpsx-klee-minty）。本章则从内部解决同样的问题。本章提出的方法从$x = (1, 1)$出发，该点甚至不可行，经过$6$步牛顿迭代后，对偶间隙低于$10^{-8}$（`TestDiet`）。@fig:ipm-opening展示了两条路径。

::: figure fig:ipm-opening {fig=c4-ipm-opening width=1}
通往饮食问题最优角点$(1, 2)$的两条道路。阴影区域是可行饮食。虚线箭头表示单纯形法从角点$(6, 0)$经过$(\frac32, \frac32)$的一次运行。粗线是@sec:ipm-path-following的中心路径，它从无穷远处下降到$(1, 2)$。黑点是@sec:ipm-primal-dual的对偶-原问题方法从$x_0 = (1, 1)$出发的迭代点：第二个点是$(0.963, 1.940)$，之后的点位于$(1, 2)$上。
:::

想法是将一个硬性约束替换为一个软性约束。惩罚项对每一条约束的违反收取费用，障碍项则对接近边界的行为收取费用。两者都将约束问题转化为一系列无约束的光滑问题，这些光滑问题由第8章的牛顿法求解。当参数增大时，这些光滑问题的解沿着一条曲线趋近于原约束问题的解。关键在于，用很少的牛顿步就能追踪这条曲线。

@sec:ipm-penalty把约束违反量的平方加到目标函数中。@sec:ipm-augmented加入乘子项，从而不再需要大的惩罚系数。@sec:ipm-barrier用对数障碍函数替代不等式，并定义中心路径，路径上的点自带各自的间隙证书。@sec:ipm-self-concordance给出这样的函数类：在其上牛顿法的步数有与坐标无关的界。@sec:ipm-path-following以$\sqrt n$量级的步数跟踪线性规划的中心路径。@sec:ipm-primal-dual把它变成梅赫罗特拉的实用方法。@sec:ipm-conic把这些方法推广到二阶锥和半定规划。本章末尾的“链接”一节考察每一步的线性系统，由C3求解。

程序位于`examples/C4/interior/`中，并复用了第8章的`examples/C4/newton/`和第5章的`examples/C4/simplex/`。每幅图均由`figs/C4/`中的程序绘制，该程序会检查其数值。

## 目标

学完本章后，你可以：

- 用二次惩罚法和乘子法求解带等式约束的优化问题，并解释为何后者无需使用大的惩罚参数。
- 写出一组不等式的对数障碍函数，计算中心路径上的点，并用$m/t$给出每个点的间隙上界；
- 检验一个函数是否自协调，并用它来界定每次中心化所需的牛顿步数；
- 陈述并证明线性规划中短步法的界限$O(\sqrt n \log(\mu_0/\varepsilon))$。
- 运行梅赫罗特拉的预测-校正方法，从一个不可行的点出发；
- 将一个问题表述为二阶锥规划或半定规划，并写出其对偶问题；
- 通过正规方程和Cholesky分解求解一步的牛顿系统。

## 先决条件

你需要第3章：KKT条件@eq:kkt-conditions、拉格朗日函数@eq:kkt-lagrange-function和Slater条件（@def:kkt-slater）。你需要第4章：对偶函数（@def:ldual-dual-function）和弱对偶性（@thm:ldual-weak）。你需要第5章：标准形式@eq:lpsx-standard、其对偶形式@eq:lpsx-dual和间隙@eq:lpsx-gap。你需要第8章：阻尼牛顿法（@alg:qnwt-damped-newton）和牛顿减量（@def:qnwt-decrement）。还需要A1的Cholesky分解（@def:cholesky-factorization），以及A2的Courant–Fischer定理（@thm:man-courant-fischer）和半正定矩阵的平方根（@thm:spec-square-root）。
