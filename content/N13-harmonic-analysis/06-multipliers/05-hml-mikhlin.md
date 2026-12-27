---
title: 米赫林与霍尔曼德定理
---

在$\mathbb{R}^n$中，一个八度$2^j \le |\xi| < 2^{j+1}$是一层壳，而变差的类似物需要$m$的导数。需要多少阶？我们把$m$切成分片，每个八度一片。各片的核都必须可积，并且对所有八度用同一个界。若$|x|^k K \in L^2$且$k > \frac n2$，则由柯西-施瓦茨不等式，$K$在$\mathbb{R}^n$上于无穷远处可积。根据普朗歇尔定理，这要求$m$在$L^2$中的$k$阶导数。大于$\frac n2$的最小整数是$[\frac n2] + 1$。

::: theorem thm:hml-mikhlin (米赫林与霍尔曼德) {lean="none: new; Mathlib has no singular integrals"}
设$k = [\frac n2] + 1$，设$m$在$\mathbb{R}^n \setminus \{0\}$上有不超过$k$阶的连续导数，并设$A \ge 0$。假设$|m| \le A$且
$$ \sup_{R > 0} \, R^{2|\beta| - n} \int_{R < |\xi| < 2R} |\partial^\beta m(\xi)|^2 \, d\xi \le A^2 \qquad (1 \le |\beta| \le k) . $$ {#eq:hml-octave-condition}
那么对$1 < p < \infty$，有$m \in \mathcal{M}_p(\mathbb{R}^n)$，其中$\lVert m \rVert_{\mathcal{M}_p} \le C_n \max(p, p') A$。对$f \in L^1 \cap L^2$和$\alpha > 0$，有$|\{|T_m f| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1$。常数$C_n$只依赖于$n$。特别地，换成另一个$C_n$时这些界仍成立，只要
$$ |\partial^\beta m(\xi)| \le A \, |\xi|^{-|\beta|} \qquad (\xi \ne 0, \; |\beta| \le k) . $$ {#eq:hml-mikhlin}
:::

这是**米赫林乘子定理**。米赫林于1956年证明了一个具有这种形式条件的定理[@mikhlin1956]。霍尔曼德1960年的版本中，阶数为$[\frac n2] + 1$，每倍频段的均方取而代之了上确界[@hormander1960]。壳$R < |\xi| < 2R$的测度大小为$R^n$，因此@eq:hml-mikhlin蕴含@eq:hml-octave-condition，其中$A$被$C_n A$所替代。若将$m(\xi)$替换为$m(t\xi)$，这两个条件均不变。

证明的思路是说明$T_m$的核满足霍尔曼德条件@eq:hcz-hormander。$m$本身的核只是一个分布。所以我们把$m$切成若干光滑块$m_j$，每个倍频段一块，并估计每个核$K_j$在$L^1$中的范数。

::: proof
设$\hat\psi$是@eq:hlp-cutoff的函数。它光滑，在$\frac12 \le |\xi| \le 2$之外为$0$，取值在$[0, 1]$内，且由@eq:hlp-telescope可得$\sum_{j \in \mathbb{Z}} \hat\psi(2^{-j} \xi) = 1$对$\xi \ne 0$成立。设$m_j(\xi) = m(\xi) \, \hat\psi(2^{-j} \xi)$，并设$K_j$是$m_j$的逆变换。

*步骤1：$L^2$中的导数。* 由乘积法则，$\partial^\beta m_j$是形如$\partial^\gamma m(\xi) \; 2^{-j|\beta - \gamma|} (\partial^{\beta - \gamma} \hat\psi)(2^{-j}\xi)$的项（其中$\gamma \le \beta$）乘常数后之和。$m_j$的支集被两个@eq:hml-octave-condition的壳层的闭包覆盖，对应$R = 2^{j-1}$和$R = 2^j$。对于$\gamma \ne 0$，$\partial^\gamma m$在这两个壳层上的$L^2$范数至多为$C A \, 2^{j(n/2 - |\gamma|)}$。对于$\gamma = 0$，这由$|m| \le A$得出。因此
$$ \lVert \partial^\beta m_j \rVert_2 \le C A \, 2^{j(n/2 - |\beta|)} \qquad (|\beta| \le k) . $$ {#eq:hml-pieces}
这里，$m$的所有导数都只通过各倍频段上的积分进入。

*步骤2：$L^1$中的核。* 函数$m_j$有紧支集，且有到$k$阶的连续导数。所以$\partial^\beta m_j$是$(-2\pi i x)^\beta K_j$的变换。因为$|x|^{2k} \le C \sum_{|\beta| = k} |x^\beta|^2$，由普朗歇尔定理和@eq:hml-pieces（对$|\beta| = k$和$\beta = 0$成立）可得
$$ \int |x|^{2k} |K_j|^2 \, dx \le C A^2 \, 2^{j(n - 2k)} , \qquad \int |K_j|^2 \, dx \le C A^2 \, 2^{jn} . $$ {#eq:hml-kernel-l2}
我们有 $2k > n$，所以 $\int_{|x| > r} |x|^{-2k} dx = C r^{n - 2k}$（@prop:cvar-power-integrable）。由柯西-施瓦茨不等式
$$ \int_{|x| > r} |K_j| \, dx \le C r^{\frac n2 - k} \cdot A \, 2^{j(\frac n2 - k)} = C A \, (2^j r)^{\frac n2 - k} \qquad (r > 0) . $$ {#eq:hml-kernel-tail}
$|x| \le 2^{-j}$的积分至多为$C 2^{-jn/2} \lVert K_j \rVert_2 \le CA$。由$r = 2^{-j}$可得$\lVert K_j \rVert_1 \le CA$。

$\partial_l K_j$的变换是$2\pi i \xi_l m_j$。在$m_j$的支集上有$|\xi_l| \le 2^{j+1}$，所以同样的步骤可得多一个因子$2^j$。因此$\lVert \nabla K_j \rVert_1 \le C A \, 2^j$。

*步骤3：霍尔曼德条件。* 设 $J \ge 1$, $m^J = \sum_{|j| \le J} m_j$ 和 $K^J = \sum_{|j| \le J} K_j$。则 $|m^J| \le |m| \le A$。对于 $y \ne 0$ 我们断言
$$ \int_{|x| > 2|y|} |K^J(x - y) - K^J(x)| \, dx \le C A , $$ {#eq:hml-hormander}
其中$C$与$J$和$y$无关。对每个$j$，有两个界。若$|x| > 2|y|$，则$|x - y| > |y|$，所以由@eq:hml-kernel-tail，$|K_j(x - y) - K_j(x)|$的积分至多为$CA (2^j |y|)^{\frac n2 - k}$。因为$K_j(x - y) - K_j(x) = -\int_0^1 y \cdot \nabla K_j(x - sy) \, ds$，该积分也至多为$|y| \, \lVert \nabla K_j \rVert_1 \le CA \, 2^j |y|$。我们对$2^j |y| \le 1$用第二个界，对$2^j |y| > 1$用第一个界。因为$\frac n2 - k \le -\frac12$，关于$j$的两个求和都被几何级数控制，从而@eq:hml-hormander成立。

*步骤4：这些界。* 因为$K^J \in L^1 \cap L^2$，我们有$T_{m^J} f = f * K^J$对$f \in L^2$成立，核为$K^J(x - y)$，在$L^2$上的界为$A$。平移之后，@eq:hml-hormander就是条件@eq:hcz-hormander。转置核$K^J(y - x)$属于符号$m^J(-\xi)$，该符号满足同样的假设。所以@thm:hcz-weak对$m^J$给出两个结论，常数与$J$无关。最后，$m^J \to m$对$\xi \ne 0$成立。规则5给出$\lVert m \rVert_{\mathcal{M}_p} \le C_n \max(p, p') A$。对于弱型界，设$f \in L^1 \cap L^2$。则$T_{m^J} f \to T_m f$在$L^2$中成立，并且对某个子列几乎处处成立。所以$\{|T_m f| > \alpha\}$的指示函数不超过$\{|T_{m^J} f| > \alpha\}$的指示函数的下极限，由法图引理得到该界。
:::

阶数$|\beta| \le k$只通过@eq:hml-pieces起作用，而$2k > n$出现两次：一次在$|x|^{-2k}$的积分中，一次在满足$2^j |y| > 1$的各倍频段求和中。对于$n = 1$，我们有$k = 1$。导数的个数不能少于$\frac n2$，正如@exr:hml-sharp所示。对于$n = 1$，条件@eq:hml-line-condition就是@eq:hml-mikhlin。

::: example ex:hml-mikhlin (齐次符号与虚数幂)
1. 设$m$在$\mathbb{R}^n \setminus \{0\}$上光滑，且满足$m(t\xi) = m(\xi)$对$t > 0$成立。则$\partial^\beta m(t\xi) = t^{-|\beta|} \partial^\beta m(\xi)$成立。因此@eq:hml-mikhlin成立，其中$A$是$|\partial^\beta m|$在单位球面上的最大值。例子是Riesz变换的符号$-i \xi_j / |\xi|$和$\xi_i \xi_j / |\xi|^2$。无需给出核的显式公式。
2. 设 $m(\xi) = |\xi|^{is}$ 与 $s \in \mathbb{R}$。由归纳法得 $\partial^\beta m = |\xi|^{is - 2|\beta|} P_\beta(s, \xi)$，其中 $P_\beta$ 是关于 $\xi$ 的次数为 $|\beta|$ 的齐次多项式，其系数是关于 $s$ 的次数不超过 $|\beta|$ 的多项式。因此 @eq:hml-mikhlin 成立于 $A = C (1 + |s|)^k$，且
$$ \lVert \, |\xi|^{is} \rVert_{\mathcal{M}_p} \le C_n \max(p, p') (1 + |s|)^{[n/2] + 1} . $$ {#eq:hml-imaginary}
该算子写作$(-\Delta)^{is/2}$，差一个模长为$1$的因子$(2\pi)^{is}$。它在$L^2$上的范数是$1$，对所有$s$成立。@exr:hml-imaginary给出了证明，并在$p$接近$2$时给出$1 + |s|$的更低次幂。
:::

::: pitfall
该条件必须在$0$附近和无穷远处用同一个常数成立。符号$\frac{\xi_1}{1 + |\xi|^2}$光滑，且满足该条件。光滑符号$e^{i\xi_1}$不满足：当$|\xi| \to \infty$时，它的导数不衰减。它是范数为$1$的乘子，对所有$p$成立，因为$T_m$是平移，但该定理看不出这一点。
:::

::: check chk:hml-mikhlin
1. @thm:hml-mikhlin在维度$1$、$2$、$3$和$4$中需要多少阶导数？
2. 检查$m(\xi) = \frac{|\xi|^2}{1 + |\xi|^2}$和$|\beta| = 1$是否满足条件@eq:hml-mikhlin。
3. 若在偶数$n$时用$k = \frac n2$，证明会在哪里失效？
:::
