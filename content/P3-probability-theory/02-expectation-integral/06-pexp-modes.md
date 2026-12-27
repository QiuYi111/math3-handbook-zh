---
title: 收敛的模式
---

P1比较了三种收敛方式：几乎必然收敛、依概率收敛和依分布收敛。有了积分，我们再加第四种——依均值收敛，从而补全这个图。

::: example ex:pexp-four-sequences (多条路径上的四个序列)
程序用种子$20$到$23$模拟四个序列各自的$20\,000$条路径：

- 尖峰$X_n = n \, \mathbf{1}\{U < 1/n\}$，极限为$0$；
- P1中的打字机序列（@ex:lln-typewriter），从$n = 1$开始编号：对$n = 2^k + j$，其中$0 \le j < 2^k$，$X_n$是$[j 2^{-k}, (j + 1) 2^{-k})$的示性函数，极限为$0$；
- 具有$\mathbb{P}(X_n = 1) = 1/n$的独立指标，其极限为$0$；
- P1中的抛硬币（@ex:lln-flip）：$X_n = 1 - X$，其中硬币是公平的，$X \in \{0, 1\}$，极限为$X$。

对每个$n$，它报告满足$|X_n - X| > \frac12$的路径比例、$|X_n - X|$的样本均值，以及满足$|X_k - X| \le \frac12$的路径比例，其中$k$从$n$到$4n$。

| 序列 | $n$ | $\mathbb{P}(\lvert X_n - X\rvert > \frac12)$ | $\mathbb{E}\lvert X_n - X\rvert$ | 稳定在$[n, 4n]$ |
| --- | --- | --- | --- | --- |
| 脉冲 | $16$ | $0.0652$ | $1.0432$ | $0.9348$ |
| 脉冲 | $256$ | $0.0037$ | $0.9600$ | $0.9962$ |
| 打字机 | $16$ | $0.0646$ | $0.0646$ | $0$ |
| 打字机 | $256$ | $0.0040$ | $0.0040$ | $0$ |
| 独立的 | $16$ | $0.0622$ | $0.0622$ | $0.2312$ |
| 独立的 | $256$ | $0.0039$ | $0.0039$ | $0.2503$ |
| 反转 | $16$ | $1$ | $1$ | $0$ |
| 反转 | $256$ | $1$ | $1$ | $0$ |

尖峰依概率收敛，也几乎必然收敛，但它们的平均距离始终接近$1$。打字机和独立示性变量依概率收敛，也依均值收敛，但它们不会稳定。抛硬币根本不依概率收敛。
:::

## 依均值收敛

::: definition def:pexp-convergence-mean (依均值收敛)
设 $p \ge 1$，设 $X_1, X_2, \ldots$ 和 $X$ 为同一概率空间上的随机变量，具有有限的阶数为 $p$ 的矩。则 $X_n \to X$ 在 $L^p$ 中成立，或在阶数为 $p$ 的意义下成立，当
$$ \mathbb{E}|X_n - X|^p \to 0 . $$
当$p = 1$时，这就是**依均值收敛**；当$p = 2$时，就是均方收敛。
:::

用N6的语言说，这就是在该概率空间的$L^p$空间范数下的收敛。在概率空间上，各种收敛有次序关系：由Lyapunov不等式（@prop:pexp-lyapunov），在$L^p$中收敛可推出对每个$q < p$都在$L^q$中收敛。

@fig:pexp-modes在一个图中展示这四种收敛，每种反推的条件，以及说明该条件必要的反例。

::: figure fig:pexp-modes {fig=p3-pexp-modes width=1.0}
收敛方式。实线箭头表示@thm:pexp-modes中的蕴含。箭头旁的注释说明何时可以反推，并指出说明反推一般失败的反例序列@ex:pexp-four-sequences。几乎必然收敛与$L^p$收敛之间的虚线箭头两个方向都不成立。
:::

::: theorem thm:pexp-modes (收敛的模式)
设$X_1, X_2, \ldots$和$X$是同一概率空间上的随机变量，且$p \ge 1$。

1. 若$X_n \to X$几乎必然成立，则$X_n \to X$依概率成立。
2. 若$X_n \to X$在$L^p$中成立，则$X_n \to X$依概率成立。
3. 若$X_n \to X$依概率成立，则$X_n \to X$依分布成立。
4. 若$X_n \to X$依概率成立，则有一个子列几乎必然收敛。
5. 若$X_n \to X$依概率成立，且$(|X_n|^p)$一致可积，则$X_n \to X$在$L^p$中成立。
6. 若$X_n \to c$依分布收敛到常数$c$，则$X_n \to c$依概率成立。

其他蕴含关系一般不成立。尖峰几乎必然收敛，但不在$L^1$中收敛；打字机在每个$L^p$中收敛，但不几乎必然收敛；抛硬币依分布收敛，但不依概率收敛。
:::

::: proof
第1部分是P1的@prop:as-implies-probability，第3部分是@prop:lln-probability-implies-distribution。对第2部分，对$|X_n - X|^p$应用Markov不等式得
$$ \mathbb{P}(|X_n - X| > \varepsilon) \le \frac{\mathbb{E}|X_n - X|^p}{\varepsilon^p} \to 0 . $$
第4部分是下面的@prop:pexp-subsequence。

对第5部分，先取$p = 1$：这就是Vitali定理（@thm:pexp-vitali）。对$p > 1$，令$Y_n = |X_n - X|^p$。则$Y_n \to 0$依概率成立。沿一个子列，$X_{n_k} \to X$几乎必然成立，所以由Fatou引理，$|X|^p$可积，这与@thm:pexp-vitali的证明中一样。由于$Y_n \le 2^{p - 1}(|X_n|^p + |X|^p)$，由$x \mapsto x^p$的凸性，族$(Y_n)$一致可积，这是由@prop:pexp-ui-forms的第2部分得到的。Vitali定理给出$\mathbb{E}[Y_n] \to 0$。

第6部分，设$\varepsilon > 0$。常数$c$的分布函数在$c - \varepsilon$和$c + \varepsilon$处连续，所以
$$ \mathbb{P}(|X_n - c| > \varepsilon) \le F_n(c - \varepsilon) + 1 - F_n(c + \varepsilon) \to 0 + 1 - 1 = 0 . $$

反例：尖峰满足$\mathbb{E}|X_n| = 1$，且几乎必然趋于$0$。对于打字机，$\mathbb{E}|X_n|^p = 2^{-k} \to 0$，且每个点在每个区块$2^k \le n < 2^{k + 1}$中被击中一次，因此$X_n(\omega)$对任何$\omega$都不收敛。翻转过程满足$|X_n - X| = 1$，而$X_n$服从$X$的分布。
:::

@fig:pexp-typewriter以$n$为横轴，画出打字机作为样本空间示意图。

::: figure fig:pexp-typewriter {fig=p3-pexp-typewriter width=1.0}
$n = 1, \ldots, 63$的打字机序列。第$n$列是$\omega$中$X_n = 1$的区间，长度为$2^{-k}$，对应$2^k \le n < 2^{k + 1}$。这些区间在每个区块中各扫过一次$[0, 1)$。点$\omega = 0.3$（虚线）在六个区块中各被击中一次，位置在圆点处，因此$X_n(0.3) = 1$对无穷多个$n$成立。
:::

@ex:pexp-four-sequences的模拟遵循以下算法，该算法需要完整的路径，因为几乎必然收敛是路径的性质。

::: algorithm alg:pexp-modes (模拟收敛模式)
输入：一种方法，用来抽出一条路径$n \mapsto X_n(\omega)$及其极限$X(\omega)$；一个下标$n$；路径数量$m$；以及容差$\varepsilon$。

1. 将三个计数器都设为$0$：far、mean 和 settled。
2. 重复$m$次：抽一条路径。设$d = |X_n(\omega) - X(\omega)|$。将$d$加到 mean 上；若$d > \varepsilon$，则将$1$加到 far 上。对每个$k$，从$n$到$4n$，若$|X_k(\omega) - X(\omega)| \le \varepsilon$，则将$1$加到 settled 上。
3. 返回 far$/m$、mean$/m$和 settled$/m$，即$\mathbb{P}(|X_n - X| > \varepsilon)$、$\mathbb{E}|X_n - X|$，以及路径在$[n, 4n]$上保持接近的概率的估计值。
:::

```go file=examples/P3/integrability/integrability.go region=modes
var st ModeStats
for range m {
    x := md.Path(rng)
    lim := 0.0
    if md.Name == "flip" {
        lim = 1 - x(1) // the coin x itself
    }
    d := math.Abs(x(n) - lim)
    st.Mean += d
    if d > eps {
        st.Far++
    }
    settled := true
    for k := n; k <= 4*n && settled; k++ {
        settled = math.Abs(x(k)-lim) <= eps
    }
    if settled {
        st.Settled++
    }
}
fm := float64(m)
return ModeStats{st.Far / fm, st.Mean / fm, st.Settled / fm}
```

settled 列需要小心。窗口$[n, 4n]$是有限的，而几乎必然收敛涉及所有$k \ge n$。对于独立指示变量，不存在$X_k$满足$n \le k \le 4n$的概率等于$1$，该概率等于
$$ \prod_{k = n}^{4n} \Big(1 - \frac1k\Big) = \frac{n - 1}{4n} , $$
由望远镜式乘积，该乘积在$n = 16$时为$0.2344$，在$n = 256$时为$0.2490$，与模拟值接近。在窗口$[n, N]$上，该乘积为$(n - 1)/N$，当$N \to \infty$时趋于$0$。因此几乎每条路径在每个下标之后都有一个$1$，且该序列不几乎必然收敛。第3章用 Borel–Cantelli 第二引理证明了这一点。

## 子列

概率收敛不蕴含几乎必然收敛，但可以保证在某个子列上成立。证明选取子列的速度足够快，使得博雷尔-坎托利第一定理适用（N6，@prop:mct-borel-cantelli）。

::: proposition prop:pexp-subsequence (一个子列几乎必然收敛)
1. 若$X_n \to X$依概率收敛，则存在下标$n_1 < n_2 < \cdots$，使$X_{n_k} \to X$几乎必然成立。
2. $X_n \to X$依概率收敛，当且仅当$(X_n)$的每个子列都有一个进一步子列几乎必然收敛到$X$。
:::

::: proof
1. 选择$n_k > n_{k - 1}$，使$\mathbb{P}(|X_{n_k} - X| > 2^{-k}) < 2^{-k}$成立。这些概率之和有限，因此由 Borel–Cantelli 引理，几乎必然只有有限多个事件发生。在这个概率为$1$的事件上，对每个充分大的$k$都有$|X_{n_k} - X| \le 2^{-k}$，所以$X_{n_k} \to X$。

2. 若$X_n \to X$依概率收敛，则每个子列也依概率收敛，且第1部分对它适用。反之，假设$X_n$不依概率趋于$X$。则存在$\varepsilon > 0$、$\eta > 0$以及一个子列，对每个$j$都有$\mathbb{P}(|X_{n_j} - X| > \varepsilon) \ge \eta$。它的一个进一步子列几乎必然收敛，因而由@thm:pexp-modes的第1部分也依概率收敛，这与界$\eta$矛盾。
:::

对于打字机，子列$n_k = 2^k$给出区间$[0, 2^{-k})$，并且只要$2^{-k} \le \omega$，就有$X_{2^k}(\omega) = 0$。因此对每个$\omega > 0$都有$X_{2^k} \to 0$。

概率收敛源于距离。

::: proposition prop:pexp-metric-probability (概率收敛的距离)
对于随机变量$X$和$Y$，令$d(X, Y) = \mathbb{E}\big[\min(|X - Y|, 1)\big]$。则$d$是随机变量上的距离，只要我们识别几乎必然相等的变量，并且$X_n \to X$当且仅当$d(X_n, X) \to 0$。
:::

::: proof
函数$t \mapsto \min(t, 1)$在$[0, \infty)$上非减且次可加，因此$\min(|X - Z|, 1) \le \min(|X - Y|, 1) + \min(|Y - Z|, 1)$，取期望即得三角不等式。若$d(X, Y) = 0$，则$X = Y$几乎必然成立。对于$0 < \varepsilon < 1$，
$$ \varepsilon \, \mathbb{P}(|X - Y| > \varepsilon) \le d(X, Y) \le \varepsilon + \mathbb{P}(|X - Y| > \varepsilon) . $$
左边的不等式是对$\min(|X - Y|, 1)$应用的马尔可夫不等式，右边的不等式把期望在事件$\{|X - Y| > \varepsilon\}$上拆分。等价关系的两个方向都成立。
:::

几乎必然收敛不存在这样的距离。在度量空间中，序列收敛当且仅当它的每个子列都有一个进一步子列收敛到同一极限。因此由@prop:pexp-subsequence的第2部分，这样的距离会使打字机序列几乎必然收敛到$0$。@exr:pexp-metric-probability要求写出细节。

::: pitfall pit:pexp-flip (依分布收敛与取值无关)
翻转$X_n = 1 - X$对每个$n$都具有$X$的分布，因此它依分布收敛到$X$、收敛到$1 - X$，也收敛到任意空间上的其他公平硬币。依分布的极限是一个分布，而不是一个随机变量。只有@thm:pexp-modes的第6部分能反推回来，而且只能反推到常数。
:::

::: check chk:pexp-modes
1. 设 $X_n = \sqrt{n} \, \mathbf{1}\{U < 1/n\}$。在四种模式中，$X_n \to 0$属于哪一种？检查 $L^1$ 和 $L^2$。
2. 对于打字机，$X_{2^k} \to 0$对每个$\omega > 0$成立。在$\omega = 0$处会怎样？找出一个子列，使它对每个$\omega \in [0, 1)$都趋于$0$。
3. 对尖峰计算$d(X_n, 0)$，其中$d$取自@prop:pexp-metric-probability。
:::
