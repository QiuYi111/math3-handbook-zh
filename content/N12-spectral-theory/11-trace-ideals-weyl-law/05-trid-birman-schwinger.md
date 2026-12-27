---
title: Birman-Schwinger 原理
---

$-\Delta + V$在$\mathbb{R}^3$中有多少个束缚态？试探函数给出下界。这里我们给出上界。

设$V \le 0$属于$L^1(\mathbb{R}^3) \cap L^\infty(\mathbb{R}^3)$，设$W = |V|^{1/2}$，并设$H = -\Delta + V$定义在$H^2(\mathbb{R}^3)$上。由@thm:essp-schrodinger，$H$是自伴的，其负谱由有限重数的特征值组成。其形式是$H^1(\mathbb{R}^3)$上的$q(u) = \lVert \nabla u \rVert^2 - \lVert W u \rVert^2$。对$E > 0$，$R_E = (-\Delta + E)^{-1}$是与$e^{-\sqrt E |x|} / (4\pi |x|)$（@prop:tdis-helmholtz）的卷积。Birman-Schwinger 算子是
$$ K_E = W R_E W , \qquad k_E(x, y) = W(x) \, \frac{e^{-\sqrt E |x - y|}}{4\pi |x - y|} \, W(y) . $$ {#eq:trid-bs-kernel}
设$\lVert V \rVert_R^2 = \int\!\!\int |V(x)| |V(y)| \, |x - y|^{-2} \, dx \, dy$。它是有限的：包含$|x - y| \ge 1$的部分至多为$\lVert V \rVert_1^2$，包含$|x - y| < 1$的部分至多为$4\pi \lVert V \rVert_\infty \lVert V \rVert_1$。因此$k_E \in L^2$，如同在@prop:trid-kss-two的证明中一样，$K_E \ge 0$是希尔伯特-施密特算子，且
$$ \lVert K_E \rVert_{\mathcal{S}_2}^2 = \frac{1}{16\pi^2} \int\!\!\int \frac{|V(x)| |V(y)|}{|x - y|^2} \, e^{-2\sqrt E |x - y|} \, dx \, dy \le \frac{\lVert V \rVert_R^2}{16\pi^2} . $$ {#eq:trid-bs-hs}

::: theorem thm:trid-birman-schwinger (Birman-Schwinger 原理)
设$V$如上所述且$E > 0$。
1. $-E$是$H$的特征值，重数为$m$，当且仅当$1$是$K_E$的特征值，重数为$m$。
2. $H$在$-E$以下的特征值个数$N(-E, H)$等于$K_E$在$1$以上的特征值个数，均按重数计。
:::

::: proof
*第1部分。* 若$Hu = -Eu$且$u \in H^2$，则$(-\Delta + E) u = W^2 u$，所以$u = R_E W \varphi$且$\varphi = W u$，并且$K_E \varphi = W u = \varphi$。反之，若$K_E \varphi = \varphi$，令$u = R_E W \varphi \in H^2$。则$W u = \varphi$，所以$(-\Delta + E) u = W \varphi = W^2 u$且$Hu = -Eu$。映射$u \mapsto Wu$和$\varphi \mapsto R_E W \varphi$是两个特征子空间之间互逆的双射。

*第二部分.* 设 $X = W R_E^{1/2}$，是一个有界算子，满足 $X X^* = K_E$。由于 $\lVert X^* \varphi \rVert^2 = \langle \varphi, K_E \varphi \rangle$，$X^*$是紧算子，且满足 $K_E$，$X$和 $X^* X$也是紧算子。对于 $\mu \ne 0$，$X$将 $X^* X$的特征空间（对应特征值 $\mu$）单射地映射到 $X X^*$的特征空间中，而 $X^*$则将其反向映射，因此 $X^* X$和 $K_E$在 $1$以上的特征值相同。现在 $R_E^{1/2}$将 $L^2$映射到 $H^1$，而对于 $u = R_E^{1/2} w$，普朗歇尔定理给出 $\lVert \nabla u \rVert^2 + E \lVert u \rVert^2 = \lVert w \rVert^2$。所以 $q(u) + E \lVert u \rVert^2 = \lVert w \rVert^2 - \langle w, X^* X w \rangle$。由 @lem:mmax-glazman可知，$N(-E, H)$是 $H^1$的一个子空间中，左边表达式为负的最大维数。因此，它也是 $L^2$的一个子空间中，$\langle w, X^* X w \rangle > \lVert w \rVert^2$成立的最大维数，这等于 $X^* X$在 $1$以上特征值的个数，由对 $-X^* X$的同一引理可得。
:::

这是**兰兰-施温格原理**[@birman1961; @schwinger1961]。$K_E$的特征值在$E$中递减，每次$1$在$E$处的交叉对应于$H$的特征值$-E$（@fig:trid-birman-schwinger）。

::: figure fig:trid-birman-schwinger {fig=n12-trid-birman-schwinger width=0.95}
$\mathbb{R}^3$中的阱 $V = -12 \cdot \mathbf{1}_{|x| < 1}$（a）$K_E$的两个最大径向特征值（实线）以及角动量 $1$ 的最大特征值（虚线，多重度 $3$），作为 $E$ 的函数。（b）同样以 $\log_{10} E$ 为自变量的情形。$1$的穿越点在 $E = 6.32$和 $E = 1.12$，所以按重数计，$H$有四个负特征值，而 @ex:trid-square-well的上界为 $36$。
:::

::: corollary cor:trid-bs-bound (Birman-Schwinger界)
$H$的负特征值个数满足
$$ N(0, H) \le \frac{1}{16\pi^2} \int\!\!\int \frac{|V(x)| |V(y)|}{|x - y|^2} \, dx \, dy . $$ {#eq:trid-bs-bound}
:::

::: proof
一个算子 $K_E \ge 0$ 在 $1$ 以上的特征值最多有 $\sum_k \mu_k(K_E)^2 = \lVert K_E \rVert_{\mathcal{S}_2}^2$ 个。由定理和 @eq:trid-bs-hs，对每个 $E > 0$，$N(-E, H)$ 至多是右边的表达式。当 $E \downarrow 0$ 时，$N(-E, H)$ 递增趋于 $N(0, H)$。
:::

两者对每个 $V \le 0$（满足 $\lVert V \rVert_R < \infty$）都成立，该参数属于罗尔尼克类。该类包含 $L^{3/2}(\mathbb{R}^3)$，其中 $H$ 按形式和解释 [@reedsimon1978，第 XIII.3 节]。该界通过截断移植到该类。设 $V_k = \max(V, -k) \mathbf{1}_{|x| < k}$，并设 $H_k = -\Delta + V_k$，在 $H^1(\mathbb{R}^3)$ 上具有形式 $q_k \ge q$。设 $L$ 是有限维子空间，且在 $L \setminus \{0\}$ 上 $q < 0$。由单调收敛，在 $L$ 上 $q_k \to q$，并且因为 $\dim L < \infty$，它在单位球面上一致成立，所以对大的 $k$，在 $L$ 的单位球面上 $q_k < 0$。由 @lem:mmax-glazman，得 $N(0, H) \le \sup_k N(0, H_k) \le \lVert V \rVert_R^2 / (16\pi^2)$，因为 $|V_k| \le |V|$。对 $V$ 的单调性不能给出这一点，因为 $V_k \ge V$。

::: example ex:trid-square-well (方势阱)
设 $V = -g \mathbf{1}_{B_a}$，其中 $g > 0$，并设 $B_a$ 是半径为 $a$ 的球。两个半径为 $a$ 的球，若球心相距 $r \le 2a$，则相交部分是体积为 $\pi (4a + r)(2a - r)^2 / 12$ 的集合。在 $z = x - y$ 的极坐标下，$\int_{B_a}\!\int_{B_a} |x - y|^{-2} \, dx \, dy = \int_0^{2a} \frac{\pi (4a + r)(2a - r)^2}{12} \, 4\pi \, dr = 4\pi^2 a^4$。所以 $N(0, H) \le g^2 a^4 / 4$，且对 $g a^2 < 2$，$H$ 没有束缚态；第一个束缚态出现在 $g a^2 = \pi^2 / 4$（@exr:trid-bs-ball）。当 $g$ 很大时，束缚态的数目像 $g^2$ 增长，真实数目则像 $g^{3/2}$ 增长。
:::

::: theorem thm:trid-clr (Cwikel-Lieb-Rozenblum 界)
存在一个常数 $C$，使得 $N(0, -\Delta + V) \le C \int_{\mathbb{R}^3} |V|^{3/2} \, dx$对 $L^{3/2}(\mathbb{R}^3)$ 中的每一个 $V \le 0$ 成立。
:::

这个界具有正确的数量级。Cwikel、Lieb 和 Rozenblum 在20世纪70年代找到了三个证明 [@cwikel1977; @lieb1976; @rozenblum1972]。Lieb 的证明将 $\lVert K_E \rVert_{\mathcal{S}_2}^2$ 替换为 $\operatorname{tr} F(K_E)$，其中 $F$ 是一个合适的参数 [@franklaptevweidl2022, 第4章]。

::: check chk:trid-birman-schwinger
1. 为什么 @eq:trid-bs-bound 在 $V(x) \mapsto \lambda^2 V(\lambda x)$（$\lambda > 0$）下不改变？束缚态的个数会改变吗？
2. 证明若$\lVert V \rVert_R < 4\pi$成立，则$H$无束缚态。
:::
