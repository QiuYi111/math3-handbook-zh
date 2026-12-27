---
title: 不等式
---

均值可以控制取大值的概率。本节汇集这类不等式以及各阶矩之间的不等式，每一条都给出取等号的情形。

::: example ex:pexp-sharp-cases (当马尔可夫与切比雪夫不等式取到等号时)
固定$a > 0$和$0 < m \le a$。令$X$以概率$m/a$取$a$，否则取$0$。则$\mathbb{E}[X] = m$且$\mathbb{P}(X \ge a) = m/a = \mathbb{E}[X]/a$，所以马尔可夫不等式取等号。对切比雪夫不等式，固定$k \ge 1$，令$Y$以概率$\frac{1}{2k^2}$分别取两个值$\pm k$，否则取$0$。则$\mathbb{E}[Y] = 0$、$\operatorname{Var}(Y) = 1$和$\mathbb{P}(|Y| \ge k) = 1/k^2$，这正是上界。两种情形下，变量把全部质量放在$0$和阈值处。
:::

## 马尔可夫、切比雪夫与詹森

P1（@thm:markov-inequality）中的马尔可夫不等式对每个随机变量 $X \ge 0$ 成立，N6 在 @prop:lint-markov 中证明了这一点：对 $a > 0$，
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$ {#eq:pexp-markov}
证明只有一行：$a \mathbf{1}\{X \ge a\} \le X$，而期望保持不等号方向。把它用于$\varphi(|X|)$（其中$\varphi \ge 0$非减，且$\varphi(a) > 0$），得到$\mathbb{P}(|X| \ge a) \le \mathbb{E}[\varphi(|X|)] / \varphi(a)$。以$\varphi(x) = x^2$和$X - \mathbb{E}[X]$代换$X$，即得切比雪夫不等式（@thm:chebyshev-inequality）。取$\varphi(x) = e^{\theta x}$时，就是 P1 中的切尔诺夫界，第八章使它成为精确的。

P1 中的詹森不等式（@thm:jensen）表明：对凸函数$\varphi$和可积随机变量$X$，有$\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$。N6 对每个概率测度证明它，即@prop:lsp-jensen；证明方法是在点$\mathbb{E}[X]$处取$\varphi$的一条支撑线。若$\varphi$严格凸，则等号成立仅当$X$几乎必然为常数。例如$(\mathbb{E}[X])^2 \le \mathbb{E}[X^2]$，其差就是方差。

## 赫尔德与李雅普诺夫

设 $1 < p < \infty$，设 $q$ 为共轭指数，且满足 $\frac1p + \frac1q = 1$。霍尔德不等式（N6，@thm:lsp-holder）对随机变量成立，
$$ \mathbb{E}|XY| \le \big(\mathbb{E}|X|^p\big)^{1/p} \big(\mathbb{E}|Y|^q\big)^{1/q} . $$ {#eq:pexp-holder}
当$p = q = 2$时，它就是柯西-施瓦茨不等式$\mathbb{E}|XY| \le \sqrt{\mathbb{E}[X^2] \, \mathbb{E}[Y^2]}$。在概率空间上可以取$Y = 1$，此时赫尔德不等式比较的是同一个随机变量的各阶矩。由此得到**李雅普诺夫不等式**。

::: proposition prop:pexp-lyapunov (李雅普诺夫不等式)
设$X$为一个随机变量且$0 < p < q < \infty$。则
$$ \big(\mathbb{E}|X|^p\big)^{1/p} \le \big(\mathbb{E}|X|^q\big)^{1/q} , $$
在$[0, \infty]$中。因此$p \mapsto (\mathbb{E}|X|^p)^{1/p}$是非递减的，且具有阶数为$q$的有限矩的随机变量，具有每一阶的有限矩$p < q$。
:::

::: proof
将$r = q/p > 1$代入，并对变量$|X|^p$和$1$应用指数$r$与@eq:pexp-holder：
$$ \mathbb{E}|X|^p = \mathbb{E}\big[|X|^p \cdot 1\big] \le \big(\mathbb{E}|X|^{pr}\big)^{1/r} \big(\mathbb{E}[1]\big)^{1 - 1/r} = \big(\mathbb{E}|X|^q\big)^{p/q} . $$
两边取$1/p$次幂。若$\mathbb{E}|X|^q = \infty$则无需证明。
:::

@fig:pexp-lyapunov展示了三种分布的函数$p \mapsto (\mathbb{E}|X|^p)^{1/p}$，其精确值来自伽马函数。使用种子$3$进行模拟，每种分布抽取$400\,000$次，得到这些数值，其中精确值括号内给出：

| $p$ | 在$[0, 1]$上均匀分布 | 指数分布 | 标准正态分布 |
| --- | --- | --- | --- |
| $0.5$ | $0.4448$ ($0.4444$) | $0.7852$ ($0.7854$) | $0.6785$ ($0.6760$) |
| $1$ | $0.5005$ ($0.5000$) | $0.9998$ ($1.0000$) | $0.8005$ ($0.7979$) |
| $2$ | $0.5779$ ($0.5774$) | $1.4140$ ($1.4142$) | $1.0028$ ($1.0000$) |
| $4$ | $0.6692$ ($0.6687$) | $2.2151$ ($2.2134$) | $1.3190$ ($1.3161$) |

每一列都上升，正如命题所述。均匀分布的数值趋于$1$，即变量的最大值；指数分布的数值无界增长，大致像$p/e$，因为该分布没有最大值。

::: figure fig:pexp-lyapunov {fig=p3-pexp-lyapunov width=0.8}
$p$对$[0, 1]$上的均匀分布律、标准正态分布律以及均值为$1$的指数分布律的范数$(\mathbb{E}|X|^p)^{1/p}$。每条曲线都是不减的。圆点分别标出均匀分布律的均值$\frac12$、正态分布律的标准差$1$和指数分布律的均值$1$。
:::

::: pitfall pit:pexp-lyapunov-needs-probability (李雅普诺夫不等式需要有限测度)
证明用到了$\mathbb{E}[1] = 1$。函数$f(x) = 1/x$定义在$[1, \infty)$上，取勒贝格测度，有$\int f^2 < \infty$和$\int f = \infty$，所以它在$L^2$中而不在$L^1$中。包含关系$L^q \subseteq L^p$（对$p < q$）在概率空间上成立（N6，@prop:lsp-inclusions），但在直线上不成立。
:::

## 尾部公式

P1证明了：对$X \ge 0$且有密度的情形，$\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt$成立；对取值于$\{0, 1, 2, \ldots\}$的情形，求和形式成立（@prop:tail-formula）。由托内利定理，该公式对每个$X \ge 0$都成立（N6，@prop:fub-tail-formula）：写出$X(\omega) = \int_0^\infty \mathbf{1}\{X(\omega) > t\} \, dt$，然后交换两个积分：
$$ \mathbb{E}[X] = \mathbb{E} \int_0^\infty \mathbf{1}\{X > t\} \, dt = \int_0^\infty \mathbb{P}(X > t) \, dt . $$ {#eq:pexp-tail}
同样地，对$p > 0$有$\mathbb{E}[X^p] = \int_0^\infty p t^{p - 1} \, \mathbb{P}(X > t) \, dt$。@fig:pexp-tail-formula把这个公式表示为一个面积。

::: figure fig:pexp-tail-formula {fig=p3-pexp-tail-formula width=1.0 panels=2}
均值等于分布函数$F$上方、水平线$1$下方的面积。(a) 均匀骰子：六条竖条，高度为$\mathbb{P}(X > k) = 1, \frac56, \ldots, \frac16$，对应$k = 0, \ldots, 5$，总面积为$3.5$。(b) 均值为$1$的指数分布律：$e^{-t}$下方的面积，等于$1$。
:::

该公式对每个分布都成立，所以对样本的经验分布也成立，程序可以检验它。对样本中大于$t$的部分所占比例进行积分，就是按排序后的样本求和，结果等于样本均值。

```go file=examples/P3/integrability/integrability.go region=tail
a := append([]float64(nil), xs...)
sort.Float64s(a)
n := float64(len(a))
s, prev := 0.0, 0.0
for i, x := range a {
    s += (x - prev) * (n - float64(i)) / n // n - i points lie above t in (prev, x)
    prev = x
}
return s
```

对于参数为$100\,000$、成功概率为$\frac14$、种子为$4$的几何分布，样本均值与尾积分均为$3.9935$，精确均值为$4$。

::: check chk:pexp-inequalities
1. 设$X$为指数分布，其均值为$1$。将$\mathbb{P}(X \ge 3)$与马尔可夫不等式及切比雪夫不等式对$\mathbb{P}(|X - 1| \ge 2)$进行比较。
2. 利用李雅普诺夫不等式证明$\mathbb{E}|X| \le \sqrt{\mathbb{E}[X^2]}$。
3. 设$X$在$\{1, 2, 3\}$上服从均匀分布。计算$\sum_{k \ge 0} \mathbb{P}(X > k)$。
:::
