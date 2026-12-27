---
title: 重对数律
---

如果一直沿着$0$走下去，一条游走会离它多远？中心极限定理说明，在固定的较大$n$下，$S_n / \sqrt n$的量级是$\sigma$。但对所有$n$而言，这个比值几乎必然无界，因为存在越来越多几乎相互独立的变大机会。令
$$ \psi(t) = \sqrt{2 t \log \log t} , \qquad t > e . $$ {#eq:dnsk-psi}
由@thm:bpth-lil可知，这正是布朗运动的合适尺度。嵌入把这个结果带到了游走。它就是那里的陈述@prop:slaw-lil，当时没有给出证明。

::: theorem thm:dnsk-hartman-wintner (重对数律，Hartman 与 Wintner) {lean="none: the proof rests on the Skorokhod embedding and on the law of the iterated logarithm for Brownian motion, which are not in Lean yet"}
设$\xi_1, \xi_2, \ldots$独立同分布，均值为$0$，方差为$\sigma^2 \in (0, \infty)$，并设$S_n = \xi_1 + \cdots + \xi_n$。则几乎必然
$$ \limsup_{n \to \infty} \frac{S_n}{\sigma \, \psi(n)} = 1 \qquad \text{and} \qquad \liminf_{n \to \infty} \frac{S_n}{\sigma \, \psi(n)} = -1 . $$
:::

::: proof
设$\sigma = 1$。上极限和下极限都是序列$(S_n)$的博雷尔函数。因此，该结论的概率只依赖于游走的分布，我们可以取@thm:dnsk-skorokhod-embedding中的游走$S_n = B_{\tau_n}$。

路径在$t / q$与$tq$之间变动很小。设$0 < \varepsilon \le 1$和$q = 1 + \varepsilon$。我们证明几乎必然地
$$ \limsup_{t \to \infty} \ \sup_{t/q \le s \le tq} \frac{\lvert B_s - B_t \rvert}{\psi(t)} \le 8 \sqrt\varepsilon . $$ {#eq:dnsk-short-moves}
若$q^j \le t \le q^{j+1}$，则所有这些$s$都在$I_j = [q^{j-1}, q^{j+2}]$中。这个区间长度为$\ell = q^{j-1} (q^3 - 1) \le 7 \varepsilon q^{j-1}$。由@cor:ctm-maximum对$B$和$-B$，以及由$\mathbb{P}(Z \ge x) \le \frac12 e^{-x^2/2}$对$x \ge 0$和$Z \sim N(0, 1)$，
$$ \mathbb{P}\big(\max_{u \in I_j} \lvert B_u - B_{q^{j-1}} \rvert \ge \lambda\big) \le 4 \, \mathbb{P}(B_\ell \ge \lambda) \le 2 e^{-\lambda^2 / (2 \ell)} . $$
对于$\lambda = 2 \sqrt{\ell \log j}$，其上界为$2 j^{-2}$。由博雷尔-坎泰利引理（@thm:borel-cantelli-first）可知，几乎必然地，对所有大的$j$，最大值均小于$\lambda$。因此，对于这些$s$和$t$，有$\lvert B_s - B_t \rvert \le 2 \lambda \le 4 \sqrt{7 \varepsilon q^{j-1} \log j}$。另一方面，有$\psi(t)^2 \ge 2 q^j \log \log q^j$，且$\log \log q^j = \log j + \log \log q$。所以比值的上极限至多为$4 \sqrt{7 \varepsilon / (2q)} \le \sqrt{56 \varepsilon} \le 8 \sqrt\varepsilon$。

*步行和路径具有相同的长度。* 根据强定律 $\frac{\tau_n}{n} \to 1$ 几乎必然成立。因此，对每个 $\varepsilon$ 和所有足够大的 $n$，都有 $n/q \le \tau_n \le nq$，并且由 @eq:dnsk-short-moves 可知，$\lvert B_{\tau_n} - B_n \rvert / \psi(n)$ 的上极限至多为 $8 \sqrt\varepsilon$。当 $\varepsilon$ 遍历 $1, \frac12, \frac13, \ldots$ 时，几乎必然地
$$ \frac{S_n - B_n}{\psi(n)} \to 0 . $$ {#eq:dnsk-strong-approximation}

*从所有时间到整数。* 还需证明$B_n$的结论成立。由@thm:bpth-lil可知，$B_n / \psi(n)$的上界至多为$1$。根据同一定理，存在时间$t_i \to \infty$满足$B_{t_i} / \psi(t_i) \to 1$。设$n_i = \lfloor t_i \rfloor$。由@eq:dnsk-short-moves知，对每个$\varepsilon$，有$\lvert B_{n_i} - B_{t_i} \rvert / \psi(t_i) \to 0$。同时有$\psi(n_i) / \psi(t_i) \to 1$。因此$B_{n_i} / \psi(n_i) \to 1$，其上界为$1$。下界的情形类似可得。
:::

这个定理在这个意义上是精确的。几乎必然地，前$n$步的平均值满足
$$ \Big\lvert \frac{S_n}{n} \Big\rvert \le (1 + \varepsilon) \, \sigma \sqrt{\frac{2 \log \log n}{n}} \qquad \text{for all large } n , $$
并将$1 - \varepsilon$代入$1 + \varepsilon$时，对无穷多个$n$，每个$\varepsilon \in (0, 1)$都失效。

::: pitfall pit:dnsk-lil (两个不同的极限)
在固定的大$n$时，比值$S_n / (\sigma \psi(n))$以高概率接近$0$：它在概率意义下趋于$0$，因为$S_n / (\sigma \sqrt n)$具有极限分布且$\log \log n \to \infty$。几乎必然地，它并不趋于$0$。两者皆成立。比值接近$1$的时刻几乎必然存在，但这些时刻很稀少。
:::

## 为何模拟无法显示它

函数$\log \log n$增长极慢。在$n = 10^6$处，界限$\psi(n) / \sqrt n$为$2.29$，在$n = 10^{100}$处为$3.30$。对于一个正常变量$Z$，概率$\mathbb{P}(\lvert Z \rvert > 2.29)$和$\mathbb{P}(\lvert Z \rvert > 3.30)$分别为$0.022$和$0.00097$。因此，在固定时间$n = 10^6$时，随机游走超出界限的概率约为$2$百分比。一个包含$10^7$步的随机游走仅经过$16$个形式为$[e^j, e^{j+1}]$的区间，因此$S_n / \sqrt n$较大仅有少数几乎独立的机会。

@fig:dnsk-lil展示了模拟行走中的这一情况。它说明了$S_n$的大小。它并不能作为极限$1$的证据：如果界限中的常数不同，看起来也会同样良好。

::: figure fig:dnsk-lil {fig=p4-dnsk-lil width=1.0 panels=2}
用 numpy 随机种子 $21$ 生成的 $10^7$ 步长的模拟行走路径，$\pm 1$ 从对数尺度上展示 $n \ge 10$。（a）四条路径的 $S_n / \sqrt n$，用虚线表示 $\pm \psi(n) / \sqrt n$。（b）相同路径中 $S_m / \psi(m)$ 在 $n \le m \le 10^7$ 上的最大值。它对 $n \to \infty$ 趋于极限 $1$ 的情况说明甚少，因为该图在 $10^7$ 处终止。在（a）中，图中每一条窄列仅显示该列内的最小值和最大值。
:::

::: check chk:dnsk-lil
1. $\lvert S_n \rvert / (\sigma \psi(n))$和$S_n / \sqrt n$的几乎必然上界是什么？
2. 为何概率中的证明$\frac{\tau_n}{n} \to 1$不足以成立？
3. @thm:dnsk-donsker是否蕴含该定理？
:::
