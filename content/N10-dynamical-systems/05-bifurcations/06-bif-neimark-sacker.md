---
title: Neimark-Sacker分岔
---

平面映射的不动点失去双曲性的第三种方式，是一对复乘子$\lambda, \bar\lambda$穿过单位圆。这相当于映射的Hopf分岔，但有一点不同：产生的是一个不变闭曲线，映射在它上面是圆周同胚，其轨道可以是周期的，也可以是稠密的。因此，分岔后的动力学由第6章的旋转数决定。

::: definition def:bif-neimark-sacker (Neimark-Sacker分岔)
设$f(x, \mu)$是$\mathbb{R}^2$的一族映射，有不动点$p(\mu)$，其乘子为$\rho(\mu) e^{\pm i\theta(\mu)}$，且$0 < \theta(\mu) < \pi$。如果$\rho(\mu_0) = 1$，且满足以下条件，就称该映射族在$\mu_0$处有**Neimark-Sacker分岔**：在$\mu_0$的一侧，存在围绕$p(\mu)$的不变闭曲线，当$\mu \to \mu_0$时它收缩到$p(\mu_0)$；而在另一侧，$p(\mu_0)$附近没有这样的闭曲线。
:::

## 正规形

取复坐标$z$，使线性部分为$z \mapsto \lambda z$。与@sec:bif-normal-forms中一样，第二个变量是$\bar z$，其乘子为$\bar\lambda$。设$\lambda_0 = e^{i\theta_0}$是$\mu_0$处的乘子。方程中关于$z$的单项式$z^p \bar z^q$在$\lambda_0 = \lambda_0^p \bar\lambda_0^q = \lambda_0^{p - q}$成立时是共振的，即$\lambda_0^{p - q - 1} = 1$成立时。对于$p = q + 1$，这总是成立，所以$z|z|^2$是共振的，与Hopf分岔一样。对其余次数为$2$和$3$的单项式，$p - q - 1$是$\pm 1$、$\pm 2$、$-3$、$-4$之一。因此，如果
$$ \lambda_0^k \ne 1 \qquad \text{for } k = 1, 2, 3, 4 , $$ {#eq:bif-strong-resonance}
它们都可以去掉，映射就变为
$$ z \mapsto \lambda(\mu) z + c_1(\mu) \, z|z|^2 + O(|z|^4) . $$ {#eq:bif-ns-normal}
排除的乘子$1$、$-1$、$e^{\pm 2\pi i/3}$、$\pm i$是**强共振**。在极坐标$z = re^{i\varphi}$下，正规形给出
$$ r \mapsto \rho(\mu) r + d(\mu) r^3 + O(r^4) , \qquad \varphi \mapsto \varphi + \theta(\mu) + O(r^2) , $$ {#eq:bif-ns-polar}
其中$d(\mu) = \operatorname{Re}(\bar\lambda c_1)/\rho(\mu)$在$\mu = 0$处等于$\operatorname{Re}(\bar\lambda_0 c_1)$。这来自$|\lambda z + c_1 z|z|^2| = |\lambda| r \, \big| 1 + (c_1/\lambda) r^2 \big|$。

::: theorem thm:bif-neimark-sacker (Neimark-Sacker分岔)
设$f(x, \mu)$是$\mathbb{R}^2$的一族$C^\infty$映射，满足$f(0, \mu) = 0$，其在$0$处的乘子为$\rho(\mu) e^{\pm i\theta(\mu)}$，其中$\rho(0) = 1$且$\rho'(0) \ne 0$。假设$\lambda_0 = e^{i\theta(0)}$满足@eq:bif-strong-resonance，且$d(0) \ne 0$在@eq:bif-ns-polar中。那么对于满足$\rho'(0)\mu/d(0) < 0$的小$\mu$，映射$f_\mu$在$0$附近有唯一的不变闭曲线。它包围$0$，与其距离为$\sqrt{|\mu|}$量级，并且在$d(0) < 0$时吸引邻近轨道、在$d(0) > 0$时排斥邻近轨道。对于另一符号的小$\mu \ne 0$，$0$附近不存在不变闭曲线。
:::

证明见[@kuznetsov2004, 第4.6和4.7节]；Neimark公布了这个结果[@neimark1959]，Sacker在由其学位论文整理成的一篇论文中证明了这个结果[@sacker1965]。这个思想在@eq:bif-ns-polar中就能看到。去掉项$O(r^4)$后，半径与角度无关，$r \mapsto \rho r + d r^3$有不动点$r^2 = (1 - \rho)/d$，当$\rho - 1$与$d$符号相反时它是正的。以这个半径为半径的圆是不变的，映射把它旋转$\theta(\mu) + O(r^2)$。项$O(r^4)$把$r$与$\varphi$耦合。证明的关键是说明这条闭曲线仍然存在，它是曲线空间$r = R(\varphi)$上一个压缩映射的不动点，其精神类似@sec:stm-graph-transform中的图变换。与Hopf分岔不同，这里没有借助庞加莱映射的简短证明：不同的点回到同一条射线所需的步数不同。

## 曲线上的运动

这个映射把不变曲线映到自身，且保持方向，所以它在第6章的意义下是圆周同胚，其旋转数为$\varrho_\mu$（@def:rotn-rotation-number）。在分岔附近，$\varrho_\mu$接近$\theta(0)/2\pi$或$1 - \theta(0)/2\pi$，取决于映射的转向。若$\varrho_\mu$是无理数，则$f_\mu$在曲线上没有周期点（@thm:rotn-rational）；若限制映射足够光滑，使Denjoy定理（@thm:rotn-denjoy）适用，则曲线上的每条轨道都在整条曲线上散布开。若$\varrho_\mu = p/q$，则曲线上有周期为$q$的轨道，通常一条吸引，一条鞍型，曲线上的其他轨道趋于吸引轨道。当$\mu$远离分岔时，旋转数会变化，并在$\mu$的一个区间内锁定在每个有理数值上。在两参数族中，这些区间填满像@def:rotn-tongue中的Arnold舌那样的区域。这些舌区从乘子的模$\rho$等于$1$的那条曲线上的点长出来，长出点是$\theta/2\pi = p/q$成立的地方。强共振@eq:bif-strong-resonance是满足$q \le 4$的舌区。它们在曲线附近太宽，所以定理给出的图景在那里不成立。

::: example ex:bif-delayed-logistic (延迟逻辑映射)
@kuznetsov2004的第4.7节分析了一个带延迟的种群模型：
$$ (x, y) \mapsto \big( y, \, \mu y (1 - x) \big) , $$
这就是逻辑映射，只是拥挤项取自上一代。对$\mu > 1$，它有不动点$(p, p)$，且$p = 1 - 1/\mu$，那里的雅可比矩阵为
$$ \begin{pmatrix} 0 & 1 \\ -\mu p & \mu(1 - p) \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ 1 - \mu & 1 \end{pmatrix} . $$
其特征多项式为 $\lambda^2 - \lambda + (\mu - 1)$。对于 $\mu > \frac54$，乘子为复数，具有 $|\lambda|^2 = \det = \mu - 1$。因此它们在 $\mu = 2$ 处穿过单位圆，具有 $\rho(\mu) = \sqrt{\mu - 1}$，$\rho'(2) = \frac12$ 和 $\lambda^2 - \lambda + 1 = 0$ 给出 $\lambda_0 = e^{\pm i\pi/3}$。由于 $\lambda_0^6 = 1$ 但 $\lambda_0^k \ne 1$ 对于 $k \le 4$，条件 @eq:bif-strong-resonance 成立。数值上，当 $\mu$ 略高于 $2$ 时，接近 $(p, p)$ 的轨道趋近于一个不变曲线，因此 $d(0) < 0$，分岔是超临界的（@fig:bif-neimark-sacker）。轨道绕 $(p, p)$ 顺时针旋转。每步顺时针方向的转角比例，接近 $\theta_0/2\pi = \frac16$ 在 $\mu = 2$ 处，为 $0.1648$ 在 $\mu = 2.02$ 处，为 $0.1618$ 在 $\mu = 2.05$ 处，为 $0.1561$ 在 $\mu = 2.1$ 处。在 @def:rotn-rotation-number 的逆时针约定下，旋转数为 $1$ 减去该比例。在 $2.18 \le \mu \le 2.2$ 处，该比例锁定在 $\frac17$，此时轨道趋于曲线上的一个吸引周期为 $7$ 的周期轨道。
:::

::: figure fig:bif-neimark-sacker {fig=n10-bif-neimark-sacker panels=3 width=1.0}
延迟逻辑斯蒂映射 $(x, y) \mapsto (y, \mu y(1 - x))$。(a) 当 $\mu = 1.95$ 时，靠近不动点 $(p, p)$（叉号）的点的轨道绕其旋转并趋近于它。(b) 当 $\mu = 2.1$ 时，靠近 $(p, p)$ 的点以及更远处的点（灰色）的轨道从内部和外部趋近于不变曲线（斜线）。(c) 曲线上运动的旋转数（每步顺时针转数）随 $\mu$ 变化：它从 $\frac16$ 开始减小，并在 $2.19$ 附近一个长度为 $\mu$ 的区间内保持为 $\frac17$。
:::

::: check chk:bif-neimark-sacker
1. 对于线性映射$z \mapsto (1 + \mu) e^{2\pi i/5} z$，当$\mu$经过$0$时会发生什么？是否存在不变的闭曲线？
2. 一族映射的乘子在$\pm i$处穿过单位圆。定理@thm:bif-neimark-sacker的哪个条件不满足？
3. 对于延迟逻辑斯蒂映射，在哪个$\mu$值处，$(p, p)$处的乘子变为复数？在$\mu = 2.1$时它们的模是多少？
:::
