---
title: 删除法求 Ramsey 数
---

把$K_n$的每条边染成红色或蓝色，每条边以概率$1/2$独立染成其中之一。Erdős 对$R(k, k) > 2^{k/2}$在$k \ge 3$（@thm:erdos-lower-bound）时的证明，要求$K_k$的单色副本的期望数小于1。现在允许这个期望值更大，再修复染色。

::: theorem thm:altr-ramsey-deletion (删除法求 Ramsey 数) {lean="none: Ramsey numbers are not in Mathlib; the deletion proof needs a mean over colorings and a deletion step"}
对所有整数 $n \ge 1$ 和 $k \ge 2$，
$$ R(k, k) > n - \binom{n}{k} 2^{1 - \binom{k}{2}} . $$ {#eq:altr-ramsey-deletion}
:::

::: proof
对 $K_n$ 的随机着色进行考虑。对于 $k$ 的顶点集合 $S$，令 $X_S$ 为事件“$S$ 内部所有边同色”的指示变量。集合 $S$ 包含 $\binom{k}{2}$ 条边。这些边全为红色的概率是 $2^{-\binom{k}{2}}$，全为蓝色的概率相同，因此为 $\mathbb{E}[X_S] = 2^{1 - \binom{k}{2}}$。令 $X$ 为所有 $k$-子集对应的 $X_S$ 之和。由期望的线性性（@thm:linearity-expectation-finite），
$$ \mathbb{E}[X] = \binom{n}{k} 2^{1 - \binom{k}{2}} . $$
一个随机变量以正概率取值不超过其期望，因此我们可以固定一种着色方式，使得$X \le \mathbb{E}[X]$成立。

现在，对这个染色的每一个单色$k$-集，各删去一个顶点。至多删去$X$个顶点，所以至少剩下$n - X$个顶点。每个单色$k$-集都失去了一个顶点，因此在剩余顶点构成的完全图上的染色中没有单色$K_k$。由$R(k, k)$的定义，得到$R(k, k) > n - X \ge n - \mathbb{E}[X]$。
:::

证明分为两步。首先，一个随机对象平均只有少数不良部分。其次，随机选择后的改变会消除这些不良部分，而期望值则界定了改变的成本。这称为**删除法**，也称为[改变法]{.idx}。

## 界限有多大？

@eq:altr-ramsey-deletion的右边在$n$较小时几乎等于$n$，在$n$较大时为负值。@fig:altr-ramsey-bound画出了$k = 10$时的函数图像。

::: figure fig:altr-ramsey-bound {fig=d4-altr-ramsey-bound width=1}
$n - \binom{n}{10} 2^{-44}$是@thm:altr-ramsey-deletion在$k = 10$时的上界。它在$n = 127$处取得最大值$115.1$。虚线标出$n = 100$，即单色$K_{10}$的平均个数小于1时的最大$n$。
:::

::: example ex:altr-ramsey-k10 ($k = 10$的情形)
当$k = 10$时，单色$K_{10}$的平均个数是$\binom{n}{10} 2^{-44}$。在$n = 100$时它是$0.98$，在$n = 101$时大于1，因此第一矩法给出$R(10, 10) > 100$。@thm:altr-ramsey-deletion的界在$n = 127$时最大。此时平均个数是$11.9$，界是$127 - 11.9 = 115.1$，所以$R(10, 10) \ge 116$。对$K_{127}$作随机染色时，平均约有12个坏集合。删除步骤约删去12个顶点，而多出的27个顶点足以抵消这些损失。Erdős 给出的界$2^{k/2}$只得到$R(10, 10) > 32$。
:::

对于大的$k$，最佳$n$给出的界限比一阶矩方法大一个因子$\sqrt{2}$。

::: corollary cor:altr-ramsey-asymptotic (界的阶) {lean="none: an asymptotic bound that rests on thm:altr-ramsey-deletion"}
当$k \to \infty$时，
$$ R(k, k) > (1 + o(1)) \frac{k \, 2^{k/2}}{e} . $$
:::

::: proof
设$k \ge 3$，并设$n_0 > 0$为满足下式的实数：
$$ n_0^{k - 1} = (k - 1)! \, 2^{\binom{k}{2} - 1} . $$ {#eq:altr-n0}
由$\binom{n}{k} \le n^k / k!$，@eq:altr-ramsey-deletion中的期望至多为$n^k 2^{1 - \binom{k}{2}} / k!$。它随$n$增大，且当$n = n_0$时，由@eq:altr-n0它等于$n_0 / k$。取$n = \lfloor n_0 \rfloor$。此时期望至多为$n_0 / k$，而@thm:altr-ramsey-deletion给出
$$ R(k, k) > n - \frac{n_0}{k} \ge n_0 \left( 1 - \frac{1}{k} \right) - 1 . $$
这个级数$e^m = \sum_j m^j / j!$有项$m^m / m!$，所以$m! \ge (m / e)^m$。由$m = k - 1$和$\binom{k}{2} - 1 = (k - 1) k / 2 - 1$，@eq:altr-n0得出
$$ n_0 \ge \frac{k - 1}{e} \, 2^{k/2} \, 2^{-1/(k - 1)} . $$
$(k - 1)(1 - 1/k)/k$和$2^{-1/(k - 1)}$都趋于1，而$1 / (k \, 2^{k/2})$趋于0。所以$R(k, k) > (1 + o(1)) k \, 2^{k/2} / e$。
:::

第一矩法要求期望小于1。第一章表明这给出$R(k, k) > (1 + o(1)) k \, 2^{k/2} / (e \sqrt{2})$。删除法再得到因子$\sqrt{2}$，第五章的局部引理再得到第二个因子$\sqrt{2}$。目前已知的任何方法都无法改进指数项的底数$\sqrt{2}$。

## 把修复方法写成程序

证明可以写成一个程序：它先随机染色，列出单色$k$-集，再从每个仍然完整的集合中删去一个顶点。

::: algorithm alg:altr-ramsey-repair (随机着色的修复)
1. 为$K_n$的每条边着红色或蓝色，红色和蓝色的概率均为$1/2$，相互独立
2. 按字典序依次处理每个$k$-集$S$：若$S$是单色的且$S$中还没有顶点被删去，就删去$S$中最大的顶点
3. 返回未被移除的顶点
:::

程序`RamseyRepair`位于`examples/D4/deletion`，它按这些步骤运行。它要检查全部$\binom{n}{k}$个集合，所以只适用于较小的$k$。

```go file=examples/D4/deletion/deletion.go region=ramsey-repair
color = RandomColoring(n, rng)
deleted := make([]bool, n)
subsets(n, k, func(s []int) {
    if !Monochromatic(color, s) {
        return
    }
    bad++
    for _, v := range s {
        if deleted[v] {
            return // this k-set has lost a vertex already
        }
    }
    deleted[s[k-1]] = true
})
for v := 0; v < n; v++ {
    if !deleted[v] {
        kept = append(kept, v)
    }
}
return color, kept, bad
```

程序的测试使用十个种子进行检验，采用$n = 10$和$k = 4$，其中@thm:altr-ramsey-deletion的界限$10 - 210/32 \approx 3.4$为正数。每次保留的顶点不包含单色$K_4$，且至少保留$n - X$个顶点。

::: check chk:altr-opening
1. 为何证明固定$X \le \mathbb{E}[X]$的着色，而非固定$X = 0$的着色？
2. 两个单色$k$-集有一个公共顶点。删除步骤必须删去多少个顶点？
3. 对于$k = 4$，找出使$n - \binom{n}{4} / 32$最大的$n$，并给出它所对应的$R(4, 4)$的界限。
:::
