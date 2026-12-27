---
title: 部分着色引理
---

随机染色会一次性给每个点定好颜色，因而某些和会很大。贝克的想法是：每一步只给一部分点染色，同时让每个和都保持较小；剩下的点在后续步骤中再染。

::: definition def:dsc-partial-coloring (部分着色)
有限集$X$的**部分着色**是一个映射$y \colon X \to \{-1, 0, 1\}$。满足$y(j) \ne 0$的点$j$已被着色，满足$y(j) = 0$的点未被着色。对$S \subseteq X$，令$y(S) = \sum_{j \in S} y(j)$。
:::

::: lean def:dsc-partial-coloring
:::

染色是不含0的部分着色。两个染色$\chi_1$和$\chi_2$给出部分着色
$$ y = \frac{\chi_1 - \chi_2}{2} , \qquad y(S) = \frac{\chi_1(S) - \chi_2(S)}{2} . $$ {#eq:dsc-half-difference}
当$\chi_1$和$\chi_2$相同时，$y(j)$的取值是0；不相同处为$\chi_1(j)$。所以$y$恰好给$d_H(\chi_1, \chi_2)$个点着色，其中$d_H$是两个符号向量的汉明距离（@def:ms-hamming-distance）。如果对每个集合，$\chi_1(S)$和$\chi_2(S)$都很接近，那么每个$y(S)$都很小。如果$\chi_1$和$\chi_2$又相距较远，那么$y$就能给很多点着色。

## 盒子

设 $\Delta > 0$。对于一个染色 $\chi$ 和一个集合 $S_i$，令
$$ B_i(\chi) = \left\lfloor \frac{\chi(S_i)}{2 \Delta} + \frac{1}{2} \right\rfloor , $$ {#eq:dsc-box}
所以 $B_i(\chi) = k$ 当且仅当 $(2k - 1) \Delta \le \chi(S_i) < (2k + 1) \Delta$。向量 $B(\chi) = (B_1(\chi), \dots, B_m(\chi))$ 是 $\chi$ 的盒子。如果 $\chi_1$ 和 $\chi_2$ 在同一个盒子中，则 $\chi_1(S_i)$ 和 $\chi_2(S_i)$ 在一个长度为 $2 \Delta$ 且右端开的区间内。因此 $\lvert \chi_1(S_i) - \chi_2(S_i) \rvert < 2 \Delta$，部分着色 @eq:dsc-half-difference 对每个 $i$ 都有 $\lvert y(S_i) \rvert < \Delta$。@fig:dsc-boxes 展示了一个小系统的盒子。

::: figure fig:dsc-boxes {fig=d4-dsc-boxes width=1}
在点 1 到 10 上取 $S_1 = \{1, \dots, 6\}$和$S_2 = \{4, \dots, 10\}$。全部 1024 种染色各对应一个点$(\chi(S_1), \chi(S_2))$，每个圆点的面积与落在该点上的染色数成正比。$\Delta = 5/2$时，灰线把平面分成@eq:dsc-box，即边长为 5、中心在 5 的倍数处的正方形。中央正方形中有 460 种染色，是所有正方形中最多的。
:::

大多数染色的和都很小，所以少数几个盒子中就集中了大部分染色。我们需要一个包含足够多染色的盒子，使其中有两个染色相距很远。@fig:dsc-partial显示了@fig:dsc-boxes中央盒子中的两种染色。

::: figure fig:dsc-partial {fig=d4-dsc-partial width=1}
@fig:dsc-boxes的中心框里有两个染色$\chi_1$和$\chi_2$，都满足$\chi(S_1) = 0$和$\chi(S_2) = -1$。它们在 6 个点上不同。它们的半差$y = (\chi_1 - \chi_2)/2$是一个有 6 个染色点的部分染色，且$y(S_1) = y(S_2) = 0$。
:::

## 包含许多染色的盒子

下一个界利用各坐标取值的权重，找出一个包含许多染色的盒子。

::: proposition prop:dsc-box-count (包含许多染色的盒子) {lean="none: an entropy argument with pigeonhole over boxes; the proof is long"}
设$n \ge 1$，$m \ge 1$，$c > 0$。设$\chi$是$[n]$的均匀随机染色，$B_1, \dots, B_m$是只依赖于$\chi$的整数。对每个$i$，设$w_i \colon \mathbb{Z} \to [0, 1]$为一个函数，满足$\sum_{k \in \mathbb{Z}} w_i(k) \le 1$，并且对每个$\chi$都有$w_i(B_i) > 0$。若
$$ \sum_{i=1}^{m} \mathbb{E} \left[ \log_2 \frac{1}{w_i(B_i)} \right] \le \frac{c n}{2} , $$ {#eq:dsc-box-condition}
则某些$b \in \mathbb{Z}^m$对至少$2^{(1 - c) n - 1}$种着色具有$B = b$。
:::

::: proof
对于$b \in \mathbb{Z}^m$，令$W(b) = \prod_i w_i(b_i)$，并令$T$为具有$b$的$W(b) \ge 2^{-cn}$的集合。$W(b)$在所有$b$上的和为$\prod_i \sum_k w_i(k) \le 1$。每个$b \in T$至少向它增加$2^{-cn}$，因此$\lvert T \rvert \le 2^{cn}$。

设 $L = \log_2 (1/W(B)) = \sum_i \log_2 (1/w_i(B_i))$。则 $L \ge 0$，且由 @eq:dsc-box-condition得 $\mathbb{E}[L] \le cn/2$。盒子 $B$位于 $T$之外当且仅当 $L > cn$。马尔可夫不等式（@thm:markov-inequality）给出
$$ \mathbb{P}(B \notin T) \le \mathbb{P}(L \ge c n) \le \frac{c n / 2}{c n} = \frac{1}{2} . $$
所以$2^n$种染色中至少有$2^{n-1}$种的盒子落在$T$中。集合$T$非空，且至多有$2^{cn}$个元素。由鸽巢原理（@thm:pigeonhole-general），存在某个$b \in T$，它至少是$2^{n-1}/2^{cn}$种染色的盒子。
:::

## 二项式求和

如果两个染色的汉明距离小于$n/10$，它们就给出一个着色点数少于$n/10$的部分着色。所以我们必须数出给定染色附近的染色个数，而这些计数是二项式系数之和。

::: proposition prop:dsc-binomial-sum (二项式求和)
设$n \ge 1$和$0 < \alpha \le 1/2$，且设$h(\alpha) = -\alpha \log_2 \alpha - (1 - \alpha) \log_2 (1 - \alpha)$。则
$$ \sum_{0 \le i \le \alpha n} \binom{n}{i} \le 2^{h(\alpha) n} . $$
:::

::: proof
设 $x = \alpha/(1 - \alpha)$。则 $0 < x \le 1$，因此 $x^{i - \alpha n} \ge 1$ 对每个 $i \le \alpha n$ 成立。于是
$$ \sum_{0 \le i \le \alpha n} \binom{n}{i} \le \sum_{i=0}^{n} \binom{n}{i} x^{i - \alpha n} = x^{-\alpha n} (1 + x)^n . $$
这里 $1 + x = 1/(1 - \alpha)$ 且 $x^{-\alpha n} = \alpha^{-\alpha n} (1 - \alpha)^{\alpha n}$。所以右边是 $\alpha^{-\alpha n} (1 - \alpha)^{-(1 - \alpha) n} = 2^{h(\alpha) n}$。
:::

::: lean prop:dsc-binomial-sum
:::

数字$\sum_{i \le \alpha n} \binom{n}{i}$计算汉明立方体$\{-1, 1\}^n$中，与给定点距离不超过$\alpha n$的点的个数。当$\alpha = 1/10$时，得到$h(0.1) = 0.469$，保留三位小数。所以，与某个给定着色距离不超过$n/10$的着色少于$2^{0.469 n}$个。@fig:dsc-binomial比较了$h$与精确和。

::: figure fig:dsc-binomial {fig=d4-dsc-binomial width=1}
函数$f_n(\alpha) = \frac{1}{n} \log_2 \sum_{i \le \alpha n} \binom{n}{i}$的$n = 10$、$40$、$160$三种情形，关于$h(\alpha)$作图，其中$0 < \alpha \le 1/2$。每个$f_n$都是不超过$h$的阶梯函数，正如@prop:dsc-binomial-sum所述；当$n$增大时，它越来越接近$h$。在$\alpha = 0.1$处，这些值是$0.346$、$0.416$、$0.450$和$h(0.1) = 0.469$。
:::

## 引理

和$\chi(S_i)$的标准差是$\sqrt{\lvert S_i \rvert} \le \sqrt{n}$。我们取宽度为$2 \Delta$的盒子，其中$\Delta = \lambda \sqrt{n}$。当$\lambda$很大时，Hoeffding不等式使$B_i \ne 0$很少发生。

::: lemma lem:dsc-partial-general (部分着色引理) {lean="none: rests on prop:dsc-box-count"}
设$n \ge 1$和$m \ge 1$，设$\mathcal{S}$是定义在$X$个$n$点上的$m$个集合组成的系统，设$\lambda \ge 2$与
$$ m \, e^{-\lambda^2/2} \left( \frac{\lambda^2}{\ln 2} + 6 \right) \le \frac{n}{5} . $$ {#eq:dsc-partial-condition}
于是，$X$有一个部分着色$y$，至少有$n/10$个点被着色，并且对每个$i$都有$\lvert y(S_i) \rvert < \lambda \sqrt{n}$。
:::

::: proof
对于$n = 1$，取$y = 1$：每个$\lvert y(S_i) \rvert \le 1 < \lambda$。设$n \ge 2$和$\Delta = \lambda \sqrt{n}$，并由@eq:dsc-box定义盒子。设$\chi$为均匀随机着色，固定$i$和$k \ge 1$。若$S_i = \emptyset$，则$B_i = 0$。否则，由Hoeffding不等式，如同@thm:dsc-random的证明中，​​
$$ \mathbb{P}(B_i \ge k) = \mathbb{P} \bigl( \chi(S_i) \ge (2k - 1) \Delta \bigr) \le e^{-(2k-1)^2 \lambda^2/2} , $$ {#eq:dsc-box-tail}
并且$\mathbb{P}(B_i \le -k) \le \mathbb{P}(\chi(S_i) \le -(2k - 1) \Delta)$有相同的上界。

设 $u = 2 e^{-\lambda^2/2}$，因此 $u \le 2 e^{-2} < 0.271$。取 $k \ne 0$ 的权重为 $w(0) = 1 - u$ 和 $w(k) = u \, 2^{-\lvert k \rvert - 1}$。它们为正数，且其和为 $1 - u + 2u \sum_{k \ge 1} 2^{-k-1} = 1$。我们对 $\mathbb{E}[\log_2 (1/w(B_i))]$ 的三部分进行估计。

1. $B_i = 0$的值最多增加$\log_2 (1/(1 - u)) \le u/((1 - u) \ln 2) \le 1.98 u$，因为$\ln(1/(1 - u)) \le u/(1 - u)$。
2. 由@eq:dsc-box-tail（取$k = 1$），$\log_2 (1/w(k)) = \log_2 (2/u) + \lvert k \rvert$中的项$\log_2 (2/u)$最多增加$\log_2 (2/u) \, \mathbb{P}(B_i \ne 0) \le u \log_2 (2/u)$。
3. $\lvert k \rvert$项加上$\sum_{k \ge 1} \bigl( \mathbb{P}(B_i \ge k) + \mathbb{P}(B_i \le -k) \bigr)$。对于$k \ge 2$，我们有$(2k - 1)^2 - 1 = 4k(k - 1) \ge 8(k - 1)$，因此这个和的$k$项至多为$u e^{-4(k-1) \lambda^2} \le u e^{-16(k-1)}$。这个和至多为$u (1 + 2 e^{-16}) \le 1.000001 u$。

综合起来，结合$\log_2 (2/u) = \lambda^2/(2 \ln 2)$，
$$ \mathbb{E} \left[ \log_2 \frac{1}{w(B_i)} \right] \le u \left( \log_2 \frac{2}{u} + 3 \right) = e^{-\lambda^2/2} \left( \frac{\lambda^2}{\ln 2} + 6 \right) . $$
由@eq:dsc-partial-condition可知，$m$个集合的和至多为$n/5 = cn/2$，且具有$c = 2/5$。由@prop:dsc-box-count可知，某个盒子$b$至少包含$2^{0.6 n - 1}$种染色。

设$\chi_1$为本框中的一个着色。对于$n \ge 8$，我们有$0.6 n - 1 > 0.469 n$。因此，由@prop:dsc-binomial-sum与$\alpha = 1/10$，本框的着色数多于以$\chi_1$为中心、距离不超过$n/10$的所有着色组成的球的着色数。所以，本框中存在某个$\chi_2$，其具有$d_H(\chi_1, \chi_2) > n/10$。对于$2 \le n \le 7$，本框至少包含$2^{0.2} > 1$个着色，因此存在第二个着色$\chi_2$，且$d_H(\chi_1, \chi_2) \ge 1 > n/10$。在两种情况下，$y = (\chi_1 - \chi_2)/2$种颜色均覆盖了超过$n/10$个点，且对每个$i$，由@eq:dsc-box后的注记可知$\lvert y(S_i) \rvert < \Delta$成立。
:::

条件@eq:dsc-partial-condition要求$m e^{-\lambda^2/2}$是$n$的一个小倍数。因此当$m$远大于$n$时，数值$\lambda$的量级为$\sqrt{\ln(m/n)}$。对于$m \ge n$一个方便的选择，可得下个定理。

::: theorem thm:dsc-partial-coloring (部分着色) {lean="none: rests on lem:dsc-partial-general"}
设$m \ge n \ge 1$，再设$\mathcal{S}$是集合$X$（有$n$个点）上由$m$个集合组成的集合系统。那么$X$有一个部分染色$y$，至少有$n/10$个染色点，并且
$$ \lvert y(S_i) \rvert < 4 \sqrt{n \ln(2m/n)} \quad \text{for each } i . $$ {#eq:dsc-partial-bound}
:::

::: proof
设$x = 2m/n \ge 2$且 $\lambda = 4 \sqrt{\ln x}$。则$\lambda^2 = 16 \ln x \ge 16 \ln 2 > 11$，所以$\lambda > 3$。另外，$e^{-\lambda^2/2} = x^{-8}$且 $m = xn/2$。于是@eq:dsc-partial-condition的左边是
$$ \frac{n}{2} \, g(x) , \qquad g(x) = x^{-7} \left( 16 \log_2 x + 6 \right) . $$
$g$的导数是$x^{-8} (16/\ln 2 - 7 (16 \log_2 x + 6))$。当$x \ge 2$时，第二项至少为$154$，且$16/\ln 2 < 24$，所以$g$递减。因此$g(x) \le g(2) = 22/128 < 0.172$，左边小于$0.086 n \le n/5$。由@lem:dsc-partial-general得到$y$，其中$\lambda \sqrt{n} = 4 \sqrt{n \ln(2m/n)}$。
:::

对于$m = n$，上界@eq:dsc-partial-bound为$4 \sqrt{\ln 2} \sqrt{n} < 3.34 \sqrt{n}$。因此，只要$\sqrt{n}$的阶，就能为十分之一的点着色，而全随机着色的和为$\sqrt{n \ln n}$的阶。

## 将搜索实现为程序

对于较小的 $n$，我们可以使用所有 $2^n$ 种着色进行证明。

::: algorithm alg:dsc-partial-search (穷举部分着色)
1. 对$2^n$种着色$\chi$中的每一种，由@eq:dsc-box计算它的盒子$B(\chi)$
2. 取着色最多的一个盒子，并取其中的第一个着色$\chi_1$
3. 在这个盒子中取一个与$\chi_1$汉明距离最大的着色$\chi_2$
4. 返回 $y = (\chi_1 - \chi_2)/2$
:::

最大盒子所含的着色数至少和@prop:dsc-box-count的盒子一样多。所以在$n \ge 2$时，并在@lem:dsc-partial-general的假设下，该算法返回一个具有引理性质的部分着色。`examples/D4/discrepancy`中的函数`PartialSearch`按$n \le 20$的步骤执行。它把着色编码为一个整数：当点$j$的颜色是$+1$时，第$j$位为1。

```go file=examples/D4/discrepancy/discrepancy.go region=partial
for c := uint32(0); c < 1<<s.N; c++ {
    x := coloring(c, s.N)
    b := make([]byte, 0, 4*len(s.Sets))
    for _, set := range s.Sets {
        v := int32(math.Floor(float64(SetSum(set, x))/(2*delta) + 0.5))
        b = append(b, byte(v), byte(v>>8), byte(v>>16), byte(v>>24))
    }
    k := key(b)
    boxes[k] = append(boxes[k], c)
    if len(boxes[k]) > len(boxes[bigK]) {
        bigK = k
    }
}
box := boxes[bigK]
c1, c2 := box[0], box[0]
for _, c := range box {
    if dist(c, c1) > dist(c2, c1) {
        c2 = c
    }
}
```

测试取五个随机的系统，每个系统在16个点上有16个集合，分别取$\Delta = 4 \sqrt{16 \ln 2} = 13.3$、$\Delta = 3$和$\Delta = 1.5$。它检查$y$的各个分量在$\{-1, 0, 1\}$中，并且每个都满足$\lvert y(S_i) \rvert < \Delta$。对第一个$\Delta$，@thm:dsc-partial-coloring的条件成立，测试还检查$y$至少着2个点。

## 熵

取权重$w_i$等于$B_i$的分布律。那么@eq:dsc-box-condition的左边是信息论中各个$B_i$的熵之和，而$h(\alpha)$是有偏硬币的熵。该引理的通常证明使用熵，而@prop:dsc-box-count用马尔可夫不等式和计数代替它。

::: check chk:dsc-partial
1. 设$\chi_1 = (1, 1, -1, -1)$和$\chi_2 = (1, -1, 1, -1)$。求$y = (\chi_1 - \chi_2)/2$，即它着色的点数，以及$y(\{1, 2, 3\})$。
2. 在@fig:dsc-boxes中，哪一个盒子里包含一种具有$\chi(S_1) = 4$和$\chi(S_2) = -3$的着色？找出这样的着色。
3. 对于$n = 100$和$m = 1000$，计算界限@eq:dsc-partial-bound，并与@thm:dsc-random的界限进行比较。
:::
