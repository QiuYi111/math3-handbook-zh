---
title: Cramér 的上界
---

P1的切尔诺夫界对任何矩生成函数有限的分布都成立。用@def:ldev-rate的速率函数表示时，它的形式很简洁，而且可以从半直线推广到所有闭集。

## 一个骰子

设$S_n$为$n$个公平骰子的和，其期望值为$3.5n$。骰子和的期望值大于或等于$4$的概率是多少？Go函数`DieTail`通过逐次添加一个骰子，精确计算$S_n$的分布，并累加其尾部。骰子在$4$处的速率是$I(4) = 0.043253$；我们在@sec:ldev-sanov中计算它，结果表现为相对熵。

| $n$ | $10$ | $100$ | $1000$ |
| --- | --- | --- | --- |
| $\mathbb{P}(S_n \ge 4n)$ | $0.20497$ | $0.0018230$ | $7.7042 \times 10^{-21}$ |
| $e^{-n I(4)}$ | $0.64886$ | $0.013229$ | $1.6420 \times 10^{-19}$ |
| $-\frac1n \log \mathbb{P}(S_n \ge 4n)$ | $0.1585$ | $0.0631$ | $0.0463$ |

每列中，上界大于精确值，最后一行的指数从上方趋近于$0.043253$。下一个定理证明了对所有$n$和所有法则，第一个事实成立。

## 对每个 n 都成立的上界

::: theorem thm:ldev-upper (Cramér 的上界)
设$X_1, X_2, \ldots$是独立同分布的，其累积生成函数为$\Lambda$，其中$0$位于$D_\Lambda$内部，均值为$m$，速率函数为$I$。设$S_n = X_1 + \cdots + X_n$。对每个$n \ge 1$：

1. 对每个$x \ge m$，$\mathbb{P}(S_n \ge nx) \le e^{-n I(x)}$；
2. 对每个$x \le m$，$\mathbb{P}(S_n \le nx) \le e^{-n I(x)}$；
3. 对每个闭集$F \subseteq \mathbb{R}$，$\mathbb{P}(S_n / n \in F) \le 2 e^{-n I(F)}$，其中$I(F) = \inf_{x \in F} I(x)$。
:::

::: proof
1. 根据切尔诺夫界（@thm:chernoff-bound），对每个$\theta \ge 0$，
$$ \mathbb{P}(S_n \ge nx) \le e^{-n\theta x} \, \mathbb{E}[e^{\theta X_1}]^n = e^{-n(\theta x - \Lambda(\theta))} . $$
对右端关于$\theta \ge 0$取下确界。由@prop:ldev-rate-properties的第3部分，对$x \ge m$有$\sup_{\theta \ge 0} (\theta x - \Lambda(\theta)) = I(x)$。
2. 变量$-X_i$的累积生成函数为$\theta \mapsto \Lambda(-\theta)$，均值为$-m$，速率函数为$x \mapsto I(-x)$。在点$-x \ge -m$处对它们应用第1部分。
3. 若$m \in F$，则$I(F) = I(m) = 0$，且界$2$成立。否则，开集$\mathbb{R} \setminus F$包含$m$。设$x_+ = \inf (F \cap [m, \infty))$，$x_- = \sup (F \cap (-\infty, m])$，当集合为空时，取$x_+ = \infty$或$x_- = -\infty$。由于$F$是闭集，当$x_+$和$x_-$有限时，它们属于$F$，且$F \subseteq (-\infty, x_-] \cup [x_+, \infty)$。由第1和第2部分，
$$ \mathbb{P}(S_n / n \in F) \le \mathbb{P}(S_n \le n x_-) + \mathbb{P}(S_n \ge n x_+) \le e^{-n I(x_-)} + e^{-n I(x_+)} \le 2 e^{-n I(F)} , $$
其中，端点无穷的项取$0$。
:::

证明很短，但它给出的不只是一个极限：对每个$n$，该界都成立。第1和第2部分中常数为$1$，第3部分中常数为$2$。所以，这是程序或统计学家对有限样本可以使用的保证。对于骰子，它说明$1000$次投掷的平均值达到$4$或更多的概率至多为$1.6 \times 10^{-19}$。

第3部分是@sec:ldev-cramer的大偏差原理所需的形式。它说明$\limsup_n \frac1n \log \mathbb{P}(S_n/n \in F) \le -I(F)$。速率$I(F)$由$F$中在$I$的意义下离均值最近的点确定，$F$中的其他点不改变指数。

## 霍夫丁界：较弱的速率

设$a \le X \le b$。将霍夫丁引理（@lem:lln-hoeffding-lemma）用于$X - m$，得$\Lambda(\theta) \le \theta m + \theta^2 (b - a)^2 / 8$。$\Lambda$越大，@eq:ldev-rate中的上确界越小，所以
$$ I(x) \ge \sup_\theta \Big( \theta (x - m) - \frac{\theta^2 (b - a)^2}{8} \Big) = \frac{2 (x - m)^2}{(b - a)^2} . $$ {#eq:ldev-hoeffding-rate}
霍夫丁不等式（@thm:hoeffding）就是以这个较小速率表示的克拉默界。它只需要取值范围$[a, b]$，不需要分布律，这是它的优点。对公平硬币，两种速率几乎相同：$2(0.1)^2 = 0.02$ 对 $I(0.6) = 0.020136$。对正面概率为$0.1$的硬币，两者不相同，见@exr:ldev-hoeffding-weak。

::: check chk:ldev-upper
1. 对均值为$100$的泊松变量$N$，用@thm:ldev-upper的第1部分和泊松速率来估计$\mathbb{P}(N \ge 200)$的上界。
2. 设骰子对应的$F = (-\infty, 2] \cup [5, \infty)$。第3部分的证明用了哪两个数$x_-$和$x_+$？
3. 为什么定理在第1部分需要$x \ge m$？对$x < m$，切尔诺夫界给出什么？
:::
