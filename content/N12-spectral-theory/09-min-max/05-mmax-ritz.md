---
title: 瑞利-里茨与坦普尔法
---

设$A$自伴且有下界，设$L \subset Q(A)$的维数为$n$，标准正交基为$\varphi_1, \ldots, \varphi_n$。$A$限制到$L$上是埃尔米特矩阵$h = (q(\varphi_i, \varphi_j))_{i, j \le n}$，其特征值$\nu_1 \le \cdots \le \nu_n$称为$L$的里茨值。对$u = \sum_j c_j \varphi_j$，有$q(u) = \langle c, h c \rangle$和$\lVert u \rVert = |c|$。

::: proposition prop:mmax-ritz (瑞利-里茨界限)
$\mu_k(A) \le \nu_k$对所有$k = 1, \ldots, n$成立。若$L \subset L'$且$\dim L' = n'$，则$L'$的里茨值$\nu'_k$满足：对所有$k \le n$有$\nu'_k \le \nu_k$。
:::

证明见@exr:mmax-ritz，其中把$h$换成@thm:man-courant-fischer。因此，递增子空间列$L_1 \subset L_2 \subset \cdots$的里茨值递减。若各$L_n$的并$C$是形式核心，它们就收敛到$\mu_k(A)$。事实上，$C$中任一维数为$k$的子空间都包含在某个$L_n$中，所以第$k$个里茨值的极限就是@prop:mmax-core中的下确界。若在@ex:sadj-oscillator的埃尔米特函数$g_0, \ldots, g_{n-1}$张成的空间中取$-\frac{d^2}{dx^2} + x^4$，且$c_2 = 0$，$c_4 = 1$，则$h$是@alg:krel-hermite-matrix的矩阵。@fig:mmax-ritz显示了前四个里茨值。

::: figure fig:mmax-ritz {fig=n12-mmax-ritz width=0.95}
(a) $\nu_1, \ldots, \nu_4$ 在 $-\frac{d^2}{dx^2} + x^4$ 相对于 $n = 1, \ldots, 24$ 的 $g_0, \ldots, g_{n-1}$ 范围内的瑞茨值。每个值出现在 $n = k$ 处，并递减至特征值 $\mu_k$（虚线）：$1.0604$, $3.7997$, $7.4557$, $11.6447$（与 $n = 60$ 相关的瑞茨值，由 `Quartic` 给出）。(b) 误差 $\nu_k - \mu_k$ 在对数尺度上相对于 $n$ 的表现。
:::

一个里茨值并不能说明它离特征值有多近。要得到下界，需要一个低于其余谱的数$\nu$。

::: theorem thm:mmax-temple (坦普尔不等式)
设$A$为自伴且有下界，设$\mu_1 = \inf \sigma(A)$，且设$\nu \le \inf (\sigma(A) \setminus \{ \mu_1 \})$。设$u \in D(A)$满足$\lVert u \rVert = 1$和$e = \langle u, A u \rangle < \nu$。则
$$ e - \frac{\lVert A u \rVert^2 - e^2}{\nu - e} \le \mu_1 \le e . $$ {#eq:mmax-temple}
:::

::: proof
上界是@eq:qfrm-bottom。对$t \in \sigma(A)$，要么有$t = \mu_1$，要么有$t \ge \nu$，两种情况下都有$(t - \mu_1)(t - \nu) \ge 0$。谱测度$\mu_u$的支集在$\sigma(A)$上，它是一个概率测度，并且由@prop:spub-integral可得$\int t \, d\mu_u = e$和$\int t^2 \, d\mu_u = \lVert A u \rVert^2$。所以
$$ 0 \le \int (t - \mu_1)(t - \nu) \, d\mu_u(t) = \lVert A u \rVert^2 - (\mu_1 + \nu) e + \mu_1 \nu , $$
也就是说，$\mu_1 (\nu - e) \ge \nu e - \lVert A u \rVert^2$。除以$\nu - e > 0$，写出$\nu e - \lVert A u \rVert^2 = e(\nu - e) - (\lVert A u \rVert^2 - e^2)$。
:::

这是**Temple 不等式**。分子$\lVert A u \rVert^2 - e^2 = \lVert (A - e) u \rVert^2$是残差的平方，所以当$u$接近特征向量、且$\nu$远大于$e$时，下界接近$e$。数$\nu$必须是$\mu_2$的下界，它可以来自比较算子（@cor:mmax-monotone）或对称性；@sec:mmax-computing为四次振子找到了这样的下界。

::: example ex:mmax-temple-oscillator (振子的 Temple 界)
设 $A = -\frac{d^2}{dx^2} + x^2$，其特征值为 $1, 3, 5, \ldots$（@ex:sadj-oscillator），设 $u$为归一化的高斯分布 $e^{-x^2}$，即 $a = 2$情形的 $e^{-a x^2/2}$，它不是特征向量。利用 @ex:mmax-gaussian的矩，$A e^{-ax^2/2} = (a + (1 - a^2) x^2) e^{-ax^2/2}$给出
$$ e = \frac{a^2 + 1}{2a} = \frac54 , \qquad \lVert A u \rVert^2 - e^2 = \frac{(1 - a^2)^2}{2a^2} = \frac98 . $$
由$\nu = 3$可知，@eq:mmax-temple得出$\mu_1 \ge \frac54 - \frac{9/8}{7/4} = \frac{17}{28} \approx 0.61$。高斯函数是偶函数，且$A$在偶函数上的限制是自伴算子，其特征值为$1, 5, 9, \ldots$。因此，对它应用@thm:mmax-temple，结合$\nu = 5$，可得$\mu_1 \ge \frac54 - \frac{9/8}{15/4} = \frac{19}{20}$。所以$0.95 \le 1 \le 1.25$。
:::

::: check chk:mmax-ritz
1. 求 $-\frac{d^2}{dx^2} + x^2$ 在 $e^{-x^2/2}$ 和 $x^2 e^{-x^2/2}$ 张成的空间中的瑞茨值。
2. 对于$A = -\frac{d^2}{dx^2} + x^2$和$u = (g_0 + g_1)/\sqrt2$，@eq:mmax-temple与$\nu = 5$结合会得到什么，又出了什么问题？
:::
