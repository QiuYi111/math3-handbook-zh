---
title: 年龄、剩余寿命与检验悖论
---

我们在时刻$t$看到的那盏灯，已经用了多久？覆盖$t$的那个间隔是$X_{N_t + 1}$。它分成两段，长度为$L_t$：
$$ A_t = t - S_{N_t} , \qquad R_t = S_{N_t + 1} - t , \qquad L_t = A_t + R_t = X_{N_t + 1} . $$ {#eq:renw-age}
*年龄*$A_t$是距上次更新以来的时间，*剩余寿命*$R_t > 0$是距下次更新还要等待的时间。@fig:renw-age把两者都画成$t$的函数。

::: figure fig:renw-age {fig=p4-renw-age width=1.0 panels=2}
@fig:renw-opening中灯的灯泡的年龄（a）和剩余寿命（b）。每次更新时，年龄降为$0$。剩余寿命跳升到新间隔的长度。
:::

::: algorithm alg:renw-simulate (模拟一个更新过程)
不断抽取间隔，直到总和超过$t$。最后一个间隔给出时刻$t$的年龄和剩余寿命。

```go file=examples/P4/renewal/renewal.go region=simulate
// Simulate returns the renewal times in (0, t], and the age and the residual life at the time t.
func Simulate(rng *rand.Rand, gap Law, t float64) (times []float64, age, residual float64) {
    last := 0.0
    for {
        next := last + gap(rng)
        if next > t {
            return times, t - last, next - t
        }
        times = append(times, next)
        last = next
    }
}
```
:::

::: lean alg:renw-simulate
:::

::: proposition prop:renw-age-limit (年龄与剩余寿命的极限分布) {lean="none: the proof rests on the key renewal theorem, which is not in Lean yet"}
设$X$的分布是非算术型的，且$\mu < \infty$。

1. 对于$a, r \ge 0$，
$$ \mathbb{P}(A_t > a, \ R_t > r) \to \frac1\mu \int_{a + r}^{\infty} \mathbb{P}(X > s) \, ds \quad \text{as } t \to \infty . $$ {#eq:renw-joint}
所以$A_t$和$R_t$都依分布收敛于在$[0, \infty)$上密度为$\mathbb{P}(X > s)/\mu$的分布。
2. 对于$x \ge 0$，$\mathbb{P}(L_t \le x) \to \mathbb{E}\big[X \, \mathbf{1}_{\{X \le x\}}\big] / \mu$。
3. 如果 $\mathbb{E}[X^2] < \infty$，那么
$$ \mathbb{E}[A_t] \to \frac{\mathbb{E}[X^2]}{2\mu} , \qquad \mathbb{E}[R_t] \to \frac{\mathbb{E}[X^2]}{2\mu} , \qquad U(t) - \frac t\mu \to \frac{\mathbb{E}[X^2]}{2\mu^2} - 1 . $$ {#eq:renw-mean-residual}
:::

::: proof
设$g(a, x) \ge 0$是年龄$a$和间隔长度$x > a$的可测函数，并设$Z(t) = \mathbb{E}[g(A_t, L_t)]$。按到$t$为止的更新次数$n$分类。在$\{S_n \le t < S_{n+1}\}$上，有$A_t = t - S_n$和$L_t = X_{n+1}$，且$X_{n+1}$与$S_n$相互独立。所以
$$ Z(t) = \sum_{n=0}^{\infty} \mathbb{E}\big[z(t - S_n) \, \mathbf{1}_{\{S_n \le t\}}\big] , \qquad z(s) = \mathbb{E}\big[g(s, X) \, \mathbf{1}_{\{X > s\}}\big] , $$ {#eq:renw-age-z}
这就是@eq:renw-solution。在下面每种情况下，$z$都是两个函数的差，如同@lem:renw-dri-monotone所示，因此@thm:renw-key适用，极限是$\frac1\mu \int_0^\infty z(s) \, ds$。

1. 设当$b > a$且$y - b > r$时$g(b, y) = 1$，否则$g(b, y) = 0$。则$z(s) = \mathbf{1}_{\{s > a\}} \mathbb{P}(X > s + r)$。它是递减函数$\mathbb{P}(X > s + r)$减去递减函数$\mathbf{1}_{\{s \le a\}} \mathbb{P}(X > s + r)$，且$\int_0^\infty \mathbb{P}(X > s) \, ds = \mu$有限。$z$的积分是$\int_{a + r}^\infty \mathbb{P}(X > s) \, ds$。$r = 0$和$a = 0$两种情形给出这两个分布，因为$R_t > 0$和$\mathbb{P}(A_t > 0) \to 1$。
2. 设 $g(b, y) = \mathbf{1}_{\{y \le x\}}$。则 $z(s) = \mathbb{P}(s < X \le x)$在$s$上是递减的，其积分是$\mathbb{E}[X \mathbf{1}_{\{X \le x\}}]$。
3. 对于$g = x - a$我们得到$z(s) = \mathbb{E}[(X - s)^+]$，这是一个递减函数，其积分是$\frac12 \mathbb{E}[X^2]$。对于$g = x$我们得到$z(s) = \mathbb{E}[X \mathbf{1}_{\{X > s\}}]$，这是一个递减函数，其积分是$\mathbb{E}[X^2]$。因此得到$\mathbb{E}[L_t] \to \mathbb{E}[X^2]/\mu$，而$\mathbb{E}[A_t] = \mathbb{E}[L_t] - \mathbb{E}[R_t]$给出了第一个极限。第三个结论来自@eq:renw-count-residual。
:::

## 解读结果

$L_t$的极限分布形式简单。若$X$的密度为$f$，则极限分布的密度为$x f(x)/\mu$。长度为$x$的间隔被抽到的概率与$x$成正比；这是$X$的尺寸偏倚分布。由@eq:renw-joint，点$t$在极限下均匀落在该间隔内：给定长度$x$，年龄在$[0, x]$上服从均匀分布（@exr:renw-uniform-split）。

由于$\mathbb{E}[X^2] = \mu^2 + \sigma^2$，@eq:renw-mean-residual中的极限是
$$ \mathbb{E}[R_t] \to \frac\mu2 \Big( 1 + \frac{\sigma^2}{\mu^2} \Big) , \qquad \mathbb{E}[L_t] \to \mu + \frac{\sigma^2}{\mu} . $$ {#eq:renw-inspection}
这是对一般分布情形的检验悖论。除非间隔是常数，平均等待时间大于$\mu/2$。对指数分布的间隔，平均等待时间等于$\mu$，此时$\sigma = \mu$。间隔变化越大，平均等待时间比一整个平均间隔还长。

::: example ex:renw-lamp-inspection (灯里的灯泡)
对伽马寿命，$\mu = 2$，$\mathbb{E}[X^2] = 6$。极限值为$\mathbb{E}[A_t] \to \frac32$、$\mathbb{E}[R_t] \to \frac32$和$\mathbb{E}[L_t] \to 3$，可与第7.1节中的模拟值$1.494$、$1.501$及其和$2.995$对比。另外，$U(t) - t/2 \to \frac68 - 1 = -\frac14$，这个常数在$43.8$与$43.55$之间。

尺寸偏倚密度为$\frac12 x \cdot x e^{-x}$，即形状参数为$3$的伽马密度。所以我们看到的灯泡的寿命相当于三个指数阶段，而不是两个（@fig:renw-inspection）。剩余寿命的极限密度为$\frac12 (1 + s) e^{-s}$。
:::

::: figure fig:renw-inspection {fig=p4-renw-inspection width=1.0 panels=2}
典型的灯泡与我们看到的灯泡。（a）$20000$个新灯泡寿命的直方图，以及密度$x e^{-x}$。（b）$20000$个模拟灯中，在时刻$50$正在燃烧的灯泡的寿命，以及尺寸偏倚密度$\frac12 x^2 e^{-x}$。虚线标出均值$2$和$3$。
:::

::: check chk:renw-age
1. 在极限下，灯中的灯泡年龄超过1的概率是多少？
2. 间隔服从分布$\mathbb{P}(X > x) = (1 + x)^{-3}$，其中$\mu = \frac12$。求$R_t$的极限分布。它的均值有限吗？
3. 为什么@prop:renw-age-limit中的分布必须是非算术型的？考察间隔为整数且$t$为整数时的$A_t$。
:::
