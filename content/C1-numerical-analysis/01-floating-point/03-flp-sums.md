---
title: 和与积
---

在双精度下，把$1$与一千个$u = 2^{-53}$相加，从左到右。每个部分和$1 + u$都是平局，会舍入到$1$，所以每一项都丢失了，算出的和是$1$。换一种顺序，小项的和$1000u$是精确的，最后一次加法得到$1.000000000000111$，即最接近$1 + 1000u$的双精度数。顺序很重要；本节探究影响有多大。

## 递推求和

普通循环把各项逐个加到累加和中。这就是递归求和。

```go file=examples/C1/floating/floating.go region=sum-recursive
s := 0.0
for _, xi := range x {
    s += xi // one rounding error at each step
}
return s
```

设$s_k = x_1 + \dots + x_k$为精确的部分和，$\hat{s}_k$为计算得到的部分和，且$\hat{s}_1 = x_1$。由@eq:flp-model可知每一步都
$$ \hat{s}_k = (\hat{s}_{k - 1} + x_k)(1 + \delta_k) , \qquad \lvert \delta_k \rvert \le u , \quad k = 2, \dots, n . $$ {#eq:flp-sum-step}

::: theorem thm:flp-recursive-sum (递推求和的误差)
设$x_1, \dots, x_n$为带$nu < 1$的$F$中的数，并设$\hat{s}$为按标准模型从左到右计算所得的和。则
$$ \hat{s} = \sum_{i = 1}^{n} x_i (1 + \theta_i) , \qquad \lvert \theta_1 \rvert \le \gamma_{n - 1} , \quad \lvert \theta_i \rvert \le \gamma_{n - i + 1} \ (i \ge 2) , $$ {#eq:flp-sum-backward}
于是
$$ \lvert \hat{s} - s \rvert \le \gamma_{n - 1} \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-sum-forward}
:::

::: proof
展开@eq:flp-sum-step。项$x_1$在$\hat{s}_1$处出现，并在每一步$k = 2, \dots, n$乘以$1 + \delta_k$，因此共乘以$n - 1$次。带$i \ge 2$的项$x_i$在第$i$步出现，并对$k = i, \dots, n$各乘以$1 + \delta_k$，因此共乘以$n - i + 1$次。所以
$$ \hat{s} = x_1 \prod_{k = 2}^{n} (1 + \delta_k) + \sum_{i = 2}^{n} x_i \prod_{k = i}^{n} (1 + \delta_k) . $$
由@lem:nla-gamma可知，一个由$m$个这样的因子构成的乘积是$1 + \theta$与$\lvert \theta \rvert \le \gamma_m$的@eq:flp-sum-backward，从而得到$\hat{s} - s = \sum_i x_i \theta_i$。接着，每个$\lvert \theta_i \rvert \le \gamma_{n - 1}$因为$\gamma_m$随$m$增长而增长。三角不等式给出@eq:flp-sum-forward。
:::

::: lean thm:flp-recursive-sum
:::

所以计算出的和是各项精确和经过相对变化后的和，每项相对变化至多$\gamma_{n - 1} \approx (n - 1) u$，用@sec:flp-stability的话说，这是很小的反向误差。界@eq:flp-sum-forward是相对于$\sum \lvert x_i \rvert$而言的，不是相对于$\lvert s \rvert$。同号时二者相等；若发生抵消，相对误差可能很大。

第二种模型形式$\hat{s}_k (1 + \eta_k) = \hat{s}_{k - 1} + x_k$显示了顺序的影响。对$\hat{s}_k = \hat{s}_{k - 1} + x_k - \eta_k \hat{s}_k$关于$k = 2, \dots, n$求和：
$$ \lvert \hat{s} - s \rvert = \Bigl\lvert \sum_{k = 2}^{n} \eta_k \hat{s}_k \Bigr\rvert \le u \sum_{k = 2}^{n} \lvert \hat{s}_k \rvert . $$ {#eq:flp-sum-partial}
小的部分和会产生小的误差，因此同号项应按大小递增的顺序相加。

## 两两相加

在递归求和中，前几项会经过几乎$n$次舍入。成对求和将各项两两相加，然后将这些和再次两两相加，如同淘汰赛的轮次。

::: proposition prop:flp-pairwise (配对求和的误差) {lean="none: the proof is long: an induction on the two halves of the sum in the standard model of this library"}
设$n \le 2^{r}$，并设$\hat{s}$为$x_1, \dots, x_n$的和，其计算方式是把各项分成两半，每半以同样方式求和，再把两个结果相加。若$ru < 1$，则
$$ \hat{s} = \sum_{i = 1}^{n} x_i (1 + \theta_i) , \quad \lvert \theta_i \rvert \le \gamma_r , \qquad \lvert \hat{s} - s \rvert \le \gamma_{r} \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-pairwise}
:::

::: proof
对$r$作归纳，每个$x_i$在到达$\hat{s}$时最多乘$r$个$1 + \delta$因子。当$r = 0$时没有舍入。当$r \ge 1$时，每半至多有$2^{r - 1}$项，所以每项至多带$r - 1$个因子，最后一次相加再加一个。于是@lem:nla-gamma与三角不等式给出@eq:flp-pairwise。
:::

所以成对求和在加法次数$n - 1$不变的情况下，把$\gamma_{n - 1}$换成$\gamma_{\lceil \log_2 n \rceil}$。Go 函数从左到右以最多 8 项为一组相加，以减少函数调用。于是每项在组内至多经过 7 次舍入，在其上还有$\lceil \log_2 n \rceil - 3$次，所以界是$\gamma_{\lceil \log_2 n \rceil + 4}$。

```go file=examples/C1/floating/floating.go region=sum-pairwise
if len(x) <= 8 { // a short block: add from left to right
    s := 0.0
    for _, xi := range x {
        s += xi
    }
    return s
}
m := len(x) / 2
return SumPairwise(x[:m]) + SumPairwise(x[m:])
```

## 补偿求和

一个加法的舍入误差可以精确计算。W. Kahan 提出的算法利用了这一点 [@kahan1965]。

::: lemma lem:flp-two-sum (一个和的误差存在于系统中。) {lean="none: this library has no rounding to nearest in a binary system yet, and the standard model alone does not give the statement"}
设$a$和$b$是满足$\beta = 2$的系统$F$中的数，并设$\operatorname{fl}(a + b)$不溢出。则误差$e = a + b - \operatorname{fl}(a + b)$属于$F$，且$\lvert e \rvert \le \min(\lvert a \rvert, \lvert b \rvert)$。
:::

::: proof
设 $s = \operatorname{fl}(a + b)$。由于 $a$ 在 $F$、$\lvert e \rvert \le \lvert a + b - a \rvert = \lvert b \rvert$ 中，同样地，$\lvert e \rvert \le \lvert a \rvert$ 也在其中。设 $0 < \lvert b \rvert \le \lvert a \rvert$，设 $k$ 为 $b$ 的指数。那么 $a$、$b$ 和 $s$ 都是 $2^{k - p + 1}$ 的整数倍，因为间隙仅随指数增大，$e$ 也是如此。由 $\lvert e \rvert \le \lvert b \rvert < 2^{k + 1}$ 可得 $e = m 2^{k - p + 1}$ 与 $\lvert m \rvert < 2^{p}$，因此 $e$ 在 $F$ 中。
:::

Kahan 方法保留一个修正项$c$，即上次舍入丢失的那部分和，并从下一项中减去它。这称为**补偿求和**，也叫 Kahan 求和。

::: algorithm alg:flp-kahan (补偿求和)
1. $s \leftarrow 0$, $c \leftarrow 0$
2. 对于$i = 1, \dots, n$
3. | $y \leftarrow x_i - c$
4. | $t \leftarrow s + y$
5. | $c \leftarrow (t - s) - y$
6. | $s \leftarrow t$
7. 返回 $s$
:::

在精确运算中$c = 0$。在浮点运算中，$t - s$是$y$参与求和的部分，$(t - s) - y$是其丢失部分的相反数。

```go file=examples/C1/floating/floating.go region=sum-kahan
s, c := 0.0, 0.0 // the sum and the correction
for _, xi := range x {
    y := xi - c     // the term with the lost part of the last step
    t := s + y      // the new sum, rounded
    c = (t - s) - y // what the rounding added; minus the lost part
    s = t
}
return s
```

由 T. Dekker 的结果 [@knuth1997, 第 4.2.2 节; @muller2018, 第 4 章]，若$\lvert s \rvert \ge \lvert y \rvert$，则第 4、5 行精确给出$c = t - (s + y)$：第 4 行的误差由@lem:flp-two-sum知在$F$中。

::: theorem thm:flp-kahan (补偿求和的误差) {lean="none: this library has no rounding to nearest in a binary system yet, and the proof of the bound is long"}
设$\hat{s}$为在二进制运算中采用就近舍入、由@alg:flp-kahan计算$x_1, \dots, x_n$所得的和。则
$$ \lvert \hat{s} - s \rvert \le \bigl( 2u + O(nu^2) \bigr) \sum_{i = 1}^{n} \lvert x_i \rvert . $$ {#eq:flp-kahan}
:::

完整证明是一个漫长的分情况讨论 [@goldberg1991, 定理8；@higham2002, 第4.3节]。我们在主情形中证明一阶项，其中第5行是精确的。

::: proof
设$s_i$、$c_i$、$y_i$和$t_i = s_i$为第$i$步后的值，$s_0 = c_0 = 0$，并假设第 5 行是精确的，故$c_i = t_i - s_{i - 1} - y_i$。第 3 行给出$y_i = (x_i - c_{i - 1})(1 + \eta_i)$，其中$\lvert \eta_i \rvert \le u$。记$S_i = s_i - c_i$。则
$$ S_i = s_{i - 1} + y_i = S_{i - 1} + c_{i - 1} + (x_i - c_{i - 1})(1 + \eta_i) = S_{i - 1} + x_i + \eta_i (x_i - c_{i - 1}) . $$
对$i$求和，取$S_0 = 0$：$S_n = s + \sum_i \eta_i (x_i - c_{i - 1})$。答案是$\hat{s} = s_n = S_n + c_n$，所以
$$ \lvert \hat{s} - s \rvert \le \lvert c_n \rvert + u \sum_{i = 1}^{n} \lvert x_i \rvert + u \sum_{i = 1}^{n} \lvert c_{i - 1} \rvert . $$
每个$c_i$都是第4行的舍入误差，因此$\lvert c_i \rvert \le u \lvert s_i \rvert \le u (1 + O(nu)) \sum_k \lvert x_k \rvert$。这得到@eq:flp-kahan。
:::

只要$nu$小，常数$2u$就与$n$无关，代价是每项要用四次运算代替一次。在开篇的 Go 示例中，程序打印了递归求和、成对求和和补偿求和的结果：

```text
1 1.0000000000001106 1.000000000000111
```

@fig:flp-summation比较了三种方法在单精度随机项中的表现。

::: figure fig:flp-summation {fig=c1-flp-summation width=0.9}
$n$个取自$[0, 1]$的随机项之和在单精度下的相对误差，$u = 2^{-24}$，按十的幂为横轴。递归求和（点）大致按$\sqrt{n} \, u$增长，远低于其界$(n - 1) u$（上虚线）。成对求和保持在$u$附近。对每个$n$，补偿求和都处于$u$（下虚线）或更低。
:::

该界假设每次舍入误差都取最大值且同号。随机误差部分抵消，所以总和约按$\sqrt{n} \, u$增长 [@higham2002, 第 2.8 节]。这是经验法则，不是定理。

## 积与商

$n$个数按任意顺序相乘得$x_1 \cdots x_n (1 + \theta)$，其中$\lvert \theta \rvert \le \gamma_{n - 1}$，因为每次乘法或除法都增加一个$1 + \delta$因子（@exr:flp-product）。所以乘积与商的链式运算能保持小的相对误差。只有异号数相加才会失去它，这是下一节的主题。

::: pitfall pit:flp-reassociate
不要让编译器重排浮点求和。在精确运算中$(t - s) - y = 0$在@alg:flp-kahan中，使用这一性质的编译器会去掉修正项。Go 从不重排加法，但有些 C 编译器在开启快速算术选项时会重排。
:::

::: check chk:flp-sums
1. 求双精度下$n = 10^{6}$时@eq:flp-sum-forward的界。
2. $1, 2^{-60}, 2^{-60}, \ldots$应按什么顺序相加，为什么？
3. 在双精度下对$1, u, u$手工运行@alg:flp-kahan。每一步后$c$和$s$各是多少？
:::
