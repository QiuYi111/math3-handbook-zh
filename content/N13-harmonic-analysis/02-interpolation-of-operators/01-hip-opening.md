---
title: 两个界给出了两者之间的全部结果
---

设$(X, \mu)$和$(Y, \nu)$为测度空间。算子$T$把$X$上的可测函数映射为$Y$上的可测函数。

::: definition def:hip-type (算子的类型) {lean="none: Mathlib has no name for operators of type p, q on a class of functions"}
设$D$是$X$上可测函数的线性空间，设$T$把$D$映射到$Y$上的可测函数，并设$1 \le p, q \le \infty$。

1. 若存在常数$M$，使对所有$f \in D \cap L^p(\mu)$都有$\lVert Tf \rVert_q \le M \lVert f \rVert_p$，则称$T$为$(p, q)$型。这样的最小常数$M$称为$T$从$L^p$到$L^q$的范数。
2. 若对所有$f \in D \cap L^p(\mu)$都有$\lVert Tf \rVert_{q,\infty} \le M \lVert f \rVert_p$，则称$T$为弱$(p, q)$型，常数为$M$。当$q = \infty$时，这就是$(p, \infty)$型，所以我们记$\lVert \cdot \rVert_{\infty,\infty} = \lVert \cdot \rVert_\infty$。
3. $T$的类型图是正方形$[0, 1]^2$中使$T$为$(p, q)$型的点$(\frac1p, \frac1q)$的集合。
:::

马尔可夫不等式给出$\alpha \, \nu\{ |g| > \alpha \}^{1/q} \le \lVert g \rVert_q$，所以$(p, q)$型算子也是弱$(p, q)$型，且常数相同。弱型的界就是弱型不等式。当$0 < \theta < 1$时，从$(\frac{1}{p_0}, \frac{1}{q_0})$到$(\frac{1}{p_1}, \frac{1}{q_1})$的线段上有点$(\frac{1}{p}, \frac{1}{q})$，满足
$$ \frac1p = \frac{1 - \theta}{p_0} + \frac{\theta}{p_1} , \qquad \frac1q = \frac{1 - \theta}{q_0} + \frac{\theta}{q_1} . $$ {#eq:hip-theta}

若$f$既属于$L^{p_0}(\mu)$又属于$L^{p_1}(\mu)$，则取@eq:hip-theta中的$p$时，有
$$ \lVert f \rVert_p \le \lVert f \rVert_{p_0}^{1 - \theta} \lVert f \rVert_{p_1}^{\theta} , $$ {#eq:hip-log-convex}
所以$\log \lVert f \rVert_p$是$\frac1p$的凸函数。@exr:hip-log-convex要求给出两个证明。

## 两个例子

::: example ex:hip-convolution-diagram (卷积)
设$g \in L^1(\mathbb{R}^n)$且$Tf = f * g$。由@prop:lsp-young-convolution，当$1 \le p \le \infty$时，$T$是$(p, p)$型，范数至多为$\lVert g \rVert_1$。所以类型图包含从$(0, 0)$到$(1, 1)$的对角线。若$g$也有界，则$\lVert f * g \rVert_\infty \le \lVert g \rVert_\infty \lVert f \rVert_1$补上顶点$(1, 0)$，@cor:hip-young补上三点之间的三角形。
:::

设$L^{p_0}(\mu) + L^{p_1}(\mu)$为所有和$g + h$的集合，其中$g \in L^{p_0}(\mu)$且$h \in L^{p_1}(\mu)$。第二个例子是定义在$L^1(\mathbb{R}^n) + L^2(\mathbb{R}^n)$上的傅里叶变换（N8，第6.7节）。其类型图包含$(1, 0)$和$(\frac12, \frac12)$，常数为$1$。由N8可知，直线$\frac1p + \frac1q = 1$以外的点都不属于类型图；由@eq:plch-chirp以及其余变量上的高斯函数，可知满足$p > 2$的点也不属于类型图。

我们可以把$f \in L^{4/3}(\mathbb{R}^n)$在高度$A > 0$处切成$g = f 1_{\{|f| > A\}}$和$h = f - g$。在$\{ |f| > A \}$上有$|f| \le A^{-1/3} |f|^{4/3}$，在其余部分有$|f|^2 \le A^{2/3} |f|^{4/3}$。所以
$$ \lVert \hat g \rVert_\infty \le \lVert g \rVert_1 \le A^{-1/3} \lVert f \rVert_{4/3}^{4/3} , \qquad \lVert \hat h \rVert_2^2 = \lVert h \rVert_2^2 \le A^{2/3} \lVert f \rVert_{4/3}^{4/3} . $$
没有单一的$A$能说明$\hat f$属于$L^4$。接下来有两种方法。

- 让$A$依赖于观察$\hat f$时的高度。这是马尔钦凯维奇的方法（@sec:hip-marcinkiewicz）。它既不需要线性，也不需要强界，但它的常数比所需的更大。
- 用一条在$z$中解析的路径$f_z$把$f$与$L^1$中的函数和$L^2$中的函数连起来，再用最大模原理。这是托林的方法（@sec:hip-riesz-thorin）。它需要线性算子和复标量，这里给出的常数是$1$。

::: check chk:hip-opening
1. 一个算子是$(2, 6)$型，也是$(4, 4)$型。线段中点对应怎样的$p$和$q$？
2. 函数$f$满足$\lVert f \rVert_1 = 4$和$\lVert f \rVert_2 = 1$。@eq:hip-log-convex对$\lVert f \rVert_{4/3}$说明了什么？
:::
