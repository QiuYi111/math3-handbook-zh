---
title: 瓦尔德恒等式与退出时间
---

P1、@thm:wald-identity求出了项数为随机、且项数与各项独立的和之期望。在一局游戏中，轮数取决于结果。可选停止定理给出了这类时间的 Wald 恒等式。

本节中$\xi_1, \xi_2, \ldots$独立同分布且可积，$S_n = \xi_1 + \cdots + \xi_n$，且每个$\xi_n$是$\mathcal{F}_n$-可测的，并与$\mathcal{F}_{n-1}$独立。

::: theorem thm:mart-wald (Wald 的恒等式)
设$\tau$为一个停时，且$\mathbb{E}[\tau] < \infty$成立。

1. $S_\tau$是可积的且$\mathbb{E}[S_\tau] = \mathbb{E}[\xi_1] \, \mathbb{E}[\tau]$。
2. 如果也满足$\mathbb{E}[\xi_1] = 0$和$\operatorname{Var}(\xi_1) = \sigma^2 < \infty$，则$\mathbb{E}[S_\tau^2] = \sigma^2 \, \mathbb{E}[\tau]$。
:::

::: proof
1. 设$\mu = \mathbb{E}[\xi_1]$，则事件$\{\tau \ge i\}$在$\mathcal{F}_{i-1}$中，所以$\xi_i$与它独立。对项$\lvert \xi_i \rvert$应用@prop:pexp-random-sum得
$$ \mathbb{E}[W] = \mathbb{E}\lvert \xi_1 \rvert \, \mathbb{E}[\tau] < \infty , \qquad W = \sum_{i=1}^{\tau} \lvert \xi_i \rvert . $$
$S_n - n\mu$是一个鞅（见@prop:mart-examples第1部分，其证明仅用到$\xi_{n+1}$与$\mathcal{F}_n$独立），而@thm:mart-optional-stopping的第1部分用于有界时间$\tau \wedge n$，得到$\mathbb{E}[S_{\tau \wedge n}] = \mu \, \mathbb{E}[\tau \wedge n]$。当$n \to \infty$时，有$S_{\tau \wedge n} \to S_\tau$，且$\lvert S_{\tau \wedge n} \rvert \le W$，以及$\tau \wedge n \uparrow \tau$。左边用控制收敛，右边用单调收敛，即得该恒等式。

2. 现在$S_n^2 - n\sigma^2$是一个鞅（见@prop:mart-examples第2部分，理由相同），所以$\mathbb{E}[S_{\tau \wedge n}^2] = \sigma^2 \, \mathbb{E}[\tau \wedge n]$。令$D_k = \xi_k \mathbf{1}\{\tau \ge k\}$，于是$S_{\tau \wedge n} = \sum_{k \le n} D_k$。当$j < k$时，变量$D_j \mathbf{1}\{\tau \ge k\}$属于$L^2$，且是$\mathcal{F}_{k-1}$-可测的；$\xi_k$与$\mathcal{F}_{k-1}$独立，期望为$0$。所以$\mathbb{E}[D_j D_k] = 0$；对$m < n$，
$$ \mathbb{E}\big[(S_{\tau \wedge n} - S_{\tau \wedge m})^2\big] = \sum_{k=m+1}^n \mathbb{E}[D_k^2] = \sigma^2 \sum_{k=m+1}^n \mathbb{P}(\tau \ge k) . $$
级数$\sum_k \mathbb{P}(\tau \ge k) = \mathbb{E}[\tau]$收敛，所以$(S_{\tau \wedge n})$是$L^2$中的柯西列。它在$L^2$中的极限几乎必然等于$S_\tau$，因此$\mathbb{E}[S_{\tau \wedge n}^2] \to \mathbb{E}[S_\tau^2]$。右边用单调收敛，证明结束。
:::

设$\tau$为公平随机游走首次到达$1$的时间。若$\mathbb{E}[\tau]$有限，第一个恒等式将给出$1 = \mathbb{E}[S_\tau] = 0$。所以$\mathbb{E}[\tau] = \infty$，而$\tau < \infty$几乎必然成立。

## 退出时间

当步长为$\pm 1$时，@prop:mart-gambler-ruin给出离开$(0, N)$的平均时间$i(N - i)$。对于其他步长，游走会越过终点，超过部分未知。Wald 第二恒等式仍能给出界。

::: proposition prop:mart-exit-time (平均退出时间)
设 $\mathbb{E}[\xi_1] = 0$、$\operatorname{Var}(\xi_1) = \sigma^2 > 0$ 和 $\lvert \xi_1 \rvert \le c$。对于 $a, b > 0$，设 $\tau = \min\{n : S_n \notin (-a, b)\}$。则 $\mathbb{E}[\tau] < \infty$ 和
$$ \frac{ab}{\sigma^2} \le \mathbb{E}[\tau] \le \frac{(a + c)(b + c)}{\sigma^2} . $$
:::

::: proof
游走以至多$c$的步长离开$(-a, b)$，所以对每个$n$，$S_{\tau \wedge n} \in [-a - c, b + c]$。如同@thm:mart-wald的第2部分，有$\sigma^2 \, \mathbb{E}[\tau \wedge n] = \mathbb{E}[S_{\tau \wedge n}^2] \le \big(\max(a, b) + c\big)^2$。由单调收敛得$\mathbb{E}[\tau] < \infty$。再由@thm:mart-wald、$\mathbb{E}[S_\tau] = 0$和$\mathbb{E}[S_\tau^2] = \sigma^2 \, \mathbb{E}[\tau]$。

现在$S_\tau \le -a$或$S_\tau \ge b$，所以$(S_\tau + a)(S_\tau - b) \ge 0$。取期望，并用$\mathbb{E}[S_\tau] = 0$：$\mathbb{E}[S_\tau^2] \ge ab$。又$-a - c \le S_\tau \le b + c$，所以$(S_\tau + a + c)(S_\tau - b - c) \le 0$；同理可得$\mathbb{E}[S_\tau^2] \le (a + c)(b + c)$。
:::

当步长为$\pm 1$且$a$、$b$为整数时，第一个乘积为$0$，且$\mathbb{E}[\tau] = ab$。当步长在$[-1, 1]$上均匀分布时，$\sigma^2 = \frac13$，$c = 1$。Go 函数`ExitTime`从$0$出发以种子$4$运行$100\,000$次游走，对$a = 3$和$b = 7$进行模拟。

| 量 | 模拟值 | 理论值 |
| --- | --- | --- |
| $\mathbb{E}[\tau]$ | $72.693$ | 介于 $63$ 和 $96$ 之间 |
| $\mathbb{E}[S_\tau]$ | $0.0075$ | $0$ |
| $\mathbb{E}[S_\tau^2] / \sigma^2$ | $72.433$ | $\mathbb{E}[\tau]$ |

期望等于下界$63$加上一项与过冲有关的量。@fig:mart-exit-time展示两种情况。

::: figure fig:mart-exit-time {fig=p3-mart-exit-time width=1.0 panels=2}
平均退出时间，numpy 种子$9$。(a) 从$i$出发、步长为$\pm 1$的公平游走，直到到达$0$或$20$：抛物线$i(20 - i)$和从每个偶数出发点出发的$2000$次游走的平均值（点）。(b) 从$0$出发、在$[-1, 1]$上均匀分布步长的游走，直到离开$(-a, 10 - a)$：@prop:mart-exit-time的界之间的带状区域，以及当$a = 1, \ldots, 9$时$2000$次游走的平均值（点）。
:::

::: check chk:mart-wald
1. 掷一个公平的骰子，直到首次出现$6$。用@thm:mart-wald求所有掷骰结果之和的期望。
2. 在@prop:mart-exit-time中取$a = b$，当$c$和$\sigma$固定、$a \to \infty$时，这些界说明了什么？
3. 为什么@thm:mart-wald需要$\mathbb{E}[\tau] < \infty$而不仅仅需要$\tau < \infty$？
:::
