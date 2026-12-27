---
title: 实际应用中的原-对偶方法
---

短步法要求初始点接近中心路径，步长也较短。实际使用的方法不再要求这两点。**原-对偶内点法**通过在方程@eq:ipm-relaxed-kkt上取牛顿步，同时改变$x$、$y$和$s$，保持$x > 0$和$s > 0$，并在每一步选择目标$\sigma \mu$和步长。S. Mehrotra [@mehrotra1992] 的版本是大多数线性规划程序的基础。

## 从一个不可行点出发

@eq:ipm-newton-system的前两行是线性的，所以牛顿法用一步完整步就能解出它们。较短的步长只能解出其中一部分。若$x_+ = x + \alpha_p \Delta x$，则
$$ r_p^+ = b - A x - \alpha_p A \Delta x = (1 - \alpha_p) \, r_p , $$
同样地，当$y$和$s$按步长$\alpha_d$移动时，有$r_d^+ = (1 - \alpha_d) r_d$。因此，该方法可以从任意满足$x > 0$、$s > 0$的点开始，例如$x = s = e$和$y = 0$。残差分别乘以$1 - \alpha_p$和$1 - \alpha_d$缩小，并在第一个完整步后变为零。$x$的步长$\alpha_p$和$(y, s)$的步长$\alpha_d$可能不同。

## 预测-校正法

在点$(x, y, s)$处，仿射步是@eq:ipm-newton-system在$\sigma = 0$时的解。它指向线性规划的解，仿射步能走多远，说明此步中$\mu$能下降多少。如果仿射步能走得远，目标就小。完整的仿射步得到的乘积是$(x_j + \Delta x_j^a)(s_j + \Delta s_j^a) = \Delta x_j^a \Delta s_j^a$，而不是$0$，校正步用来消去这个二阶项。

::: algorithm alg:ipm-primal-dual (Mehrotra 的预测-校正法) {lean="none: the routine works with floating point numbers and a tolerance, and Mathlib has no specification for its output"}
输入：$A$、$b$、$c$，一个$x > 0$且$s > 0$的点，以及容差$\varepsilon > 0$。
1. 重复：
2. | 计算$r_p$、$r_d$和$\mu = \langle x, s \rangle / n$；若$\mu$、$\lVert r_p \rVert$和$\lVert r_d \rVert$相对于$b$和$c$低于$\varepsilon$，则停止
3. | 预测步：取$r_c = -XSe$解@eq:ipm-newton-system，得到仿射步$(\Delta x^a, \Delta y^a, \Delta s^a)$
4. | 设$\alpha_p^a$和$\alpha_d^a$是不超过$1$的最大步长，使得$x + \alpha_p^a \Delta x^a \ge 0$和$s + \alpha_d^a \Delta s^a \ge 0$成立
5. | 设$\mu_a = \langle x + \alpha_p^a \Delta x^a, s + \alpha_d^a \Delta s^a \rangle / n$和$\sigma = (\mu_a / \mu)^3$
6. | 校对：用相同的矩阵解@eq:ipm-newton-system和$r_c = \sigma \mu e - XSe - \Delta X^a \Delta S^a e$
7. | 设$\alpha_p$和$\alpha_d$为$1$与$0.99$倍的到达$x \ge 0$、$s \ge 0$边界的步长二者中的最小值
8. | 设$x = x + \alpha_p \Delta x$和$(y, s) = (y, s) + \alpha_d (\Delta y, \Delta s)$
:::

两次求解共用一个矩阵。按本章末尾链接部分给出的形式，该矩阵是$A D A^{\mathsf T}$，其中$D = XS^{-1}$，它的 Cholesky 分解是每步的主要开销。第二次求解只需两次三角求解。$\sigma = (\mu_a/\mu)^3$中的三次方是实验得到的规则，在许多问题上都效果良好[@mehrotra1992]。函数`PrimalDual`在`examples/C4/interior/`中的步长为

```go file=examples/C4/interior/primaldual.go region=mehrotra
rc := make([]float64, n)
for j := range rc {
    rc[j] = -x[j] * s[j]
}
L := Factor(lp.A, x, s)                        // one factorization for both solves
ax, _, as := Newton(lp.A, L, x, s, rp, rd, rc) // the affine step
ap, ad := maxStep(x, ax), maxStep(s, as)
muAff := convex.Dot(step(x, ap, ax), step(s, ad, as)) / float64(n)
sigma := math.Pow(muAff/mu, 3) // the centering parameter
for j := range rc {
    rc[j] = sigma*mu - x[j]*s[j] - ax[j]*as[j]
}
dx, dy, ds := Newton(lp.A, L, x, s, rp, rd, rc) // the corrector step
ap = math.Min(1, 0.99*maxStep2(x, dx))
ad = math.Min(1, 0.99*maxStep2(s, ds))
x, y, s = step(x, ap, dx), step(y, ad, dy), step(s, ad, ds)
```

这里`maxStep`给出了至多$1$的最大步长，而`maxStep2`给出了无上限的最大步长。

## 运行结果

在第5章饮食问题的标准形式中，取$n = 5$，初始点$x = s = e$、$y = 0$时，对偶性度量为
$$ \mu_0, \dots, \mu_6 = 1, \ 0.332, \ 4.89 \cdot 10^{-3}, \ 4.89 \cdot 10^{-5}, \ 4.89 \cdot 10^{-7}, \ 4.89 \cdot 10^{-9}, \ 4.89 \cdot 10^{-11} . $$
$x$的前两个分量从$(1, 1)$变到$(0.963, 1.940)$，再变到$(0.998, 2.0016)$，最后间隙$\langle c, x \rangle - \langle b, y \rangle$为$2.6 \cdot 10^{-10}$。乘子$y$得到$(1, 1, 0)$，即第5章的对偶解（`TestDiet`）。从第三步起，$\mu$每一步都乘以因子$100$缩小。这是步长$0.99$走向边界的效果：该步接近仿射步，会使$\mu$几乎为零，而因子$0.01$仍然保留。

在$100$个随机问题上，$5$行$10$列时，该方法需要$8$到$14$步。其最优值与第5章精确单纯形法的结果一致，相对误差低于$10^{-8}$（`TestRandomLPs`）。@fig:ipm-counts显示了步数如何随规模增长。

::: figure fig:ipm-counts {fig=c4-ipm-counts width=0.8}
Mehrotra 方法在$10$个随机线性规划上的平均步数，这些线性规划有$m$行和$2m$列，对应$m = 10$、$20$、$50$、$100$、$200$和$400$：分别为$9.8$、$11.7$、$13.2$、$14.2$、$15.4$和$16.5$。灰色曲线$9.8 \sqrt{m/10}$的形状是@thm:ipm-short-step的界，并在$m = 400$时达到$62$。
:::

步数增长缓慢，大致像规模的对数，远低于$\sqrt n$的界。上述形式的方法还没有证明这样的界，其理论需要程序很少使用的保护措施[@wright1997]。该方法返回的是接近最优面的点，而不是顶点。需要顶点时，再用单纯形法做几次转轴就能完成。

当 N. Karmarkar 在1984年发表了一种此类方法@karmarkar1984时，其界是问题规模的多项式。自1947年以来，单纯形法一直是实际应用中的标准方法。在接下来的十年里，上述类型的原-对偶方法在大问题上变得能与单纯形法竞争。

::: check chk:ipm-primal-dual
对于从$x = s = e$和$y = 0$出发的“最小化$x_1 + 2 x_2$，满足$x_1 + x_2 = 1$、$x \ge 0$”，计算$r_p$、$r_d$和仿射步。证明完整的仿射步恰好落在解上，并求出$\sigma$。那么@alg:ipm-primal-dual的第7步会做什么？
:::
