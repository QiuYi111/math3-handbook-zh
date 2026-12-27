---
title: 这个电路是零吗？
---

$(x + y)(x - y) - (x^2 - y^2)$是零多项式吗？我们可以展开它来看看。现在取$100$个和，例如$(x_1 + x_2)(x_3 + x_4) \cdots$。展开后，它有$2^{100}$项。一个简短的多项式规则可以代表一个无法写出来的和。

::: definition def:bppr-pit (算术电路与恒等式检验) {lean="none: Mathlib has no arithmetic circuits"}
一个大小为$s$的算术电路是一组$s$个门的列表。每个门是变量$x_j$，或是常数$1$，或是具有形式$g + h$、$g - h$或$g \times h$，其中$g$和$h$是前面的门，可以相同。每个门计算一个整数系数的多项式，最后一个门计算整个电路的多项式。**多项式恒等式检验**是判断给定电路所计算的多项式是否为零的问题。集合$\mathrm{PIT}$包含所有答案为“是”的电路。
:::

比较两个电路，测试它们的差异。长度为$s$的电路其长度至少为$s$。

零意味着这里的所有系数都是 $0$。在整数范围内，这等价于在每一个整数点上取值为 $0$（@thm:gmx-schwartz-zippel在大集合上成立）。

自然的检验方法是选取一个带有硬币的点并计算其值。如果多项式不为零，那么根据 @thm:gmx-schwartz-zippel，其值仅在一大块矩形区域内的少数点上等于 $0$。但这些数值有多大呢？

::: example ex:bppr-tower (一百次平方)
取门$1$和$1 + 1$，然后取平方前一扇门的门$100$。该电路有$102$个门且不含变量。其值为$2, 2^2, 2^4, 2^8, \dots$，最后一个值是$2^{2^{100}}$。这个数有大约$3.8 \cdot 10^{29}$个十进制数字。没有计算机能写出它。

其模 $101$的值需要对小于 $101$ 的数进行 $100$ 次平方运算。费马小定理可手动得出结果：$2^{100} \equiv 1 \pmod{101}$。指数 $2^{100}$ 在模 $100$ 下等于 $76$。因此 $2^{2^{100}} \equiv 2^{76} \equiv 81 \pmod{101}$。
:::

机器也选择一个用硬币表示的整数$k$，并计算模$k$。模数必须不能整除该值。一个具有指数级位数的数可能有多个因数，但其因数数量相比具有$O(s)$位的全部质数而言仍然很少。

::: lemma lem:bppr-circuit-size (次数与值) {lean="none: Mathlib has no arithmetic circuits"}
设 $B \geq 2$，且电路的门为 $g_1, \dots, g_s$。多项式 $g_i$的次数至多为 $2^{i - 1}$。若每个变量的绝对值不超过 $B$，则 $g_i$的绝对值不超过 $B^{2^{i - 1}}$。
:::

::: proof
我们对 $i$进行归纳。第一个门是变量或 $1$。设 $i > 1$，且让 $g_i$来自两个更早的门。它们的次数最多为 $2^{i - 2}$，因此 $g_i$的次数最多为 $2 \cdot 2^{i - 2} = 2^{i - 1}$。它们的值的绝对值最多为 $V = B^{2^{i - 2}}$。$g_i$的值最多为 $\max(2V, V^2) = V^2 = B^{2^{i - 1}}$，因为 $V \geq 2$。
:::

::: theorem thm:bppr-pit (硬币的恒等性检验) {lean="none: Mathlib has the lemma of Schwartz and Zippel, but no circuits and no such classes"}
$\mathrm{PIT} \in \mathrm{coRP}$.

一轮测试在大小为 $s$ 的电路 $C$ 上的运行方式如下：从 $\{ 0, \dots, 2^{s + 1} - 1 \}$ 中均匀选择每个变量，并从 $\{ 1, \dots, 2^{2s + 4} \}$ 中均匀选择整数 $k$。计算 $C$ 模 $k$ 的值，若其不等于 $0$，则说明“非零”。如果 $C$ 的多项式不为零，则一轮测试以至少 $\frac{3}{32 (s + 2)}$ 的概率发现该情况，且在至少 $8(s + 2)$ 轮测试中发现该情况的概率超过 $\frac12$。
:::

思路：以较高的概率，该点处的值不是 $0$。那么它至多有 $s \, 2^s$个素因数，而 $k$常常是其中一个并非其因数的素数。

::: proof
*时间。* 一轮最多有 $s$ 个变量，所有数字都有 $O(s)$ 位，因为我们每经过一个门就模 $k$。因此，共需 $8(s + 2)$ 轮，总时间是多项式时间。两个区间的大小都是 2 的幂，因此硬币恰好给出选择。

一个零多项式。那么它的值对每个$k$而言都是$0$，测试永远不会给出“非零”的结果。测试仅在一边出错。

*这一点。* 设多项式$f$的次数为$C$，且不为零。由引理可知，其次数至多为$2^{s - 1}$。由@thm:gmx-schwartz-zippel知，对于域$\mathbb{Q}$及集合$\{ 0, \dots, 2^{s + 1} - 1 \}$，在随机点$a$处的取值$v = f(a)$满足
$$ \Pr[v = 0] \leq \frac{2^{s - 1}}{2^{s + 1}} = \frac14 . $$

*约数。* 设 $v \neq 0$。由带 $B = 2^{s + 1}$ 的引理可知 $|v| \leq 2^{(s + 1) 2^{s - 1}}$。$j$ 个不同质数的乘积至少为 $2^j$。因此 $v$ 至多有 $(s + 1) \, 2^{s - 1}$ 个不同的质因数。

*质数。* 填入$m = 2^{2s + 3}$。由@lem:spcx-primes可知，不超过$2m = 2^{2s + 4}$的质数至少有$\frac{m}{\log(2m)} = \frac{2^{2s + 3}}{2s + 4}$个。如果它们中最多有一半能整除$v$，则
$$ (s + 1) \, 2^{s - 1} \leq \frac12 \cdot \frac{2^{2s + 3}}{2s + 4} , \quad \text{that is,} \quad (s + 1)(2s + 4) \leq 2^{s + 3} . $$ {#eq:bppr-half}
对于$s = 1$这表示$12 \leq 16$。从$s$到$s + 1$，左边以因子$\frac{s + 3}{s + 1} \leq 2$增长，右边以因子$2$增长。因此@eq:bppr-half对所有$s \geq 1$成立。

一轮。整数$k$是质数且不整除$v$的概率至少为
$$ \frac12 \cdot \frac{2^{2s + 3}}{2s + 4} \cdot \frac{1}{2^{2s + 4}} = \frac{1}{8 (s + 2)} . $$
则模 $k$ 的值不是 $0$。由于点与 $k$ 无关，每轮找到非零值的概率至少为 $\frac34 \cdot \frac{1}{8(s + 2)} = \frac{3}{32(s + 2)}$。

*所有轮次。* 由$1 - u \leq e^{-u}$可知，所有$8(s + 2)$轮次失败的概率至多为$e^{-3/4} < 0.48$。
:::

该程序不改变这些数值。其函数`Value`计算所有门对$k$取模。

```go file=examples/D14/random/random.go region=identity
// Value is the value of the circuit at the point a modulo k.
func (c Circuit) Value(a []*big.Int, k *big.Int) *big.Int {
    v := make([]*big.Int, len(c))
    for i, g := range c {
        v[i] = new(big.Int)
        switch g.Op {
        case 'x':
            v[i].Set(a[g.I])
        case '1':
            v[i].SetInt64(1)
        case '+':
            v[i].Add(v[g.I], v[g.J])
        case '-':
            v[i].Sub(v[g.I], v[g.J])
        case '*':
            v[i].Mul(v[g.I], v[g.J])
        }
        v[i].Mod(v[i], k)
    }
    return v[len(c)-1]
}

// IsZero makes 8(s+2) rounds. It is true for each circuit of the zero polynomial,
// and false with probability at least 1/2 for each other circuit.
func (c Circuit) IsZero(vars int, rng *rand.Rand) bool {
    s := len(c)
    a := make([]*big.Int, vars)
    for range 8 * (s + 2) {
        for j := range a {
            a[j] = randomBits(s+1, rng)
        }
        k := randomBits(2*s+4, rng)
        if c.Value(a, k.Add(k, big.NewInt(1))).Sign() != 0 {
            return false
        }
    }
    return true
}
```

矩阵的行列式具有多项式规模的电路，@exr:bppr-matching利用这一点来求解完美匹配。

$\mathrm{PIT}$是否在$\mathrm{P}$中？这个问题在2026年12月25日仍悬而未决。一个证明将对这个问题以外的许多领域产生深远影响（@sec:bppr-coins）。

::: check chk:bppr-identity
1. 设计一个包含$5$个门的电路，其对应的多项式次数为$8$。
2. 一个规模为$s$的电路取替了随机点处的点$(0, \dots, 0)$。对于哪个非零多项式，该测试会失效？
3. 如果$k = 1$会发生什么？这会破坏定理吗？
:::
