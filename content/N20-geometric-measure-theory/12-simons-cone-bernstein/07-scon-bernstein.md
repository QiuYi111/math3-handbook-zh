---
title: 整体极小图
---

在$\mathbb{R}^m$上的仿射函数是最小曲面方程（@def:eql-minimal-surface）的解

$$ \operatorname{div} \frac{\nabla u}{\sqrt{1 + \lvert \nabla u \rvert^2}} = 0 . $$ {#eq:scon-mse}

在$\mathbb{R}^m$的*整个*空间上还有其他解吗？解$u \in C^2(\mathbb{R}^m)$的图像称为**整体极小图**。对调和函数来说，答案不同：$x_1 x_2$在$\mathbb{R}^2$上调和，但不是仿射函数。1915年，伯恩斯坦证明了：对于$m = 2$，在整个平面上@eq:scon-mse的每个解都是仿射的[@bernstein1915]。对于哪些$m$成立，这个问题称为**伯恩斯坦问题**。答案要用最后几节中的数$8$。

## 从远处

设$u$是$\mathbb{R}^m$上的一个解，设$n = m + 1$，且设

$$ E = \{ (x', x_n) \in \mathbb{R}^m \times \mathbb{R} : x_n < u(x') \} $$

设其图像下方的区域为@thm:mnsr-graph-minimizes。由$G = \mathbb{R}^m$可知，集合$E$在$\mathbb{R}^n$中是周长极小集。我们从越来越远的地方观察它：$\frac1r E$是函数$\frac1r u(r x')$的图像下方的区域，见图@fig:scon-blowdown。对某个合适的序列$r_j \to \infty$，存在极限，并且该极限是一个锥$C$（@thm:mnsr-cones）。这个锥可能比一个图像更陡，但它保持一个性质。设$e = e_n$为竖直方向。若把$E$向下移动，它始终位于$E$内，因此$C - te \subset C$对$t > 0$成立。

::: figure fig:scon-blowdown {fig=n20-scon-blowdown width=0.95}
从越来越远的地方看两个图像：$\frac1r u(r x)$对应$r = 1, 3, 10$。（a）$u = \frac{x}{2} + \sin x$趋于一条直线。（b）$u = \sqrt{1 + x^2}$趋于一个带尖角的锥。这些函数只用来展示缩放，并不满足@eq:scon-mse。
:::

::: lemma lem:scon-degiorgi-step (可以向下移动的锥) {lean="none: Mathlib has no sets of finite perimeter"}
设$n \ge 3$，设$C$是$\mathbb{R}^n$中的周长极小集，是一个以$0$为顶点的锥，且$0$在其边界上。假设$\operatorname{sing} C \subset \{0\}$，并且存在单位向量$e$，使得对所有$t > 0$都有$C - te$包含于$C$中（至多相差一个零测集）。那么$C$是一个半空间（至多相差一个零测集）。
:::

::: proof
设$M$是$C$的去掉$0$的边界，外法向量为$\nu$。它是一个极小超曲面，是$S^{n-1}$中一个非空紧超曲面$\Sigma$上的锥，如@prop:scon-no-cone的证明中那样。设$w = \nu \cdot e$。若在某点$w(x) < 0$，那么$-e$在$x$处指向$C$的外侧，并且对小的$t$，$C$中靠近$x$的点沿$-te$平移后会离开$C$。所以$w \ge 0$。

*函数$w$是局部常数。* 由@eq:scon-translation，$\Delta w + \lvert A \rvert^2 w = 0$。函数$w$在每条射线上都是常数，所以$\nabla w$与径向方向正交。设$\psi \in C_c^1((0, \infty))$，其中$\psi \ge 0$。我们用$\psi(r)$相乘并分部积分。$\psi(r)$的梯度是径向的，所以

$$ \int_M \psi(r) \, \lvert A \rvert^2 w = - \int_M \psi(r) \, \Delta w = \int_M \nabla \psi(r) \cdot \nabla w = 0 . $$

两个因子都非负，且$\psi$任意，所以$\lvert A \rvert^2 w = 0$且$\Delta w = 0$。同样地，$\int_M \psi(r) \lvert \nabla w \rvert^2 = - \int_M \psi(r) \, w \, \Delta w - \int_M w \, \nabla \psi(r) \cdot \nabla w = 0$。所以$w$在$M$的每个连通分支上是常数。

*情形 1：在某个分支$M'$上$w > 0$。* 那么$M'$上$A = 0$。如同@thm:scon-stable-cones的证明，取超平面$P = \{ x \cdot a = 0 \}$，有$M' = P \setminus \{0\}$。假设还存在另一个分支$M''$。它不与$P$相交，所以$x \cdot a$在其上保持固定符号，且从不为$0$。在极小超曲面上，$\Delta (x \cdot a) = \operatorname{div}_M (a - (a \cdot \nu) \nu) = - (a \cdot \nu) H = 0$。$x \cdot a$的径向导数为$\frac{x \cdot a}{r}$。我们乘以$\psi(r)$，并在$M''$（即$\Sigma$的某个分支$\Sigma''$上的锥）上分部积分：

$$ 0 = \int_{M''} \psi'(r) \, \frac{x \cdot a}{r} = \int_0^\infty \psi'(r) \, r^{n-2} \, dr \cdot \int_{\Sigma''} \sigma \cdot a \, d\sigma . $$

第一个因子是$-(n-2) \int \psi(r) \, r^{n-3} \, dr$，对$\psi \ne 0$它不等于$0$。第二个因子由于符号固定而不等于$0$。这是矛盾。所以$M = P \setminus \{0\}$，并且$C$是半空间。

*情形 2：$w = 0$在$M$上。* 那么$e$是$M$在每一点处的切向量。所以过点$x \in M$的直线$t \mapsto x + te$只要不与$0$相交，就留在$M$内，因为$M$在$\mathbb{R}^n \setminus \{0\}$中是闭的。由于$\dim M = n - 1 \ge 2$，存在点$x \in M$不在直线$\mathbb{R} e$上。对这样的$x$和$t > 0$，点$\frac1t x + e = \frac1t (x + te)$在$M$中。当$t \to \infty$时，它趋于$e$，所以$e \in M$，且$e$是正则点。向量$x$是$t$乘以该点与$e$之差。所以$x$属于$M$在$e$处的切空间$T$。直线$\mathbb{R} e$上属于$M$的点也在$T$中，因为$e \in T$。所以$M \subset T \setminus \{0\}$。集合$M$在$T$中是开的，在$\mathbb{R}^n \setminus \{0\}$中是闭的，因此$M = T \setminus \{0\}$，且$C$是半空间。
:::

::: theorem thm:scon-bernstein (伯恩斯坦定理直到七维为止) {lean="none: Mathlib has no sets of finite perimeter"}
设$1 \le m \le 7$，设$u \in C^2(\mathbb{R}^m)$在$\mathbb{R}^m$上解@eq:scon-mse。那么$u$是仿射的。
:::

::: proof
当$m = 1$时，方程说明$u' / \sqrt{1 + u'^2}$是常数。所以$u'$是常数。

设$2 \le m \le 7$且$n = m + 1$，从而$3 \le n \le 8$。我们可以减去一个常数并取$u(0) = 0$。设$E$是图像下方的区域，并设$C$是$\frac{1}{r_j} E$在$L^1_{\mathrm{loc}}(\mathbb{R}^n)$中当序列$r_j \to \infty$时的极限。由@thm:mnsr-cones，这样的极限存在：$C$是周长极小集，是以$0$为顶点的锥，且$0$在其边界上。包含关系$E - te \subset E$对所有$t > 0$成立，所以它对$\frac{1}{r_j} E$和$C$也成立（至多相差一个零测集）。

由@thm:scon-regularity，当$n \le 7$时$\operatorname{sing} C$是空的。当$n = 8$时，它没有极限点，并且是一个锥，所以它包含于$\{0\}$。现在@lem:scon-degiorgi-step说明$C$是半空间。由@cor:mnsr-regular-cone，$E$也是半空间。它是有限值函数的图像下方的区域，所以它的边界超平面不竖直。因此$u$是仿射的。
:::

证明不丢失维度：一个定义在$\mathbb{R}^7$上的图存在于$\mathbb{R}^8$中，其中存在一个奇异锥，但无法将具有一个奇异点的锥向下移动。该引理是德吉奥吉步骤的一种形式。1965年，他证明了在$\mathbb{R}^m$上非仿射的解会产生一个位于$\mathbb{R}^m$中的奇异极小锥，其维度比空间维度低一维[@degiorgi1965]。我们仅需该引理用于具有孤立奇异点的锥。

莫泽在再加一个假设的条件下，证明了对所有维数都成立。

::: theorem thm:scon-moser (莫瑟) {lean="none: needs the Harnack inequality for bounded measurable coefficients"}
设 $m \ge 1$，设 $u \in C^2(\mathbb{R}^m)$在 $\mathbb{R}^m$上满足 @eq:scon-mse。若 $\lvert \nabla u \rvert$有界，则 $u$为仿射函数。
:::

::: proof
$m = 1$的情形已经完成。设$m \ge 2$且$\lvert \nabla u \rvert \le K$。设$g(p) = p / \sqrt{1 + \lvert p \rvert^2}$，其中$p \in \mathbb{R}^m$。它的导数是这个对称矩阵

$$ Dg(p) = \frac{1}{\sqrt{1 + \lvert p \rvert^2}} \Bigl( I - \frac{p \, p^{\mathsf T}}{1 + \lvert p \rvert^2} \Bigr) , $$

特征值特性：沿方向$p$的特征值是$(1 + \lvert p \rvert^2)^{-3/2}$，在与$p$正交的方向上的特征值是$(1 + \lvert p \rvert^2)^{-1/2}$。当$\lvert p \rvert \le K$时，它们介于$(1 + K^2)^{-3/2}$与$1$之间。

固定$h \in \mathbb{R}^m$，并设$v(x) = u(x + h) - u(x)$。$u$和$u(\cdot + h)$都满足方程$\operatorname{div} g(\nabla u) = 0$。两方程相减得

$$ \operatorname{div} (B \nabla v) = 0, \qquad B(x) = \int_0^1 Dg \bigl( \nabla u(x) + \tau \nabla v(x) \bigr) \, d\tau . $$

向量$\nabla u(x) + \tau \nabla v(x)$位于从$\nabla u(x)$到$\nabla u(x + h)$的线段上，所以它们的长度至多为$K$。因此$B$是连续的对称矩阵，所有特征值介于$(1 + K^2)^{-3/2}$与$1$之间，并满足@eq:ewk-elliptic。函数$v$属于$C^2$，并且$\lvert v \rvert \le K \lvert h \rvert$。由关于这类方程的刘维尔定理（@cor:edg-liouville），$v$是常数。所以对所有$x$和$h$，都有$\nabla u(x + h) = \nabla u(x)$，并且$\nabla u$是常数。
:::

这是莫泽为他的 Harnack 不等式[@moser1961]给出的应用之一。证明只有系数的界可用，因为它们在无穷远处的连续性一无所知。

## 答案

::: remark rem:scon-nonaffine (八维及以上)
对于$m = 8$，该定理不成立。Bombieri、De Giorgi 和 Giusti 构造了$\mathbb{R}^8$上@eq:scon-mse的一个解，该解不是仿射的[@bombieri1969]。我们不证明这一点。他们的构造从$S^3 \times S^3$上的锥开始。对于$m > 8$，同一个函数（在其他变量上取常数）是$\mathbb{R}^m$上的一个解。因此，每一个在$\mathbb{R}^m$整体上定义的极小图都是超平面，当且仅当$m \le 7$。由@thm:scon-moser可知，该解在$\mathbb{R}^8$上的梯度无界。
:::

::: check chk:scon-bernstein
1. 为何图形下方区域的下压包含其自身向下平移后的结果？
2. 设$C$为$\mathbb{R}^3$中的半空间$\{ x_1 < 0 \}$，且$e = e_3$。这是@lem:scon-degiorgi-step的证明中的哪种情况？
3. 证明@thm:scon-moser的过程中，缺少$\nabla u$的界时，哪一步失败了？
:::
