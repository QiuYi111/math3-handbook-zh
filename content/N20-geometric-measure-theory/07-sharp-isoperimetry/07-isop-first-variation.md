---
title: 第一变分
---

一个球在其体积下具有最小周长。另一个问题是哪些集合是“临界”的：即在体积保持不变的情况下，微小变化不会导致周长发生一阶变化。我们通过一个场移动集合，并求其导数。

对于可逆矩阵$M$，设$\operatorname{cof} M = \det M \cdot M^{-T}$为余子式矩阵。若$M$将一个具有单位法向量$\nu$的平面小区域映射到另一个区域，则$|\operatorname{cof} M \, \nu|$是面积的缩放因子。

::: lemma lem:isop-image (图像的周长)
设 $P(E) < \infty$。设 $\Phi \colon \mathbb{R}^n \to \mathbb{R}^n$ 是一个 $C^1$ 微分同胚，且 $\det D\Phi > 0$ 在紧集外为恒等映射。则
$$ P(\Phi(E)) = \int_{\partial^*E} |\operatorname{cof} D\Phi \; \nu_E| \, d\mathcal{H}^{n-1} . $$ {#eq:isop-image}
:::

::: proof
设$Y \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$与$|Y| \le 1$，且设$Z = \det D\Phi \, (D\Phi)^{-1} (Y \circ \Phi)$。该场具有连续性且具有紧支集。设$\varphi \in C_c^1(\mathbb{R}^n)$和$\psi = \varphi \circ \Phi^{-1}$。则$\nabla \varphi = D\Phi^T \, (\nabla \psi) \circ \Phi$。因此由变量替换（@thm:cvar-change-of-variables）
$$ \int Z \cdot \nabla \varphi \, dx = \int \big( (Y \cdot \nabla \psi) \circ \Phi \big) \det D\Phi \, dx = \int Y \cdot \nabla \psi \, dy = - \int \psi \operatorname{div} Y \, dy = - \int \varphi \, d \, dx $$
以$d = (\operatorname{div} Y) \circ \Phi \, \det D\Phi$为出发点。取$\varphi = \rho_\varepsilon(x - \cdot)$。我们看到$\operatorname{div} (Z * \rho_\varepsilon) = d * \rho_\varepsilon$。对于$\varepsilon \to 0$，场$Z * \rho_\varepsilon$及其散度一致收敛于$Z$和$d$，且所有支撑集均包含在一个紧集内。因此，$Z * \rho_\varepsilon$的高斯-格林公式在极限情况下给出
$$ \int_{\Phi(E)} \operatorname{div} Y \, dy = \int_E d \, dx = \int_{\partial^*E} Z \cdot \nu_E \, d\mathcal{H}^{n-1} = \int_{\partial^*E} (Y \circ \Phi) \cdot (\operatorname{cof} D\Phi \; \nu_E) \, d\mathcal{H}^{n-1} . $$ {#eq:isop-moved-field}
左端在 $Y$ 上的上确界是 $P(\Phi(E))$。每一个满足 $|\eta| \le 1$ 的 $\eta \in C_c(\mathbb{R}^n; \mathbb{R}^n)$ 都是这类场 $Y \circ \Phi$ 的一致极限：对 $\eta \circ \Phi^{-1}$ 进行平滑处理。因此，由 @eq:hcov-variation-sup 可知，右端的上确界是向量测度 $(\operatorname{cof} D\Phi \; \nu_E) \, \mathcal{H}^{n-1} \llcorner \partial^*E$ 的总变差。这就是 @eq:isop-image 的右边。
:::

对于$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$设$\Phi_t(x) = x + t X(x)$。若$|t| \sup \lVert DX \rVert < 1$，则$x \mapsto y - t X(x)$对每个$y$都是压缩映射。所以$\Phi_t$是双射，并满足@lem:isop-image的条件。

::: theorem thm:isop-first-variation (周长的首变分)
设$P(E) < \infty$和$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$，并在$\partial^*E$上写出$\operatorname{div}_E X = \operatorname{div} X - \nu_E \cdot DX \, \nu_E$。则
$$ \frac{d}{dt} P(\Phi_t(E)) \Big|_{t=0} = \int_{\partial^*E} \operatorname{div}_E X \, d\mathcal{H}^{n-1} . $$ {#eq:isop-first-variation}
如果 $|E| < \infty$，那么
$$ \frac{d}{dt} |\Phi_t(E)| \, \Big|_{t=0} = \int_{\partial^*E} X \cdot \nu_E \, d\mathcal{H}^{n-1} . $$ {#eq:isop-volume-variation}
:::

::: proof
对于矩阵$M$，有$\det(I + tM) = 1 + t \operatorname{tr} M + O(t^2)$和$(I + tM)^{-T} = I - t M^T + O(t^2)$，对$M$在有界集上一致成立。因此，取$M = DX$，
$$ |\operatorname{cof}(I + tM) \, \nu| = \big| \nu + t (\operatorname{tr} M \; \nu - M^T \nu) + O(t^2) \big| = 1 + t (\operatorname{tr} M - \nu \cdot M \nu) + O(t^2) . $$ {#eq:isop-cofactor}
测度$\mathcal{H}^{n-1}(\partial^*E) = P(E)$是有限的。积分并用@eq:isop-image。体积$|\Phi_t(E)| = \int_E \det(I + t DX)$的导数为$\int_E \operatorname{div} X$，而@cor:fper-gauss-green给出@eq:isop-volume-variation。
:::

数字$\operatorname{div}_E X$是*切向发散量*。它忽略了法向方向上的拉伸，因为这种拉伸不会改变面积。

设$0 < |E| < \infty$和$P(E) < \infty$。我们称$E$对等周问题为*关键*的，如果对所有$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$满足$\int_{\partial^*E} X \cdot \nu_E = 0$时都有$\int_{\partial^*E} \operatorname{div}_E X = 0$。

::: corollary cor:isop-critical (乘数)
设 $0 < |E| < \infty$ 和 $P(E) < \infty$。

1. 假设对满足$|\Phi(E)| = |E|$且$X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n)$、并使$|X| + \lVert DX \rVert$足够小的所有映射$\Phi = \mathrm{id} + X$，都有$P(E) \le P(\Phi(E))$。则$E$是临界集。
2. $E$是临界集，当且仅当存在数$\lambda$，使
$$ \int_{\partial^*E} \operatorname{div}_E X \, d\mathcal{H}^{n-1} = \lambda \int_{\partial^*E} X \cdot \nu_E \, d\mathcal{H}^{n-1} \qquad \text{for all } X \in C_c^1(\mathbb{R}^n; \mathbb{R}^n) . $$ {#eq:isop-critical}
3. 若临界集$E$有界，则$\lambda = \frac{(n-1) P(E)}{n |E|}$。
:::

::: proof
由@thm:isop-inequality得$P(E) > 0$。因此存在场$Y$，使$\int_{\partial^*E} Y \cdot \nu_E = 1$。

*第一部分.* 设 $\int_{\partial^*E} X \cdot \nu_E = 0$。图像 $E$ 在 $\mathrm{id} + sX + tY$ 作用下的体积 $F(s, t)$ 是关于 $s$ 和 $t$ 的多项式，且在 $0$ 附近满足 $\partial_s F = 0$ 和 $\partial_t F = 1$，在 $0$ 处成立。由 @thm:bder-implicit-function 知，存在一个 $C^1$ 函数 $t(s)$，满足 $t(0) = 0$、$t'(0) = 0$ 和 $F(s, t(s)) = |E|$。因此，$X_s = sX + t(s) Y$ 在 $C^1$ 规范下是 $sX + o(s)$ 的。图像在 $\mathrm{id} + X_s$ 作用下的周长在 $s = 0$ 处的导数为 $\int \operatorname{div}_E X$，由 @eq:isop-image 和 @eq:isop-cofactor 得出。该值在 $s = 0$ 处取得最小值，故导数为 $0$。

*第二部分.* 若$E$是临界集，则令$\lambda = \int_{\partial^*E} \operatorname{div}_E Y$，并对场$X - \big( \int_{\partial^*E} X \cdot \nu_E \big) Y$应用定义。反过来显然成立。

*第三部分.* 取$X(x) = x$，位于$E$的闭包附近。则$\operatorname{div}_E X = n - 1$，且$\int_{\partial^*E} x \cdot \nu_E = n |E|$。
:::

## 常平均曲率

设$E$有界且开，其边界为$C^2$类。则外法向有$C^1$扩张$N$到$\partial E$的邻域，且$|N| = 1$。由$|N|^2 = 1$得，对所有向量$w$有$N \cdot DN \, w = 0$。因此，在$\partial E$上有$\operatorname{div} N = \operatorname{div}_E N$。它是$\partial E$的主曲率之和。这里我们称之为$H$。对于半径为$r$的球，可取$N = \frac{x}{|x|}$，因此$H = \frac{n-1}{r}$。对满足$\eta \in C_c^1$的$X = \eta N$，含$\nabla \eta$的项相互抵消，且
$$ \operatorname{div}_E (\eta N) = \eta H + \nabla \eta \cdot N - (N \cdot N)(\nabla \eta \cdot N) = \eta H . $$ {#eq:isop-curvature}
若$E$是临界集，则对所有$\eta$有$\int_{\partial E} \eta (H - \lambda) = 0$。因此$H = \lambda$：*临界集的边界具有常平均曲率*。物理学家从肥皂泡知道这一点。泡内压强恒定，与薄膜张力平衡。

哪些集合是临界集？两个半径相等、闭包不相交的球的并集是临界集，其$\lambda = \frac{n-1}{r}$，但它的周长不是最小的。我们不加证明地陈述两个定理。

- *Alexandrov*：在$\mathbb{R}^n$中有界、连通的开集，若其边界连通、属于$C^2$类且具有常平均曲率，则它是一个球[@alexandrov1962]。
- Delgadino 和 Maggi：在体积有限且周长有限的集合中，临界集恰好是有限个两两不相交、半径相等的球的并[@delgadinomaggi2019]。这些球可以相切。

第二个定理完全不假设光滑性。因此，有限周长的集合足够一般，可以提出这个问题，而答案并不出人意料。

::: check chk:isop-first-variation
1. 求球$B(0, r)$以及球附近满足$X(x) = x$的场在@thm:isop-first-variation中的两个导数。
2. 平面上的环$\{1 < |x| < 2\}$是临界集吗？
3. 两个不相交的球的半径为$1$和$2$。给出一个场，说明它们的并集不是临界集。
:::
