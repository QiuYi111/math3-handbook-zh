---
title: 波利亚罐子模型
---

罐子里有$r$个红球和$b$个蓝球，其中$r, b \ge 1$为整数。每一步都等概率地抽出一个球，再把它和另一个同色球一起放回罐中。抽取$n$次后，罐里共有$n + r + b$个球，其中$R_n$个是红球，且$M_n = R_n / (n + r + b)$。这就是**波利亚罐子模型**。如@ex:mart-polya所述，在给定过去的条件下，下一次抽到红球的概率为$M_n$，因此
$$ \mathbb{E}[M_{n+1} \mid \mathcal{F}_n] = \frac{R_n + M_n}{n + r + b + 1} = M_n , $$
且$(M_n)$是取值于$[0, 1]$的鞅。

## 抽取结果分布

考虑由$n$次抽取组成的序列，其中$k$次抽到红球。第$i$次抽到红球时，罐里有$r + i - 1$个红球；第$j$次抽到蓝球时，罐里有$b + j - 1$个蓝球。无论抽取顺序如何，球的总数都依次取遍$r + b, \ldots, r + b + n - 1$。因此该序列的概率为
$$ \frac{r (r + 1) \cdots (r + k - 1) \cdot b (b + 1) \cdots (b + n - k - 1)}{(r + b)(r + b + 1) \cdots (r + b + n - 1)} = \frac{B(r + k, \, b + n - k)}{B(r, b)} , $$
其中$B(x, y) = \Gamma(x) \Gamma(y) / \Gamma(x + y)$是贝塔函数。它只依赖于$k$，所以这些抽取结果是可交换的，并且
$$ \mathbb{P}(R_n = r + k) = \binom{n}{k} \frac{B(r + k, \, b + n - k)}{B(r, b)} , \qquad k = 0, \ldots, n . $$ {#eq:mconv-beta-binomial}
这是贝塔-二项分布。由于$B(x, y) = \int_0^1 \theta^{x - 1} (1 - \theta)^{y - 1} \, d\theta$，每个包含$k$次红球抽取的序列的概率为
$$ \int_0^1 \theta^k (1 - \theta)^{n - k} \, \beta_{r,b}(\theta) \, d\theta , \qquad \beta_{r,b}(\theta) = \frac{\theta^{r-1} (1 - \theta)^{b-1}}{B(r, b)} . $$ {#eq:mconv-mixture}
所以抽样服从一枚硬币抛掷的结果分布，该硬币的偏差$\Theta$首先从贝塔密度$\beta_{r,b}$中抽取。对于$r = b = 1$，这是具有均匀偏差@prop:cexp-random-bias的硬币，且$\mathbb{P}(R_n = k + 1) = \frac{1}{n + 1}$。

::: algorithm alg:mconv-polya (波利亚罐子模型及其精确分布)
```go file=examples/P3/mconv/mconv.go region=polya
// PolyaPath runs Pólya's urn from r red and b blue balls for n draws. Each
// draw picks a ball uniformly and returns it with one more ball of its
// colour. The result holds the fractions of red balls M_0, ..., M_n.
func PolyaPath(rng *rand.Rand, r, b, n int) []float64 {
    m := make([]float64, n+1)
    red, total := r, r+b
    m[0] = float64(red) / float64(total)
    for k := 1; k <= n; k++ {
        if rng.IntN(total) < red {
            red++
        }
        total++
        m[k] = float64(red) / float64(total)
    }
    return m
}

// BetaBinomial returns the probability that k of the first n draws of the urn
// from r red and b blue balls are red:
// C(n, k) B(r + k, b + n - k) / B(r, b), with B the beta function.
func BetaBinomial(r, b, n, k int) float64 {
    if k < 0 || k > n {
        return 0
    }
    return math.Exp(lchoose(n, k) + lbeta(r+k, b+n-k) - lbeta(r, b))
}

```
:::

Go 测试检查@eq:mconv-beta-binomial之和是否为$1$，以及它在$r = b = 1$时是否为均匀分布。函数`PolyaLimits`对$10^5$个罐子各抽取$1000$次。取种子$2$且$r = b = 1$时，$M_{1000}$的分布与均匀分布之间的柯尔莫哥洛夫距离为$0.00292$。取种子$3$，且$r = 1$、$b = 2$时，到密度为$2(1 - x)$的分布的距离为$0.00261$。@fig:mconv-polya-limit展示了$r = 1$时的分布、较小规模运行下的$b = 2$，以及$r = 2$、$b = 3$时的分布。

::: figure fig:mconv-polya-limit {fig=p3-mconv-polya-limit width=1.0 panels=2}
从 numpy 随机种子$2$生成的$10\,000$个罐子中$M_{1000}$的直方图，并叠加了贝塔密度$\beta_{r,b}$。(a) 当$r = 1$和$b = 2$时，与$2(1 - x)$比较；柯尔莫哥洛夫距离为$0.0067$。(b) 当$r = 2$和$b = 3$时，与$12 x (1 - x)^2$比较；距离为$0.0080$。
:::

## 问题

由@eq:mconv-beta-binomial可知，$M_n$的分布趋于贝塔分布$\beta_{r,b}$（@prop:mconv-polya）。这对单次运行说明不了什么。独立的均匀变量$U_1, U_2, \ldots$在分布意义下收敛，但路径并不收敛。@eq:mconv-mixture中的硬币提示了更多。给定$\Theta = \theta$时，强大数定律给出$R_n / n \to \theta$，因此我们期望每次运行中都有$M_n \to \Theta$。@sec:mconv-doob不借助硬币，直接利用鞅的性质证明了收敛；@prop:mconv-polya则求出极限的分布。

::: check chk:mconv-polya
1. 罐子里有$2$个红球和$1$个蓝球。求前三次依次抽到红、蓝、红的概率，并用单个序列的公式检验。
2. 对于$r = b = 1$，求$\mathbb{P}(M_2 = \frac12)$。
3. 为什么罐子模型的抽取结果不独立？
:::
