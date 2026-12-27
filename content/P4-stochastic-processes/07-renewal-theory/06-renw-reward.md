---
title: 更新报酬与再生过程
---

这盏灯每年花费多少？答案只需两个均值：一个用于费用，一个用于周期长度。

## 奖励

::: theorem thm:renw-reward (再生奖励定理) {lean="none: the proof needs the almost sure limit of the count divided by the time and Wald's identity for the mean part, which are not in Lean yet"}
设$(X_n, Y_n)$，$n \ge 1$，为独立同分布的对，其中$X_n > 0$是更新过程的间隔，满足$\mu < \infty$，且$\mathbb{E}|Y_1| < \infty$。设$C_t = \sum_{n \le N_t} Y_n$为到时刻$t$为止已完成周期的报酬。则
$$ \frac{C_t}{t} \to \frac{\mathbb{E}[Y_1]}{\mu} \quad \text{almost surely, and} \quad \frac{\mathbb{E}[C_t]}{t} \to \frac{\mathbb{E}[Y_1]}{\mu} . $$ {#eq:renw-reward}
这是**更新奖励定理**。
:::

::: proof
*几乎必然。* 当$N_t \ge 1$时记$C_t / t = (C_t / N_t) \cdot (N_t / t)$。当$t \to \infty$时，$N_t \to \infty$依次取遍所有正整数，所以由强大数定律，第一个因子趋于$\mathbb{E}[Y_1]$。由@eq:renw-rate，第二个因子趋于$1/\mu$。

*均值意义下。* 设$\mathcal{G}_n$为前$n$对的$\sigma$-代数。对它而言，$N_t + 1$是均值有限的停时，所以对$Y_n$应用 Wald 恒等式得$\mathbb{E}[C_t] + \mathbb{E}[Y_{N_t + 1}] = \mathbb{E}[Y_1] \, (U(t) + 1)$。由@thm:renw-elementary，只需$\mathbb{E}|Y_{N_t + 1}| / t \to 0$即可。如同@eq:renw-age-z中那样，
$$ \mathbb{E}|Y_{N_t + 1}| = \mathbb{E}\Big[\sum_{n=0}^{N_t} z(t - S_n)\Big] , \qquad z(s) = \mathbb{E}\big[|Y_1| \, \mathbf{1}_{\{X_1 > s\}}\big] . $$
函数$z$递减，不超过$\mathbb{E}|Y_1|$，且由控制收敛定理趋于$0$。给定$\varepsilon > 0$，选取$b$使$z(b) \le \varepsilon$。满足$t - S_n \ge b$的项之和不超过$\varepsilon (1 + U(t))$。其余项满足$S_n \in (t - b, t]$，由@eq:renw-window知它们的和不超过$\mathbb{E}|Y_1| \, (2 + U(b))$。除以$t$：对每个$\varepsilon > 0$，上极限不超过$\varepsilon / \mu$。
:::

同一对中的变量$X_n$和$Y_n$可以相关。覆盖$t$的间隔不是典型的，所以$\mathbb{E}[Y_{N_t + 1}]$一般不等于$\mathbb{E}[Y_1]$，但这一个周期长期来看无关紧要。

::: example ex:renw-replacement (在灯泡损坏前更换)
灯泡损坏一次花费$5$单位，因为必须立即派人。计划更换花费$1$单位。规则是：每个灯泡在损坏时或达到年龄$c$时更换，以先到者为准。一个周期长度为$\min(X, c)$，其费用在$X > c$时为$1$，否则为$5$。对于伽马寿命，$\mathbb{P}(X > c) = (1 + c) e^{-c}$，$\mathbb{E}[\min(X, c)] = 2 - (2 + c) e^{-c}$，所以每千小时的费用为
$$ \frac{5 - 4 (1 + c) e^{-c}}{2 - (2 + c) e^{-c}} . $$ {#eq:renw-replacement}
不做计划更换时，$c = \infty$，费用为$\frac52$。最小值在$c \approx 1.305$处为$2.265$，节省$9$%。对指数寿命，计划更换从不划算，因为旧灯泡和新灯泡一样好（@exr:renw-replace-exponential）。
:::

## 再生过程

许多报酬随时间增长，例如队列为空的时间。下一个概念涵盖路径可切成独立同分布片段的过程。

::: definition def:renw-regenerative (再生过程)
设随机过程 $(Q_t)_{t \ge 0}$ 取值于可测空间 $E$，且映射 $(t, \omega) \mapsto Q_t(\omega)$ 可测。如果存在一个更新过程 $(S_n)$，使得下列各个周期相互独立且同分布，就称原过程为**再生过程**。
$$ \big( X_n, \ (Q_{S_{n-1} + s})_{0 \le s < X_n} \big) , \quad n \ge 1 , $$
这里的时刻 $S_n$ 称为它的*再生时刻*。
:::

::: lean def:renw-regenerative
:::

年龄$A_t$和剩余寿命$R_t$是再生的。从$x$出发的负常返链也是再生的，把它画成时间的阶梯函数：各周期就是它的游程（@prop:cmc-excursions-iid）。

::: proposition prop:renw-regenerative (长期时间比例) {lean="none: the proof rests on the renewal reward theorem, which is not in Lean yet"}
设$(Q_t)$是再生的，$\mu < \infty$，并设$g : E \to \mathbb{R}$可测，且$\mathbb{E}\big[\int_0^{X_1} |g(Q_s)| \, ds\big] < \infty$。则
$$ \frac1t \int_0^t g(Q_s) \, ds \to \frac1\mu \, \mathbb{E}\Big[ \int_0^{X_1} g(Q_s) \, ds \Big] \quad \text{almost surely} . $$ {#eq:renw-regenerative}
对于$g = \mathbf{1}_B$，处于$B$中的时间比例趋于一个周期内在$B$中的平均时间除以$\mu$。
:::

::: proof
设 $g \ge 0$，并设 $Y_n = \int_{S_{n-1}}^{S_n} g(Q_s) \, ds$。各对 $(X_n, Y_n)$ 独立同分布，且 $\int_0^t g(Q_s) \, ds$ 位于 $C_t = Y_1 + \cdots + Y_{N_t}$ 和 $C_t + Y_{N_t + 1}$ 之间。由 @thm:renw-reward 得 $C_t / t \to \mathbb{E}[Y_1]/\mu$。因为 $Y_n$ 的平均值收敛，所以 $Y_n / n \to 0$ 几乎必然成立，从而 $Y_{N_t + 1}/t \to 0$。对于一般的 $g$，取其正部和负部。
:::

@fig:renw-reward 给出了一个例子。这里的 $X$ 的分布可能是格点分布。

::: figure fig:renw-reward {fig=p4-renw-reward width=1.0 panels=2}
一台交替工作和休息的服务器，是一个再生过程。(a) 路径：服务器工作时路径为 $1$，每个工作期开始时发生再生。阴影区域的面积是奖励 $Y_n$。(b) 到时刻 $t$ 为止处于工作状态的时间比例，其极限为 $\frac{2}{3}$；这里工作期均值为 $2$，休息期均值为 $1$。
:::

::: example ex:renw-time-averages (没有极限定律的检查悖论)
取 $Q_t = R_t$ 和 $g(r) = r$。在长度为 $X$ 的一个周期内，剩余寿命从 $X$ 降到 $0$，其下方的面积为 $\frac12 X^2$。因此，当 $\mathbb{E}[X^2] < \infty$ 时，平均值 $\frac1t \int_0^t R_s \, ds$ 几乎必然趋于 $\mathbb{E}[X^2]/(2\mu)$。对于第7.1节中的地震，同一块面积也可以从数据中读出。对第一次地震和最后一次地震之间所有时刻取平均，等下一次地震的时间是 $\sum X_n^2 / (2 \sum X_n) = 25.81$ 天。这比平均间隔 $23.79$ 天要长。
:::

::: check chk:renw-reward
1. 一台机器工作一段时间，平均为9天，然后进行维修，平均时间为1天。它工作的时间占总时间的几分之几？这里的独立同分布（i.i.d.）指的是什么？
2. 求灯泡在长期中年龄大于1的时间比例，并与 @chk:renw-age 比较。
3. 一辆出租车在行程 $n$ 中赚得 $Y_n$，耗时 $X_n$。每小时收入是 $Y_n / X_n$ 的平均值吗？
:::
