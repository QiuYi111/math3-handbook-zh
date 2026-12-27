---
title: Paley-Zygmund 不等式
---

当$\operatorname{Var} X \ge (\mathbb{E} X)^2$时，@thm:smm-second-moment给出的界什么也说明不了，因为许多计数的均值都是常数阶。更精确的界以$\mathbb{E}[X^2]$为分母。

## 不等式

::: theorem thm:smm-paley-zygmund (帕莱和齐木诺德)
设随机变量$X \ge 0$满足$0 < \mathbb{E}[X^2] < \infty$，并设$0 \le \theta < 1$。则
$$ \mathbb{P}(X > \theta \, \mathbb{E} X) \ge (1 - \theta)^2 \, \frac{(\mathbb{E} X)^2}{\mathbb{E}[X^2]} . $$ {#eq:smm-paley-zygmund}
:::

::: proof
均值$\mathbb{E} X$是有限的，因为$X \le 1 + X^2$。设$B$为事件$\{X > \theta \, \mathbb{E} X\}$。把$X = X \mathbf{1}_{B^c} + X \mathbf{1}_B$拆成两部分。在补集$B^c$上，有$X \le \theta \, \mathbb{E} X$，所以$\mathbb{E}[X \mathbf{1}_{B^c}] \le \theta \, \mathbb{E} X$。对$X$和$\mathbf{1}_B$应用柯西-施瓦茨不等式（@thm:cauchy-schwarz-expectation），得到
$$ \mathbb{E}[X \mathbf{1}_B] \le \sqrt{\mathbb{E}[X^2] \, \mathbb{E}[\mathbf{1}_B^2]} = \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(B)} . $$
将两个界相加得到$(1 - \theta) \, \mathbb{E} X \le \sqrt{\mathbb{E}[X^2] \, \mathbb{P}(B)}$。两边都非负。两边平方后再除以$\mathbb{E}[X^2] > 0$，就得到@eq:smm-paley-zygmund。
:::

::: lean thm:smm-paley-zygmund
:::

结果是 **Paley-Zygmund 不等式** [@paleyzygmund1932]。结合 $\theta = 0$可知
$$ \mathbb{P}(X > 0) \ge \frac{(\mathbb{E} X)^2}{\mathbb{E}[X^2]} , \qquad \text{so} \qquad \mathbb{P}(X = 0) \le \frac{\operatorname{Var} X}{\mathbb{E}[X^2]} . $$ {#eq:smm-pz-zero}
由于$\mathbb{E}[X^2] \ge (\mathbb{E} X)^2$，这个界总是不比@eq:smm-second-moment差，并且小于 1。对$G(100, p)$中$K_4$的各个副本，它是@fig:smm-chebyshev中的下方曲线；在$c = 2$处，它给出$0.371$，而不是$0.589$。

## 置换的不动点

一个排列$\sigma$在$[n]$中有一个不动点$i$当且仅当$\sigma(i) = i$。没有不动点的排列称为错排（@def:derangement）。设$\sigma$在所有$n!$个排列中均匀分布，设$F$为其不动点的个数。

::: proposition prop:smm-fixed-points (不动点) {lean="none: random permutations as a probability space and their moments; the proof is long"}
设$n \ge 2$。则$\mathbb{E} F = 1$、$\mathbb{E}[F^2] = 2$和$\operatorname{Var} F = 1$成立。@thm:smm-second-moment给出$\mathbb{P}(F = 0)$的上界为 1，而@thm:smm-paley-zygmund给出
$$ \mathbb{P}(F > \theta) \ge \frac{(1 - \theta)^2}{2} \quad \text{for } 0 \le \theta < 1 , \qquad \text{so} \quad \mathbb{P}(F \ge 1) \ge \frac{1}{2} . $$
:::

::: proof
设事件$A_i$为$\sigma(i) = i$。固定了$i$的排列就是其余$n - 1$个点的排列，因此$\mathbb{P}(A_i) = (n - 1)!/n! = 1/n$。同理，当$i \ne j$时$\mathbb{P}(A_i \cap A_j) = (n - 2)!/n! = 1/(n(n - 1))$。所以$\mathbb{E} F = n \cdot (1/n) = 1$。展开$F^2 = \sum_i \sum_j \mathbf{1}_{A_i} \mathbf{1}_{A_j}$。满足$i = j$的$n$项，每项的平均值为$1/n$；满足$i \ne j$的$n(n - 1)$项，每项的平均值为$1/(n(n - 1))$。因此$\mathbb{E}[F^2] = 1 + 1 = 2$，且$\operatorname{Var} F = 2 - 1 = 1 = (\mathbb{E} F)^2$。所以由@eq:smm-second-moment得到$\mathbb{P}(F = 0) \le 1$。取$\mathbb{E} F = 1$和$\mathbb{E}[F^2] = 2$，则由@eq:smm-paley-zygmund得到所要的界。当$\theta = 0$时，事件$F > 0$就是事件$F \ge 1$。
:::

真值为$\mathbb{P}(F \ge 1) = 1 - D_n / n!$，其中$D_n$是错排的个数（@thm:derangement-count）。它趋于$1 - 1/e \approx 0.632$（@prop:ie-derangement-limit）。所以界$1/2$只相差一个很小的因子。

@fig:smm-paley画出了$F$在$n = 10$时的界，以及$X$在二项分布$B(20, 1/2)$时的界。在那里$\mathbb{E} X = 10$，$\mathbb{E}[X^2] = \operatorname{Var} X + 100 = 105$。界$(1 - \theta)^2 \cdot 100/105$在$\theta = 0$附近接近真值，并当$\theta \to 1$时降至 0。真值只降到$\mathbb{P}(X \ge 10) \approx 0.588$。

::: figure fig:smm-paley {fig=d4-smm-paley width=1}
Paley-Zygmund 界（虚线）与真实概率$\mathbb{P}(X > \theta \, \mathbb{E} X)$（实线）的对比，其中$0 \le \theta < 1$。（a）10个点的随机排列的不动点数$F$：对每个$\theta$，真值都是$\mathbb{P}(F \ge 1) = 0.632$，而该界为$(1 - \theta)^2/2$。（b）服从二项分布$B(20, 1/2)$的变量$X$：真值从 1 逐级降到$0.588$，而该界为$(1 - \theta)^2 \cdot 100/105$。
:::

::: check chk:smm-paley
1. 一个变量$X \ge 0$具有$\mathbb{E} X = 3$和$\mathbb{E}[X^2] = 18$。比较@eq:smm-second-moment和@eq:smm-pz-zero在$\mathbb{P}(X = 0)$上的界限。
2. 证明@thm:smm-paley-zygmund的过程中，哪一步使用了$X \ge 0$？
3. 在@prop:smm-fixed-points中，为什么$A_1$和$A_2$不独立？
:::
