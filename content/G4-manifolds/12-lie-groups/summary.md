---
title: 本章小结
---

- 李群是带有群结构的光滑流形，其乘法和逆运算都是光滑的（@def:lgp-lie-group）。例子有 $\mathbb{R}^n$、$S^1$、$T^n$、$\mathrm{GL}_n(\mathbb{R})$，直线的仿射群和单位四元数 $S^3$。左平移给出一个全局坐标系，因此每个李群都是定向的（@prop:lgp-orientable）。
- $\mathrm{GL}_n(\mathbb{R})$的闭子群由方程确定，是矩阵李群（@def:lgp-matrix-lie-group），其维数为@prop:lgp-dimensions。$SU(2)$由$S^3$与@eq:lgp-quaternion-matrix决定，且$O(3)$有两个连通分支。$\exp$的像生成一个连通群（@lem:lgp-generated）。
- 左不变场由其在$e$处的值确定，且它们的括号是左不变的（@def:lgp-left-invariant，@thm:lgp-lie-algebra）。因此$\mathfrak{g} = T_eG$是一个李代数（@def:lgp-lie-algebra）。对于矩阵群，括号为$AB - BA$（@prop:lgp-commutator），且$\mathfrak{so}(3)$是带有叉积的$\mathbb{R}^3$（@prop:lgp-so3-cross）。
- 经过$e$的左不变向量场的积分曲线是单参数子群，且这些向量场是完备的（@thm:lgp-exponential）。指数映射$\exp(v) = \gamma_v(1)$在$0$处是光滑的且为局部微分同胚，对于矩阵群而言它是$e^A$（@def:lgp-exponential，@prop:lgp-exp-local）。
- 在$SO(3)$中，$\exp(\theta\hat{\mathbf{n}})$是罗德里格公式@eq:lgp-rodrigues，而$\exp$是满射（@prop:lgp-rodrigues）。在$SL(2, \mathbb{R})$中，每个指数的迹至少为$-2$，因此$\operatorname{diag}(-2, -\frac{1}{2})$不是单射（@prop:lgp-sl2-not-onto）。
- 一个李群同态满足 $F \circ \exp = \exp \circ dF_e$，其导数保持括号关系，且在连通群上由其导数唯一确定（@thm:lgp-homomorphism）。因此 $\det e^A = e^{\operatorname{tr} A}$（@prop:lgp-det-exp）。
- $\mathrm{GL}_n(\mathbb{R})$的闭子群是一个嵌入的流形，其李代数为@eq:lgp-closed-algebra（@thm:lgp-closed-subgroup）。该证明使用了李积公式@eq:lgp-lie-product。$T^2$中的稠密直线是一个不是闭合的子群，每个子代数都通过弗罗贝尼乌斯（@prop:lgp-subalgebra）给出一个浸入的子群。
- 一个传递的光滑作用将$M$与$G/G_x$关联起来，且轨道映射是子浸入（@def:lgp-smooth-action，@thm:lgp-homogeneous）。例子：$S^2 = SO(3)/SO(2)$（@prop:lgp-sphere-quotient），$S^n$，$\mathbb{R}P^n$， Grassmannians 和 $\mathbf{H}^2 = O^+(2, 1)/O(2)$。左作用的生成元会反转括号。
- $q \mapsto (v \mapsto q v \bar{q})$是$S^3$到$SO(3)$的满同态，其核为$\{\pm 1\}$，且$q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$给出$R(\mathbf{n}, \theta)$（@thm:lgp-su2-so3）。通过提升（@lem:lgp-lifting），旋转角度为$2\pi$的循环不会收缩为一点，但其两倍会（@prop:lgp-loop）。
- $\mathfrak{so}(3)$与$\mathfrak{so}(2, 1) \cong \mathfrak{sl}(2, \mathbb{R})$在其中一个括号@eq:lgp-so21-brackets的符号上不同，且在$S^2$与$\mathbf{H}^2$的曲率符号上也不同。
- 由计算机计算，$e^A$来自缩放与平方（@alg:lgp-exp），以及由两个哈密顿乘积每列构成的四元数旋转（@alg:lgp-su2-so3）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $L_g$ | 左平移 $h \mapsto gh$ | @sec:lgp-lie-groups |
| $\mathbb{H}$ | 四元数，带有 $i^2 = j^2 = k^2 = ijk = -1$ | @sec:lgp-lie-groups |
| $U(n)$ | 单位群 | @sec:lgp-matrix-groups |
| $SU(n)$ | 特殊酉群 | @sec:lgp-matrix-groups |
| $v^L$ | 左不变向量场，在$e$处取值为$v$ | @sec:lgp-lie-algebra |
| $\mathfrak{g}$ | $G$的李代数 | @sec:lgp-lie-algebra |
| $\mathfrak{so}(n)$, $\mathfrak{su}(n)$, $\mathfrak{sl}(n, \mathbb{R})$ | $SO(n)$、$SU(n)$、$SL(n, \mathbb{R})$的李代数 | @sec:lgp-lie-algebra |
| $\exp X$ | 指数映射 $\mathfrak{g} \to G$ 在 $X$ | @sec:lgp-exponential |
| $\operatorname{Ad}(g)$ | 在$e$处，由$g$进行共轭的导数 | @sec:lgp-closed-subgroups |
| $G_x$ | 兰兰在作用下的$x$的稳定子 | @sec:lgp-actions |
| $V_v$ | $v$作用的无穷小生成元 | @sec:lgp-actions |
| $\rho(q)$ | 单位四元数的旋转 $v \mapsto q v \bar{q}$ | @sec:lgp-su2-so3 |
