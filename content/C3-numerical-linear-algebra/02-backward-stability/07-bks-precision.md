---
title: 低精度与运行误差界
---

前几节的界限是先验的：它们在计算开始前就对所有数据成立。这些界限也是悲观的，至少相差$\sqrt n$倍，如@fig:bks-dot-error所示。本节介绍三种改进方法：结合计算结果来计算的界限、概率界限，以及谨慎使用低精度。

## 运行误差界限

C1 在计算多项式的过程中，同时得出了霍纳法的误差界限（@alg:flp-horner-running）。这一思路适用于任何由乘法和加法构成的算法。

::: definition def:bks-running-bound (运行误差界) {lean="none: a definition for the analysis of rounding errors, as in A2"}
算法的**运行误差界**，是算法在计算出结果的同时，根据计算过程中的中间值得出的、对该结果误差的界限。
:::

运行误差界使用模型的第二种形式@eq:bks-model，$\operatorname{fl}(x \operatorname{op} y) = (x \operatorname{op} y)/(1 + \eta)$。这样，每一步运算的误差就是计算结果（的程序可得知的数值）的$\eta$倍。

::: proposition prop:bks-running-dot (一个内积的运行上界) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
设$\hat{z}_i = \operatorname{fl}(x_i y_i)$，$\hat{s}_1 = \hat{z}_1$，且对$i = 2, \dots, n$有$\hat{s}_i = \operatorname{fl}(\hat{s}_{i - 1} + \hat{z}_i)$。则
$$ \lvert \hat{s}_n - x^{\mathsf T} y \rvert \le u \sum_{i = 1}^{n} \bigl( \lvert \hat{s}_i \rvert + \lvert \hat{z}_i \rvert \bigr) . $$ {#eq:bks-running-dot}
:::

::: proof
由模型的第二种形式，$\hat{z}_i (1 + \epsilon_i) = x_i y_i$和$\hat{s}_i (1 + \eta_i) = \hat{s}_{i - 1} + \hat{z}_i$，其中$\lvert \epsilon_i \rvert , \lvert \eta_i \rvert \le u$，$\eta_1 = 0$。于是$\hat{z}_i = x_i y_i - \epsilon_i \hat{z}_i$，$\hat{s}_i = \hat{s}_{i - 1} + \hat{z}_i - \eta_i \hat{s}_i$。把这些等式对$i = 1, \dots, n$相加，并利用$\hat{s}_0 = 0$：
$$ \hat{s}_n = \sum_{i = 1}^{n} x_i y_i - \sum_{i = 1}^{n} (\epsilon_i \hat{z}_i + \eta_i \hat{s}_i) . $$
三角不等式给出 @eq:bks-running-dot。
:::

程序在每一步都会累加$\lvert \hat{s}_i \rvert + \lvert \hat{z}_i \rvert$。这个和本身也是用浮点数计算的，其相对误差最多约为$\gamma_{2n}$；这对界限的影响可以忽略。

```go file=examples/C3/fpa/fpa.go region=running-dot
mu := 0.0
for i := range x {
    z := float64(x[i] * y[i]) // rounded, so no fused multiply-add
    s += z
    mu += math.Abs(s) + math.Abs(z)
}
return s, mu * Double.U()
```

测验`TestRunningDot`使用双精度的随机正态数据。当$n = 10^6$时，误差为$2.09 \cdot 10^{-11}$，运行误差界为$1.03 \cdot 10^{-7}$，而先验界限$\gamma_n \lvert x \rvert^{\mathsf T} \lvert y \rvert$为$7.07 \cdot 10^{-5}$。运行误差界要好约700倍，因为它能看出部分和一直很小。代价是每一步多做两次加法。

## 概率界限

比率$\sqrt n$和@fig:bks-dot-error的关系是有原因的。如果舍入误差$\delta_i$是均值为 0 的独立随机变量，那么它们的和会像$\sqrt n \, u$那样增长，就像随机游走一样。N. Higham 和 T. Mary 对此给出了严格的表述 [@highammary2019]。

::: proposition prop:bks-probabilistic (概率界限) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
设$\delta_1, \dots, \delta_n$是均值为 0、满足$\lvert \delta_i \rvert \le u$的独立随机变量，并设$\rho_i = \pm 1$。对每个$\lambda > 0$，
$$ \Bigl\lvert \prod_{i = 1}^{n} (1 + \delta_i)^{\rho_i} - 1 \Bigr\rvert \le \exp \Bigl( \lambda \sqrt n \, u + \frac{n u^2}{1 - u} \Bigr) - 1 = \lambda \sqrt n \, u + O(u^2) $$ {#eq:bks-probabilistic}
的概率至少为$1 - 2 \exp(-\lambda^2 (1 - u)^2/2)$。如果长度为$n$的内积的舍入误差满足这些假设，那么$\lvert \hat{s} - s \rvert \le (\lambda \sqrt n \, u + O(u^2)) \lvert x \rvert^{\mathsf T} \lvert y \rvert$的概率至少为$1 - 2n \exp(-\lambda^2 (1 - u)^2/2)$。
:::

证明时先取对数，把乘积变成有界独立项之和，再对这个和应用霍夫丁集中不等式 [@highammary2019]。取$\lambda = 10$时，失败的概率约为$4n \cdot 10^{-22}$，因此该界限在实践中成立，其中用$10 \sqrt n$代替$n$。当$n = 10^6$时，单精度下这正是$6 \cdot 10^{-2}$与$6 \cdot 10^{-4}$的差别。

这些假设并不总是成立。舍入到最接近的数是确定的函数，而不是随机的。@fig:bks-dot-error给出了一个例子：当数据为正时，部分和不断增大，其附近浮点数之间的间隔也随之增大，后几次加法的误差便带有相同的符号。此时，误差在$n = 10^6$时超过$\sqrt n \, u$。最坏情况$nu$也会发生，如下一例所示。

## 半精度及其陷阱

半精度的数值范围很小：其最大值是$65504$，所以$300^2 = 90000$会溢出。小于$6.1 \cdot 10^{-5}$的数是次正规数，会损失相对精度；小于$2^{-25} \approx 3 \cdot 10^{-8}$的数舍入为 0。半精度算法必须对数据缩放，以避免这两种情况。bfloat16 格式的范围与单精度相同，所以很少溢出，但只有约两位十进制有效数字。

舍入到最接近的数也可能使累加停止增长。半精度中，2048 到 4096 之间的数间隔为 2。所以$2048 + 1 = 2049$正好位于 2048 和 2050 之间，舍入到偶数得 2048。半精度下 4096 个 1 相加的结果停在 2048，bfloat16 下停在 256。这种现象称为停滞。相对误差分别为$1/2$和$15/16$，远超$\sqrt n \, u$。

## 随机舍入

**随机舍入**随机地把$x$向上或向下舍入。如果$x$位于该格式相邻的两个数$a < b$之间，则以概率$(x - a)/(b - a)$返回$b$，否则返回$a$。于是结果的期望值就是$x$本身。因此无论数据是什么，每次舍入误差的均值都为 0。

```go file=examples/C3/fpa/fpa.go region=stochastic
if x == 0 || math.IsInf(x, 0) || math.IsNaN(x) {
    return x
}
q := f.spacing(x)
lo := math.Floor(x / q)
p := x/q - lo // the probability of rounding up, in [0, 1)
r := lo * q
if rng.Float64() < p {
    r = (lo + 1) * q
}
if math.Abs(r) > f.Max() {
    return math.Copysign(math.Inf(1), x)
}
return r
```

使用随机舍入时，1 的累加不再停滞。和为 2048 时，下一次加法以概率$\frac12$舍入到 2050，平均每步增长 1。测试`TestSumOnes`在半精度下，对种子 1 到 5 得到的总和分别为 4152、4100、4042、4068 和 4048，均值为 4082。bfloat16 下总和的变化更大，从 3680 到 4256，因为该格式中 2048 到 4096 的间隔为 16。@fig:bks-stochastic给出了这些总和。

::: figure fig:bks-stochastic {fig=c3-bks-stochastic width=0.95}
$n$个1的和，从$n$到4096。四舍五入后，半精度表示在2048处停止，bfloat16表示在256处停止。在半精度中使用随机舍入时，该和会接近精确值$n$。
:::

随机舍入的误差按构造均值为 0，满足用$2u$代替$u$的模型（@exr:bks-stochastic-mean）。它们并不相互独立，但在给定先前的误差后，每个误差的均值都是 0。M. Connolly、N. Higham 和 T. Mary 用鞅方法证明，不需要对数据作任何假设，就能成立类似@prop:bks-probabilistic的界，其中用$2u$[@connollyhighammary2021]。因此，一些机器学习硬件提供了这种舍入方式。

## 混合精度

**混合精度**在一个算法中使用两种或更多格式：昂贵的部分用低精度，需要精度的部分用较高精度。两个半精度数相乘，其乘积至多有 22 位有效数字，因此在单精度下是精确的。许多处理器用半精度做乘法，用单精度把乘积相加。此时@prop:bks-dot-order成立，其中求和用单精度的$u$，半精度带来的误差只来自数据的存储。第三章的方案就属于这一类：它用低精度分解$A$，再用高精度计算迭代精化的残差。因子比较粗略，但精化能恢复高精度的准确度。

::: check chk:bks-precision
1. 用精确算术手工运行@prop:bks-running-dot的算法，输入$x = (1, 2, 3)$和$y = (1, 1, 1)$。以$u$为单位的运行误差界是多少？
2. 第一个不能在半精度中表示的整数是哪个？在一个有$p$位的格式中，1 的累加会停在哪里？
3. 对$x = 2049$在半精度下做随机舍入，得到 2048 或 2050。各自概率是多少？并验证期望为 2049。
:::
