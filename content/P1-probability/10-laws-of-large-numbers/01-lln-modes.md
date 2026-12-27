---
title: 三种收敛类型
---

一个数列$a_n$当$|a_n - a|$变得很小并始终保持很小时趋近于$a$。一个随机变量序列$X_n$是定义在$\Omega$上的函数序列，对每个样本点$\omega$，我们得到一个数列$X_n(\omega)$。我们可以要求对每个$\omega$都有$X_n(\omega) \to X(\omega)$。对于抛硬币来说，这个要求过高。“全为反面”这个结果属于$\Omega$，对它来说，对每个$n$，正面所占的比例都是0。因此，正面比例并非在每个样本点上都趋近于$\frac12$。它在绝大多数样本点上收敛，这种收敛的含义需要我们精确说明。概率论使用三种收敛，本节分别给出它们的定义。

## 依概率收敛

第一种要求对每个充分大的$n$，出现较大误差的概率很小。

::: definition def:convergence-in-probability (概率收敛)
设$X, X_1, X_2, \ldots$是同一概率空间上的随机变量。若对每个$\varepsilon > 0$，当序列**依概率收敛**到$X$时，
$$ \mathbb{P}(|X_n - X| > \varepsilon) \to 0 \quad \text{as } n \to \infty . $$
我们写$X_n \xrightarrow{\mathbb{P}} X$。
:::

::: lean def:convergence-in-probability
:::

设$X_n$在$[0, \frac1n]$上服从均匀分布。只要$\frac1n \le \varepsilon$，就有$\mathbb{P}(|X_n - 0| > \varepsilon) = 0$，从而$X_n \xrightarrow{\mathbb{P}} 0$。设$X_n$以概率$\frac1n$取值为$n$，否则取0。则$\mathbb{P}(|X_n| > \varepsilon) \le \frac1n$，所以仍然有$X_n \xrightarrow{\mathbb{P}} 0$，尽管对每个$n$都有$\mathbb{E}[X_n] = 1$。依概率收敛不涉及均值：一个取值很大但概率很小的变量不会影响依概率收敛。

## 几乎必然收敛

第二种收敛考察固定一个样本点后的整个序列$X_1(\omega), X_2(\omega), \ldots$。

::: definition def:almost-sure-convergence (几乎必然收敛)
设$X, X_1, X_2, \ldots$是同一概率空间上的随机变量。当序列**几乎必然收敛**到$X$时，
$$ \mathbb{P}\big(\{\omega : X_n(\omega) \to X(\omega)\}\big) = 1 . $$
我们记作$X_n \to X$a.s.，或$X_n \xrightarrow{\text{a.s.}} X$。
:::

::: lean def:almost-sure-convergence
:::

定义中的集合是一个事件。根据极限的定义，对每个$k \ge 1$都存在正整数$N$，使得当$n \ge N$时$|X_n(\omega) - X(\omega)| \le \frac1k$，此时$X_n(\omega) \to X(\omega)$。于是
$$ \{X_n \to X\} = \bigcap_{k \ge 1} \bigcup_{N \ge 1} \bigcap_{n \ge N} \Big\{ |X_n - X| \le \tfrac1k \Big\} , $$
可数个事件的并集和交集仍是事件（@def:sigma-algebra）。其补集是序列不收敛于$X$的事件。

对于抛硬币，强大数定律（@sec:lln-strong-law）表明，正面所占的比例几乎必然收敛到$\frac12$。“全为反面”这个结果属于例外集合，其他许多结果也属于例外集合，例如只有在编号为$1, 4, 9, 16, \ldots$的位置出现正面的那些序列。但例外集合的概率是0。

## 依分布收敛

第三类仅比较分布。它不需要在一个概率空间上定义变量。

::: definition def:convergence-in-distribution (分布收敛)
设$X, X_1, X_2, \ldots$是分布函数为$F, F_1, F_2, \ldots$的随机变量。当序列**依分布收敛**到$X$时，
$$ F_n(x) \to F(x) \quad \text{for each } x \text{ at which } F \text{ is continuous.} $$
我们写$X_n \xrightarrow{d} X$。
:::

::: lean def:convergence-in-distribution
:::

为何仅在连续点上成立？设$X_n = \frac1n$和$X = 0$为常数。每一种合理的收敛概念都应满足$X_n \to X$。但对每个$n$有$F_n(0) = \mathbb{P}(\frac1n \le 0) = 0$，而$F(0) = 1$。点0是$F$的一个跳跃点，该定义忽略了这一点。在每个$x \ne 0$处，我们有$F_n(x) \to F(x)$。第11章深入研究分布收敛，因为中心极限定理就是这种类型的陈述。

## 三者之间的关系如何

::: proposition prop:as-implies-probability (几乎必然收敛蕴含依概率收敛)
如果$X_n \to X$几乎必然成立，则$X_n \xrightarrow{\mathbb{P}} X$。
:::

::: proof
固定$\varepsilon > 0$，令$A_N = \bigcup_{n \ge N} \{|X_n - X| > \varepsilon\}$，即时刻$N$之后出现某个误差大于$\varepsilon$的事件。事件$A_N$递减。若$\omega$属于每个$A_N$，则对无穷多个$n$有$|X_n(\omega) - X(\omega)| > \varepsilon$，并且$X_n(\omega) \not\to X(\omega)$。于是$\bigcap_N A_N \subseteq \{X_n \not\to X\}$，而该事件的概率为0。由概率的上连续性（@thm:continuity-of-probability），$\mathbb{P}(A_N) \to \mathbb{P}(\bigcap_N A_N) = 0$。又因为$\{|X_N - X| > \varepsilon\} \subseteq A_N$，所以$\mathbb{P}(|X_N - X| > \varepsilon) \to 0$。
:::

::: lean prop:as-implies-probability
:::

::: proposition prop:lln-probability-implies-distribution (依概率收敛蕴含依分布收敛)
如果 $X_n \xrightarrow{\mathbb{P}} X$，那么 $X_n \xrightarrow{d} X$。
:::

::: proof
设$F_n$和$F$分别是分布函数，设$x$是$F$的连续点，并设$\varepsilon > 0$。若$X_n \le x$，则$X \le x + \varepsilon$或$|X_n - X| > \varepsilon$。于是
$$ F_n(x) \le F(x + \varepsilon) + \mathbb{P}(|X_n - X| > \varepsilon) . $$
同样地，如果$X \le x - \varepsilon$，则$X_n \le x$或$|X_n - X| > \varepsilon$，所以$F(x - \varepsilon) \le F_n(x) + \mathbb{P}(|X_n - X| > \varepsilon)$。设$n \to \infty$。大误差的概率趋于0，且
$$ F(x - \varepsilon) \le \liminf_n F_n(x) \le \limsup_n F_n(x) \le F(x + \varepsilon) . $$
现在令 $\varepsilon \to 0$。由于 $F$在 $x$处连续，两端都趋近于 $F(x)$，因此 $F_n(x) \to F(x)$。
:::

::: lean prop:lln-probability-implies-distribution
:::

逆命题不成立。@fig:lln-modes展示了这些蕴含关系，以及说明反向蕴含不成立的例子。

::: figure fig:lln-modes {fig=p1-modes-of-convergence width=0.9}
三种收敛的关系。实线箭头表示蕴含。带叉的箭头表示蕴含不成立，旁边是说明它不成立的例子。虚线箭头仅在标签所注的附加条件下成立，该条件由@lem:lln-fast-convergence证明。
:::

::: example ex:lln-typewriter (打字机例子：依概率收敛但不几乎必然收敛)
设$\Omega = [0, 1]$，其上取均匀概率。把$[0, 1]$先分成2段，再分成4段，再分成8段，依此类推，并按这个次序排列这些小区间：$[0, \frac12], [\frac12, 1], [0, \frac14], [\frac14, \frac12], \ldots$。令$X_n$为编号$n$的小区间的示性函数。@fig:lln-typewriter画出了开头的几个小区间。编号$n$的小区间的长度是$2^{-k}$，其中$2^k \le n + 1 < 2^{k+1}$。因此对每个$\varepsilon \in (0, 1)$都有$\mathbb{P}(X_n > \varepsilon) \le 2^{-k} \to 0$，且$X_n \xrightarrow{\mathbb{P}} 0$。

但每个$\omega \in [0, 1]$都落在每一轮分割的至少一个小区间里。因此对无穷多个$n$有$X_n(\omega) = 1$，而对无穷多个$n$有$X_n(\omega) = 0$，因为从第二轮起，每一轮都有不含$\omega$的小区间。序列$X_n(\omega)$对任何$\omega$都不收敛。小区间反复扫过整个区间，就像打字机的字头，每一轮都会碰到每个点。
:::

::: figure fig:lln-typewriter {fig=p1-typewriter width=1}
打字机序列。每一行对应一个$X_n$：深色条是满足$X_n = 1$的集合。这些条越来越短，所以$\mathbb{P}(X_n = 1) \to 0$。但每一轮都扫过整个$[0, 1]$，所以位于$\omega = 0.6$处的灰色竖线在每一轮都会与一条相交，而$X_n(0.6)$不收敛。
:::

::: example ex:lln-flip (依分布收敛但不依概率收敛)
设$X$以概率$\frac12$分别取值0或1，且对每个$n$令$X_n = 1 - X$。则$X_n$与$X$同分布，所以$F_n = F$且$X_n \xrightarrow{d} X$。但对每个样本点都有$|X_n - X| = 1$，所以$X_n$不依概率收敛于$X$。依分布收敛只看分布，不看样本点上的取值。
:::

从依概率收敛回到几乎必然收敛，有一种办法。如果出现大误差的概率趋于0的速度足够快，使得这些概率之和有限，那么收敛就是几乎必然的。这是证明强大数定律的工具。

::: lemma lem:lln-fast-convergence (依概率的快速收敛)
设$X, X_1, X_2, \ldots$是定义在同一概率空间上的随机变量。若$\sum_n \mathbb{P}(|X_n - X| > \varepsilon) < \infty$对每个$\varepsilon > 0$成立，则$X_n \to X$几乎必然成立。
:::

::: proof
固定$k \ge 1$，令$B_k$为$|X_n - X| > \frac1k$对无穷多个$n$成立的事件。由博雷尔-坎特利第一引理（@thm:borel-cantelli-first），$\mathbb{P}(B_k) = 0$。令$B = \bigcup_k B_k$。由并集界（@thm:union-bound），$\mathbb{P}(B) \le \sum_k \mathbb{P}(B_k) = 0$。若$\omega \notin B$，则对每个$k$，只有有限个$n$满足$|X_n(\omega) - X(\omega)| > \frac1k$。因此$X_n(\omega) \to X(\omega)$，而这在概率为0的事件之外成立。
:::

::: lean lem:lln-fast-convergence
:::

::: pitfall pit:lln-same-space (同一空间中的两个变量)
依概率收敛和几乎必然收敛比较的是同一概率空间上$X_n(\omega)$和$X(\omega)$的取值，因此所有随机变量都必须定义在同一个概率空间上。依分布收敛只比较分布函数。“$n$次抛掷中正面次数经标准化后，依分布收敛于正态变量”这句话有意义。“它依概率收敛于正态变量”则没有意义，除非指明是哪个正态变量，以及定义在哪个概率空间上。
:::

::: check chk:lln-modes
1. 设$X_n$在$[-\frac1n, \frac1n]$上服从均匀分布。$X_n$依概率收敛吗？收敛到什么极限？
2. 设随机变量 $X$ 的分布函数为 $X_n = X + \frac{1}{n}$。证明 $X_n \to X$ 几乎必然成立。
3. 在@ex:lln-typewriter中，找出前14个变量中所有满足$X_n(0.6) = 1$的$n$。
:::
