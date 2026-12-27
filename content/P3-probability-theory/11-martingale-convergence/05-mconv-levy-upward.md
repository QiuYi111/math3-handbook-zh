---
title: Lévy 向上定理
---

设$U$在$[0, 1)$上均匀分布，设$\mathcal{D}_n$是由$2^n$个二进制区间$[j 2^{-n}, (j + 1) 2^{-n})$生成的σ-代数。这样，$\mathcal{D}_n$保留的是$U$的前$n$位二进制数字。对于可积的$f$，猜测$\mathbb{E}[f(U) \mid \mathcal{D}_n]$是$f$在包含$U$、长度为$2^{-n}$的二进制区间上的平均值。取$f(u) = u^2$和$U = 0.7$。Go函数`DyadicMean`给出这些平均值：

| $n$ | $0$ | $1$ | $2$ | $4$ | $8$ |
|---|---|---|---|---|---|
| $u^2$的平均值 | $0.333333$ | $0.583333$ | $0.395833$ | $0.516927$ | $0.491643$ |

他们趋近于 $f(0.7) = 0.49$。对于 $f = 1_{[0, 1/3)}$，在 $[0, \frac13)$ 内部的区间上平均值为 $1$，在 $[\frac13, 1)$ 内部的区间上平均值为 $0$。由于 $\frac13$ 不是二进制数，对每个大的 $n$，每个 $u \ne \frac13$ 都位于这些区间中的一个，因此平均值趋于 $f(u)$。@fig:mconv-levy-upward 同时展示了这两种效应。猜测构成一个闭合的鞅，而该定理说明了它的极限位置。

::: figure fig:mconv-levy-upward {fig=p3-mconv-levy-upward width=1.0 panels=2}
二进制平均值$f = 1_{[0, 1/3)}$。（a）$f$及其在$4$$16$$64$区间上的平均值。仅包含$\frac13$的区间其值介于$0$与$1$之间。（b）$\mathbb{E}[f(U) \mid \mathcal{D}_n]$对$n$在二十个均匀点$U$上的对比，这些点由numpy种子$4$生成。每条路径到达$0$或$1$后便停留在该状态。
:::

::: theorem thm:mconv-levy-upward (莱维上行定理)
设$X$可积，设$(\mathcal{F}_n)$为一个滤子，且$\mathcal{F}_\infty = \sigma\big(\bigcup_n \mathcal{F}_n\big)$。则
$$ \mathbb{E}[X \mid \mathcal{F}_n] \to \mathbb{E}[X \mid \mathcal{F}_\infty] \qquad \text{almost surely and in } L^1 . $$
:::

::: proof
写$X = X^+ - X^-$，并为每一部分证明该命题。所以设$X \ge 0$。鞅$X_n = \mathbb{E}[X \mid \mathcal{F}_n]$由$X$封闭，因此由@thm:mconv-ui它几乎必然且在$L^1$中收敛到极限$X_\infty$。每个$X_n$都是$\mathcal{F}_\infty$-可测的，所以$X_\infty$也是$\mathcal{F}_\infty$-可测的。固定$n$和$A \in \mathcal{F}_n$。如同在@thm:mconv-ui的证明中，$L^1$中的收敛性给出
$$ \mathbb{E}[X_\infty ; A] = \mathbb{E}[X_n ; A] = \mathbb{E}[X ; A] . $$
所以有限测度 $A \mapsto \mathbb{E}[X_\infty ; A]$ 和 $A \mapsto \mathbb{E}[X ; A]$ 在 $\bigcup_n \mathcal{F}_n$ 上一致。这个类包含 $\Omega$，且是一个 π-系统，因为 $\mathcal{F}_n$ 是递增的。由 π-λ 定理（N6，@thm:salg-pi-lambda），两个测度在 $\mathcal{F}_\infty$ 上一致。因此 $X_\infty = \mathbb{E}[X \mid \mathcal{F}_\infty]$。
:::

**莱维上界定理** 指的是递增的σ代数。@sec:mconv-backward讨论的是递减的σ代数。如果 $X$是 $\mathcal{F}_\infty$-可测的，极限就是 $X$本身：信息充分时，猜测会变得精确。

::: proposition prop:mconv-dyadic (二分平均值收敛)
设$f$在$[0, 1)$上可积，令$f_n(u)$为$f$在包含$u$且长度为$2^{-n}$的dyadic区间上的平均值。则对几乎每一个$u$有$f_n(u) \to f(u)$，且$\int_0^1 \lvert f_n - f \rvert \, du \to 0$。若$f \in L^2$，则也有$\int_0^1 (f_n - f)^2 \, du \to 0$。
:::

::: proof
在 $\big([0, 1), \text{Lebesgue}\big)$ 中，$U(u) = u$、$f_n = \mathbb{E}[f \mid \mathcal{D}_n]$。$[0, 1)$ 中的每个开区间是可数个二进制区间的并集，因此 $\sigma\big(\bigcup_n \mathcal{D}_n\big)$ 是 Borel σ-代数，$f$ 对其可测。@thm:mconv-levy-upward 证明了前两个结论。对于 $f \in L^2$，$(f_n)$ 在 $L^2$（@sec:mconv-ui）中有界，因此由 @prop:mconv-lp 可知其在 $L^2$ 中收敛，极限仍是 $f$。
:::

这是勒贝格微分定理的一个二进制形式（N6，@thm:ldiff-lebesgue-differentiation），它用所有围绕$u$的区间代替了二进制区间。它保持了第九章的承诺：第九章开头表格中的误差对每个$X \in L^2$都趋于$0$，不仅对$X(\omega) = \omega + \frac12 \sin(4\pi\omega)$如此。该定理并未涉及速度问题。该表格显示，对于一个光滑的$X$，从$k = 4$开始误差接近$1.3146 \cdot 2^{-k}$，而对于$f = 1_{[0, 1/3)}$，$L^1$误差最多为$2^{-n}$。

波利亚 urn 提供了第二个例子。设$\mathcal{F}_n$表示前$n$次抽取的结果。极限$M_\infty$是$\mathcal{F}_\infty$-可测的，因此@thm:mconv-levy-upward对每个有界可测函数$g$给出$\mathbb{E}[g(M_\infty) \mid \mathcal{F}_n] \to g(M_\infty)$。对于$g(x) = x$，这又是$M_n \to M_\infty$。对于指示函数$g$，它说明关于极限的事件的条件概率趋于$0$或$1$。下一节将延续这一思想。

::: check chk:mconv-levy-upward
1. 计算 $\mathbb{E}[U^2 \mid \mathcal{D}_1]$ 作为 $U$ 的函数，并在 $U = 0.7$ 处验证值 $0.583333$。
2. 对每个 $n$，令 $\mathcal{F}_n = \mathcal{F}_0$。那么 @thm:mconv-levy-upward 说明了什么？
3. 对哪些$f$，每个$n \ge N$都成立$f_n = f$？
:::
