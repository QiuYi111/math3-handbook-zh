---
title: 实际中的稀有事件
---

大偏差理论解答实际问题。模拟稀有事件需要多少次运行？保险公司的资本应有多少才能确保安全？需要多少观测值才能区分两个假设？本节为这些问题提供一个答案，其共同工具是速率函数。

## 重要性抽样

再看@sec:ldev-tilting末尾的表格。倾斜估计在$10^4$次运行中，对于$n = 100$和$n = 1000$，相对误差仅为几个百分点，而$p$则下降了$10^8$倍。下一个命题解释了这一点。它以率函数界定了单个记录方差。将$W = e^{-\theta S_n + n\Lambda(\theta)}$按@prop:ldev-tilted-mean第3部分的方式写出，使得对每个事件$A$，有$\mathbb{E}_\theta[W \mathbf{1}_A] = \mathbb{P}(A)$，由$X_1, \ldots, X_n$给出。

::: proposition prop:ldev-importance (倾斜估计的误差)
设$\Lambda$在$\theta \ge 0$处有限，设$x = \Lambda'(\theta)$，设$A = \{S_n \ge nx\}$，且设$p = \mathbb{P}(A) > 0$。记录$R = W \mathbf{1}_A$在$\mathbb{P}_\theta$下的平均值为$p$且
$$ \frac{\operatorname{Var}_\theta(R)}{p^2} \le \frac{e^{-n I(x)}}{p} - 1 . $$ {#eq:ldev-importance}
$N$个独立记录的平均值具有相对标准偏差$\sqrt{\operatorname{Var}_\theta(R)/N}/p$。
:::

::: proof
由@prop:ldev-tilted-mean的第2部分可知，$\mathbb{P}_\theta$关于$\mathbb{P}$的密度为$1/W$。因此$\mathbb{E}_\theta[R^2] = \mathbb{E}_\theta[W \cdot W \mathbf{1}_A] = \mathbb{E}[W \mathbf{1}_A]$。在$A$上，$-\theta S_n \le -\theta n x$，所以$W \le e^{-n(\theta x - \Lambda(\theta))} = e^{-nI(x)}$，因为$\theta$在@eq:ldev-rate中当$\Lambda'(\theta) = x$时取得上确界。所以$\mathbb{E}_\theta[R^2] \le e^{-nI(x)} \mathbb{P}(A) = e^{-nI(x)} p$，且$\operatorname{Var}_\theta(R) = \mathbb{E}_\theta[R^2] - p^2$。最后一条是独立同分布随机变量的均值的方差。
:::

对于简单估计，在$\mathbb{P}$下记录为$\mathbf{1}_A$，比值为$(1 - p)/p$。该比值以$e^{nI(x)}$的速度增长。对于倾斜记录，由@eq:ldev-coin-bounds的下界，当$nx$为整数时，硬币的情形给出$e^{-nI(x)}/p \le n + 1$。因此比值至多以$n$的速度增长，而不是指数增长。取$N = 10^4$和$x = 0.6$，由@eq:ldev-importance得到：

| $n$ | $e^{-nI(x)}/p$ | 倾斜误差的上界 | 观测值 | 简单估计误差 |
| --- | --- | --- | --- | --- |
| $100$ | $4.694$ | $0.0192$ | $0.015$ | $0.058$ |
| $500$ | $9.49$ | $0.0291$ | $0.022$ | $4.7$ |
| $1000$ | $13.19$ | $0.0349$ | $0.026$ | $856$ |

简单估计误差为$\sqrt{(1 - p)/(Np)}$。观测到的误差是Go程序的估计值，它们始终低于上界。@fig:ldev-importance画出了$n$从$10$到$1000$时的两种误差。

::: figure fig:ldev-importance {fig=p3-ldev-importance width=1.0 panels=2}
$\mathbb{P}(S_n \ge 0.6n)$的公平硬币重要性抽样，进行$N = 10^4$次试验。（a）对数尺度上的相对误差：普通蒙特卡洛方法（虚线，由公式$\sqrt{(1-p)/(Np)}$给出）、误差界@eq:ldev-importance（实线）以及倾斜试验的估计误差（点状，numpy 随机种子$3$）。（b）倾斜估计值除以精确值$p$（点状），带误差区间$1 \pm 2b$（阴影区域），其中$b$为相对误差的上界。
:::

使$\Lambda'(\theta) = x$成立的倾斜在指数尺度上是最优倾斜。若换成另一个倾斜$\eta$，二阶矩为$\mathbb{E}[W_\eta \mathbf{1}_A]$，其中$W_\eta = e^{-\eta S_n + n\Lambda(\eta)}$。在@sec:ldev-cramer的窗口$nx \le S_n < n(x + \delta)$上，$W_\eta$约为$e^{-n(\eta x - \Lambda(\eta))}$。因此二阶矩至多以$e^{-n(I(x) + \eta x - \Lambda(\eta))}$的速度衰减。由于$\theta$是$\eta x - \Lambda(\eta)$的唯一最大点，该指数小于$2I(x)$，相对方差呈指数增长。@exr:ldev-tilted-sim通过模拟验证了这一点。同样的思想出现在@exr:sim-importance中：正态分布的倾斜就是一个平移。

## 保险公司的破产

一家保险公司以资本$u$开始。保费以每单位时间$c$的速率到达。索赔按速率为$\lambda$的泊松过程到达，金额$Y_1, Y_2, \ldots$独立同分布、为正，且与到达时刻独立。在时刻$t$的资本为
$$ U(t) = u + ct - \sum_{j \le N(t)} Y_j , $$
其中$N(t)$是截至时刻$t$的索赔次数。破产是指存在某个$t$使$U(t) < 0$成立，$\psi(u)$是它的概率。这就是Cramér-Lundberg模型[@lundberg1903]。

@fig:ldev-ruin的(a)部分展示了索赔服从$\operatorname{Exp}(1)$、取$\lambda = 1$和$c = 1.2$时的路径。保费比单位时间内的平均索赔额多出$20\%$。大多数路径向上漂移。少数路径在早期、漂移起作用之前就低于$0$。

::: figure fig:ldev-ruin {fig=p3-ldev-ruin width=1.0 panels=2}
参数为$\operatorname{Exp}(1)$、索赔，$\lambda = 1$和$c = 1.2$的Cramér-Lundberg模型。(a) 从$u = 5$出发的资本$U(t)$的十条路径（numpy 随机种子$11$）；达到负资本的路径用第二种颜色绘制，并在该处以圆点终止。(b) 对数尺度上的破产概率$\psi(u)$：模拟值（圆点，由$20\,000$条$2000$步随机游走的最大值得出，numpy 随机种子$12$）、精确值$\frac{\lambda}{c} e^{-Ru}$（实线）和Lundberg上界$e^{-Ru}$（虚线），其中$R = \frac16$。
:::

资本只在索赔时减少，所以破产只能发生在索赔时刻。设$T_j$为第$j - 1$次与第$j$次索赔之间的时间，则$T_j$独立同分布，服从$\operatorname{Exp}(\lambda)$。第$k$次索赔刚发生后，资本为$u - (Z_1 + \cdots + Z_k)$，其中$Z_j = Y_j - cT_j$。所以破产就是步长为$Z_j$的随机游走曾经超过$u$这一事件。当$c/\lambda > \mathbb{E}[Y_1]$时，步长的均值为负，这是该随机游走的大偏差。

::: proposition prop:ldev-lundberg (Lundberg不等式)
在Cramér-Lundberg模型中，设$R > 0$满足
$$ \lambda \big( \mathbb{E}[e^{R Y_1}] - 1 \big) = cR . $$ {#eq:ldev-lundberg}
则对每个$u \ge 0$，有$\psi(u) \le e^{-Ru}$。
:::

::: proof
步长$Z_j$独立同分布，且
$$ \mathbb{E}[e^{RZ_1}] = \mathbb{E}[e^{RY_1}] \, \mathbb{E}[e^{-RcT_1}] = \mathbb{E}[e^{RY_1}] \frac{\lambda}{\lambda + cR} = 1 $$
由@eq:ldev-lundberg。设$\psi_k(u)$为随机游走在前$k$步内超过$u$的概率。我们对$k$作归纳，证明$\psi_k(u) \le e^{-Ru}$对所有$u$成立。当$k = 0$时，$\psi_0 = 0$。第一步之后，随机游走$Z_2, Z_2 + Z_3, \ldots$与$Z_1$独立，且与整个随机游走同分布。所以
$$ \psi_{k+1}(u) = \mathbb{P}(Z_1 > u) + \mathbb{E}\big[ \psi_k(u - Z_1) \mathbf{1}\{Z_1 \le u\} \big] . $$
在$\{Z_1 > u\}$上，$1 \le e^{-R(u - Z_1)}$。在$\{Z_1 \le u\}$上，$\psi_k(u - Z_1) \le e^{-R(u - Z_1)}$由归纳假设可知。所以$\psi_{k+1}(u) \le \mathbb{E}[e^{-R(u - Z_1)}] = e^{-Ru}$。事件随$k$增加而增大，因此$\psi(u) = \lim_k \psi_k(u) \le e^{-Ru}$由$\mathbb{P}$的连续性得证。
:::

方程@eq:ldev-lundberg即$\Lambda_Z(R) = 0$，其中$\Lambda_Z$是步长的累积量生成函数。它是凸函数，且$\Lambda_Z(0) = 0$、$\Lambda_Z'(0) = \mathbb{E}[Z_1] < 0$，所以至多有一个正根。当$\operatorname{Exp}(1)$时，$\mathbb{E}[e^{RY_1}] = 1/(1 - R)$，方程变为$\lambda/(1 - R) = c$，即$R = 1 - \lambda/c$。当$c = 1.2$时，得到$R = \frac16$。对于指数分布的索赔，精确值为$\psi(u) = \frac{\lambda}{c} e^{-Ru}$[@feller1971]，所以该上界只差常数因子$\frac{\lambda}{c}$。Go函数`Ruined`用种子$7$模拟该随机游走：

| $u$ | 模拟值 | 精确值 | Lundberg上界 |
| --- | --- | --- | --- |
| $0$ | $0.8304$ | $0.8333$ | $1$ |
| $5$ | $0.3615$ | $0.3622$ | $0.4346$ |
| $10$ | $0.1575$ | $0.1574$ | $0.1889$ |
| $20$ | $0.0289$ | $0.0297$ | $0.0357$ |

当路径的资本超过$u + 150$时，模拟就停止该路径，因为从这里起破产概率低于$e^{-25}$。要得到$\psi(u) \le 10^{-3}$，该上界要求资本至少为$u \ge 6 \log 1000 = 41.4$个平均索赔。第10章用鞅和可选停时定理再次证明了Lundberg不等式。

## 分辨两枚硬币

一枚硬币的正面概率为$0.5$或$0.6$，我们观察$n$次抛掷。似然比检验在$0.6$下的似然不小于$0.5$下的似然时选择$0.6$。设$\mu_0 = (0.5, 0.5)$和$\mu_1 = (0.4, 0.6)$是$\{\text{tails}, \text{heads}\}$上的两个分布律。在$\mu_0$下，对数似然比是$S_n = \sum_i X_i$，其中$X_i = \log(\mu_1(\xi_i)/\mu_0(\xi_i))$，$\xi_i$是第$i$次抛掷的结果。$X_1$在$\mu_0$下的累积量生成函数为
$$ \Lambda(t) = \log \sum_a \mu_0(a)^{1 - t} \mu_1(a)^t . $$
在$\mu_0$下的错误事件为$\{S_n \ge 0\}$。每一项的均值为$\mathbb{E}_0[X_1] = -H(\mu_0 \mid \mu_1) < 0$，所以这是大偏差。由Chernoff界和@thm:ldev-cramer，其概率为$e^{-nC + o(n)}$，其中
$$ C = I(0) = -\min_{0 \le t \le 1} \log \sum_a \mu_0(a)^{1 - t} \mu_1(a)^t . $$ {#eq:ldev-chernoff-information}
数$C$是这两个分布律的Chernoff信息[@chernoff1952]。在$\mu_1$下的错误事件有相同的指数，因为@eq:ldev-chernoff-information中的和在交换$\mu_0$与$\mu_1$、交换$t$与$1 - t$时是对称的。最小值在$[0, 1]$内，因为$\Lambda(0) = \Lambda(1) = 0$且$\Lambda$是凸的。Go函数`ChernoffInformation`在$t = 0.4983$处给出$C = 0.005077$。所以两种错误事件都不超过$e^{-0.005077 n}$，取$n = 908$次抛掷可使两种都不超过$1\%$。分卷P5“信息论”对此有进一步讨论。

::: check chk:ldev-uses
1. 在@prop:ldev-importance中，当$n = 100$且$N = 10^6$次试验时，倾斜均值的相对误差上界是多少？
2. 求$R$在@eq:ldev-lundberg中的值，针对固定大小的$1$，以$\lambda = 1$和$c = 2$为条件，保留三位有效数字。
3. 为什么$C$最多为$H(\mu_0 \mid \mu_1)$，且最多为$H(\mu_1 \mid \mu_0)$？
:::

## 统计中的相对熵 {#sec:ldev-link-p2 link=P2}

在P2中，相对熵即Kullback-Leibler散度。最大似然估计量最大化$\frac1n \sum_i \log p_\vartheta(X_i)$，且根据强定律，当数据服从$\mu$时，它趋近于$-H(\mu \mid p_\vartheta) - h(\mu)$。因此，该估计量在相对熵意义上寻找最接近$\mu$的模型分布。当参数集合是有限且$\mu = p_{\vartheta_0}$时，错误参数仅在大偏差情形下获胜，且@eq:ldev-chernoff-information对其概率给出了界限。这样的估计量是一致估计量，其错误概率呈指数衰减。Neyman-Pearson引理指出，本节中的似然比检验是给定大小下的最优检验，而P2中的似然比检验将其推广到复合假设的情形。
