---
title: 级联码
---

还有一种从大字母表到小字母表的方法：每个大字母写成小字母，再用第二种码保护这些小字母。

## 两个相邻的码

::: definition def:rsb-concatenated (级联码)
设$C_{\mathrm{out}}$是$\mathbb{F}_{q^m}$上的$[N, K, D]$码，称为**外码**。设$C_{\mathrm{in}}$是$\mathbb{F}_q$上的$[n, m, d]$码，称为**内码**，且$\varphi \colon \mathbb{F}_{q^m} \to C_{\mathrm{in}}$是$\mathbb{F}_q$-线性双射。**级联码**是
$$ \{ (\varphi(c_1), \varphi(c_2), \dots, \varphi(c_N)) : c \in C_{\mathrm{out}} \} \subseteq \mathbb{F}_q^{Nn} . $$
:::

::: lean def:rsb-concatenated
:::

内码的维数恰好是$m$，所以外码的每个字母对应一个内消息（@fig:rsb-concat）。$\mathbb{F}_{q^m}$的基和$C_{\mathrm{in}}$的生成矩阵给出这样的映射$\varphi$。

::: figure fig:rsb-concat {fig=d5-rsb-concat width=1}
一个$\operatorname{RS}_8[7, 3]$的码字，点为$\alpha^0, \dots, \alpha^6$，每个字母下方是它在$[7, 3, 4]$单纯形码中的码字。每个非零块权为4。外码字有五个非零字母，所以整个码字的权为20。
:::

::: theorem thm:rsb-concatenated (级联码的参数)
$[N, K, D]$码定义在$\mathbb{F}_{q^m}$上，$[n, m, d]$码定义在$\mathbb{F}_q$上；它们的级联码是$\mathbb{F}_q$上的$[Nn, Km]$码，最小距离至少为$dD$。
:::

::: proof
映射$c \mapsto (\varphi(c_1), \dots, \varphi(c_N))$是$\mathbb{F}_q$-线性的，且是单射。外码有$q^{mK}$个码字，所以像的维数为$Km$。设$c \ne 0$。则$c_i$中至少有$D$个非零。对每个这样的字母，$\varphi(c_i)$是内码的非零码字，权至少为$d$。所以整个码字的权至少为$dD$。
:::

::: lean thm:rsb-concatenated
:::

最小距离可以大于$dD$。取$\operatorname{RS}_8[7, 3, 5]$和$\mathbb{F}_2$上的平凡内码$[3, 3, 1]$时，界为5；`TestConcat`发现$[21, 9]$码有$d = 6$。

::: algorithm alg:rsb-concat (用级联码编码)
1. 输入：消息$m_0, \dots, m_{K-1} \in \mathbb{F}_{q^m}$，外码的点，以及内码的$m \times n$生成矩阵$A$
2. 用@alg:rsb-encode生成外码字$c \leftarrow$
3. 对$i = 1, \dots, N$：将$c_i = \sum_s z_s \beta_s$在基$\beta_1, \dots, \beta_m$下表示，并输出行$z A$
:::

::: lean alg:rsb-concat
:::

程序中$q$是素数$p$，基为$1, x, \dots, x^{m-1}$。于是域元素就是这样的数：它用$p$进制写，各位数字就是坐标。

```go file=examples/D5/rs/rs.go region=concat
for _, s := range Encode(f, a, Ones(len(a)), message) {
    block := make([]int, len(inner[0]))
    for _, row := range inner {
        for i, x := range row {
            block[i] = (block[i] + s%p*x) % p
        }
        s /= p
    }
    word = append(word, block...)
}
```

## 长码中的短码

G. D. 福尼提出级联码，正是为了这个问题：找速率接近容量、解码又不慢的码@forney1966。取长度约为$\log N$的内码。它很短，所以找好码、用查表做最近码字解码，都只需关于$N$的多项式时间。外码是里德-所罗门码，能纠正内码解码器弄错的少数几个字母；第8章给出了它的快速解码。

同一方案可得到距离好的长码。

::: proposition prop:rsb-zyablov (齐亚布洛夫界) {lean="none: rests on thm:cbd-varshamov"}
设$q$是素数幂，$\theta = 1 - 1/q$，$0 < \delta < \theta$。设$h_q^{-1}$是$h_q$在$[0, \theta]$上的反函数。对每个满足$0 < r < 1 - h_q(\delta)$的$r$和每个$\varepsilon > 0$，存在$\mathbb{F}_q$上的级联码，长度可任意大，相对距离至少为$\delta - \varepsilon$，速率至少为
$$ r \Bigl( 1 - \frac{\delta}{h_q^{-1}(1 - r)} \Bigr) - \varepsilon . $$ {#eq:rsb-zyablov}
:::

只给思路。熵函数及其反函数见@def:chan-entropy和@prop:chan-entropy-increasing。由@thm:cbd-asymptotic，存在速率接近$r$、相对距离接近$h_q^{-1}(1 - r)$的内码。速率接近$R$的外层里德-所罗门码，相对距离高于$1 - R$。适当选择$R$，使乘积$(1 - R) \, h_q^{-1}(1 - r)$等于$\delta$。最好的$r$给出齐亚布洛夫界 [@zyablov1971]。完整证明见 [@roth2006]。

对$q = 2$、$\delta = 0.1$，最佳值是$0.142$，此时$r$接近$0.318$。吉尔伯特-瓦尔沙莫夫界保证速率可达$1 - h(0.1) = 0.531$。我们损失了速率，但能在多项式时间内构造这个码。

## 尤斯滕森码

查表选内码不是公式。1972年，J. 尤斯滕森避开了查表。他对每个位置取不同的内码，取自一个码表 [@justesen1972]，其中大多数码是好的。

::: proposition prop:rsb-justesen (Justesen码) {lean="none: needs the ensemble of inner codes of Justesen and entropy estimates for binomial sums; the proof is long"}
设$0 < R < 1/2$。存在二元线性码$C_1, C_2, \dots$，由显式公式给出，其长度趋于无穷，速率趋于$R$。对每个$\varepsilon > 0$，除有限多个以外，这些码的相对距离至少为
$$ (1 - 2R) \, h^{-1}(1/2) - \varepsilon , \qquad h^{-1}(1/2) = 0.1100\ldots $$ {#eq:rsb-justesen}
从某个索引开始，这些码构成一个渐近良好的码族。
:::

*思路。* 设$\alpha$生成$\mathbb{F}_{2^m}^\times$，并设$N = 2^m - 1$。外码是$\operatorname{RS}_{2^m}[N, K]$，其中$K/N$接近$2R$。第$i$个内码是
$$ \{ (x, \alpha^i x) : x \in \mathbb{F}_{2^m} \} \qquad (0 \le i < N) , $$ {#eq:rsb-wozencraft}
把它看成二元$[2m, m]$码。这列码构成沃曾克拉夫特集合。非零对$(x, y)$至多属于一个码，因为$x \ne 0$和$y$唯一确定了$\alpha^i = y/x$。长为$2m$、权至多为$2m\omega$的二元字的个数至多为$2^{2m h(\omega)}$（@thm:chan-ball-entropy）。当$\omega < h^{-1}(1/2)$时，这只是$N$中趋于0的比例。因此几乎所有内码的相对距离都高于$\omega$。非零码字有超过$N - K$个非零块，其中几乎所有块都至少有$2m\omega$个1。@exr:rsb-wozencraft把这点说清楚。

尤斯滕森的码是最早有显式构造的渐近好码之一。第4章的随机码更好，但我们只知道它们存在。

## 来自内解码器的列表 {#sec:rsb-link-d16}

内解码器可以给出不止一个答案。如果它为每个块返回一个短列表，外解码器就必须找出所有与这些列表中许多项相符的码字。第13章为里德-所罗门码给出了这样的解码器。D16 用带列表解码的级联码构造看似随机的对象，如提取器。

::: check chk:rsb-concatenation
1. 求$\operatorname{RS}_4[4, 2]$与二元$[3, 2, 2]$码的级联码的参数和距离界。
2. 为什么$\varphi$必须在@def:rsb-concatenated上是$\mathbb{F}_q$-线性的？对任意双射，还有什么仍然成立？
3. 对$R = 1/4$，求$\varepsilon \to 0$时界@eq:rsb-justesen的极限。
:::
