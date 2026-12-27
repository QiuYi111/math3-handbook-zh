---
title: 为何不存在好的基
---

原子$g_{na, mb}$能否构成$L^2(\mathbb{R})$的空间的一个正交归一基，对于一个带有小盒子的窗口$g$而言？这样的基需要满足$ab = 1$：对于$ab > 1$没有框架，而对于$ab < 1$总是存在冗余@grochenig2001，第7章。我们先考虑两个已存在的基（@fig:tfrq-extremes）。

::: example ex:tfrq-extremes (两个正交归一基)
设 $a = b = 1$。

1. 设 $g = \mathbf{1}_{[0, 1)}$。固定$n$时，函数$e^{2\pi i m t} \mathbf{1}_{[n, n + 1)}(t)$是$L^2([n, n + 1))$的一组正交归一基，所以合起来构成$L^2(\mathbb{R})$的一组正交归一基。其展布为$\Delta(g) = \frac{1}{\sqrt{12}}$。但$|\hat g(\xi)| = \frac{|\sin \pi\xi|}{\pi |\xi|}$，且
$$ \int_{-R}^R \xi^2 \, |\hat g(\xi)|^2 \, d\xi = \frac{1}{\pi^2} \int_{-R}^R \sin^2 \pi\xi \, d\xi = \frac{1}{\pi^2} \Big( R - \frac{\sin 2\pi R}{2\pi} \Big) . $$ {#eq:tfrq-box-energy}
这会无限增长，所以 $\Delta(\hat g) = \infty$。
2. 设函数$g$为$\hat g = \mathbf{1}_{[-1/2, 1/2)}$，即$g(t) = \frac{\sin \pi t}{\pi t}$。函数$g_{n, m}$的变换为$e^{-2\pi i n \xi} \, \hat g(\xi - m)$，因为$e^{2\pi i n m} = 1$。因此，由第1部分及普朗歇尔定理可知，它也是一个正交归一基。现在$\Delta(\hat g) = \frac{1}{\sqrt{12}}$和$\Delta(g) = \infty$。
:::

::: figure fig:tfrq-extremes {fig=c6-tfrq-extremes width=0.95}
两个正交基的窗口（左）及其傅里叶变换（右）。顶部的框$\mathbf{1}_{[-1/2, 1/2)}$在时间上较短，其变换仅以$\frac{1}{|\xi|}$的速度衰减。对于$\frac{\sin \pi t}{\pi t}$（底部），角色互换。
:::

窗函数的跳跃导致其变换的展布为无穷大。更平滑的窗函数能否做得更好？答案是**巴利安–洛定理**。

::: theorem thm:tfrq-balian-low (巴利安与洛) {lean="none: Mathlib has no Balian-Low theorem, which needs the Zak transform and its zeros"}
设$g \in L^2(\mathbb{R})$且$ab = 1$。若$g$按步长$a$、$b$构成的 Gabor 系统是$L^2(\mathbb{R})$的正交归一基，则
$$ \Delta(g) = \infty \quad \text{or} \quad \Delta(\hat g) = \infty . $$ {#eq:tfrq-balian-low}
:::

::: proof
该证明出自巴特勒[@battle1988]。我们在该基上比较位置算子和频率算子。

映射$f(t) \mapsto \sqrt a \, f(at)$是幺正的。它将$g_{na, mb}$映射到$e^{2\pi i m t} \sqrt a \, g(at - na)$，后者是窗口$\sqrt a \, g(a \, \cdot)$在步长$1$和$1$下的原子。它只改变两个展布，因子分别为$\frac1a$和$a$。因此我们可以取$a = b = 1$。

假设两个展布都有限。则满足$\hat v(\xi) = \xi \, \hat g(\xi)$的函数$u(t) = t \, g(t)$和$v$属于$L^2(\mathbb{R})$。第一个论断是
$$ \langle u, g_{n, m} \rangle = \langle g_{-n, -m}, u \rangle , \qquad \langle v, g_{n, m} \rangle = \langle g_{-n, -m}, v \rangle , \qquad n, m \in \mathbb{Z} . $$ {#eq:tfrq-battle}
利用$t = s + n$和$e^{2\pi i m n} = 1$，
$$ \langle u, g_{n, m} \rangle = \int_{\mathbb{R}} t \, \overline{g(t)} \, e^{2\pi i m t} g(t - n) \, dt = \int_{\mathbb{R}} (s + n) \, \overline{g(s + n)} \, e^{2\pi i m s} g(s) \, ds = \langle g_{-n, -m}, u \rangle + n \, \langle g_{-n, -m}, g \rangle . $$
最后一项是$0$：当$n = 0$时，这是由于因子$n$；而当$n \ne 0$时，这是因为$g_{-n, -m}$和$g = g_{0, 0}$正交。对于$v$，我们使用傅里叶变换。由普朗歇尔定理及代换$\xi = \eta + m$，
$$ \langle v, g_{n, m} \rangle = \int_{\mathbb{R}} \xi \, \overline{\hat g(\xi)} \, e^{-2\pi i n \xi} \hat g(\xi - m) \, d\xi = \langle g_{-n, -m}, v \rangle + m \, \langle g_{-n, -m}, g \rangle , $$
再次，最后一项是 $0$。

原子构成一组正交归一基，因此由帕塞瓦尔恒等式（@thm:hilb-parseval）和@eq:tfrq-battle可得
$$ \langle u, v \rangle = \sum_{n, m} \langle u, g_{n, m} \rangle \, \langle g_{n, m}, v \rangle = \sum_{n, m} \langle g_{-n, -m}, u \rangle \, \langle v, g_{-n, -m} \rangle = \langle v, u \rangle . $$
所以$\langle u, v \rangle$是实数。但变换$2\pi i \xi \hat g$对应的函数是$2\pi i v$，而@eq:uncp-cs中$f = g$的第一部分说明
$$ \lVert g \rVert^2 = -2 \operatorname{Re} \langle u, 2\pi i v \rangle = 4\pi \operatorname{Im} \langle u, v \rangle = 0 . $$
这与$\lVert g \rVert = 1$相矛盾。
:::

该定理对框架同样成立：如果一个满足$ab = 1$的 Gabor 系统是框架，则$\Delta(g) = \infty$或$\Delta(\hat g) = \infty$。我们只陈述，不给出证明；参见[@benedetto1994]和[@grochenig2001，第8章]。特别地，高斯窗在$ab = 1$时取 Gabor 的选择，不构成框架。当$ab < 1$时，障碍消失了，正如@prop:tfrq-smooth-tight所示。因此，对于指数函数，我们必须在正交归一基与好的窗函数之间做出选择。

::: check chk:tfrq-balian-low
1. 计算@eq:tfrq-box-energy中的积分，其中$R = 100$。
2. @ex:tfrq-cosine-bump中的余弦鼓包有两个有限展布。为何这不与定理矛盾？
3. 证明中哪里用到了原子的完备性？
:::
