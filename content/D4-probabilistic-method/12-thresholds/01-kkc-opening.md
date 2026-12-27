---
title: 一个性质出现在哪里
---

第四章找到了若干图性质的阈值：三角形出现在$p = 1/n$附近，连通性出现在$p = \ln n / n$附近。每项证明都利用了该性质的结构。本章提出一个一般性问题：对于一个递增性质，其阈值与计数平均值给出的最简单上界之间最多相差多远？2022年得出的答案是，对所有递增性质而言，这种差距至多是一个对数因子。

## 有限集合的上集

设$X$是一个包含$N \ge 1$个点的有限集合，且设$0 \le p \le 1$。设$X_p$是$X$的一个随机子集，其中每个点被选中的概率为$p$，且相互独立。其分布是第8章（@eq:corr-product）中的乘积测度$\mu_p$，其中所有$p_i = p$：一个集合$S \subseteq X$具有$\mu_p(S) = p^{|S|} (1 - p)^{N - |S|}$。对于$X$的子集族$\mathcal{F}$，我们记作$\mu_p(\mathcal{F}) = \mathbb{P}(X_p \in \mathcal{F})$。

本章中，族是一个上集（@def:corr-up-set）：只要包含$\mathcal{F}$的某个成员，就属于该族。若上集不空且不包含空集，就称它是*非平凡的*。因为包含$\emptyset$的上集包含所有集合，所以非平凡上集既不是空集，也不是整个$\mathcal{P}(X)$。它的*极小元素*是不包含其他成员的成员。每个成员都包含一个极小元素，所以该上集就是所有包含某个极小元素的集合构成的族。用$\mathcal{H}$表示极小元素构成的族，并记
$$ \ell(\mathcal{F}) = \max \{ |S| : S \in \mathcal{H} \} $$ {#eq:kkc-ell}
为一个极小元素的最大大小。非平凡上集有$\ell(\mathcal{F}) \ge 1$。

图性质就是这种上集。取$X$为$[n]$的全部$\binom{n}{2}$个二元子集组成的集合，这样$X_p$就是$G(n, p)$（@def:gnp-model）的边集。当$n$为偶数时，有完美匹配的图构成上集。它的极小元素是$K_n$的$(n - 1)(n - 3) \cdots 1$个完美匹配，每个有$n/2$条边，因此$\ell = n/2$。对于哈密顿圈，极小元素是$(n-1)!/2$个圈，且$\ell = n$。本章开头的问题出现在由$[n]$的全部$\binom{n}{3}$个三元子集构成的集合$X$上，其中$\ell = n/3$。

## 临界概率

概率$\mu_p(\mathcal{F})$是$p$的多项式。若$a_k$是大小为$k$的成员个数，则
$$ \mu_p(\mathcal{F}) = \sum_{k=0}^{N} a_k \, p^k (1 - p)^{N - k} . $$ {#eq:kkc-mu-poly}
对于非平凡上集，它在$p = 0$处取值为$0$，在$p = 1$处取值为$1$。它还是严格递增的。证明用到了@prop:gnp-monotone-coupling中的耦合。独立地给每个点$x$赋一个$[0, 1]$上的均匀随机数$U_x$，并令$X_p = \{ x : U_x \le p \}$。对$p < p'$，有$X_p \subseteq X_{p'}$，因此$X_p \in \mathcal{F}$蕴含$X_{p'} \in \mathcal{F}$。此外，固定一个极小元$S$。以正概率，每个$U_x$都大于$p$，且满足$x \in S$的$U_x$至多有$p'$个。于是$X_p = \emptyset$不属于$\mathcal{F}$，但$X_{p'} \supseteq S$属于，所以$\mu_p(\mathcal{F}) < \mu_{p'}(\mathcal{F})$。从$0$到$1$的连续严格递增函数只在一点取到值$1/2$。

::: definition def:kkc-critical (临界概率)
设$\mathcal{F}$是有限集$X$的非平凡上集。**临界概率**$p_c(\mathcal{F})$是唯一的$p \in (0, 1)$，满足$\mu_p(\mathcal{F}) = 1/2$。
:::

::: lean def:kkc-critical
:::

值$1/2$只是一种约定。Bollobás–Thomason 定理（@thm:gnp-bollobas-thomason）对任意上集都成立，证明相同：当$p \le p_c/\omega$时$\mu_p(\mathcal{F}) \le (\ln 2)/k$，当$\omega p_c \le p \le 1$时$\mu_p(\mathcal{F}) \ge 1 - 2^{-k}$，其中$k = \lfloor \omega \rfloor$。因此，对一列非平凡上集，例如每个$n$对应的递增图性质，临界概率是@def:gnp-threshold意义下的阈值函数。要找出性质在何处出现，精确到常数因子，就是要估计$p_c$，精确到常数因子。

::: example ex:kkc-three-families (三个小上集)
设$\mathcal{F}_1$为$\{1, 2, 3, 4\}$中包含$\{1, 2\}$的子集族，$\mathcal{F}_2$为与$\{1, 2, 3\}$相交的子集族。设$\mathcal{F}_3$为$K_4$的边集中含完美匹配的集合构成的族。$K_4$的三个完美匹配作为边集互不相交，所以“匹配存在”的事件相互独立。则
$$ \mu_p(\mathcal{F}_1) = p^2 , \qquad \mu_p(\mathcal{F}_2) = 1 - (1 - p)^3 , \qquad \mu_p(\mathcal{F}_3) = 1 - (1 - p^2)^3 . $$
解$\mu_p = 1/2$得$p_c(\mathcal{F}_1) = 1/\sqrt{2} \approx 0.7071$、$p_c(\mathcal{F}_2) = 1 - 2^{-1/3} \approx 0.2063$和$p_c(\mathcal{F}_3) = \sqrt{1 - 2^{-1/3}} \approx 0.4542$。这里$\ell(\mathcal{F}_1) = 2$、$\ell(\mathcal{F}_2) = 1$和$\ell(\mathcal{F}_3) = 2$。@fig:kkc-mu-p画出了这三条曲线。
:::

::: figure fig:kkc-mu-p {fig=d4-kkc-mu-p width=1}
三个上集@ex:kkc-three-families的概率$\mu_p(\mathcal{F})$关于$p$的曲线。每个圆点标出临界概率，即曲线穿过$1/2$的位置：$\mathcal{F}_2$为$0.2063$，$\mathcal{F}_3$为$0.4542$，$\mathcal{F}_1$为$0.7071$。
:::

## 计算$\mu_p$和$p_c$

对于较小的地面集，程序可以精确求出多项式@eq:kkc-mu-poly。它把上集存成一个$2^N$位的数组，索引是$X = \{0, \dots, N - 1\}$的子集，用二进制数表示。

::: algorithm alg:kkc-mu-p (由极小元求多项式$\mu_p(\mathcal{F})$)
1. 在数组`up`中标记极小元，该数组有$2^N$位
2. 对每个点$i = 0, \dots, N - 1$，以及每个含$i$的集合$S$：若$S \setminus \{i\}$已被标记，就标记$S$
3. 数出每个大小$k$的被标记集合的个数；由此得到$a_0, \dots, a_N$
4. 返回和$\sum_k a_k \, p^k (1 - p)^{N - k}$
:::

处理完点$i$后，集合$S$被标记，当且仅当它包含某个满足$S \setminus U$⊆$\{0, \dots, i\}$的极小元$U$。因此，处理完最后一轮后，被标记的集合正是$\mathcal{F}$的成员。各轮共需$N \, 2^N$步。

```go file=examples/D4/thresholds/thresholds.go region=up-set
up := make([]bool, 1<<n)
for _, s := range sets {
    up[s] = true
}
for i := 0; i < n; i++ { // now up[s] holds when a member u lies inside s and s - u lies inside {0, ..., i}
    for s := 0; s < 1<<n; s++ {
        if s&(1<<i) != 0 && up[s^(1<<i)] {
            up[s] = true
        }
    }
}
```

临界概率就是$\mu_p(\mathcal{F}) = 1/2$的根。由于$\mu_p(\mathcal{F})$递增，可以用二分法求出。

::: algorithm alg:kkc-critical (二分法求解$p_c$)
1. 设定$lo = 0$和$hi = 1$，使得$\mu_{lo} \le 1/2 < \mu_{hi}$
2. 重复 $60$ 次：令 $mid = (lo + hi)/2$；若 $\mu_{mid}(\mathcal{F}) \le 1/2$，则设 $lo = mid$，否则设 $hi = mid$
3. 返回 $lo$
:::

每一步都保持$p_c$在$[lo, hi]$中，并把区间长度减半。经过$60$步后，误差至多为$2^{-60}$，小于求和的舍入误差。

```go file=examples/D4/thresholds/thresholds.go region=bisect
lo, hi := 0.0, 1.0 // f(lo) <= 1/2 < f(hi)
for range 60 {
    mid := (lo + hi) / 2
    if f(mid) <= 0.5 {
        lo = mid
    } else {
        hi = mid
    }
}
return lo
```

测试检验@ex:kkc-three-families的闭式公式，并把数组结果与逐个集合直接检验的结果比较。在$50$个随机族上，检验$\mu_p(\mathcal{F})$在步长为$0.01$的网格上是否递增。

::: check chk:kkc-opening
1. 设$\mathcal{F}$为$\{1, 2, 3, 4\}$的子集族，其中每个子集至少包含$3$个点。求其极小元$\ell(\mathcal{F})$和$\mu_p(\mathcal{F})$。
2. 为什么在$p_c$的定义中必须排除上集$\emptyset$和$\mathcal{P}(X)$？
3. 设$\mathcal{F}$为包含所有$X$的集合族。求$p_c(\mathcal{F})$和$\ell(\mathcal{F})$。
:::
