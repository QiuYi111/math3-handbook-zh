---
title: 随机变量与期望值
---

许多关于试验的问题都要求给出一个数：两枚骰子的点数和、抛十次硬币中正面的次数、排序程序进行比较的次数。随机变量就是这样的数，期望值则是它按概率加权的平均值。

## 随机变量

::: definition def:random-variable-finite (随机变量)
一个有限概率空间上的**随机变量**$\Omega$是函数$X \colon \Omega \to \mathbb{R}$。
:::

::: lean def:random-variable-finite
:::

随机变量本身没有随机性；随机性在于结果的选择。对于一个值$x$，我们用$\{X = x\}$表示事件$\{\omega \in \Omega : X(\omega) = x\}$，用$\mathbb{P}(X = x)$表示它的概率。把$X$的各个值与这些概率列在一起，就是$X$的分布。两枚骰子的和$S$是36个结果上的随机变量，其中$\mathbb{P}(S = 7) = 6/36$，$\mathbb{P}(S = 12) = 1/36$。

::: definition def:indicator-variable (指示变量)
事件$A$的**示性变量**是随机变量$\chi_A$，当$\omega \in A$时$\chi_A(\omega) = 1$，当$\omega \notin A$时$\chi_A(\omega) = 0$。
:::

::: lean def:indicator-variable
:::

这是第一章集合$A$在$\Omega$上的指示函数。指示函数能把计数变成求和。如果$X$统计事件$A_1, \dots, A_n$中有多少个发生，那么$X = \chi_{A_1} + \dots + \chi_{A_n}$，因为对每个结果，右边的和都会为每个包含它的集合加1，如@fig:indicator-sum所示。

::: figure fig:indicator-sum {fig=d1-indicator-sum width=0.9}
抛十次硬币的一种结果，以及事件$A_i$“第$i$次出现正面”的指示变量$\chi_{A_i}$。正面的次数（这里是6）就是这十个指示变量之和。在每种结果下这个等式都成立，所以它对随机变量也成立。
:::

## 期望

::: definition def:expectation-finite (期望)
在有限概率空间上，随机变量$X$的**期望值**（也称均值）是
$$ \mathbb{E}[X] = \sum_{\omega \in \Omega} p(\omega) \, X(\omega) . $$
:::

::: lean def:expectation-finite
:::

这个和式中每个结果对应一项。如果把结果按$X$的值分组，就得到按取值求的和。

::: proposition prop:dp-expectation-values (按取值求期望)
$$ \mathbb{E}[X] = \sum_{x} x \, \mathbb{P}(X = x) , $$ {#eq:dp-mean-values}
其中$x$取遍$X$的所有值。
:::

::: proof
不同的值$x$对应的各个事件$\{X = x\}$两两不相交，它们的并集是$\Omega$。所以对$\Omega$的求和可以拆成对这些事件的求和。在$\{X = x\}$上，项$p(\omega) X(\omega)$等于$p(\omega) \, x$，而$p(\omega)$在这个事件上的和是$\mathbb{P}(X = x)$。
:::

::: lean prop:dp-expectation-values
:::

对一枚均匀骰子，@eq:dp-mean-values给出$\mathbb{E}[X] = (1 + 2 + \dots + 6)/6 = 7/2$。期望值不一定是$X$的某个取值；它是分布的质心，在点$x$处放着质量（权重）$\mathbb{P}(X = x)$。对于指示变量，$\mathbb{E}[\chi_A] = 1 \cdot \mathbb{P}(A) + 0 \cdot \mathbb{P}(A^c) = \mathbb{P}(A)$。

## 线性

关于期望值最有用的事实，对随机变量完全不需要加任何条件。

::: theorem thm:linearity-expectation-finite (期望的线性性质)
对于同一有限概率空间上的随机变量$X$和$Y$，以及实数$a$和$b$，
$$ \mathbb{E}[aX + bY] = a \, \mathbb{E}[X] + b \, \mathbb{E}[Y] . $$
特别地，$\mathbb{E}[X_1 + \dots + X_n] = \mathbb{E}[X_1] + \dots + \mathbb{E}[X_n]$。
:::

::: proof
由@def:expectation-finite，得$\mathbb{E}[aX + bY] = \sum_\omega p(\omega) \bigl(a X(\omega) + b Y(\omega)\bigr)$。将和拆分为两个和，并将$a$与$b$提出。第二个结论通过关于$n$的归纳法得出。
:::

::: lean thm:linearity-expectation-finite
:::

证明只有两行，但定理很强，因为$X$和$Y$可以以任何方式相互依赖。结合指示变量，它可以在不依赖分布的情况下计算期望：如果$X$统计了发生的事件$A_1, \dots, A_n$的个数，那么
$$ \mathbb{E}[X] = \mathbb{P}(A_1) + \dots + \mathbb{P}(A_n) . $$ {#eq:dp-count-mean}

::: example ex:dp-empty-boxes (空盒子)
将 $n$ 个球随机投入 $n$ 个盒子，每个球独立地等概率地投入一个盒子。平均有多少个盒子为空？盒子 $i$ 为空当所有 $n$ 个球都未落入它时发生，其概率为 $(1 - 1/n)^n$。由 @eq:dp-count-mean 可得空盒子的期望数量为 $n (1 - 1/n)^n$。对于 $n = 100$ 情况，该值约为 $36.6$，接近于 $n/e$。空盒子数量的分布较为复杂，但我们从未需要它。
:::

两个骰子点数之和的期望值为$7/2 + 7/2 = 7$，进行$n$次试验，每次成功的概率为$q$，则平均有$nq$次成功，这等于$n$个指示变量之和，每个指示变量的期望值为$q$。

## 独立随机变量

::: definition def:dp-independent-variables (独立随机变量)
同一个样本空间上的随机变量$X$和$Y$相互独立，当且仅当对$X$的所有取值$x$和$Y$的所有取值$y$，都有$\mathbb{P}(X = x, Y = y) = \mathbb{P}(X = x) \, \mathbb{P}(Y = y)$。
:::

::: lean def:dp-independent-variables
:::

这里$\mathbb{P}(X = x, Y = y)$是事件$\{X = x\} \cap \{Y = y\}$的概率。由@prop:dp-product-independent可知，两枚骰子是独立的随机变量。线性性质对所有随机变量成立；下面的乘积法则需要独立性。

::: proposition prop:dp-product-mean (乘积的平均值)
如果$X$和$Y$相互独立，那么$\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$。
:::

::: proof
按$(X, Y)$的取值对结果分组，如同证明@prop:dp-expectation-values那样：$\mathbb{E}[XY] = \sum_{x, y} x y \, \mathbb{P}(X = x, Y = y)$。由独立性可知，双重求和为$\sum_x x \, \mathbb{P}(X = x) \cdot \sum_y y \, \mathbb{P}(Y = y)$。
:::

::: lean prop:dp-product-mean
:::

对于$X = Y = \chi_A$且$0 < \mathbb{P}(A) < 1$的情况，该规则不成立：$\mathbb{E}[\chi_A \chi_A] = \mathbb{P}(A)$，但$\mathbb{E}[\chi_A]^2 = \mathbb{P}(A)^2$。

## 通过模拟进行估计

计算机可以用随机数生成器把同一个实验重复很多次。事件发生的次数占总次数的比例，可以用来估计该事件的概率；随机变量取值的平均数，可以用来估计它的期望。

::: algorithm alg:simulate-finite (通过模拟来估计概率)
输入：一个报告事件$A$是否发生的实验，以及运行次数$T$。

1. $h \gets 0$
2. $t$从1到$T$执行下列步骤：
3. $\quad$用新的随机数运行一次实验
4. $\quad$如果$A$发生，那么$h \gets h + 1$
5. 返回$h / T$
:::

::: lean alg:simulate-finite
:::

返回值是$T$个指示变量在多次运行中的平均值，这些指示变量表示$A$是否发生。因此，由线性性质可知，它的期望值是$\mathbb{P}(A)$。第5节表明，其误差的量级为$1/\sqrt{T}$。Go 版本把实验作为一个函数，并使用带种子的随机数生成器。因此，用同一个种子运行，会得到相同的估计值。

```go file=examples/D1/simulate/simulate.go region=estimate
hits := 0
for t := 0; t < trials; t++ {
    if event(r) { // one run of the experiment
        hits++
    }
}
return float64(hits) / float64(trials)
```

::: check chk:dp-expectation
1. 一个随机变量以概率$1/4, 1/2, 1/4$分别取$0, 1, 2$。求它的期望。
2. 十个人每人掷一枚均匀的骰子。掷出6点的人数的期望是多少？
3. 设$X$为一枚均匀骰子的点数。计算$\mathbb{E}[X^2]$，并将它与$\mathbb{E}[X]^2$比较。
:::
