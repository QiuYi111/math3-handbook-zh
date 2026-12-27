---
title: 本章小结
---

- 二次惩罚$f + \frac\rho2 \lVert h \rVert^2$把带等式约束的问题化为无约束问题。当$\rho \to \infty$时，其最小点收敛到解，$\rho h$估计乘子，但Hessian的条件数按$\rho$增长。$\ell_1$惩罚项在有限的$\rho$下是精确的，代价是出现折点（@def:ipm-quadratic-penalty，@thm:ipm-penalty-convergence，@prop:ipm-penalty-multiplier，@prop:ipm-penalty-conditioning，@prop:ipm-exact-penalty）。
- 增广拉格朗日法加入乘子项 $\langle \nu, h \rangle$。乘子法通过 $\rho h$ 更新 $\nu$，即在对偶函数上的上升步骤，并以适度的 $\rho$（@def:ipm-augmented-lagrangian、@alg:ipm-multipliers、@prop:ipm-multipliers-dual-ascent）收敛。
- 对数障碍$\varphi = -\sum_i \log(-g_i)$是凸的。$t f + \varphi$的最小点$x^*(t)$构成中心路径，路径上每一点给出一个间隙为$m/t$的对偶点。障碍法先中心化，把$t$增大为原来的$\kappa$倍，再中心化（@def:ipm-log-barrier，@def:ipm-central-path，@thm:ipm-central-path-gap，@alg:ipm-barrier，@cor:ipm-barrier-count）。
- 自洽函数在每条直线上满足$\lvert \phi''' \rvert \le 2 \phi''^{3/2}$。对此类函数，阻尼牛顿法至多需$(f(x_0) - p^*)/\gamma + \log_2 \log_2 (1/\varepsilon)$步，界中不含该函数的常数（@def:ipm-self-concordant，@prop:ipm-self-concordant-calculus，@thm:ipm-self-concordant-newton）。
- 对于线性规划问题，中心路径由$Ax = b$、$A^{\mathsf T} y + s = c$、$x_j s_j = \mu$给出。短步法使迭代点保持在$\mathcal{N}_2(0.4)$，将$\mu$乘以$1 - 0.4/\sqrt n$，需要$2.5 \sqrt n \log(\mu_0/\varepsilon)$步（@prop:ipm-relaxed-kkt、@def:ipm-neighbourhood、@prop:ipm-newton-stays-near、@thm:ipm-short-step）。
- Mehrotra法从不可行的点出发，由仿射步选定$\sigma = (\mu_a/\mu)^3$，修正二阶项，求解本章随机问题需$8$到$17$步（@alg:ipm-primal-dual）。
- 半定规划与二阶锥规划以自对偶锥替代象限。弱对偶性成立，且在严格可行条件下强对偶性成立。障碍函数$-\log(t^2 - \lVert x \rVert^2)$和$-\log \det X$在中心路径上给出间隙$\vartheta/t$（@def:ipm-sdp、@thm:ipm-sdp-duality、@prop:ipm-socp-barrier）。
- 每一步求解一个牛顿系统，实际中通过法方程 $A D A^{\mathsf T} \Delta y = r$ 和具有固定模式的稀疏Cholesky分解来实现。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $P_\rho$ | 二次惩罚函数 $f + \frac\rho2 \lVert h \rVert^2$ 与惩罚参数 $\rho$ | @sec:ipm-penalty |
| $L_\rho(x, \nu)$ | 增广拉格朗日函数 $f + \langle \nu, h \rangle + \frac\rho2 \lVert h \rVert^2$ | @sec:ipm-augmented |
| $\varphi$ | 对数障碍 $-\sum_i \log(-g_i)$ | @sec:ipm-barrier |
| $x^*(t)$ | 中心路径上的点，是$t f + \varphi$的最小化点 | @sec:ipm-barrier |
| $\lambda^*(t)$ | 中心路径的对偶点 $\lambda_i^*(t) = -1/(t g_i(x^*(t)))$ | @sec:ipm-barrier |
| $\kappa$ | 惩罚参数或障碍参数增长的倍数 | @sec:ipm-barrier |
| $\phi$ | $f$在一条直线上的限制$\phi(s) = f(x + s v)$ | @sec:ipm-self-concordance |
| $\mu$ | 对偶度量 $\langle x, s \rangle / n$ | @sec:ipm-path-following |
| $\theta$ | 邻域的宽度 $\mathcal{N}_2(\theta)$ | @sec:ipm-path-following |
| $\mathcal{N}_2(\theta)$ | 中心路径的邻域 $\lVert XSe - \mu e \rVert \le \theta \mu$ | @sec:ipm-path-following |
| $\sigma$ | 中心化参数，目标 $\sigma \mu$ | @sec:ipm-path-following |
| $r_p, r_d, r_c$ | 残差 $b - Ax$、$c - A^{\mathsf T} y - s$ 和 $\sigma \mu e - XSe$ | @sec:ipm-path-following |
| $D$ | 正规方程的对角矩阵 $XS^{-1}$ | 相关章节 |
| $\vartheta$ | 兰兰所设计的屏障参数为 $\varphi(sx) = \varphi(x) - \vartheta \log s$ | @sec:ipm-conic |
