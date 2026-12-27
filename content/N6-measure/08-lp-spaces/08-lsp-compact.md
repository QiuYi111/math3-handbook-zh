---
title: $L^p$的紧集
---

在$\mathbb{R}^n$中，一个集合是紧集当且仅当它闭且有界。在$L^p$中这不再成立，两个例子展示了它失效的两种方式。$\mathbb{R}$上的“小凸包”$\mathbf{1}_{[k, k + 1]}$范数为$1$，但任意两个这样的凸包之间的距离为$2^{1/p}$，所以没有子列是柯西序列。它们的质量逃向无穷远。函数$w_k(x) = \sin(2 \pi k x)$在$[0, 1]$上取值，在$0$处取零，它们都留在$[0, 1]$中。但$j \ne k$时$\langle w_j, w_k \rangle = 0$，所以$\lVert w_j - w_k \rVert_2^2 = \lVert w_j \rVert_2^2 + \lVert w_k \rVert_2^2 = 1$，同样没有收敛的子列。它们的振荡越来越快。

## 一致条件

一个小平移使每个函数在$L^p$（@prop:lsp-translation）中的变化很小。对$w_k$来说，这并非一致地小。@fig:lsp-translates画出了$\lVert \tau_h w_k - w_k \rVert_1$关于$h$的图。

::: figure fig:lsp-translates {fig=n6-lsp-translates width=0.85}
距离$\lVert \tau_h w_k - w_k \rVert_1$关于$h \in [0, \frac12]$的图像，其中$w_k(x) = \sin(2 \pi k x)$定义在$[0, 1]$上，且$k = 1, 2, 4$。每条曲线从$0$出发，在$h = \frac{1}{2k}$处达到$\frac{4}{\pi} \approx 1.27$。这个峰值随着$k$增大而向$h = 0$移动。因此当$|h| < \delta$时，没有一个统一的$\delta$能使距离对所有$k$都变小。
:::

::: theorem thm:lsp-kolmogorov-riesz (Kolmogorov-Riesz 定理)
设$1 \le p < \infty$且$\mathcal{F} \subseteq L^p(\mathbb{R}^n)$。则$\mathcal{F}$全有界，即其闭包是紧集，当且仅当

1. $\mathcal{F}$有界：$\sup_{f \in \mathcal{F}} \lVert f \rVert_p < \infty$；
2. 平移是一致接近的：$\sup_{f \in \mathcal{F}} \lVert \tau_h f - f \rVert_p \to 0$，当$h \to 0$；
3. 尾部是一致小的：$\sup_{f \in \mathcal{F}} \int_{|x| > R} |f|^p \to 0$，当$R \to \infty$。
:::

这是**柯尔莫哥洛夫-里斯定理**。两个结论形式一致，由@cor:cpt-closed-totally-bounded可知，因为$L^p$是完备的。函数$w_k$破坏条件3，而 bumps 破坏条件2。我们证明三个条件是充分的。@exr:lsp-kr-converse证明了它们是必要的。

::: proof
设$\delta > 0$，并设$C = \sup_{f \in \mathcal{F}} \lVert f \rVert_p$。根据条件3选取$R$，使得对所有$f \in \mathcal{F}$有$\int_{|x| > R} |f|^p < \delta^p$，并令$K$为闭球$|x| \le R$。根据条件2选取$\varepsilon > 0$，使得对所有$|h| \le \varepsilon$和$f \in \mathcal{F}$有$\lVert \tau_h f - f \rVert_p < \delta$。令$\varphi$为光滑化算子，$q$为$p$的共轭指数。由@eq:lsp-mollify-bound，对所有$f \in \mathcal{F}$有$\lVert f * \varphi_\varepsilon - f \rVert_p \le \delta$。

@prop:lsp-mollify的证明给出，对所有$f \in \mathcal{F}$和$x$，
$$ |f * \varphi_\varepsilon(x)| \le C \lVert \varphi_\varepsilon \rVert_q , \qquad |f * \varphi_\varepsilon(x + h) - f * \varphi_\varepsilon(x)| \le \lVert \tau_h f - f \rVert_p \lVert \varphi_\varepsilon \rVert_q . $$
由条件1和2，函数$f * \varphi_\varepsilon$在$K$上有界且等度连续。由 Arzelà-Ascoli 定理（@thm:asc-arzela-ascoli），它们在$C(K)$中配一致范数构成全有界集。因此存在$f_1, \dots, f_N \in \mathcal{F}$，使得每个$f \in \mathcal{F}$都有某个$i$满足在$K$上$|f * \varphi_\varepsilon - f_i * \varphi_\varepsilon| < \delta \, m(K)^{-1/p}$。对这个$i$，把$f - f_i$分成在$K$外的部分和在$K$上的部分，再把$K$上的部分分成三部分：
$$ \lVert f - f_i \rVert_p \le \lVert (f - f_i) \mathbf{1}_{\mathbb{R}^n \setminus K} \rVert_p + \lVert f - f * \varphi_\varepsilon \rVert_p + \lVert (f * \varphi_\varepsilon - f_i * \varphi_\varepsilon) \mathbf{1}_K \rVert_p + \lVert f_i * \varphi_\varepsilon - f_i \rVert_p . $$
这四项分别至多为$2\delta$、$\delta$、$\delta$和$\delta$。因此，以$f_1, \dots, f_N$为中心、半径为$5 \delta$的球覆盖$\mathcal{F}$，$\mathcal{F}$全有界。
:::

证明用光滑函数逼近整个函数族，再由 Arzelà-Ascoli 定理加以控制。用小球上的平均代替$\varphi_\varepsilon$，同样的思想可给出一个只用阶梯函数的证明。

::: check chk:lsp-compact
1. 对于$L^1(\mathbb{R})$中的凸包$\{\mathbf{1}_{[k, k + 1]} : k \ge 1\}$，三个条件中哪些成立？
2. 求 $\lVert \tau_h w_k - w_k \rVert_2$，对于 $h = \frac{1}{2k}$，精确到两端长度为 $\frac{1}{2k}$的部分。
3. 集合$\{\mathbf{1}_{[0, t]} : 0 \le t \le 1\}$在$L^1(\mathbb{R})$中是否全有界？
:::
