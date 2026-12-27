---
title: 短时傅里叶变换
---

N8 定义了以窗口 $g$进行的短时傅里叶变换 $f$，相关内容见于 $L^2(\mathbb{R})$：
$$ V_g f(x, \xi) = \int_{\mathbb{R}} f(t) \, \overline{g(t - x)} \, e^{-2\pi i t \xi} \, dt = \langle g_{x, \xi}, f \rangle , \qquad g_{x, \xi}(t) = e^{2\pi i t \xi} g(t - x) . $$ {#eq:tfrq-stft}
原子$g_{x, \xi}$是被移至时间$x$与频率$\xi$的窗口。

::: definition def:tfrq-spectrogram (频谱图)
设 $f, g \in L^2(\mathbb{R})$ 与 $\lVert g \rVert = 1$。函数 $f$ 以窗口 $g$ 的**谱图**是定义在 $\mathbb{R}^2$ 上的函数 $|V_g f|^2$。
:::

::: lean def:tfrq-spectrogram
:::

N8 使用了高斯窗，并仅对施瓦茨函数证明了反演公式（@prop:uncp-stft-inversion）。$L^2(\mathbb{R})$中的任意一个窗都可以使用，甚至可以用第二个窗来重建。

::: theorem thm:tfrq-orthogonality (能量与双窗反演) {lean="none: Mathlib has the Plancherel theorem on L^2, but not the short-time Fourier transform as a map into L^2 of the plane with Fubini for the double integral, which the relations need"}
设 $f, u, g, h \in L^2(\mathbb{R})$。

1. $V_g f$和$V_h u$在$L^2(\mathbb{R}^2)$中，且
$$ \iint \overline{V_h u} \; V_g f \, dx \, d\xi = \langle u, f \rangle \, \langle g, h \rangle . $$ {#eq:tfrq-orthogonality}
2. 若$\lVert g \rVert = 1$，则$f \mapsto V_g f$是从$L^2(\mathbb{R})$到$L^2(\mathbb{R}^2)$的等距变换。
3. 设 $\langle g, h \rangle \ne 0$ 和 $K_R = [-R, R]^2$。积分
$$ f_R = \frac{1}{\langle g, h \rangle} \iint_{K_R} V_g f(x, \xi) \, h_{x, \xi} \, dx \, d\xi $$ {#eq:tfrq-inversion}
趋近于 $f$ 在 $L^2(\mathbb{R})$ 中当 $R \to \infty$。
:::

::: proof
对于固定的$x$，$\xi \mapsto V_g f(x, \xi)$是$k_x(t) = f(t) \overline{g(t - x)}$的变换，且$V_h u(x, \cdot)$是$l_x(t) = u(t) \overline{h(t - x)}$的变换。由托内利定理（@thm:fub-tonelli），得$\iint |k_x(t)|^2 \, dt \, dx = \lVert f \rVert^2 \lVert g \rVert^2$。因此，对几乎每一个$x$有$k_x \in L^1 \cap L^2$，同样的结论也适用于$l_x$。在$\xi$中，普朗歇尔定理（@thm:plch-plancherel）给出$\int |V_g f(x, \xi)|^2 \, d\xi = \int |k_x(t)|^2 \, dt$，所以$V_g f \in L^2(\mathbb{R}^2)$。它同样给出
$$ \iint \overline{V_h u} \; V_g f \, d\xi \, dx = \int_{\mathbb{R}} \int_{\mathbb{R}} \overline{u(t)} f(t) \, h(t - x) \overline{g(t - x)} \, dt \, dx . $$
最后一个积分中的函数在平面上是可积的。根据菲比定理（@thm:fub-fubini），我们可以先对$x$进行积分。结果是$\langle g, h \rangle \int \overline{u} f \, dt$。这是第一部分。第二部分是情况$u = f$，$h = g$。

在第3部分中，积分是一个由其内积定义的向量：$\langle u, f_R \rangle = \frac{1}{\langle g, h \rangle} \iint_{K_R} V_g f \, \langle u, h_{x, \xi} \rangle \, dx \, d\xi$对于$u \in L^2(\mathbb{R})$。由柯西-施瓦茨不等式及第1部分可知，右边被一个$\lVert u \rVert$的倍数所限制，因此由@thm:hilb-riesz-frechet可知$f_R$存在。现在$\langle u, h_{x, \xi} \rangle = \overline{V_h u(x, \xi)}$，所以由@eq:tfrq-orthogonality
$$ |\langle u, f - f_R \rangle| = \frac{1}{|\langle g, h \rangle|} \, \Big| \iint_{\mathbb{R}^2 \setminus K_R} \overline{V_h u} \, V_g f \Big| \le \frac{\lVert u \rVert \lVert h \rVert}{|\langle g, h \rangle|} \Big( \iint_{\mathbb{R}^2 \setminus K_R} |V_g f|^2 \Big)^{1/2} . $$
以$u = f - f_R$这个界限$\lVert f - f_R \rVert$被一个常数乘以最后一个根，该根趋于$0$。
:::

因此，谱图将能量$\lVert f \rVert^2$分布在时间和频率的平面上。

## 窗户的框

::: proposition prop:tfrq-box (一个值所见之物) {lean="none: the time and frequency spread of one value needs the short-time Fourier transform of the Fourier transform and the spreads Delta of g and its transform, which Mathlib does not have"}
设 $f, g \in L^2(\mathbb{R})$，其中 $\lVert g \rVert = 1$、$\Delta(g)$ 和 $\Delta(\hat g)$ 为有限量，且 $\mu(g) = \mu(\hat g) = 0$。

1. $V_g f(x, \xi) = e^{-2\pi i x \xi} \, V_{\hat g} \hat f(\xi, -x)$.
2. 原子 $g_{x, \xi}$ 具有平均值 $x$ 和离散度 $\Delta(g)$。其变换具有平均值 $\xi$ 和离散度 $\Delta(\hat g)$。以该中心和这些半边长构成的矩形区域面积为 $4 \Delta(g) \Delta(\hat g) \ge \frac1\pi$，且仅对高斯函数 $c \, e^{-\pi a t^2}$、$a > 0$ 成立。
3. 设 $r > 0$。若 $f(t) = 0$ 对于 $|t - x| < r$，则 $|V_g f(x, \xi)| \le \frac{\Delta(g)}{r} \lVert f \rVert$。若 $\hat f(\eta) = 0$ 对于 $|\eta - \xi| < r$，则 $|V_g f(x, \xi)| \le \frac{\Delta(\hat g)}{r} \lVert f \rVert$。
:::

::: proof
由@prop:ftr-rules，经连续性延拓至$L^2(\mathbb{R})$，函数$g_{x, \xi}$的变换为$\eta \mapsto e^{-2\pi i x (\eta - \xi)} \hat g(\eta - \xi)$。因此，普朗歇尔定理给出
$$ V_g f(x, \xi) = \int_{\mathbb{R}} \hat f(\eta) \, \overline{\hat g(\eta - \xi)} \, e^{2\pi i x (\eta - \xi)} \, d\eta , $$
这是第一部分。第二部分中的平均值与离散程度由$|g_{x, \xi}(t)| = |g(t - x)|$和$|\hat g_{x, \xi}(\eta)| = |\hat g(\eta - \xi)|$得出。面积的界限是@eq:uncp-heisenberg-spread，而@prop:uncp-equality给出了等号成立的情况。第三部分中，柯西-施瓦茨不等式给出
$$ |V_g f(x, \xi)|^2 \le \lVert f \rVert^2 \int_{|s| \ge r} |g(s)|^2 \, ds \le \lVert f \rVert^2 \int_{|s| \ge r} \frac{s^2}{r^2} |g(s)|^2 \, ds \le \lVert f \rVert^2 \, \frac{\Delta(g)^2}{r^2} . $$
第二个界限同样地由第一部分得出。
:::

频谱图在$(x, \xi)$中通过围绕$(x, \xi)$的矩形框显示了$f$。我们可以选择矩形框的形状，但其面积不得小于$\frac1\pi$。

给出高斯窗时，以其宽度来表示较为方便。对于$\sigma > 0$设
$$ g_\sigma(t) = (2\pi\sigma^2)^{-1/4} \, e^{-t^2/(4\sigma^2)} , \qquad \Delta(g_\sigma) = \sigma , \qquad \Delta(\hat g_\sigma) = \frac{1}{4\pi\sigma} . $$ {#eq:tfrq-gauss}
这里$|g_\sigma|^2$是均值为$0$、标准差为$\sigma$的正态密度函数，$|\hat g_\sigma|^2$是标准差为$\frac{1}{4\pi\sigma}$的正态密度函数。

::: example ex:tfrq-tones-clicks (两个音调和两个点击声)
设 $f(t) = e^{2\pi i \nu_1 t} + e^{2\pi i \nu_2 t}$ 与 $\nu_1 < \nu_2$。它不属于 $L^2(\mathbb{R})$，但积分 @eq:tfrq-stft 收敛，且
$$ |V_{g_\sigma} f(x, \xi)|^2 = \big| \hat g_\sigma(\xi - \nu_1) + e^{2\pi i x (\nu_2 - \nu_1)} \hat g_\sigma(\xi - \nu_2) \big|^2 . $$
一个周期内$x$的平均值为$|\hat g_\sigma(\xi - \nu_1)|^2 + |\hat g_\sigma(\xi - \nu_2)|^2$，是两个正态密度函数的和，标准差为$s = \frac{1}{4\pi\sigma}$，距离为$d = \nu_2 - \nu_1$。在中间位置，该和函数的二阶导数符号为$\frac{d^2}{4 s^2} - 1$。因此当$d > 2s$时，两个音调之间会出现一个凹陷，即
$$ \sigma > \frac{1}{2\pi d} . $$ {#eq:tfrq-tones}
一次点击对应的时间$t_1$是一个极短的脉冲，其窗口在该脉冲上保持恒定。两个大小相等、相距为$\tau$的点击，在对频率取平均后，形成两个正态密度函数的叠加，其标准差为$\sigma$。当满足$\sigma < \frac\tau2$时，两者之间出现一个凹陷。

对于$d = 20$赫兹，我们需要$\sigma > 7.96$毫秒，而对于$\tau = 10$毫秒，我们需要$\sigma < 5$毫秒。没有高斯窗能同时满足两者。一般而言，一个高斯窗只能分离这两个成对的情况，当且仅当$\tau d > \frac1\pi$成立。这即是海森堡对盒子面积的限制的另一种形式。@fig:tfrq-windows展示了$\sigma = 24$毫秒和$\sigma = 2$毫秒的谱图。
:::

::: figure fig:tfrq-windows {fig=c6-tfrq-windows width=0.95}
两个频率为$100$和$120$赫兹的音调，以及两个在$\pm 5$毫秒处的点击声，用两个窗口来观察。左图：用$\sigma = 24$毫秒的窗口时，两个音调表现为两条线，两个点击声表现为一团模糊，它忽隐忽现，周期为$100$赫兹。右图：用$\sigma = 2$毫秒的窗口时，两个点击声表现为两条线，两个音调融合成一条带，它以$50$毫秒为周期产生拍频。每个角上的方框是窗口的盒子。
:::

右边，音调带忽强忽弱。短窗口把两个相近的音调显示为一个强弱变化的音调。

::: check chk:tfrq-stft
1. 设 $\lVert f \rVert = 2$，设 $g$ 是一个范数为 $1$ 的窗口。求 $\iint |V_g f|^2 \, dx \, d\xi$。
2. 哪两个范数为$1$的窗口$g$、$h$不能在@eq:tfrq-inversion中一起使用？
3. 高斯窗的宽度为$5$毫秒。它的变换在赫兹上的宽度是多少？
:::
