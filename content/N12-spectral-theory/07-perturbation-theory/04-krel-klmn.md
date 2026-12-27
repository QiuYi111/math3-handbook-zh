---
title: 型：KLMN定理与Hardy不等式
---

势能$-c/|x|^2$在$\mathbb{R}^3$中不属于$L^2 + L^\infty$（@exr:krel-power），且δ势不是函数。两者在形式意义下均远小于$-\Delta$。设$A \ge 0$为自伴算子，其闭形式为$q$，形式域为$Q(q) = D(A^{1/2})$（@thm:qfrm-representation）。

::: theorem thm:krel-klmn (KLMN 定理)
设$\beta$是定义在$Q(q)$上的对称半双线性型，且
$$ |\beta(u)| \le a \, q(u) + b \lVert u \rVert^2 \qquad (u \in Q(q)) $$ {#eq:krel-form-bound}
对某些$a < 1$和$b \ge 0$成立。则$q + \beta$在$Q(q)$上是闭的，下有界$-b$。因此恰有一个自伴算子$C \ge -b$，对$u \in Q(q)$和$v \in D(C)$满足$D(C) \subset Q(q)$和$\langle u, C v \rangle = q(u, v) + \beta(u, v)$。$q$的每个型核心都是$q + \beta$的型核心。
:::

这就是**KLMN定理**，以Kato、Lions、Lax、Milgram和Nelson命名。若$\beta(u, v) = \int V \bar u v$对一个实值函数$V$成立，我们把算子$C$表示为@thm:krel-klmn的$A \dotplus V$，这扩展了@exr:qfrm-form-sum的记号，当$A = -\Delta$成立时，记为$-\Delta + V$。

::: proof
由@eq:krel-form-bound，有$(q + \beta)(u) \ge (1 - a) q(u) - b \lVert u \rVert^2 \ge -b \lVert u \rVert^2$。取$q$的型范数$\lVert u \rVert_q^2 = q(u) + \lVert u \rVert^2$和$q + \beta$的型范数$\lVert u \rVert_{q + \beta}^2 = (q + \beta)(u) + (1 + b) \lVert u \rVert^2$。再由@eq:krel-form-bound，得
$$ (1 - a) \lVert u \rVert_q^2 \le \lVert u \rVert_{q + \beta}^2 \le (1 + a + 2b) \lVert u \rVert_q^2 . $$
所以这两个范数在$Q(q)$上等价。$Q(q)$在第一个范数下完备，所以在第二个范数下也完备，因而$q + \beta$是闭的。等价范数有相同的稠密子空间，这就给出型核心。@thm:qfrm-representation给出$C$。
:::

对于$H^2(\mathbb{R}^n)$上的$A = -\Delta$，$A^{1/2}$是乘子$2\pi |\xi|$（@prop:spub-laplacian），所以$Q(q) = H^1(\mathbb{R}^n)$，且$q(u) = \int 4\pi^2 |\xi|^2 |\hat u|^2 \, d\xi = \lVert \nabla u \rVert^2$。由@thm:qfrm-representation的第2部分，$H^2$是型核心；$C_c^\infty(\mathbb{R}^n)$也是型核心，并且它在$H^2$中关于$H^2$的更强范数稠密（@prop:ubd-laplacian-core）。

## 哈代不等式

::: theorem thm:krel-hardy (哈代不等式)
设 $n \ge 3$。对每一个 $u \in H^1(\mathbb{R}^n)$，
$$ \int_{\mathbb{R}^n} \frac{|u(x)|^2}{|x|^2} \, dx \le \frac{4}{(n - 2)^2} \int_{\mathbb{R}^n} |\nabla u(x)|^2 \, dx , $$ {#eq:krel-hardy}
且不存在更小的常数对所有 $u \in H^1(\mathbb{R}^n)$ 成立。
:::

这是**拉普拉斯算子的哈代不等式**。在$\mathbb{R}^3$中，常数是$4$。

::: proof
设$u \in C_c^\infty(\mathbb{R}^n)$，$c = \frac{n - 2}{2}$和$F(x) = x / |x|^2$，使得$x \ne 0$上的$|F|^2 = |x|^{-2}$和$\operatorname{div} F = (n - 2) |x|^{-2}$成立。由于$2 \operatorname{Re}(\bar u \nabla u) = \nabla |u|^2$，
$$ 0 \le \int |\nabla u + c F u|^2 = \int |\nabla u|^2 + c^2 \int \frac{|u|^2}{|x|^2} + c \int F \cdot \nabla |u|^2 . $$
在$\{|x| > \varepsilon\}$上对最后一项分部积分。边界项至多为$\varepsilon^{-1} \sup |u|^2$乘以球面的面积$\omega \varepsilon^{n-1}$，由于$n \ge 3$，它随$\varepsilon \to 0$趋于$0$。于是$c \int F \cdot \nabla |u|^2 = -c(n - 2) \int |u|^2 |x|^{-2} = -2c^2 \int |u|^2 |x|^{-2}$，不等式为$c^2 \int |u|^2 |x|^{-2} \le \int |\nabla u|^2$，即@eq:krel-hardy。对$u \in H^1$，取$u_k \in C_c^\infty$，使$u_k \to u$在$H^1$中成立，并且对某个子列几乎处处成立（@prop:lsp-riesz-subsequence）。Fatou引理给出@eq:krel-hardy，对$u$成立。

*常数。* 对$0 < \varepsilon < 1$，令$u_\varepsilon(x) = \varphi(|x|)$，其中$r < 1$上$\varphi(r) = r^{\varepsilon - c} (1 - r)$，$r \ge 1$上$\varphi = 0$。则$u_\varepsilon \in H^1(\mathbb{R}^n)$，且由极坐标得，
$$ \int \frac{|u_\varepsilon|^2}{|x|^2} = \omega \int_0^1 r^{2\varepsilon - 1} (1 - r)^2 \, dr = \frac{\omega}{\varepsilon (2\varepsilon + 1)(2\varepsilon + 2)} , \qquad \int |\nabla u_\varepsilon|^2 = \omega \int_0^1 r^{2\varepsilon - 1} \big( (\varepsilon - c) - (\varepsilon - c + 1) r \big)^2 \, dr . $$
第二个积分是$\omega (\varepsilon - c)^2 / 2\varepsilon$加上一项，当$\varepsilon \to 0$时该项保持有界。所以右积分与左积分之比趋于$c^2$（@fig:krel-hardy），不存在小于$1/c^2$的常数可行的情形。
:::

::: figure fig:krel-hardy {fig=n12-krel-hardy width=0.95}
(a) 族$u_\varepsilon$在$\mathbb{R}^3$中的径向轮廓$\varphi(r) = r^{\varepsilon - 1/2} (1 - r)$，分别取$\varepsilon = 0.4$、$0.2$和$0.1$，按$r = 0.1$处的值$1$缩放。(b) $\int |\nabla u_\varepsilon|^2 / \int |u_\varepsilon|^2 |x|^{-2}$关于$\varepsilon$的比值。它等于$(\varepsilon + \frac12)^2$，并随$\varepsilon \to 0$减小到$c^2 = \frac14$，即最佳常数$4$的倒数。
:::

::: example ex:krel-inverse-square ($-c/|x|^2$在$\mathbb{R}^3$中的势能)
设$\beta(u) = -c \int |u|^2 |x|^{-2}$在$H^1(\mathbb{R}^3)$上，以$c > 0$。由@eq:krel-hardy，得$|\beta(u)| \le 4c \lVert \nabla u \rVert^2$。

对于$c < \frac14$，@eq:krel-form-bound成立且具有$a = 4c < 1$和$b = 0$。由KLMN定理可知$-\Delta \dotplus (-c/|x|^2)$是自伴的且$\ge 0$，$C_c^\infty(\mathbb{R}^3)$是形式核。

对$c > \frac14$，最佳常数给出满足$\lVert \nabla u \rVert^2 < c \int |u|^2 |x|^{-2}$的$u \in H^1$，因此$(q + \beta)(u) < 0$。对$u_\lambda(x) = u(\lambda x)$，两个积分按$\lambda^{2 - 3}$缩放、$\lVert u_\lambda \rVert^2$按$\lambda^{-3}$缩放，所以当$\lambda \to \infty$时$(q + \beta)(u_\lambda) / \lVert u_\lambda \rVert^2 = \lambda^2 (q + \beta)(u) / \lVert u \rVert^2 \to -\infty$。该型无下界，所以没有下有界的自伴算子以它为型，$c = \frac14$是阈值。@exr:krel-half-line在半直线上达到它。
:::

## 德尔塔势

在一维中，$|u(0)|^2$关于$-\frac{d^2}{dx^2}$是型有界的，相对界为$0$。事实上，对$u \in H^1(\mathbb{R})$有$|u(0)|^2 = -\int_0^\infty (|u|^2)' \, dx \le 2 \int_0^\infty |u| |u'|$，在$(-\infty, 0)$上也同样成立。二者取平均，得对每个$\varepsilon > 0$都有$|u(0)|^2 \le \lVert u \rVert \lVert u' \rVert \le \varepsilon \lVert u' \rVert^2 + \frac{1}{4\varepsilon} \lVert u \rVert^2$。

::: proposition prop:krel-delta (点相互作用)
设$\alpha \in \mathbb{R}$。在$H^1(\mathbb{R})$上的型$q_\alpha(u) = \lVert u' \rVert^2 + \alpha |u(0)|^2$是闭的且下有界。其算子$H_\alpha$的定义域由满足以下条件的$u \in H^1(\mathbb{R})$组成：限制在$(-\infty, 0)$和$(0, \infty)$上属于$H^2$，满足$u'(0+) - u'(0-) = \alpha u(0)$，并且在$0$之外有$H_\alpha u = -u''$。
:::

$H_\alpha$是**点相互作用**$-\frac{d^2}{dx^2} + \alpha \delta$，也称**δ势**。证明见@exr:krel-delta。跃变条件来自对$-u'' + \alpha \delta u = E u$在$0$上的积分。

::: example ex:krel-delta-bound-state (δ势阱的束缚态)
设$\alpha < 0$和$\psi(x) = e^{\alpha |x| / 2} \in H^1(\mathbb{R})$。它在$0$处的单侧导数为$\pm \frac\alpha2$，所以$\psi'(0+) - \psi'(0-) = \alpha = \alpha \psi(0)$，且$\psi \in D(H_\alpha)$。在$0$之外，有$-\psi'' = -\frac{\alpha^2}{4} \psi$。所以$-\frac{\alpha^2}{4}$是$H_\alpha$的特征值。对$\alpha \ge 0$，型为$\ge 0$，因此没有负特征值。
:::

::: check chk:krel-klmn
1. 证明：由不等式$|u(0)|^2 \le \varepsilon \lVert u' \rVert^2 + \frac{1}{4\varepsilon} \lVert u \rVert^2$和KLMN定理得，对$\alpha < 0$，取$\varepsilon$时$H_\alpha \ge -\frac{\alpha^2}{4}$成立。
2. 在$\mathbb{R}^5$中，哈代不等式与KLMN定理为$-\Delta \dotplus (-c/|x|^2)$定义了哪些$c$？
:::
