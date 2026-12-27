---
title: 约束势
---

在无穷远处增长的势会把每个能量有界的状态限制在有界区域内。因此本质谱为空。算符由其形式定义，所以$V$只需在有界集上可积。

::: theorem thm:essp-confining (约束势)
设$V$是$\mathbb{R}^n$上的实值函数，在有界集上可积，且对某个常数$c \ge 0$有$V \ge -c$，并且当$|x| \to \infty$时$V(x) \to \infty$。令
$$ q(u) = \int |\nabla u|^2 \, dx + \int V |u|^2 \, dx , \qquad Q(q) = \Big\{ u \in H^1(\mathbb{R}^n) : \int |V| |u|^2 \, dx < \infty \Big\} . $$
则$q$是闭的，下界为$-c$；由@thm:qfrm-representation得，其算子$H$有紧预解式。因此$\sigma_{ess}(H) = \emptyset$，而$\sigma(H)$是一列有限重数的特征值，趋于$\infty$。
:::

证明是 @exr:essp-confining。形式由 @exr:qfrm-form-sum在 $V + c \ge 0$上得出。为紧致性，如同 @lem:qfrm-compact-embedding所述，$Q(q)$在范数 $(q(u) + (c + 1) \lVert u \rVert^2)^{1/2}$下的单位球满足 @thm:lsp-kolmogorov-riesz的条件。平移部分彼此接近，因为 $\lVert \tau_h u - u \rVert \le |h| \lVert \nabla u \rVert$。尾部部分很小，因为
$$ \int_{|x| > R} |u|^2 \, dx \le \frac{1}{m(R)} \int (V + c + 1) |u|^2 \, dx \le \frac{1}{m(R)} , \qquad m(R) = \inf_{|x| > R} (V(x) + c + 1) \to \infty . $$ {#eq:essp-tails}

::: example ex:essp-oscillators (谐振子)
当$V = x^2$在$\mathbb{R}$上时，定理给出一个有紧预解式的算子$H$。它就是@ex:sadj-oscillator的谐振子。对$u \in C_c^\infty(\mathbb{R})$分部积分，得$q(v, u) = \langle v, -u'' + x^2 u \rangle$对所有$v \in Q(q)$成立。所以$H$按@thm:qfrm-representation第4部分延拓了谐振子的闭包；由@prop:sadj-maximal，这两个自伴算子相等。因此$\sigma_{ess}(-\frac{d^2}{dx^2} + x^2) = \emptyset$，正如特征值$2n + 1$所示。

对$\beta \ge 0$，@eq:krel-anharmonic的非谐振子$H(\beta)$是由形式$\lVert u' \rVert^2 + \lVert x u \rVert^2 + \beta \lVert x^2 u \rVert^2$给出的算子。当$V = x^2 + \beta x^4$时，该形式$q$。这个$V$趋于$\infty$，所以$H(\beta)$有紧预解式，其谱是一列特征值$E_0(\beta) \le E_1(\beta) \le \cdots \to \infty$。第七章用的就是这个事实。
:::

$V \to \infty$的条件是不必要的。在$\mathbb{R}^2$上，势能$V(x, y) = x^2 y^2$在两个坐标轴上都为零，经典粒子无论能量多大，都能沿绕轴的通道走到无穷远（@fig:essp-confining）。但$-\Delta + x^2 y^2$仍有紧预解式。西蒙的论证[@simon1983]很简短。对固定的$y$，由@ex:sadj-oscillator经缩放得到的振子界$-\frac{d^2}{dx^2} + y^2 x^2 \ge |y|$，给出
$$ \int \Big( |\partial_x u|^2 + x^2 y^2 |u|^2 \Big) \, dx \ge |y| \int |u|^2 \, dx . $$
对$y$积分，并将$x$和$y$互换后同样处理，得到$q(u) \ge \frac12 \int \big( |\nabla u|^2 + (|x| + |y|) |u|^2 \big)$。因此，$q$的单位球包含在形式为约束势能$\frac12 (|x| + |y|)$的球内，且定理的证明成立。通道的宽度衰减如$1/|y|$，狭窄带来的代价$|y|$在量子力学中束缚了粒子。

::: figure fig:essp-confining {fig=n12-essp-confining width=0.95}
(a) 水平线$x^2 y^2 = 1$、$4$和$16$在正方形$[-5, 5]^2$中的表现。阴影区域$\{ x^2 y^2 < 4 \}$包含沿坐标轴的四条通道，每条通道在高度$y$处宽度为$4/|y|$。(b) $-\frac{d^2}{dx^2} + y^2 x^2$的最低特征值$|y|$相对于$y$的数值，通过有限差分法计算得出，对应直线为$|y|$。
:::

::: check chk:essp-confining
1. $V(x) = \log(1 + x^2)$是否满足@thm:essp-confining的条件？$V(x) = -x^2$呢？
2. 证明 $\int_{\{ x^2 y^2 < 1 \}} dx \, dy = \infty$。为什么这不与紧致性矛盾？
:::
