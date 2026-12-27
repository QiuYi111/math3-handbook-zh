---
title: 解析族
---

::: definition def:krel-analytic-family ((A) 型解析族)
设$D \subset \mathbb{C}$为开连通集。闭算子族$T(\beta)$（$\beta \in D$）称为 **（A）型解析族**：如果所有$T(\beta)$有相同的定义域$D_0$，且对每个$x \in D_0$，$\beta \mapsto T(\beta) x$在$D$上解析。如果$D$与$\mathbb{R}$相交，且对每个实$\beta \in D$，$T(\beta)$是自伴的，则该族是自伴的。
:::

设$A$为自伴算子，$B$为对称算子，且@eq:krel-relative。对$|\beta| a < 1$，$\lVert A u \rVert \le \lVert (A + \beta B) u \rVert + |\beta| (a \lVert A u \rVert + b \lVert u \rVert)$，所以$A$与$A + \beta B$的图范数等价，且$A + \beta B$在$D(A)$上是闭的。因此$A + \beta B$（$|\beta| < 1/a$）是（A）型解析族，由@thm:krel-kato-rellich知它是自伴的。

::: theorem thm:krel-rellich (Rellich 定理)
设$T(\beta)$是在$D$上的（A）型自伴解析族，设$\beta_0 \in D$为实数，$E_0$是$T(\beta_0)$的重数为$1$的孤立特征值，特征向量为$\psi_0$。则存在以$\beta_0$为心的圆盘$U$、一个$\varepsilon > 0$，以及解析函数$E \colon U \to \mathbb{C}$和$\psi \colon U \to \mathcal{H}$，满足$E(\beta_0) = E_0$，$\psi(\beta_0) = \psi_0$，$\psi(\beta) \ne 0$和$T(\beta) \psi(\beta) = E(\beta) \psi(\beta)$。对$\beta \in U$，$E(\beta)$是满足$|z - E_0| < \varepsilon$的$\sigma(T(\beta))$中唯一的点$z$。当$\beta$为实数时，它是实数，且重数为$1$。
:::

::: proof
*预解式.* 固定$z_0 \in \rho(T(\beta_0))$，记$R_0(z) = (z - T(\beta_0))^{-1}$。对每个$\beta$，$T(\beta) R_0(z_0)$是闭的，且在$\mathcal{H}$上处处有定义，所以由闭图像定理（@thm:omap-closed-graph），它有界。每个$\beta \mapsto F(\beta) y = T(\beta) R_0(z_0) y$解析，因此在$D$中的闭圆盘上有界；由 Banach–Steinhaus 定理（@thm:omap-banach-steinhaus），$\lVert F(\beta) \rVert$也有界。柯西公式$F(\beta) y = \frac{1}{2\pi i} \oint F(\zeta) y \, \frac{d\zeta}{\zeta - \beta}$对每个$y$成立，结合这个界可得$F$的差商在范数下收敛，所以$F$按范数解析。设$\Gamma$为圆$|z - E_0| = \varepsilon$，$\varepsilon$取得足够小，使$E_0$是$\sigma(T(\beta_0))$在闭圆盘内的唯一点。对$z \in \Gamma$，令
$$ K(\beta, z) = \big( F(\beta) - F(\beta_0) \big) \big( I + (z_0 - z) R_0(z) \big) = \big( T(\beta) - T(\beta_0) \big) R_0(z) . $$
它在$\beta$处解析，在$z$和$K(\beta_0, z) = 0$处连续，因此在以$\beta_0$为中心的盘$U$内，对$z \in \Gamma$和$\beta$有$\lVert K(\beta, z) \rVert \le \frac12$。在$D_0$上，$z - T(\beta) = (I - K(\beta, z)) (z - T(\beta_0))$，所以$\Gamma \subset \rho(T(\beta))$。
$$ R(\beta, z) = R_0(z) \big( I - K(\beta, z) \big)^{-1} , $$
在$\beta$处按范数是解析的，由Neumann级数可知，并在$z$处连续。

*特征值。* Riesz 投影$P(\beta) = \frac{1}{2\pi i} \oint_\Gamma R(\beta, z) \, dz$关于$\beta$解析，由@prop:krel-riesz-projection可知$P(\beta_0)$是到$\mathbb{C} \psi_0$上的投影。把$U$缩小之后，$\lVert P(\beta) - P(\beta_0) \rVert < 1$，而@thm:krel-stability的证明中的论证给出$\dim \operatorname{ran} P(\beta) = 1$。令$\psi(\beta) = P(\beta) \psi_0$。它解析，$\psi(\beta_0) = \psi_0$，并且在较小的$U$上$\psi(\beta) \ne 0$。由@prop:krel-riesz-projection的第 1 和第 2 部分，$\operatorname{ran} P(\beta) = \mathbb{C} \psi(\beta)$落在$D_0$中，在$T(\beta)$下不变，并且$\Gamma$内$\sigma(T(\beta))$是$T(\beta)$在其上的唯一特征值$E(\beta)$。如同@prop:krel-riesz-projection的第 1 部分，$T(\beta) P(\beta) = \frac{1}{2\pi i} \oint_\Gamma z R(\beta, z) \, dz$解析，所以
$$ E(\beta) = \frac{\langle \psi_0, T(\beta) P(\beta) \psi_0 \rangle}{\langle \psi_0, P(\beta) \psi_0 \rangle} $$
是解析的。分母在更小的$U$上不为$0$，因为它趋于$\lVert \psi_0 \rVert^2$。对实数$\beta$，$T(\beta)$是自伴的，因此$E(\beta)$是实数；由第3部分，$P(\beta)$是到$\ker(T(\beta) - E(\beta))$上的投影，所以重数为$1$。
:::

该证明还表明$T(\beta_0) P(\beta) = \frac{1}{2\pi i} \oint_\Gamma (z R_0(z) - I) (I - K(\beta, z))^{-1} \, dz$按范数解析，因为$T(\beta_0) R_0(z) = z R_0(z) - I$。所以$T(\beta_0) \psi(\beta) = T(\beta_0) P(\beta) \psi_0$是解析的，且$\psi$作为到$D_0$的映射，赋予$T(\beta_0)$的图范数后是解析的。

## 瑞利-薛定谔级数

设$H_0$是自伴算子，且具有紧预解式。由@thm:spub-compact-resolvent，它有特征向量标准正交基$\psi_k$，$k \ge 0$，对应特征值为$\lambda_k$。设$\lambda_0$是单重的，设$B$是对称的，且关于$H_0$有界。则$H_0 + \beta B$的特征值在$\lambda_0$附近的泰勒级数$E(\beta) = \sum_{j \ge 0} E_j \beta^j$就是**瑞利-薛定谔级数**。

::: proposition prop:krel-rayleigh-schrodinger (前两项)
在此设定下，$H_0 + \beta B$的特征值$E(\beta)$在$\beta = 0$附近解析，且$E(0) = \lambda_0$，并
$$ E_1 = \langle \psi_0, B \psi_0 \rangle , \qquad E_2 = - \sum_{k \ge 1} \frac{|\langle \psi_k, B \psi_0 \rangle|^2}{\lambda_k - \lambda_0} . $$ {#eq:krel-second-order}
:::

::: proof
把@thm:krel-rellich应用于族$H_0 + \beta B$，可知$E$与$\psi$在$0$附近解析。由于$\langle \psi_0, \psi(0) \rangle = 1$，$\varphi(\beta) = \psi(\beta) / \langle \psi_0, \psi(\beta) \rangle$在$0$附近解析，且$\langle \psi_0, \varphi(\beta) \rangle = 1$。它是以图范数映入$D(H_0)$的解析函数，且$B$在该空间上有界，因此$B \varphi(\beta)$是解析的，其泰勒系数由$B$作用于$\varphi$的泰勒系数得到。记$\varphi(\beta) = \psi_0 + \beta \varphi_1 + O(\beta^2)$，其中$\langle \psi_0, \varphi_1 \rangle = 0$。将$(H_0 + \beta B) \varphi = E \varphi$与$\psi_k$取内积，并利用$\langle \psi_k, H_0 \varphi \rangle = \lambda_k \langle \psi_k, \varphi \rangle$：
$$ (E(\beta) - \lambda_k) \langle \psi_k, \varphi(\beta) \rangle = \beta \langle \psi_k, B \varphi(\beta) \rangle . $$
对于$k = 0$这是$E(\beta) - \lambda_0 = \beta \langle \psi_0, B \varphi(\beta) \rangle$，$\beta$和$\beta^2$阶的项给出$E_1 = \langle \psi_0, B \psi_0 \rangle$和$E_2 = \langle \psi_0, B \varphi_1 \rangle = \langle B \psi_0, \varphi_1 \rangle$。对于$k \ge 1$，$\beta$阶的项给出$(\lambda_0 - \lambda_k) \langle \psi_k, \varphi_1 \rangle = \langle \psi_k, B \psi_0 \rangle$，所以
$$ \varphi_1 = - \sum_{k \ge 1} \frac{\langle \psi_k, B \psi_0 \rangle}{\lambda_k - \lambda_0} \, \psi_k , $$
并且 $\langle B \psi_0, \varphi_1 \rangle$ 是 @eq:krel-second-order。
:::

对于基态 $\lambda_k > \lambda_0$，因此 $E_2 \le 0$。

::: proposition prop:krel-hellmann-feynman (Hellmann-Feynman 定理)
设$A$和$B$如@thm:krel-kato-rellich所述，设$E(\beta)$和$\psi(\beta)$如@thm:krel-rellich所述，针对族$A + \beta B$。则对实数$\beta \in U$，
$$ E'(\beta) = \frac{\langle \psi(\beta), B \psi(\beta) \rangle}{\lVert \psi(\beta) \rVert^2} . $$
:::

这就是**Hellmann-Feynman定理**；@exr:krel-hellmann-feynman给出了证明。

## 交叉与回避交叉

::: example ex:krel-crossing (交叉与回避交叉)
设 $\gamma \ge 0$ 和
$$ T(\beta) = \begin{pmatrix} \beta & \gamma \\ \gamma & -\beta \end{pmatrix} \quad \text{on } \mathbb{C}^2 , \qquad \text{with the eigenvalues } \pm \sqrt{\beta^2 + \gamma^2} . $$
对于$\gamma = 0$，特征值$\beta$和$-\beta$是解析的，并在$\beta = 0$处相交，此时特征值$0$的重数为$2$。@thm:krel-rellich在那里不适用，但分支是解析的。对于$\gamma > 0$，特征值在$\mathbb{R}$上从不相遇：在$\beta = 0$处的间隙为$2\gamma$，这是一个回避交叉（@fig:krel-crossing）。但$\sqrt{\beta^2 + \gamma^2}$在$\beta = \pm i\gamma$处有分支点，两个特征值在那里相遇，因此它在$0$处的泰勒级数收敛半径为$\gamma$。间隙小，收敛圆盘就小。
:::

::: figure fig:krel-crossing {fig=n12-krel-crossing width=0.95}
@ex:krel-crossing的特征值随实数$\beta$的变化。(a) 当$\gamma = 0$时，直线$\pm\beta$在$\beta = 0$处相交。(b) 当$\gamma = 0.3$时，曲线$\pm\sqrt{\beta^2 + \gamma^2}$在$\beta = 0$处保持间隙$2\gamma$；虚线是 (a) 中的曲线。
:::

::: check chk:krel-analytic
1. 设$T(\beta) = \operatorname{diag}(0, 1) + \beta \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$。由@eq:krel-second-order求$0$附近特征值的$E_1$和$E_2$，并与精确特征值$\frac12 (1 - \sqrt{1 + 4\beta^2})$比较。
2. 对于含参数$\gamma > 0$的@ex:krel-crossing族，实数$\beta$超过什么值时，$\sqrt{\beta^2 + \gamma^2}$在$0$处的级数发散？
:::
