---
title: 维纳积分
---

当被积函数是确定性函数时，积分是高斯变量。这些积分早于伊藤积分：Paley、Wiener和Zygmund在1933年为确定性$f$定义了$\int f \, dB$。

设$f \in L^2([0, \infty))$为博雷尔函数。它是循序可测的，且$\int_0^t f^2 \, ds < \infty$，所以$f \cdot B$由第2.5节定义。其二次变差$\int_0^t f(s)^2 \, ds$被$\lVert f \rVert_2^2$有界，所以$f \cdot B \in \mathbb{H}^2$（@prop:qvs-h2-bracket），且**维纳积分**$\int_0^\infty f \, dB = (f \cdot B)_\infty$的二阶矩为$\lVert f \rVert_2^2$。

::: proposition prop:itoi-wiener-gaussian (维纳积分是高斯变量)
对$f_1, \dots, f_m \in L^2([0, \infty))$，向量$(\int f_1 \, dB, \dots, \int f_m \, dB)$是高斯向量，均值为$0$，协方差为
$$ \operatorname{Cov}\Bigl( \int_0^\infty f_i \, dB, \int_0^\infty f_j \, dB \Bigr) = \int_0^\infty f_i(s) f_j(s) \, ds . $$ {#eq:itoi-wiener-covariance}
所以$f \mapsto \int f \, dB$是从$L^2([0, \infty))$到$L^2(\mathbb{P})$的一个线性等距映射，其像为一组高斯变量构成的闭子空间。过程$\int_0^t f \, dB$是具有独立增量的高斯过程。
:::

::: proof
对同一划分上的阶梯函数$f_i = \sum_k c_{ik} \mathbf{1}_{(t_k, t_{k+1}]}$，由@cor:itoi-isometry得$\int f_i \, dB = \sum_k c_{ik} \Delta_k$，且增量$\Delta_k$相互独立且服从高斯分布（@prop:brown-increments）。所以该向量是高斯向量，其协方差为@eq:itoi-wiener-covariance。

阶梯函数在$L^2([0, \infty))$中稠密（@thm:lsp-dense）。取$L^2$中的阶梯函数$f_i^n \to f_i$。由等距性质，在$L^2(\mathbb{P})$中有$Y_i^n = \int f_i^n \, dB \to Y_i = \int f_i \, dB$，且协方差收敛到@eq:itoi-wiener-covariance。对$u \in \mathbb{R}^m$，$|e^{ix} - e^{iy}| \le |x - y|$给出
$$ \mathbb{E} e^{i \sum_i u_i Y_i} = \lim_n \mathbb{E} e^{i \sum_i u_i Y_i^n} = \lim_n e^{-\frac12 \sum_{i, j} u_i u_j \int f_i^n f_j^n} = e^{-\frac12 \sum_{i, j} u_i u_j \int f_i f_j} , $$
且@prop:chf-vector-uniqueness的第1部分表明该向量是高斯向量。等距映射的像是完备的，因此是闭的。对不相交区间$(s_1, t_1], \dots, (s_r, t_r]$，$\int_0^t f \, dB$的增量是函数$f \mathbf{1}_{(s_i, t_i]}$的积分，而这些函数在$L^2$中正交。所以这些增量构成高斯向量，其协方差矩阵是对角矩阵。它的特征函数是各坐标特征函数的乘积，且@prop:chf-vector-uniqueness的第2部分表明这些增量相互独立。
:::

设$(h_n)$为$L^2([0, 1])$的标准正交基。由@prop:itoi-wiener-gaussian，变量$Z_n = \int_0^1 h_n \, dB$相互独立且服从$N(0, 1)$。由@thm:hilb-parseval，在$L^2$中有$\mathbf{1}_{[0, t]} = \sum_n \bigl( \int_0^t h_n \bigr) h_n$，且等距性质给出
$$ B_t = \int_0^1 \mathbf{1}_{[0, t]} \, dB = \sum_n \Bigl( \int_0^t h_n(s) \, ds \Bigr) Z_n \quad \text{in } L^2(\mathbb{P}). $$ {#eq:itoi-haar-series}
取基$1$和$\sqrt2 \cos(k \pi s)$（$k \ge 1$），这就是P4第10章Wiener级数@eq:bmc-wiener-series的倒读。那里给定$Z_n$，级数构造出$B$；这里给定$B$，其系数是Wiener积分。取Haar系$1$，由@prop:hilb-haar-complete中的$\psi_{j,k}$可知，函数$\int_0^t \psi_{j,k}$是帐篷函数，该级数就是P3中的Lévy中点构造（@thm:brown-levy-construction）。带$j < n$的项张成阶梯函数$V_n$，所以只对这些项的部分和，是经过$B$在点$m 2^{-n}$处取值（@fig:itoi-wiener）的多边形。

::: figure fig:itoi-wiener {fig=p6-itoi-wiener width=0.95}
(a) Haar函数$\psi_{0,0}$、$\psi_{1,0}$和$\psi_{1,1}$。(b) 一条布朗路径，以及@eq:itoi-haar-series在$1$上的部分和；这些部分和再按$\psi_{j,k}$求和，其中$j < n$，且分别取$n = 1$、$3$和$6$，得到在$2$、$8$和$64$个等步长处的路径点的多边形。
:::

::: example ex:itoi-wiener-pair (两个方差为$1/3$的积分)
由@prop:itoi-wiener-gaussian，$\int_0^1 s \, dB_s$的分布为$N(0, 1/3)$。由@exr:itoi-parts，$\int_0^1 B_s \, ds = B_1 - \int_0^1 s \, dB_s = \int_0^1 (1 - s) \, dB_s$，所以它的分布也是$N(0, 1/3)$，且@eq:itoi-wiener-covariance给出协方差$\int_0^1 s(1 - s) \, ds = 1/6$。`examples/P6/itointegral`中的检验用$20000$条路径证实了这三个值。
:::

@exr:itoi-parts这一步对$[0, t]$上每个有限变差连续函数$f$都成立。分部求和给出
$$ \sum_{k=0}^{n-1} f(t_k) \Delta_k = f(t) B_t - \sum_{k=0}^{n-1} B(t_{k+1}) \bigl( f(t_{k+1}) - f(t_k) \bigr) . $$
由@prop:itoi-riemann，左边依概率趋于$\int_0^t f \, dB$；由@thm:bv-rs-exists，最后一项对每条路径趋于Stieltjes积分$\int_0^t B \, df$。所以
$$ \int_0^t f \, dB = f(t) B_t - \int_0^t B_s \, df(s) $$ {#eq:itoi-pwz}
几乎必然成立。右边是逐路径定义的，Paley、Wiener和Zygmund正是这样首次定义该积分的。对$C^1$中的$f$，$df(s) = f'(s) \, ds$。该公式要求$f$有有限变差。对$f = B$，第2.1节表明$\int_0^t B \, dB$的和在区间内不同点处有不同极限，所以$\int B \, dB$不是Stieltjes积分。

::: example ex:itoi-ou (Ornstein-Uhlenbeck过程)
对$x \in \mathbb{R}$，设
$$ X_t = e^{-t} x + \int_0^t e^{-(t - s)} \, dB_s = e^{-t} x + e^{-t} \int_0^t e^s \, dB_s . $$ {#eq:itoi-ou}
由@prop:itoi-wiener-gaussian可知，$X$是一个均值为$e^{-t} x$的高斯过程。对于$s \le t$，
$$ \operatorname{Cov}(X_s, X_t) = e^{-s-t} \int_0^s e^{2r} \, dr = \frac{e^{-|t - s|} (1 - e^{-2 \min(s, t)})}{2} . $$ {#eq:itoi-ou-covariance}
由$x = 1$，在$t = 1$处的均值为$e^{-1} = 0.3679$，方差为$(1 - e^{-2})/2 = 0.4323$（@fig:itoi-ou）。现在设$X_0$服从$N(0, 1/2)$，且与$B$独立，并把$x$换成$X_0$。则$X$是高斯过程，均值为$0$，对$s \le t$有协方差$e^{-s-t}/2 + e^{-|t - s|}(1 - e^{-2s})/2 = e^{-|t - s|}/2$。这就是@def:gpr-ou中的平稳Ornstein-Uhlenbeck过程，取$\lambda = 1$和$\sigma^2 = 1/2$。第五章证明$X$满足$dX_t = -X_t \, dt + dB_t$。
:::

::: figure fig:itoi-ou {fig=p6-itoi-ou width=0.95}
从$x = 1$出发、$[0, 3]$上的Ornstein-Uhlenbeck过程五条路径，以及均值$e^{-t}$和其两侧两倍标准差带$\pm 2 ((1 - e^{-2t})/2)^{1/2}$。
:::

公式@eq:itoi-ou给出一个精确的采样器。对于步长$h$，$X_{t+h} = e^{-h} X_t + \int_t^{t+h} e^{-(t+h-s)} \, dB_s$。最后一项是$N(0, (1 - e^{-2h})/2)$，它与$\mathcal{F}_t$独立。由`examples/P6/itointegral`中的函数`OUPath`使用这个步长，所以无论步长多大，它的样本都服从正确的分布。

::: example ex:itoi-bridge (一座向未来延伸的桥)
对于$0 \le t < 1$设
$$ X_t = (1 - t) \int_0^t \frac{dB_s}{1 - s} . $$
对于每个 $t < 1$，被积函数 $\mathbf{1}_{[0, t]}(s)/(1 - s)$ 属于 $L^2([0, \infty))$，因此由 @prop:itoi-wiener-gaussian 可得 $X$ 是一个中心高斯过程。对于 $T < T' < 1$，$[0, T]$ 和 $[0, T']$ 在 $[0, T]$ 上的积分由 @prop:itoi-stopping 一致，因此它们定义了一个在 $[0, 1)$ 上的连续过程，且 $X$ 的路径在该区间上连续。对于 $s \le t < 1$，@eq:itoi-wiener-covariance 给出
$$ \operatorname{Cov}(X_s, X_t) = (1 - s)(1 - t) \int_0^s \frac{dr}{(1 - r)^2} = (1 - s)(1 - t) \frac{s}{1 - s} = \min(s, t) - st , $$
布朗桥的协方差为@def:gpr-bridge。方差为$t(1 - t)$，当$t \to 1$时趋于$0$。第5章表明$X_t \to 0$几乎必然成立，因此$X$在$X_1 = 0$下是布朗桥，且$X$满足方程$dX_t = -X_t/(1 - t) \, dt + dB_t$。P4中的桥$B_t - t B_1$使用终点值$B_1$，而$X_t$只用到了时间$t$之前的路径，因此$X$是适应的。
:::

::: check chk:itoi-wiener
1. 求$\int_0^2 (1 + s) \, dB_s$的分布。
2. $B_1$和$\int_0^1 (1 - 2s) \, dB_s$是否独立？
:::
