---
title: 练习
---

::: exercise exr:hgr-which-hyperbolic {level=1}
哪些矩阵是双曲矩阵？对于每一个双曲矩阵，给出$E^s$和$E^u$。
$$ \begin{pmatrix} 2 & 0 \\ 0 & \frac13 \end{pmatrix}, \quad \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \quad \begin{pmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{pmatrix} . $$
:::

::: exercise exr:hgr-three-by-three {level=1}
求其稳定子空间和不稳定子空间。
$$ A = \begin{pmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & \frac12 \end{pmatrix} , $$
并描述$x = (1, 1, 1)$的轨道$A^k x$，当$k \to \infty$时及当$k \to -\infty$时。
:::

::: exercise exr:hgr-time-one-eigenvalues {level=1}
设$B$为实$2 \times 2$矩阵。用$B$的特征值表示$e^B$的特征值。证明$e^B$是双曲的，当且仅当$B$没有位于虚轴上的特征值。找出一个矩阵$B$，其特征值不在虚轴上，但$e^B$有一对复特征值。
:::

::: exercise exr:hgr-henon-fixed {level=1}
设$H(x, y) = (1 - a x^2 + y, \, 0.3 x)$，其中$a = 0.3$。精确求出$H$的两个不动点，计算$DH$在每个不动点处的特征值，并判断每个点是汇、源还是鞍点。对哪些$a$，$H$根本没有不动点？
:::

::: exercise exr:hgr-classify {level=2}
设 $\lambda, \mu$ 为实数，且满足 $|\lambda|, |\mu| \notin \{ 0, 1 \}$。证明映射 $x \mapsto \lambda x$ 和 $x \mapsto \mu x$ 对 $\mathbb{R}$ 是拓扑共轭的，当且仅当 $\lambda$ 和 $\mu$ 同号，且要么都满足 $|\lambda|, |\mu| < 1$，要么都满足 $|\lambda|, |\mu| > 1$。（提示：尝试 $h(x) = \operatorname{sign}(x) |x|^\alpha$，并注意 $\mathbb{R}$ 上的同胚是单调的。）
:::

::: exercise exr:hgr-adapted-two {level=2}
设矩阵$A$的行向量为$(0, 1)$和$(-\frac12, 1)$。

1. 证明$A$是收缩映射，且其欧几里得算子范数大于$1$。
2. 证明$\lVert (x, y) \rVert = \sqrt{x^2 + (2y - x)^2}$对所有$z$满足$\lVert A z \rVert = \lVert z \rVert / \sqrt 2$。
3. 用一个特征向量的实部和虚部来说明这个范数的来源。
:::

::: exercise exr:hgr-planar-conjugacy {level=2}
证明平面中的线性映射$\operatorname{diag}(\frac12, 2)$和$\operatorname{diag}(\frac13, 5)$在拓扑上共轭，共轭形式为$h(x, y) = (h_1(x), h_2(y))$。$h$或$h^{-1}$在$0$处可微吗？
:::

::: exercise exr:hgr-power-conjugacy {level=2}
寻找一个从 $\mathbb{R}$ 到 $h(x/2) = h(x)/3$ 的同胚 $h$。证明 $h$ 在 $0$ 处可微，而在 $h^{-1}$ 处不可微。一个从 $k$ 到 $k(x/2) = k(x)/3$ 的同胚 $0$ 在 $k'(0) \ne 0$ 处可微吗？
:::

::: exercise exr:hgr-koenigs-second {level=2}
设 $f(x) = \lambda x + x^2$ 与 $0 < |\lambda| < 1$。求 Koening 函数 $\varphi(x) = x + a x^2 + b x^3 + O(x^4)$ 的系数 $a$ 和 $b$。验证 $\lambda = \frac12$ 给出 @sec:hgr-koenigs 的值 $4$ 和 $\frac{32}{3}$。
:::

::: exercise exr:hgr-cycle-multipliers {level=2}
在极坐标中设 $r' = r(1 - r^2)$, $\theta' = 1$。

1. 证明单位圆是周期轨道，并从截面$\theta = 0$上的庞加莱映射求出它的 Floquet 乘子。
2. 将答案与@eq:pbt-multiplier对照，通过计算圆上向量场的散度来验证。
3. 在柱坐标中添加方程$z' = c z$。对哪些$c$，$\mathbb{R}^3$中的周期轨是双曲的？何时它是鞍点？
:::

::: exercise exr:hgr-saddle-unstable {level=2}
设$p$是$C^1$映射在$\mathbb{R}^n$上的双曲不动点，且$E^u \ne \{ 0 \}$。利用@thm:hgr-hartman-grobman，证明$p$不稳定：存在$p$的邻域$N$，使得$p$的每个邻域都包含一个点，其正向轨道离开$N$。
:::

::: exercise exr:hgr-adapted-necessary {level=3}
1. 若一个范数对所有 $x$ 满足 $\lVert A x \rVert \le \lambda \lVert x \rVert$，则矩阵 $A$ 的每一个特征值的模不超过 $\lambda$。
2. 用一个若尔当块的例子说明，@thm:hgr-adapted-norm中的条件$\max(\rho_s, \rho_u) < \lambda$一般不能减弱为$\max(\rho_s, \rho_u) \le \lambda$。
3. 当$A$在$\mathbb{C}$上可对角化时，该条件可以减弱。
:::

::: exercise exr:hgr-continuous-dependence {level=3}
在@lem:hgr-unique的情形下，设$F = 0$，令$u_G$是扰动$G$的解，使得$k = I + u_G$满足$k \circ A = (A + G) \circ k$。证明：对两个利普希茨常数为$\delta$的扰动$G$和$G'$，$\lVert u_G - u_{G'} \rVert_\infty \le C \lVert G - G' \rVert_\infty$，其中$C = 1/(1 - \lambda - \delta)$。（提示：$u_G$是依赖于$G$的压缩映射的不动点。）
:::

::: exercise exr:hgr-resonant-family {level=3}
设 $\lambda > 1$ 和 $f(x, y) = (\lambda x, \, \lambda^2 y + x^2)$。

1. 证明在$0$附近不存在$C^2$微分同胚，把$f$共轭到$\operatorname{diag}(\lambda, \lambda^2)$。
2. 找出一个形如$h(x, y) = (x, y + c x^2 \log|x|)$的$C^1$共轭。
3. 证明满足$\mu \ne \lambda^2$的$f(x, y) = (\lambda x, \, \mu y + x^2)$可用一个多项式映射共轭到其线性部分。
:::

::: exercise exr:hgr-koenigs-repelling {level=3}
设$f$是$\mathbb{R}$中$0$附近的$C^2$映射，且$f(0) = 0$，$f'(0) = \lambda$，$|\lambda| > 1$。证明$f$在$0$附近有$C^2$逆映射$g$，且$\varphi(x) = \lim_{n \to \infty} \lambda^n g^n(x)$是$0$附近的$C^1$微分同胚，满足$\varphi \circ f = \lambda \varphi$。对$f(x) = 2x + x^2$，计算$\varphi$到二阶。
:::

::: exercise exr:hgr-compute-grid {level=2 compute=true}
取@fig:hgr-conjugacy-grid的鞍点$f(x, y) = (x/2, 3y) + 0.2 \, \chi(\lVert z \rVert_2) (y^2, x^2)$，使用@prop:hgr-cutoff中的截断$\chi$。

1. 用@alg:hgr-conjugacy计算$h(z)$，可以用软件包`linearize`或你自己的程序，在$-10 \le i, j \le 10$下的格点$(0.15 i, 0.15 j)$上计算，打印$h(f(z)) = A h(z)$截断到$n = 5$、$10$和$15$项时的最大误差。
2. 速率$|\lambda_u|^{-n} = 3^{-n}$和$|\lambda_s|^n = 2^{-n}$控制两个级数的尾部。为什么这个网格上的误差下降得更快，并在有限的$n$处就达到舍入误差水平？
3. 将$0.2$替换为$2$。这种方法仍然有效吗？估算$F$在两种情况下的利普希茨常数，并与@lem:hgr-unique证明所需的界$1 - \lambda = \frac12$进行比较。
:::

::: exercise exr:hgr-lean {level=2 lean=true}
设$A$为包含元素$2$和$\frac12$的对角矩阵，作为`Matrix (Fin 2) (Fin 2) ℝ`。在Lean中证明$\det A = 1$和$\operatorname{tr} A = \frac52$，使用`Matrix.det_fin_two_of`和`norm_num`。手动推导可知矩阵$A$的特征值为$2$和$\frac12$，是方程$\mu^2 - \frac52 \mu + 1$的根。
:::

::: exercise exr:hgr-hartman {level=4 source=hartman1960}
Hartman 的文章@hartman1960先证明了关于映射的定理，再推出关于流的版本。

1. 阅读他引理的陈述。他对线性映射的扰动作了什么假设？它与@lem:hgr-unique相比如何？
2. 将他的共轭构造与@eq:hgr-operator的收缩进行比较。每个论证中在哪里使用了扰动具有小的利普希茨常数这一条件？
3. 他如何从映射推导出流，与@thm:hgr-flows的证明进行比较。
:::

::: exercise exr:hgr-grobman {level=4 source=grobman1959}
格罗布曼的注记@grobman1959独立于哈特曼宣布了这一定理。

1. 利用该注记或 zbMATH 上的评论，陈述格罗布曼定理：系统的类别、特征值上的条件以及结论。
2. 证明他的假设蕴含@thm:hgr-flows中的假设，并由此推导出他的结论。
3. 本章关于流的定理是局部的。请举一个具有双曲平衡点且在整个空间上不与它的线性部分共轭的系统例子。
:::
