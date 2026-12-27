---
title: 练习
---

::: exercise exr:hrs-end-points {level=1}
给出斯坦-托马斯定理的端点指数$p = \frac{2(n+1)}{n+3}$，以及当$n = 5$和$n = 7$时的对偶指数。
:::

::: exercise exr:hrs-cap {level=1}
设$n = 3$，设$S_\delta$为单位球面上满足$|\xi - e_3| \le \delta$、$0 < \delta \le 1$的球冠。证明$\sigma(S_\delta) = \pi\delta^2$，并证明在球冠上$1 - \xi_3 \le \frac{\delta^2}{2}$。计算第11.3节中管状区域$|x'| \le \frac{1}{12\delta}$、$|x_3| \le \frac{1}{6\delta^2}$的体积。
:::

::: exercise exr:hrs-radius {level=1}
设$C$为@eq:hrs-restriction在单位球面上的最佳常数。设$\sigma_r$为球面$|\xi| = r$的表面测度。证明$\sigma_r$的最佳常数为$r^{(n-1)/q - n/p'} \, C$。若$q = 2$，该常数在什么条件下与$r$无关，即对哪些$p$成立？
:::

::: exercise exr:hrs-antipodes {level=1}
列出$|k| = 5$中满足$k + l = 0$的$12$个整数点$\{k, l\}$的所有配对。在$m = (8, 4)$和$m = (8, 6)$处求$b_m$，假设所有系数都等于$1$。
:::

::: exercise exr:hrs-hyperplane {level=2}
证明 @prop:hrs-hyperplane。
:::

::: exercise exr:hrs-tt-star {level=2}
证明 @lem:hrs-tt-star。
:::

::: exercise exr:hrs-constant {level=2}
设$n \ge 2$。利用@eq:hos-sphere证明：单位球面上函数$1$的延拓$E1$属于$L^q(\mathbb{R}^n)$，当且仅当$q > \frac{2n}{n-1}$。
:::

::: exercise exr:hrs-knapp {level=2}
证明@prop:hrs-knapp。取函数$f$，使$\hat f$是两个凸起的乘积：一个在切方向上尺度为$\delta$，一个在法方向上尺度为$\delta^2$。
:::

::: exercise exr:hrs-scaling {level=2}
设$q \in [1, \infty)$，且对所有$f \in \mathcal{S}(\mathbb{R}^n)$假设$\lVert u \rVert_{L^q(\mathbb{R}^{n+1})} \le C \lVert f \rVert_2$，其中$u$是方程$\partial_t u = i\Delta u$满足初值$u(\cdot, 0) = f$的解。证明$q = \frac{2(n+2)}{n}$。
:::

::: exercise exr:hrs-gaussian {level=3}
设$n = 1$和$f(x) = e^{-\alpha x^2}$，其中$\alpha \in \mathbb{C}$、$\operatorname{Re} \alpha > 0$。当$C = 1$时计算@eq:hrs-strichartz的两边，并证明对每个这样的$\alpha$，两边之比为$12^{-1/12}$。
:::

::: exercise exr:hrs-paraboloid {level=3}
设$S = \{(\xi, -2\pi|\xi|^2) : \xi \in \mathbb{R}^n\}$。对$S$中位于$\mathbb{R}^{n+1}$内且满足$|\xi| \le 1$的部分使用@thm:hrs-stein-tomas，给出@thm:hrs-strichartz的另一种证明。
:::

::: exercise exr:hrs-cone {level=3}
设$S = \{\xi \in \mathbb{R}^3 : \xi_3 = |(\xi_1, \xi_2)|, \ 1 < \xi_3 < 2\}$，它是锥面的一部分。设$\mu = \psi\sigma$，其中$\psi \ge 0$在$S$中光滑且具有紧支集，但不满足$0$。证明$|\hat\mu(\xi)| \le C(1 + |\xi|)^{-1/2}$。对哪些$p$，@thm:hrs-stein-tomas的证明能给出从$L^p(\mathbb{R}^3)$到$L^2(\mu)$的界？
:::

::: exercise exr:hrs-equal {level=3}
设$\Lambda$为以$0$为中心、半径为$\rho > 0$的圆上的所有整数点的集合。设$N$为其个数，且假设$N \ge 2$。证明当$P = \sum_{k \in \Lambda} e^{2\pi i k \cdot x}$时，有$\lVert P \rVert_4^4 = 3N^2 - 3N$。当圆心为$z$且满足$2z \notin \mathbb{Z}^2$时，情况如何变化？
:::

::: exercise exr:hrs-critical {level=3}
设$n \ge 2$、$a \ge 0$和$1 \le p < 2$，且对所有$f \in \mathcal{S}(\mathbb{R}^n)$假设$\lVert B_1^a f \rVert_p \le C \lVert f \rVert_p$成立。证明$K_a \in L^p$，并证明$a > \frac np - \frac{n+1}{2}$。第二部分的证明中，用$M > a + \frac12$阶的$m_a$之差从下方来界定$\int_{|x| > \varepsilon R} |K_a|^2 \, dx$。
:::

::: exercise exr:hrs-foschi {level=4 source=foschi2007}
证明@eq:hrs-strichartz中对于$n = 1$的最佳常数是$12^{-1/12}$，对于$n = 2$的最佳常数是$2^{-1/2}$。把$u^3$或$u^2$写成对频率的积分，然后在空间和时间上使用普朗歇尔定理。
:::

::: exercise exr:hrs-carleson-sjolin {level=4 source=carlesonsjolin1972}
设$n = 2$。假设$B_1^a$在每个$a > 0$下在$L^4(\mathbb{R}^2)$上都有界（这是卡尔松和舍林证明的）。证明$B_1^a$对所有$1 \le p \le \infty$和$a > \max(a(p), 0)$在$L^p(\mathbb{R}^2)$上有界。
:::

::: exercise exr:hrs-compute {level=2 compute=true}
对$1 \le M \le 10^4$，令$N(M)$为圆$|k|^2 = M$上整数点的个数。分别计算这些圆在所有系数都等于$1$时的$\lVert P \rVert_4^4 / \lVert P \rVert_2^4$，并与$3 - \frac3N$比较。最大值是多少，在哪个$M$处取得？其他系数的选择是否能在其中一个圆上得到更大的值？
:::

::: exercise exr:hrs-lean {level=2 lean=true}
在 Lean 中证明：在$\mathbb{R}^2$中，两个半径相同的不同圆至多有两个公共点。使用如下形式：若$k$和$l$同时位于两个圆上，且$k \ne l$，则每个公共点都是$k$或$l$。然后用`decide`计算$396$的值@ex:hrs-circle-five。
:::

::: lean exr:hrs-lean
:::

## 谈谈它

- 把$\hat f$限制到一个球面上，对满足某种$p > 1$的$f \in L^p$是有意义的，但对超平面则没有意义。这两个曲面的区别何在？先用文字就曲面的小块来描述，再在证明中说明。
- @thm:hrs-plane和@thm:hrs-zygmund的证明都用到了正方形。用这种方法能得到哪些指数？为什么同样的方法对环面上的$p' = 5$不适用？
- 有人认为，传播的波必须损失质量。$\lVert u(\cdot, t) \rVert_2$和@thm:hrs-strichartz对此有何说法？
