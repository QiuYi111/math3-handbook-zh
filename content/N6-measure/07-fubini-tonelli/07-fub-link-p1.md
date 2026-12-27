---
title: 链接：独立性与无穷积
---

P1 从第二章起就使用独立随机变量序列，并保证它们存在。本节利用 Lebesgue 测度在$[0, 1)$上从同一个数的二进制数字出发构造这些序列。后面的章节不依赖它。

## 独立作为乘积 {#sec:fub-probability link=P1}

### 独立随机变量的联合分布

设随机变量$X_1, \dots, X_n$的分布为$\mu_1, \dots, \mu_n$（@def:distribution）。随机向量$(X_1, \dots, X_n)$（@def:random-vector）的分布是$\mathcal{B}(\mathbb{R}^n)$上的测度$B \mapsto \mathbb{P}((X_1, \dots, X_n) \in B)$。由@def:independent-random-variables可知，这些随机变量相互独立，当且仅当该分布把每个盒子$B_1 \times \cdots \times B_n$（由 Borel 集组成）的值取为$\mu_1(B_1) \cdots \mu_n(B_n)$。逐因子构造的乘积测度$\mu_1 \otimes \cdots \otimes \mu_n$也是如此。这些盒子构成一个 π-系，生成$\mathcal{B}(\mathbb{R}^n)$（@prop:fub-borel-plane）。因此由@thm:salg-uniqueness可知，$X_1, \dots, X_n$相互独立，当且仅当它们的联合分布是$\mu_1 \otimes \cdots \otimes \mu_n$。

然后，Tonelli 定理和 Fubini 定理用来计算期望。对相互独立的$X$和$Y$以及 Borel 函数$g, h \ge 0$，@prop:lint-translation中的变量替换和 Tonelli 定理给出
$$ \mathbb{E}[g(X) h(Y)] = \int\!\!\int g(x) h(y) \, d\mu_X(x) \, d\mu_Y(y) = \mathbb{E}[g(X)] \, \mathbb{E}[h(Y)] . $$
这再次给出了@thm:expectation-product-independent，而且证明不需要 P1 中那样的取整函数。

### 二进制数字是相互独立的

对于$x \in [0, 1)$，设$d_k(x) = \lfloor 2^k x \rfloor - 2 \lfloor 2^{k-1} x \rfloor$为其第$k$个二进制数字，因此有$x = \sum_k d_k(x) 2^{-k}$。这是不以$1, 1, 1, \dots$结尾的展开式。@fig:fub-binary-digits画出了前三个数字。

::: figure fig:fub-binary-digits {fig=n6-fub-binary-digits width=0.95}
数字$d_1$、$d_2$和$d_3$作为$[0, 1)$上的函数。在长度为$2^{-k}$的区间上，数字$d_k$依次取$0$和$1$。对三位数字的每种取法，满足$d_1 = a_1$、$d_2 = a_2$和$d_3 = a_3$的集合是一个长度为$\frac18$的区间。
:::

::: theorem thm:fub-binary-digits (这些数字就像公平的硬币)
在$[0, 1)$上的 Lebesgue 测度$m$下，数字$d_1, d_2, \dots$是独立的随机变量，且对每个$k$都有$m\{d_k = 1\} = \frac12$。
:::

::: proof
对数字$a_1, \dots, a_n \in \{0, 1\}$，集合$\{d_1 = a_1, \dots, d_n = a_n\}$是区间$[s, s + 2^{-n})$，其中$s = \sum_{k \le n} a_k 2^{-k}$。所以它的测度是$2^{-n}$。对未固定的数字$a_k$求和，得到$m\{d_k = a\} = \frac12$；并且对任意$k_1 < \dots < k_j \le n$
$$ m\{d_{k_1} = a_{k_1}, \dots, d_{k_j} = a_{k_j}\} = 2^{n - j} \cdot 2^{-n} = 2^{-j} = \prod_{i \le j} m\{d_{k_i} = a_{k_i}\} . $$
对于取值在$\{0, 1\}$中的变量，这就是独立性。
:::

因此，$[0, 1)$上的 Lebesgue 测度是公平硬币无限次抛掷的模型。映射$x \mapsto (d_1(x), d_2(x), \dots)$把$m$对应到@thm:cp-coin-tossing在$p = \frac12$下的概率。

### 无穷多个独立随机变量

为了从一个数得到许多均匀分布的随机数，把它的各位数字分开。每个$r \ge 1$都恰好对应一对$i, j \ge 0$中的$r = 2^i (2j + 1)$。把数字$d_r$分给数$U_i$，作为它的第$j + 1$位数字：
$$ U_i = \sum_{j \ge 0} d_{2^i (2j + 1)} \, 2^{-(j + 1)}, \qquad i = 0, 1, 2, \dots $$
所以$U_0$取数字$d_1, d_3, d_5, \dots$，$U_1$取$d_2, d_6, d_{10}, \dots$，$U_2$取$d_4, d_{12}, d_{20}, \dots$。

::: algorithm alg:fub-digits (从一个数的各位数字得到独立的均匀随机数)
1. 给定数字$d_1, d_2, \dots$，输出的个数$k$，以及每个输出的数字位数$b$
2. 对于$i = 0, \dots, k - 1$
3. | 集合 $U_i = \sum_{j < b} d_{2^i (2j + 1)} 2^{-(j + 1)}$
4. 返回$U_0, \dots, U_{k-1}$
:::

```go file=examples/N6/fubini/fubini.go region=digits
u := make([]float64, k)
for i := 0; i < k; i++ {
    w := 0.5
    for j := 0; j < b; j++ {
        r := (1 << i) * (2*j + 1) // the digit d_r goes to U_i
        u[i] += float64(d[r-1]) * w
        w /= 2
    }
}
return u
```

该软件包的测试会检查每个数字最多使用一次。在$20\,000$条随机数字流上，还检查$U_0, \dots, U_3$的均值与$\frac12$相差不超过$0.01$，二阶矩与$\frac13$相差不超过$0.01$，相关系数低于$0.03$。

::: proposition prop:fub-independent-sequences
设$F_1, F_2, \dots$为分布函数。在$([0, 1), \mathcal{B}, m)$上存在相互独立的随机变量$X_1, X_2, \dots$，使得$X_i$具有分布函数$F_i$。
:::

::: proof
每个$U_i$都是阶梯函数的极限，因此可测。固定$n$以及长度为$2^{-b}$的二进区间$I_0, \dots, I_n$。在零测集之外，$U_i \in I_i$恰好说明$U_i$的前$b$位数字取什么值。这个零测集就是某些$U_i$的数字以$1, 1, 1, \dots$结尾的地方。这些条件涉及$(n + 1) b$个不同的数字，共有$n + 1$个。由@thm:fub-binary-digits可知，
$$ m\{U_0 \in I_0, \dots, U_n \in I_n\} = 2^{-(n + 1) b} = m(I_0) \cdots m(I_n) . $$
由二进区间组成的盒子$I_0 \times \cdots \times I_n$连同空集构成一个 π-系，它生成$[0, 1)^{n+1}$的 Borel 集。因此由@thm:salg-uniqueness可知，$U_0, \dots, U_n$的联合分布是$m \otimes \cdots \otimes m$。每个$U_i$都是均匀分布，且$U_0, U_1, \dots$相互独立。最后，设$G_i$为$F_i$的分位数函数，并定义$X_i = G_i(U_{i-1})$，在$U_{i-1} \notin (0, 1)$的零测集上取$X_i = 0$。则由@prop:omeas-quantile可知，$X_i$的分布为$F_i$。$X_i$相互独立，因为$\{X_i \in B\} = \{U_{i-1} \in G_i^{-1}(B)\}$且$G_i^{-1}(B)$是 Borel 集。
:::

设每个$F_i$是满足$\mathbb{P}(1) = p$的硬币的分布函数。映射$x \mapsto (X_1(x), X_2(x), \dots)$把$m$对应到$\{0, 1\}^{\mathbb{N}_{\ge 1}}$上具有@thm:cp-coin-tossing的概率。因此，对每个$p$，无限次抛硬币的模型都存在。它的唯一性由@thm:salg-uniqueness得出，因为集合$[a_1 \dots a_n]$连同空集构成一个 π-系。

### 尾部公式

::: proposition prop:fub-tail-formula
设$X \ge 0$为一个随机变量。则在$[0, \infty]$中，
$$ \mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt . $$
:::

::: proof
这就是有限测度$\mathbb{P}$的分层公式@eq:fub-layer-cake。
:::

第六章证明了@prop:tail-formula的第 1 部分。现在第 2 部分对每个$X \ge 0$都成立，无论是否有密度。

::: check chk:fub-link-p1
1. $x$中的哪些数字组成$U_3$？找出前三个。
2. 设$x = 0.1011\,0110\ldots$为二进制数。求$U_0$和$U_1$的前两位数字。
3. 设$X$在$\{1, 2, 3\}$上服从均匀分布。验证@prop:fub-tail-formula。
:::
