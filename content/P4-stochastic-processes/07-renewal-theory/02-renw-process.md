---
title: 更新过程
---

::: definition def:renw-process (更新过程)
设$X_1, X_2, \ldots$是相互独立同分布的随机变量，满足$\mathbb{P}(X_1 > 0) = 1$，均值为$\mu = \mathbb{E}[X_1] \in (0, \infty]$。设$S_0 = 0$和$S_n = X_1 + \cdots + X_n$。序列$(S_n)$是一个**更新过程**，间隔为$X_n$，更新时刻为$S_1, S_2, \ldots$。它的计数过程是
$$ N_t = \max\{n \ge 0 : S_n \le t\} \quad (t \ge 0) . $$ {#eq:renw-count}
:::

::: lean def:renw-process
:::

本章中$(S_n)$始终是这样的过程，$X$是一个服从间隔分布的随机变量，且$1/\infty = 0$。时间与计数由下面的关系联系起来：
$$ \{N_t \ge n\} = \{S_n \le t\} . $$ {#eq:renw-inverse}
由强大数定律，$S_n \to \infty$几乎必然成立，所以对所有的$t$，$N_t$同时有限。当间隔服从指数分布时，计数过程就是泊松过程。

P3 对有限的$\mu$证明了$N_t / t \to 1 / \mu$几乎必然成立。那里的证明对$\mu = \infty$也成立，只需用@prop:slaw-infinite-mean代替均值有限的强大数定律。所以
$$ \frac{N_t}{t} \to \frac1\mu \quad \text{almost surely, for each } \mu \in (0, \infty] . $$ {#eq:renw-rate}
@fig:renw-counting展示了五条路径。

::: figure fig:renw-counting {fig=p4-renw-counting width=1.0}
这是 7.1 节中伽马寿命的五盏模拟灯的比值$N_t / t$。所有路径都趋于速率$1/\mu = 0.5$。虚线曲线是$0.5 \pm 2 \cdot \sqrt{0.25/t}$，由下一节的中心极限定理给出，是两倍标准差。
:::

## 更新函数

::: definition def:renw-function (更新函数)
对$t \ge 0$，**更新函数**是$U(t) = \mathbb{E}[N_t]$。
:::

::: lean def:renw-function
:::

起始时刻$0$不计入。把起点计入的书用的是函数$1 + U$。由@eq:renw-inverse和尾和公式，
$$ U(t) = \sum_{n=1}^{\infty} \mathbb{P}(S_n \le t) . $$ {#eq:renw-series}

::: proposition prop:renw-finite (更新函数是有限的)
设$q = \mathbb{E}[e^{-X}]$。则$q < 1$，且对所有$t \ge 0$和$n \ge 1$，
$$ \mathbb{P}(N_t \ge n) \le e^t q^n , \qquad U(t) \le \frac{q \, e^t}{1 - q} < \infty . $$
所以$N_t$的一切矩都是有限的。对$s, h \ge 0$，
$$ U(s + h) - U(s) \le 1 + U(h) . $$ {#eq:renw-window}
:::

::: proof
由于$X > 0$几乎必然成立，$e^{-X} < 1$几乎必然成立，且$q < 1$。由马尔可夫不等式和独立性，$\mathbb{P}(N_t \ge n) = \mathbb{P}(e^{-S_n} \ge e^{-t}) \le e^t \, \mathbb{E}[e^{-S_n}] = e^t q^n$。对$n \ge 1$求和，可得到$U(t)$的上界。$N_t$的尾部是几何的，所以一切矩都有限。

对@eq:renw-window，设$M = N_s + 1$，于是$S_M$是$s$之后的第一个更新时刻。若$S_M > s + h$，则$(s, s + h]$内没有更新。若$S_M \le s + h$，则$(s, s + h]$内的更新包括$S_M$本身，以及满足$S_{M+k} - S_M \le h$的那部分$S_{M + k}$。对每个$m$，事件$\{M = m\}$只由$X_1, \ldots, X_m$决定，所以在给定$M = m$的条件下，间隔$X_{m+1}, X_{m+2}, \ldots$仍然独立同分布，服从$X$的分布。因此这类$k \ge 1$的平均个数是$U(h)$，总个数至多是$1 + U(h)$。
:::

::: lean prop:renw-finite
:::

由@eq:renw-window可知，无论窗口在哪里，给定长度的窗口里平均都不会有太多更新。7.4 节需要这个界。

## 下一个更新时刻的 Wald 恒等式

设$\mathcal{F}_n$是由$\sigma$生成的$X_1, \ldots, X_n$-代数。证明中用到了：第一次在$t$之后的更新的序号$N_t + 1$是停时，因为$\{N_t + 1 \le n\} = \{S_n > t\} \in \mathcal{F}_n$。它的均值$U(t) + 1$是有限的。所以对$\mu < \infty$，由 Wald 恒等式（@thm:mart-wald）得到
$$ \mathbb{E}[S_{N_t + 1}] = \mu \, (U(t) + 1) . $$ {#eq:renw-wald}

时刻$S_{N_t + 1}$等于$t$加上到下一次更新的等待时间$R_t = S_{N_t + 1} - t$。所以@eq:renw-wald等同于
$$ U(t) = \frac{t}{\mu} - 1 + \frac{\mathbb{E}[R_t]}{\mu} . $$ {#eq:renw-count-residual}
对灯泡来说，模拟的平均等待时间$1.501$给出$43.8 - 1 + 0.7505 = 43.55$，接近模拟出的计数$43.56$。

::: example ex:renw-gamma (伽马寿命)
形状为$2$、速率为$1$的伽马变量，是两个独立、速率均为$1$的指数变量之和。所以灯的更新时刻是一个速率为$1$的泊松过程的第$2, 4, 6, \ldots$个到达时刻。若$M$表示到$t$为止的计数，则$N_t = \lfloor M / 2 \rfloor = \frac12 M - \frac12 \mathbf{1}_{\{M \text{ odd}\}}$。均值为$t$的泊松变量取奇数的概率是$\frac12 (1 - e^{-2t})$，所以
$$ U(t) = \frac t2 - \frac14 + \frac14 e^{-2t} . $$ {#eq:renw-gamma}
在$t = 87.6$处这等于$43.55$。@fig:renw-function画出了$U$和直线$t/2$。
:::

::: figure fig:renw-function {fig=p4-renw-function width=1.0 panels=2}
灯的更新函数。在 (a) 中，$U(t)$画成实线，$t/\mu$画成虚线。点是对 20000 盏模拟灯取的平均值。在 (b) 中，差值$U(t) - t/\mu$趋于它的极限$-\frac14$。
:::

::: check chk:renw-process
1. 证明$\{N_t = n\} = \{S_n \le t < S_{n+1}\}$，且该事件属于$\mathcal{F}_{n+1}$。
2. 间隔都等于一个常数$c > 0$。求$N_t$、$U(t)$和$R_t$，并验证@eq:renw-count-residual。
3. 用@eq:renw-gamma和@eq:renw-count-residual求灯的$\mathbb{E}[R_t]$。它在$t = 0$处等于多少？为什么？
:::
