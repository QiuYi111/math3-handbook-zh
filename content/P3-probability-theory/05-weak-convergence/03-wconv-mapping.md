---
title: 连续映射定理
---

若$X_n \Rightarrow X$且$h$连续，则$h(X_n) \Rightarrow h(X)$：对$f \in C_b$，函数$f \circ h$有界且连续，因此$\mathbb{E}[f(h(X_n))] \to \mathbb{E}[f(h(X))]$。这通常太弱。集合的示性函数和如$x \mapsto 1/x$的函数并非处处连续。本节的定理允许在极限不赋予质量的地方存在间断点。

## 标准化计数的平方

::: example ex:wconv-square (标准化计数的平方)
设$X_n$为标准化二项计数，其参数为$p = 0.3$，而$Z$为标准正态变量。则$X_n^2 \Rightarrow Z^2$，且$Z^2$服从自由度为一的卡方分布。该 Go 程序计算精确概率：

| $n$ | $10$ | $100$ | $1000$ | 极限 |
| --- | --- | --- | --- | --- |
| $\mathbb{P}(X_n^2 \le 1)$ | $0.7004$ | $0.6740$ | $0.6830$ | $0.6827$ |
| $\mathbb{P}(X_n^2 \le 3.8415)$ | $0.9244$ | $0.9372$ | $0.9509$ | $0.9500$ |

数字$3.8415 \approx 1.96^2$是卡方分布上尾概率为$0.05$的分位点。当$X_n^2 > 3.8415$时拒绝的检验，在$n$大时势接近$0.05$，而当$n = 10$时为$0.0756$。
:::

@fig:wconv-mapping将$X_n^2$的分布函数与卡方分布的分布函数进行比较，分别在$n = 10$和$n = 100$时。

::: figure fig:wconv-mapping {fig=p3-wconv-mapping width=1.0 panels=2}
标准化二项计数（参数$p = 0.3$）的$X_n^2$的分布函数（阶梯线），与自由度为1的卡方分布的分布函数（虚线）对比。(a) $n = 10$。(b) $n = 100$。图注给出最大的纵向间隙。
:::

## 定理

对度量空间之间的函数$h : S \to S'$，令$D_h$为$S$中$h$不连续的点所成的集合。由@exr:wconv-discontinuity-set可知，集合$D_h$是 Borel 集。**连续映射定理**允许$h$有间断点，只要极限法则给这些点分配质量$0$。

::: theorem thm:wconv-mapping (连续映射定理)
设$S$和$S'$为度量空间，且$h : S \to S'$为 Borel 函数。若$\mu_n \Rightarrow \mu$在$S$上且$\mu(D_h) = 0$，则$\mu_n \circ h^{-1} \Rightarrow \mu \circ h^{-1}$在$S'$上。用随机元素来说：若$X_n \Rightarrow X$且$\mathbb{P}(X \in D_h) = 0$，则$h(X_n) \Rightarrow h(X)$。
:::

::: proof
我们使用@thm:wconv-portmanteau的闭集形式。设$F \subseteq S'$为闭集。我们先证明
$$ \overline{h^{-1}(F)} \subseteq h^{-1}(F) \cup D_h . $$
设$x$在$h^{-1}(F)$的闭包中，并设$h$在$x$处连续。存在点$x_k \to x$满足$h(x_k) \in F$。则$h(x_k) \to h(x)$，又因$F$是闭集，故$h(x) \in F$。所以$x \in h^{-1}(F)$。

现在对闭集$\overline{h^{-1}(F)}$应用 Portmanteau 定理：
$$ \limsup_n \mu_n\big(h^{-1}(F)\big) \le \limsup_n \mu_n\big(\overline{h^{-1}(F)}\big) \le \mu\big(\overline{h^{-1}(F)}\big) \le \mu\big(h^{-1}(F)\big) + \mu(D_h) = \mu\big(h^{-1}(F)\big) . $$
这是关于法则$\mu_n \circ h^{-1}$和$\mu \circ h^{-1}$的闭集形式。
:::

通过 Skorokhod 的表示法可得第二个证明@sec:wconv-skorokhod。概率分布$\mu_n$可能赋予$D_h$质量。只有极限$\mu$必须将其质量$0$赋予该处。

::: example ex:wconv-sign (标准化计数的符号)
令$h(x) = 1$对$x > 0$，且$h(x) = 0$对$x \le 0$。则$D_h = \{0\}$，且正常律赋予其质量$0$。所以$h(X_n) \Rightarrow h(Z)$，即$\mathbb{P}(X_n > 0) \to \frac12$。对于$p = 0.3$，Go程序给出$\mathbb{P}(X_n \le 0) = 0.6080$，$0.5491$和$0.5156$分别对应$n = 20$、$100$和$1000$。对于这些$n$，数$np$是整数，因此$X_n$在$0$处有一个原子，这是$D_h$的一个点。该原子的质量为阶$1/\sqrt{n}$，不会造成影响。

条件$\mu(D_h) = 0$不能去掉。设$X_n = 1/n$和$X = 0$。则$X_n \Rightarrow X$，但$h(X_n) = 1$且$h(X) = 0$。
:::

::: example ex:wconv-quotient (两个坐标的函数)
设$(X_n, Y_n) \Rightarrow (X, Y)$在$\mathbb{R}^2$中。则$X_n + Y_n \Rightarrow X + Y$和$X_n Y_n \Rightarrow XY$，因为和与积在$\mathbb{R}^2$上连续。若$\mathbb{P}(Y = 0) = 0$，则也有$X_n / Y_n \Rightarrow X / Y$，无论$x/0$取何值：商在直线$\{y = 0\}$外连续，而该直线的质量为$0$。注意需要联合收敛。$Y_n$趋于常数时，由@sec:wconv-slutsky可得这一性质。
:::

::: pitfall pit:wconv-marginals (坐标收敛并非联合收敛)
设$X_n = Z$和$Y_n = (-1)^n Z$，其中$Z$是一个标准正态变量。则$X_n \Rightarrow Z$和$Y_n \Rightarrow Z$，因为$-Z$的分布与$Z$相同。但$X_n + Y_n$当$n$为偶数时是$2Z$，当$n$为奇数时是$0$，所以它不依分布收敛。连续映射定理要求随机元素对$(X_n, Y_n)$在$\mathbb{R}^2$中收敛。
:::

::: check chk:wconv-mapping
1. 设$X_n \Rightarrow Z$，其中$Z$为标准正态变量。$1/X_n$是否依分布收敛？收敛到什么？
2. 设 $X_n \Rightarrow X$，其中 $X$在 $\{0, 1\}$上均匀分布。$\lfloor X_n \rfloor \Rightarrow \lfloor X \rfloor$能否由 @thm:wconv-mapping推出？
3. 设 $X_n \Rightarrow Z$。证明 $\max(X_n, 0) \Rightarrow \max(Z, 0)$。
:::
