---
title: 在 U(sl₂) 中计算
---

## 改写

我们用$f < h < e$给$\mathfrak{sl}_2$的基排序。$U(\mathfrak{sl}_2)$的 PBW 基由单项式$f^ah^be^c$组成。要把一个词写成这组基的形式，我们借助以下规则，逐个去掉错误的相邻对：
$$ hf = fh - 2f, \qquad ef = fe + h, \qquad eh = he - 2e . $$ {#eq:pbw-sl2-rules}

::: example ex:pbw-reorder (两个词)
词$ef^2$需要三次交换：
$$ ef^2 = (fe + h)f = f(ef) + hf = f(fe + h) + fh - 2f = f^2e + 2fh - 2f . $$ {#eq:pbw-eff}
这是$[e, f^k] = kf^{k-1}(h - k + 1)$在$k = 2$时的情形。@fig:pbw-reordering用树形图展示了这些步骤。对于词$e^2f$，
$$ e^2f = e(fe + h) = (fe + h)e + he - 2e = fe^2 + 2he - 2e . $$ {#eq:pbw-eef}
:::

::: figure fig:pbw-reordering {fig=a9-pbw-reordering width=0.9}
词$ef^2$用规则@eq:pbw-sl2-rules重写。每个含有错误相邻对的词，其错误对用下划线标出，都有两个子节点：交换后的词，以及用括号代替该相邻对的词。阴影部分的叶子是有序的，它们的和是$f^2e + 2fh - 2f$。
:::

::: algorithm alg:pbw-rewrite (改写为 PBW 基)
输入：一个带有有序基$x_1, \dots, x_d$及其结构常数的李代数，以及由词组成的组合$u$。输出：$u$在 PBW 基中的系数。

1. 从$u$中取一个词$w$（来自$u$），系数为$a$。如果没有词剩下，就停止。
2. 如果$w$有序，将$a$加到$w$在结果中的系数上，然后回到步骤1。
3. 否则 $w = vx_ix_jv'$与$i > j$。将$a \cdot vx_jx_iv'$和$a \cdot v[x_i, x_j]v'$加到$u$上，然后回到步骤1。
:::

算法会停止：在第 3 步中，一个新词长度不变，但逆序数少 1；其余的词都更短。每一步都把一个词换成一个在$U(L)$中相等的元素。由@thm:pbw-theorem可知，结果与$w$的选择以及错误相邻对的选择无关。

```go file=examples/A9/pbw/pbw.go region=rewrite
for len(u) > 0 {
    for w, a := range u {
        delete(u, w)
        i := descent(w) // the first i with w[i] > w[i+1], or -1
        if i < 0 {
            out.add(w, a)
            continue
        }
        x, y := w[i], w[i+1]
        u.add(w[:i]+string([]byte{y, x})+w[i+2:], a) // the swap
        for l, b := range c[x][y] {                  // the bracket
            if b.Sign() != 0 {
                v := w[:i] + string([]byte{byte(l)}) + w[i+2:]
                u.add(v, new(big.Rat).Mul(a, b))
            }
        }
    }
}
return out
```

## 权重

映射$\operatorname{ad} h$、$u \mapsto hu - uh$定义在整个$U(\mathfrak{sl}_2)$上。它满足乘积法则$[h, uv] = [h, u]v + u[h, v]$。由$[h, f] = -2f$、$[h, h] = 0$和$[h, e] = 2e$可得
$$ [h, f^ah^be^c] = 2(c - a)\, f^ah^be^c . $$ {#eq:pbw-weight}
所以 PBW 基由$\operatorname{ad} h$的特征向量组成。我们称$2(c - a)$为单项式（@fig:pbw-weights）的权重。$U(\mathfrak{sl}_2)$中在$\mathbb{C}$上的元素与$h$交换，当且仅当它是满足$a = c$的单项式的组合。

::: figure fig:pbw-weights {fig=a9-pbw-weights width=0.9}
按$\operatorname{ad} h$下的权重，列出次数不超过$3$的$20$个单项式。权重为$0$的那一列加了阴影。中心元素就是这类单项式的组合。
:::

## 中心

在本部分中，$k = \mathbb{C}$。设
$$ c = ef + fe + \tfrac12 h^2 = 2fe + h + \tfrac12 h^2 \in U(\mathfrak{sl}_2) . $$ {#eq:pbw-c}

::: proposition prop:pbw-center-sl2 ($U(\mathfrak{sl}_2)$的中心) {lean="none: needs the PBW theorem and the Casimir element, which Mathlib does not have"}
在$\mathbb{C}$上，$U(\mathfrak{sl}_2)$的中心是$\mathbb{C}[c]$，且幂$1, c, c^2, \dots$线性无关。
:::

字母$c$在$f^ah^be^c$中仍表示指数；元素$c$绝不出现在指数位置。我们用到第二章的三个事实。模$V(m)$有一组基$v_0, \dots, v_m$，$e$、$h$、$f$在这组基上的作用由@eq:sltw-action给出，其中$\lambda = m$。对每个$\lambda \in \mathbb{C}$，同样的公式在基为$v_0, v_1, v_2, \dots$的空间上定义一个模（@prop:sltw-infinite）。我们在这里称它为$M(\lambda)$。并且$c$在$V(m)$上以标量$\tfrac12m(m + 2)$作用（@prop:sltw-c-scalar）。

::: proof
$c$的幂是中心元素。模块$V = U(\mathfrak{sl}_2)$在左乘法和@prop:sltw-c-central作用下给出$c(xu) = x(cu)$，适用于$x \in \mathfrak{sl}_2$和$u \in U(\mathfrak{sl}_2)$。对于$u = 1$，这是$cx = xc$。因此$c$与生成元可交换，是中心元素。所以$\mathbb{C}[c]$位于中心。

*中心元素给出一个多项式。* 设$z$是中心元。它与$h$交换，所以由@eq:pbw-weight
$$ z = \sum_{a \ge 0} f^a g_a(h) e^a $$ {#eq:pbw-weight-zero}
其中的多项式$g_a$只有有限多个不是$0$。在$M(\lambda)$中，有$ev_0 = 0$和$hv_0 = \lambda v_0$，所以$zv_0 = g_0(\lambda)v_0$。因为$z$与$f$、$v_i = f^iv_0/i!$交换，所以$z$在整个$M(\lambda)$上以标量$g_0(\lambda)$作用。在$V(m)$上同样成立，其中$\lambda = m$。

*$g_0$的对称性。* 设$m \ge 0$是整数。在$M(m)$中，向量$w = v_{m+1}$满足$ew = (m - (m + 1) + 1)v_m = 0$和$hw = (m - 2(m + 1))w = (-m - 2)w$。所以$zw = g_0(-m - 2)w$。但$z$在$M(m)$上以$g_0(m)$作用，且$w \neq 0$。所以$g_0(m) = g_0(-m - 2)$。令$q(t) = g_0(t - 1)$。则对$t = 1, 2, 3, \dots$，有$q(t) = q(-t)$。有无穷多个零点的多项式是$0$，所以对所有$t$，有$q(t) = q(-t)$，而$q$是$t^2$的多项式。所以$g_0(\lambda)$是$(\lambda + 1)^2 = 2 \cdot \tfrac12\lambda(\lambda + 2) + 1$的多项式。所以对某个多项式$P$，有$g_0(\lambda) = P(\tfrac12\lambda(\lambda + 2))$。

*差为$0$。* 令$y = z - P(c)$。它是中心元，在每个$V(m)$上以$g_0(m) - P(\tfrac12m(m + 2)) = 0$作用。假设$y \neq 0$，并用新的多项式$g_a$把$y = \sum_a f^ag_a(h)e^a$中的式子写出来。设$a$是使$g_a \neq 0$成立的最小指标。当$m \ge a$时，把$y$作用于$v_a \in V(m)$。含$e^{a'}$的项（$a' > a$）给出$0$。由@eq:sltw-action，有$e^av_a = m(m - 1) \cdots (m - a + 1)v_0$，它不为$0$。并且$f^av_0 = a!\,v_a$。所以$0 = yv_a$是$g_a(m)v_a$的非零倍数，而且对所有整数$m \ge a$，有$g_a(m) = 0$。于是$g_a = 0$，矛盾。所以$z = P(c)$。

*独立性。* 若$P(c) = 0$对多项式$P$成立，则$P(\tfrac12m(m + 2)) = 0$对所有$m \ge 0$成立。因此$P = 0$。
:::

@exr:pbw-center-sl2用首项再次求出中心。

## 有限维模

一个无限维代数可能除以$0$以外没有有限维模。特征为$0$的 Weyl 代数$A_1(k)$就是一个例子（@prop:lmod-weyl-no-finite）。它的关系$\partial x - x\partial = 1$看起来像规则@eq:pbw-sl2-rules，并且由@ex:pbw-weyl-graded可知，它的分次代数也是多项式环。但交换子的迹为$0$，而$1$的迹等于维数。在$U(\mathfrak{sl}_2)$中，没有交换子是非零标量：@ex:pbw-counit的同态$\varepsilon$把每个交换子都送到$0$。在$\mathbb{C}$上，每个维数$m + 1 \ge 1$都有一个不可约模$V(m)$（@thm:sltw-classification）。分次代数看不出这个差别（@fig:pbw-weyl-compare）。

::: figure fig:pbw-weyl-compare {fig=a9-pbw-weyl-compare width=0.9}
特征为$0$的两个代数，其分次代数都是多项式环。$\mathbb{C}$上的$U(\mathfrak{sl}_2)$在每个维数$1, 2, 3, \dots$都有一个不可约模。Weyl 代数没有非零有限维模。
:::

::: check chk:pbw-sl2
1. 把$h^2f$和$eh^2$写成$f < h < e$的 PBW 基下的形式。
2. $c^2 - 4c$在$V(2)$上作用的标量是什么？$c^2 - 4c = 0$在$U(\mathfrak{sl}_2)$中吗？
3. 找出一个属于$U(\mathfrak{sl}_2)$且与$h$可交换但不是中心元素的元素。
:::
