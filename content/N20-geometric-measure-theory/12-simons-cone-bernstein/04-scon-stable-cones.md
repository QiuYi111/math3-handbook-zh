---
title: 稳定的锥在低维情况下是平坦的。
---

现在，稳定性不等式与西蒙斯恒等式相结合。我们用$\varphi = \lvert A \rvert \rho$检验锥体的稳定性，其中$\rho$是我们稍后选取的截断函数。

::: proposition prop:scon-cone-inequality (以曲率为检验函数的稳定性) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
设$M \subset \mathbb{R}^n \setminus \{0\}$是稳定的极小超曲面，对所有$\lambda > 0$有$\lambda M = M$。则对$M$中每个紧支集的利普希茨函数$\rho$，

$$ 2 \int_M \frac{\lvert A \rvert^2 \rho^2}{r^2} \le \int_M \lvert A \rvert^2 \, \lvert \nabla \rho \rvert^2 . $$ {#eq:scon-cone-inequality}
:::

::: proof
函数$\lvert A \rvert$在$A = 0$处不必可导。因此我们取$h = \sqrt{\lvert A \rvert^2 + \delta}$与$\delta > 0$的组合，这是一个$C^\infty$类函数，并用$\varphi = h \rho$进行检验。然后

$$ \lvert \nabla \varphi \rvert^2 = \lvert \nabla h \rvert^2 \rho^2 + \frac12 \nabla h^2 \cdot \nabla \rho^2 + h^2 \lvert \nabla \rho \rvert^2 . $$

分部积分并用@thm:scon-simons-identity，其中$h^2 = \lvert A \rvert^2 + \delta$，得到

$$ \frac12 \int_M \nabla h^2 \cdot \nabla \rho^2 = - \frac12 \int_M \rho^2 \, \Delta \lvert A \rvert^2 = - \int_M \rho^2 \bigl( \lvert \nabla A \rvert^2 - \lvert A \rvert^4 \bigr) . $$

我们将此式代入$\int \lvert A \rvert^2 h^2 \rho^2 \le \int \lvert \nabla \varphi \rvert^2$。由于$\lvert A \rvert^2 h^2 \ge \lvert A \rvert^4$，四阶项消失：

$$ \int_M \bigl( \lvert \nabla A \rvert^2 - \lvert \nabla h \rvert^2 \bigr) \rho^2 \le \int_M h^2 \lvert \nabla \rho \rvert^2 . $$ {#eq:scon-difference}

现在$\lvert \nabla h \rvert^2 = \frac{1}{4 h^2} \bigl\lvert \nabla \lvert A \rvert^2 \bigr\rvert^2$。由@lem:scon-cone-gradient可知，它至多为$\frac{\lvert A \rvert^2}{h^2} \lvert \nabla A \rvert^2 - \frac{2 \lvert A \rvert^4}{h^2 r^2}$。由于$\lvert A \rvert^2 \le h^2$，式子@eq:scon-difference中的括号至少为$\frac{2 \lvert A \rvert^4}{h^2 r^2}$。令$\delta \to 0$。左边$\frac{\lvert A \rvert^4}{h^2}$增大到$\lvert A \rvert^2$，右边$h^2$在$\rho$的紧支撑上减小到$\lvert A \rvert^2$。
:::

两边的曲率相同，因此只需考虑函数$\rho$。它的最佳尺度是$r$的幂。

::: theorem thm:scon-stable-cones (西蒙斯) {lean="none: Mathlib has no second fundamental form of a hypersurface"}
设$3 \le n \le 7$，设$\Sigma$是$S^{n-1}$中一个非空、无边界的紧致超曲面，且设$M = \{ r \sigma : r > 0, \sigma \in \Sigma \}$。若$M$是稳定的极小超曲面，则$M = P \setminus \{0\}$对过$0$的超平面$P$成立。
:::

::: proof
*曲率为零。* 我们有$\lvert A \rvert^2 = r^{-2} \alpha(\sigma)$，其中$\alpha \ge 0$是$\Sigma$上的连续函数。假设$\alpha_0 = \int_\Sigma \alpha > 0$。令$\psi \in C_c^1(\mathbb{R})$，并

$$ \rho = r^{(5-n)/2} \, \psi(\log r) . $$

以$s = \log r$代入，@eq:scon-cone-inequality式左边为$2 \alpha_0 \int \rho^2 r^{n-6} \, dr = 2 \alpha_0 \int \psi^2 \, ds$。右边为$\rho' = r^{(3-n)/2} \bigl( \psi' + \frac{5-n}{2} \psi \bigr)$，交叉项$\int \psi \psi' \, ds$为$0$。除以$\alpha_0$后

$$ 2 \int_{\mathbb{R}} \psi^2 \, ds \le \int_{\mathbb{R}} \psi'^2 + \Bigl( \frac{n-5}{2} \Bigr)^2 \psi^2 \, ds . $$ {#eq:scon-one-variable}

将$\psi(s)$替换为$\psi(s/L)$，除以$L$，并令$L \to \infty$。含$\psi'$的项趋于$0$，所以$2 \le \bigl( \frac{n-5}{2} \bigr)^2$。这就是$(n - 5)^2 \ge 8$。但由$3 \le n \le 7$得$\lvert n - 5 \rvert \le 2$，矛盾。因此$\alpha_0 = 0$，且在$M$上$A = 0$。

*圆锥是一个超平面。* 由于 $A = 0$，法向量 $\nu$ 在 $M$ 的每个连通分支 $M'$ 上是常数，记为 $\nu = a$。过 $x \in M'$ 的射线在 $x$ 处与 $M$ 相切，因此 $x \cdot a = 0$。故 $M'$ 包含于 $P \setminus \{0\}$，其中 $P$ 是超平面 $\{ x \cdot a = 0 \}$。集合 $M'$ 在 $P$ 中是开集，因为两者维数均为 $n - 1$。它在 $\mathbb{R}^n \setminus \{0\}$ 中是闭集，因为 $\Sigma$ 是紧致的。集合 $P \setminus \{0\}$ 是连通的，因为 $\dim P = n - 1 \ge 2$。所以 $M' = P \setminus \{0\}$。两个通过 $0$ 的不同超平面位于 $\mathbb{R}^n$ 中，且满足 $n \ge 3$，至少相交于一条直线，但不同的连通分支是不相交的。因此只有一个连通分支。
:::

该证明在$(n - 5)^2 < 8$成立时即可成立，即适用于

$$ 2.17 = 5 - 2\sqrt2 < n < 5 + 2\sqrt2 = 7.83 . $$ {#eq:scon-range}

这个数$5 + 2\sqrt2$与锥体上球面乘积的检验（@ex:scon-test）中的数相同。原因在于：在这些锥体上，@lem:scon-cone-gradient取等号，且$\lvert A \rvert$是$r^{-1}$的倍数。因此，定理中的检验函数$r^{(3-n)/2}$（带截断）是最优的。

::: remark rem:scon-two-powers (用两个幂代替截断)
另一种选择是：对$r \le 1$取$\rho = r^{a}$，对$r \ge 1$取$\rho = r^{b}$。积分$\int \rho^2 r^{n-6} \, dr$在$0$处收敛当且仅当$a > \frac{5-n}{2}$，在$\infty$处收敛当且仅当$b < \frac{5-n}{2}$。此时，在$0$和$\infty$附近作截断影响很小，而@eq:scon-cone-inequality给出

$$ (2 - a^2) \int_{\{ r < 1 \}} \frac{\lvert A \rvert^2 \rho^2}{r^2} + (2 - b^2) \int_{\{ r > 1 \}} \frac{\lvert A \rvert^2 \rho^2}{r^2} \le 0 . $$

所以，若$a^2 < 2$且$b^2 < 2$，则$A = 0$。两个指数都能选取，当且仅当$\frac{5-n}{2}$严格位于$-\sqrt2$和$\sqrt2$之间，见图@fig:scon-powers。
:::

::: figure fig:scon-powers {fig=n20-scon-powers width=0.85}
维数$n$与指数对的对应图。条带是平方小于$2$的指数组成的集合。直线是$\frac{5-n}{2}$。当整数$n$从$3$取到$7$时，直线位于条带内部，因此存在位于其上方的指数$a$和位于其下方的指数$b$。
:::

对于$n = 8$，论证不再适用，而且确实应当如此：以$S^3 \times S^3$为底的锥是稳定的（由@prop:scon-cone-stability），且它不是超平面。对于$n = 2$，定理因另一原因而失效。过$0$的一对直线满足$A = 0$，且由四条射线组成，它们在$0$之外互不相交。

::: check chk:scon-stable-cones
1. 证明@prop:scon-cone-inequality时，哪里用到了$M$是锥这一条件？
2. 要使证明在维数$8$中成立，@eq:scon-cone-inequality左边常数需要取什么值？
3. 设$n = 7$。给出用两个幂表示的检验函数的指数$a$和$b$。
:::
