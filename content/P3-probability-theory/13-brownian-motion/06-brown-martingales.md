---
title: 鞅、退出与最大值
---

从$0$出发，当路径离开区间$(-1, 2)$时停止。函数`ExitLeft`运行$20\,000$条网格路径，网格步长为$1/1000$，初始种子为$8$。其中比例为$0.6663$的路径在$-1$处离开，平均退出时间为$2.0573$。对于整数上的简单随机游走，赌徒破产问题给出在$-1$处离开的概率为$\frac{2}{1 + 2} = \frac23$，平均时间为$1 \cdot 2 = 2$（@prop:mart-gambler-ruin的第1部分）。@fig:brown-exit表明布朗运动也遵循相同的规则。

::: figure fig:brown-exit {fig=p3-brown-exit width=1.0 panels=2}
布朗路径离开区间，来自 numpy 随机种子 $9$。（a）八条网格路径，网格步长为$1/2000$，运行直到离开$(-1, 2)$，在$2$处离开的用一种颜色，在$-1$处离开的用另一种颜色。（b）对于$a = 1$和$b = 0.5, 1, \ldots, 4$，网格步长为$1/400$的$4000$条路径中，在$-a$处离开$(-a, b)$的比例，以点表示，横轴为$b/(a + b)$。
:::

网格路径只在网格时刻检查。它可能在两个网格时刻之间离开区间又返回，因此网格较晚才发现它离开。这解释了为什么$2.0573$略高于$2$。

## 三个鞅

设$\mathcal{F}_t = \sigma(B_u : u \le t)$。如第10章所述，过程$(X_t)$适应于$(\mathcal{F}_t)$，且每个$X_t$可积，若$\mathbb{E}[X_t \mid \mathcal{F}_s] = X_s$对$s \le t$成立，则称它为鞅。随机时间$\tau$称为停时，若对每个$t$，都有$\{\tau \le t\} \in \mathcal{F}_t$。

::: proposition prop:brown-martingales (布朗运动的鞅)
过程$B_t$、$B_t^2 - t$，以及对每个$\theta \in \mathbb{R}$的过程$\exp(\theta B_t - \theta^2 t / 2)$，都是$(\mathcal{F}_t)$的鞅。
:::

::: proof
正态变量的各阶矩都有限，所以每个变量都可积。设$s < t$和$D = B_t - B_s$。由@thm:brown-invariance的第3部分，$D \sim N(0, t - s)$与$\mathcal{F}_s$独立。由@prop:cexp-independent、$\mathbb{E}[D \mid \mathcal{F}_s] = 0$和$\mathbb{E}[D^2 \mid \mathcal{F}_s] = t - s$，得$\mathbb{E}[B_t \mid \mathcal{F}_s] = B_s$。接下来，$B_t^2 = B_s^2 + 2 B_s D + D^2$。由“取出已知量”（@thm:cexp-properties的第4部分）得$\mathbb{E}[B_s D \mid \mathcal{F}_s] = B_s \, \mathbb{E}[D \mid \mathcal{F}_s] = 0$，所以$\mathbb{E}[B_t^2 \mid \mathcal{F}_s] = B_s^2 + t - s$。最后，$e^{\theta B_t} = e^{\theta B_s} e^{\theta D}$且$\mathbb{E} e^{\theta D} = e^{\theta^2 (t - s)/2}$，所以$\mathbb{E}[e^{\theta B_t} \mid \mathcal{F}_s] = e^{\theta B_s} e^{\theta^2 (t - s)/2}$。
:::

## 离开区间

::: proposition prop:brown-exit (离开区间)
设$a, b > 0$和$\tau = \inf\{t \ge 0 : B_t \notin (-a, b)\}$。则几乎必然有$\tau < \infty$，且
$$ \mathbb{P}(B_\tau = -a) = \frac{b}{a + b} , \qquad \mathbb{E}[\tau] = ab . $$
:::

::: proof
时间$\tau$是停时，因为由连续性，$\tau \le t$当且仅当$B_q$到$(-a, b)$的补集的距离，等于该距离在有理数$q \le t$和$q = t$上的下确界$0$。若对某个$k \le n$有$\lvert B_k - B_{k-1} \rvert \ge a + b$，则路径在时刻$n$之前已离开$(-a, b)$。这些增量独立同分布于$N(0, 1)$，所以$\mathbb{P}(\tau > n) \le (1 - p)^n$，其中$p = \mathbb{P}(\lvert Z \rvert \ge a + b) > 0$。因此几乎必然有$\tau < \infty$。

固定$n$和$N$，令$\sigma_n = \lceil 2^n \tau \rceil / 2^n$，即网格步长为$2^{-n}$、在不早于$\tau$的第一个网格时刻。值$X_k = B_{k 2^{-n}}$关于$\mathcal{G}_k = \mathcal{F}_{k 2^{-n}}$构成鞅；由@prop:brown-martingales，$X_k^2 - k 2^{-n}$也构成鞅。时间$2^n \sigma_n$是$(\mathcal{G}_k)$的停时，因为$\{\sigma_n \le k 2^{-n}\} = \{\tau \le k 2^{-n}\}$。在有界时刻$2^n (\sigma_n \wedge N)$处使用可选停时（@thm:mart-optional-stopping的第1部分），得
$$ \mathbb{E}\big[B_{\sigma_n \wedge N}\big] = 0 , \qquad \mathbb{E}\big[B_{\sigma_n \wedge N}^2\big] = \mathbb{E}[\sigma_n \wedge N] . $$
如$n \to \infty$，$\sigma_n \downarrow \tau$，则由连续性得$B_{\sigma_n \wedge N} \to B_{\tau \wedge N}$。变量被$\sup_{s \le N} \lvert B_s \rvert$所限制，且由@eq:brown-doob知其平方可积。控制收敛定理给出$\mathbb{E}[B_{\tau \wedge N}] = 0$和$\mathbb{E}[B_{\tau \wedge N}^2] = \mathbb{E}[\tau \wedge N]$。

现在令$N \to \infty$。由于$\lvert B_{\tau \wedge N} \rvert \le \max(a, b)$且$\tau < \infty$，左端用控制收敛定理、右端用单调收敛定理，分别得到$\mathbb{E}[B_\tau] = 0$和$\mathbb{E}[B_\tau^2] = \mathbb{E}[\tau]$。令$q = \mathbb{P}(B_\tau = -a)$。则$-aq + b(1 - q) = 0$，所以$q = b/(a + b)$，且$\mathbb{E}[\tau] = a^2 q + b^2 (1 - q) = ab$。
:::

该证明体现了一种模式：先停在网格上，用第10章的离散定理，再由连续性令网格步长趋于$0$。对于步长被$c$界住的随机游走，@prop:mart-exit-time只能给出平均退出时间的界，因为游走可能越过端点。连续路径不会越过端点，所以这些界变成等式。

## 随机游走的最大值

开头要求求$\mathbb{P}(\max_{t \le 1} B_t \ge 1)$。对于简单随机游走，D1第3章的反射原理给出了最大值$M_n = \max_{k \le n} S_k$的精确分布。@fig:brown-reflection展示了其中的思想。

::: figure fig:brown-reflection {fig=p3-brown-reflection width=0.9}
反射原理，来自 numpy 随机种子 $7$。一条$30$步的路径在时刻$T$到达水平$a = 4$，终点低于$a$。在$T$之后，反射后的路径（虚线）以水平$a$为镜面，成为原来的镜像，终点为$2a - S_{30}$。
:::

::: theorem thm:brown-walk-reflection (随机游走的反射原理)
设$a \ge 0$和$b \le a$为整数。则
$$ \mathbb{P}(M_n \ge a, \, S_n = b) = \mathbb{P}(S_n = 2a - b) . $$
因此$\mathbb{P}(M_n \ge a) = \mathbb{P}(S_n \ge a) + \mathbb{P}(S_n > a)$且$\mathbb{P}(M_n = a) = \mathbb{P}(S_n = a) + \mathbb{P}(S_n = a + 1)$。
:::

::: proof
对于路径$(s_0, \ldots, s_n)$，若$\max_k s_k \ge a$，令$T$为第一个满足$s_k = a$的$k$。当$k \le T$时取$s'_k = s_k$，当$k > T$时取$s'_k = 2a - s_k$。新路径也首次在$T$到达$a$，所以这个映射是它自身的逆。它在最大值至少为$a$的路径之间是一个双射，并把终点$b$映为$2a - b$。这$2^n$条路径每条的概率都是$2^{-n}$。所以满足$M_n \ge a$和$S_n = b$的路径，与满足$M_n \ge a$和$S_n = 2a - b$的路径一样多。由于$2a - b \ge a$，第二个条件蕴含第一个条件，由此得到公式。对$b < a$求和得$\mathbb{P}(M_n \ge a, S_n < a) = \mathbb{P}(S_n > a)$，这给出第二个公式。第三个公式是第二个公式在$a$和$a + 1$处的差。
:::

这就是D1，@thm:reflection-principle，用随机游走的语言表述。对$n = 10$，Go函数`WalkMaxCount`遍历全部$1024$条路径。满足$M_{10} = 0, 1, \ldots, 10$的路径数为$252, 210, 210, 120, 120, 45, 45, 10, 10, 1, 1$，正如第三个公式所预测：$\binom{10}{5}$，然后两个$\binom{10}{6}$，依此类推。

::: algorithm alg:brown-walk-max (随机游走最大值的分布)
```go file=examples/P3/brownian/brownian.go region=walkmax
// WalkMaxLaw returns P(M_n = a) for a = 0, ..., n, where M_n is the maximum
// of S_0 = 0, S_1, ..., S_n. By the reflection principle P(M_n >= a) equals
// P(S_n >= a) + P(S_n > a), so P(M_n = a) = P(S_n = a) + P(S_n = a + 1).
func WalkMaxLaw(n int) []float64 {
    s := WalkLaw(n)
    at := func(x int) float64 {
        if x > n {
            return 0
        }
        return s[x+n]
    }
    m := make([]float64, n+1)
    for a := 0; a <= n; a++ {
        m[a] = at(a) + at(a+1)
    }
    return m
}

```
:::

除以$\sqrt{n}$。由中心极限定理（@thm:chf-clt），有$\mathbb{P}(S_n > x\sqrt{n}) \to 1 - \Phi(x)$。每个单点的概率满足$\mathbb{P}(S_n = k) \le \binom{n}{\lfloor n/2 \rfloor} 2^{-n} \to 0$。所以
$$ \mathbb{P}\big(M_n \ge x \sqrt{n}\big) \to 2\big(1 - \Phi(x)\big) = \mathbb{P}(\lvert Z \rvert \ge x) , $$ {#eq:brown-walk-max-limit}
且$M_n / \sqrt{n} \Rightarrow \lvert Z \rvert$。对$x = 1$，由`WalkMaxLaw`算出的精确值为：当$n = 100$时是$0.3197$，当$n = 10^4$和$n = 10^6$时是$0.3173$。极限是$2(1 - \Phi(1)) = 0.3173$。@fig:brown-maximum比较了$M_n / \sqrt{n}$的分布与$\lvert Z \rvert$的分布。

::: figure fig:brown-maximum {fig=p3-brown-maximum width=1.0 panels=2}
随机游走的最大值，来自 numpy 随机种子 $8$。（a）$20\,000$条、$n = 900$步的路径的$M_n / \sqrt{n}$的直方图，每组宽度为$0.2$，每组含$M_n$个值，与$\lvert Z \rvert$的密度$2\varphi(x)$对照。（b）由@thm:brown-walk-reflection得到的$n = 100$的精确尾部概率$\mathbb{P}(M_n \ge x\sqrt{n})$，以点表示，与$2(1 - \Phi(x))$对照。
:::

布朗运动也服从同样的分布，即巴舍利尔形式。

::: proposition prop:brown-maximum (布朗运动的最大值)
对$a > 0$和$t > 0$，
$$ \mathbb{P}\Big(\max_{s \le t} B_s \ge a\Big) = 2 \, \mathbb{P}(B_t \ge a) = \mathbb{P}(\lvert B_t \rvert \ge a) . $$
:::

我们不加证明地陈述此式。一种证明在布朗路径首次到达$a$处作反射，需要用到P4的强马尔可夫性。另一种证明通过@sec:brown-next中的Donsker定理从随机游走过渡到布朗运动。由@eq:brown-max-scaling，只需取$t = 1$，此时该公式就是@eq:brown-walk-max-limit中的极限。

::: check chk:brown-martingales
1. 从$(-1, 3)$离开时，求$\mathbb{P}(B_\tau = 3)$和$\mathbb{E}[\tau]$。
2. 用@thm:brown-walk-reflection的第三个公式求$\mathbb{P}(M_4 = 1)$，并列出$16$条路径加以验证。
3. 用@prop:brown-maximum求$\mathbb{P}(\max_{s \le 4} B_s \ge 2)$，用$\Phi$表示。
:::
