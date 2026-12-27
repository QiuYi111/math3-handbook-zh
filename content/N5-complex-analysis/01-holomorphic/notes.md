---
title: 补充阅读
---

## 历史

挪威测量员 Caspar Wessel 于1797年向丹麦皇家科学院宣读了一篇论文，把复数画成平面上的有向线段。他这样乘两条线段：长度相乘，角度相加，如@prop:hol-polar-product[@wessel1799]所示。这篇论文在丹麦以外一个世纪内无人知晓。Jean-Robert Argand 于1806年在一本不署名的小书中发表了同样的想法[@argand1806]。高斯在研究双二次剩余时，用平面上的点表示复数。在他1831年的公告中，他把$a + bi$解释为格点，并给这些数起名为“复数”[@gauss1831]。

@thm:hol-cauchy-riemann的方程出现在达朗贝尔和欧拉关于流体与积分的研究中，柯西在复极限积分的研究中也使用了它们。黎曼在1851年的论文中把这些方程作为复变函数的定义。他证明了这样的函数保持角度，并通过实部与虚部来研究它，实部与虚部满足拉普拉斯方程[@riemann1851]。偏导数连续时的条件@thm:hol-cr-sufficient是大多数教材采用的条件。Looman 在1923年提出：如果只知道偏导数存在，还能得到什么？并给出了例子@exr:hol-looman[@looman1923]。Hurwitz 在1898年证明，在$\mathbb{R}^n$上存在满足$|xy| = |x||y|$的乘积，当且仅当$n = 1, 2, 4, 8$[@hurwitz1898]。四元数和八元数分别给出$n = 4$和$n = 8$的情形的乘积，而@exr:hol-no-three证明了$n = 3$的情形。

## 后续内容

第二章用幂级数定义复数的指数、正弦和余弦，并证明$e^{i\theta} = \cos\theta + i\sin\theta$。它在沿负实轴割开的平面上定义对数，其中@prop:hol-arg-continuous给出其虚部。第三章沿曲线积分全纯函数。第四章证明全纯函数有任意阶导数，因此@cor:hol-harmonic-parts中的二阶导数总是存在。第八章从这一推论出发，求解圆盘上的狄利克雷问题。第九章用黎曼球面讨论莫比乌斯变换，其中@exr:hol-inversion-sphere通过$1/z$引入这些变换。N15 研究多复变函数，其中柯西-黎曼方程对每个变量都成立。

## 其他书籍

@ahlfors1979的第1章讨论复数、球面和平面的几何，@ahlfors1979的第2章讨论解析函数和柯西-黎曼方程。@steinshakarchi2003的第1章用更少的篇幅讲了相同的内容，并进一步讲到幂级数。@needham2023把复导数描绘成一个小的旋转和拉伸（见@fig:hol-small-square），并在全书中使用这类图。在 Mathlib 中，复数对应`Complex`，并有`Complex.normSq`、`Complex.mul_conj`和`Complex.conj_conj`。模就是范数，有`norm_mul`和`norm_add_le`。主辐角是`Complex.arg`，有`Complex.neg_pi_lt_arg`、`Complex.arg_le_pi`和`Complex.norm_mul_exp_arg_mul_I`。扩充平面是`OnePoint ℂ`，`onePointEquivSphereOfFinrankEq`和`stereographic'`分别给出球面和投影。复导数是`HasDerivAt`和`DifferentiableAt`，`HasDerivAt.real_of_complex`和`HasDerivAt.complexToReal_fderiv`给出@thm:hol-cauchy-riemann的实导数。全纯函数和整函数是`DifferentiableOn`和`Differentiable`，`conformalAt_iff_differentiableAt_or_differentiableAt_comp_conj`说明保持角度的映射是全纯或反全纯的。Mathlib 中没有@thm:hol-cr-sufficient或@thm:hol-stereographic-circles这种形式@mathlib2026。
