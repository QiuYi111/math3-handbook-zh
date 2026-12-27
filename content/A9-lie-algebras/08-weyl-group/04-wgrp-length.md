---
title: 长度
---

$W$的一个元素可以以多种方式表示为简单反射的乘积。这样的乘积最短可能有多长？我们如何不通过搜索就能看出这一点？

## 词语

字是由$1$到$\ell$的指标构成的有限序列$(i_1, \dots, i_k)$。它的乘积是$s_{i_1}s_{i_2}\cdots s_{i_k}$，在向量上，最后一个字母$s_{i_k}$先作用。由@thm:wgrp-generated可知，每个$w \in W$都是某个字的乘积。

::: definition def:wgrp-length (长度)
$w \in W$的**韦伊群中的长度**是使$w$为$k$个简单反射乘积的最小$k$。记作$\ell(w)$。$w$的最短字是含$\ell(w)$个字母、乘积为$w$的字。
:::

::: lean def:wgrp-length
:::

长度取决于基。只有当$w = e$时才有$\ell(w) = 0$，且只有简单反射满足$\ell(w) = 1$。按相反顺序排成的字给出$w^{-1}$，所以$\ell(w^{-1}) = \ell(w)$。

每个反射的行列式都是$-1$。因此，对于$w$中每个由$k$个字母构成的词，都有$\det w = (-1)^k$，且$w$中所有词的长度奇偶性相同。左乘一个简单反射至多使$\ell$改变$1$，并改变其奇偶性。所以$\ell(ws_i)$等于$\ell(w) + 1$或$\ell(w) - 1$。

长度是卡约利图中的距离（@def:cos-cayley-graph）。为$W$中的每一个元素画一个顶点，对每一个$i$在$w$和$ws_i$之间画一条线。则$\ell(w)$是从$e$到$w$所需的最少线条数（@fig:wgrp-cayley-a2）。

::: figure fig:wgrp-cayley-a2 {fig=a9-wgrp-cayley-a2 width=0.5}
$W(A_2)$的凯莱图是一个六边形。一条粗实线连接$w$和$ws_1$，一条细虚线连接$w$和$ws_2$。与$e$距离为$0$、$1$、$2$、$3$的元素个数分别为$1$、$2$、$2$、$1$。
:::

## 变为负数的根

对于$w \in W$设
$$ \operatorname{Inv}(w) = \{\beta \in \Phi^+ : w\beta \in \Phi^-\} , \qquad n(w) = \lvert\operatorname{Inv}(w)\rvert . $$ {#eq:wgrp-inversions}
例如 $\operatorname{Inv}(s_i) = \{\alpha_i\}$，由 @lem:wgrp-simple-permutes得。@fig:wgrp-inversions展示了一个有两个元素的集合。

::: figure fig:wgrp-inversions {fig=a9-wgrp-inversions width=1}
(a) $A_2$ 的正根。 (b) 它们在 $w = s_1s_2$ 下的像。两个根用粗线表示，$\alpha_2$ 和 $\alpha_1 + \alpha_2$ 映射到 $-\alpha_1 - \alpha_2$ 和 $-\alpha_1$，因此形成 $\operatorname{Inv}(w)$。第三个根 $\alpha_1$ 映射到 $\alpha_2$。虚线将正根与负根分开。
:::

当我们把$w$从右边乘以$s_i$时，映射$s_i$会置换正根$\beta \neq \alpha_i$。对于这样的根$ws_i(\beta) = w(s_i\beta)$，所以$\beta \in \operatorname{Inv}(ws_i)$当且仅当$s_i\beta \in \operatorname{Inv}(w)$。而且$ws_i(\alpha_i) = -w\alpha_i$，因此$\alpha_i$恰好属于两个集合中的一个。这给出了
$$ n(ws_i) = \begin{cases} n(w) + 1 & \text{if } w\alpha_i \in \Phi^+ , \\ n(w) - 1 & \text{if } w\alpha_i \in \Phi^- . \end{cases} $$ {#eq:wgrp-step}
在第一种情形下 $\operatorname{Inv}(ws_i) = s_i\operatorname{Inv}(w) \cup \{\alpha_i\}$。由于 $n(e) = 0$，一个由 $k$ 个简单反射构成的乘积具有 $n(w) \leq k$。因此 $n(w) \leq \ell(w)$。

## 删除字母

::: lemma lem:wgrp-deletion (删除条件) {lean="none: Mathlib has Coxeter systems, but does not make the Weyl group of a root system one"}
设 $w = s_{i_1}s_{i_2}\cdots s_{i_k}$。

1. 若对某单根$\alpha_j$有$w\alpha_j \in \Phi^-$，则$ws_j$是把词$(i_1, \dots, i_k)$中一个字母删去后所得词的乘积。
2. 若$n(w) < k$，则$w$是马虎$(i_1, \dots, i_k)$删去两个字母后所得词的乘积。特别地，当该词不是$w$的最短词时，此结论成立。
:::

::: proof
1. 从右向左让根$\alpha_j$依次通过词中的各字母：对$a = k, \dots, 1$依次令$\beta_k = \alpha_j$和$\beta_{a-1} = s_{i_a}\beta_a$。于是$\beta_k$为正，$\beta_0 = w\alpha_j$为负。因此存在$a$，使得$\beta_a$为正，$\beta_{a-1} = s_{i_a}\beta_a$为负。由@lem:wgrp-simple-permutes知，这只在$\beta_a = \alpha_{i_a}$时发生。令$u = s_{i_{a+1}}\cdots s_{i_k}$。于是$u\alpha_j = \beta_a = \alpha_{i_a}$，而@prop:wgrp-finite的第3部分给出$us_ju^{-1} = s_{i_a}$，所以$s_{i_a}u = us_j$。所以
$$ ws_j = s_{i_1}\cdots s_{i_{a-1}}\, s_{i_a}u\, s_j = s_{i_1}\cdots s_{i_{a-1}}\, us_js_j = s_{i_1}\cdots s_{i_{a-1}}\, s_{i_{a+1}}\cdots s_{i_k} , $$ {#eq:wgrp-exchange}
哪个词去掉一个字母就是$i_a$。

2. 设 $w_b = s_{i_1}\cdots s_{i_b}$ 对于 $0 \leq b \leq k$。由 @eq:wgrp-step 知，数 $n(w_b)$ 每步变化 $1$。它从 $0$ 开始，到 $n(w) < k$ 结束，因此并非每步都上升。所以存在 $b$ 与 $w_{b-1}\alpha_{i_b} \in \Phi^-$。由第1部分知，$w_b = w_{b-1}s_{i_b}$ 是 $(i_1, \dots, i_{b-1})$ 去掉一个字母的乘积。附加 $i_{b+1}, \dots, i_k$：乘积为 $w$，且缺少两个字母。若该词不是最短词，则 $n(w) \leq \ell(w) < k$。
:::

第1部分称为交换性质。我们可以把它写成$w = s_{i_1}\cdots s_{i_{a-1}}s_{i_{a+1}}\cdots s_{i_k}s_j$。末尾的新字母$j$替代了词中的字母$i_a$。

::: example ex:wgrp-shorten (缩短一个词)
在$A_2$中取词$s_2s_1s_2s_1$。用@eq:wgrp-step追踪$n$。有$s_2(\alpha_1) = \alpha_1 + \alpha_2$和$s_2s_1(\alpha_2) = s_2(\alpha_1 + \alpha_2) = \alpha_1$，所以$n$依次为$1$、$2$、$3$，经过三个字母之后。接着$s_2s_1s_2(\alpha_1) = s_2s_1(\alpha_1 + \alpha_2) = s_2(\alpha_2) = -\alpha_2$为负，所以$b = 4$。我们从右向左追踪$\alpha_1$：$\alpha_1 \mapsto \alpha_1 + \alpha_2 \mapsto \alpha_2 \mapsto -\alpha_2$。符号在词的第1个字母处改变，所以$a = 1$。删去第1个和第4个字母，得到$s_2s_1s_2s_1 = s_1s_2$。
:::

## 长度公式

::: proposition prop:wgrp-length-inversions (长度与逆序) {lean="none: needs the Weyl group as a Coxeter system with its length, which Mathlib does not give for root systems"}
设 $w \in W$。

1. $\ell(w) = n(w)$：长度是$w$将正根映射到负根的根数。
2. 如果 $w\alpha_i$ 为正，则取 $\ell(ws_i) = \ell(w) + 1$；如果 $w\alpha_i$ 为负，则取 $\ell(ws_i) = \ell(w) - 1$。
3. 若$(i_1, \dots, i_k)$是$w$的最短词，则$\operatorname{Inv}(w)$由$k$个根$s_{i_k}s_{i_{k-1}}\cdots s_{i_{a+1}}(\alpha_{i_a})$组成，其中$1 \leq a \leq k$。
:::

::: proof
1. 我们知道$n(w) \leq \ell(w)$。若$n(w) < \ell(w)$，则@lem:wgrp-deletion会从$w$的最短词中删去两个字母，而乘积仍为$w$。这是一个矛盾。

2. 这就是@eq:wgrp-step中的第1部分。

3. 设$w_b = s_{i_1}\cdots s_{i_b}$。由于$n(w) = k$，数$n(w_b)$在$k$步中每一步都增加。因此对$1 \leq b \leq k$有$\operatorname{Inv}(w_b) = s_{i_b}\operatorname{Inv}(w_{b-1}) \cup \{\alpha_{i_b}\}$。对$b$归纳可得$w_b$的列表，而$b = k$就是结论。
:::

所以 $\ell(w) \leq N$ 对所有 $w$ 成立。求长度无需搜索。

::: algorithm alg:wgrp-length (一个元素的长度)
输入：乘积为$w$的一个词，以及用$\Delta$中系数表示的正根。输出：$\ell(w)$。

1. 对每个正根$\beta$，将单词的字母按倒序依次作用于$\beta$。
2. 返回其像有负系数的$\beta$的个数。
:::

```go file=examples/A9/weyl/weyl.go region=length
for _, b := range pos {
    if Negative(Apply(a, word, b)) {
        n++
    }
}
```

在$A_n$中，该公式涉及排列。正根是满足$i < j$的$\varepsilon_i - \varepsilon_j$，且$w(\varepsilon_i - \varepsilon_j) = \varepsilon_{w(i)} - \varepsilon_{w(j)}$。因此$\ell(w)$是满足$w(i) > w(j)$的数对$i < j$的个数，即排列的逆序数。对排列$3142$，顺序颠倒的值对是$31$、$32$和$42$，所以其长度为$3$。

@fig:wgrp-length-a3展示了$W(A_3)$中各长度元素的个数$1, 3, 5, 6, 5, 3, 1$。要在其他类型中计数，从满足对所有$j$都有$p_j = 1$的点出发，运行@alg:wgrp-orbit。下一节将说明，该轨道中每个$W$的元素对应一个点。到点$wv$所需的步数为$\ell(w)$。

::: figure fig:wgrp-length-a3 {fig=a9-wgrp-length-a3 width=1}
$W(A_3) = S_4$的$24$个元素按长度分行排列，每个写成列表$w(1)w(2)w(3)w(4)$。左侧是长度，右侧是该长度的元素个数。$36$条线连接$w$和$ws_i$，交换列表中相邻两项的位置。
:::

::: check chk:wgrp-length
1. 求$s_1s_2s_1s_2s_1$在$W(B_2)$和$W(A_2)$中的长度。
2. 排列$w = 4231$是$S_4$中的一个对换。它的长度是多少？
3. 设$\ell(w) = 5$且$w\alpha_1 \in \Phi^-$。$\ell(ws_1)$和$\ell(w^{-1})$各是多少？$w$有没有以$s_1$结尾的最短词？
:::
