---
title: 维塔利覆盖引理
---

要估计球并集的测度，我们希望得到两两不相交的球，因为它们的测度可以相加。从一族相互重叠的球中，我们挑出不相交的球，代价是乘上一个常数。下面的**维塔利覆盖引理**做的就是这件事。对球$B = B(x, r)$，记$3B = B(x, 3r)$，于是由@prop:omeas-dilation得$m(3B) = 3^n m(B)$。

::: theorem thm:ldiff-vitali-lemma (维塔利覆盖引理)
1. 设$B_1, \dots, B_k$为$\mathbb{R}^n$中的开球。其中一些，即$B_{i_1}, \dots, B_{i_j}$，互不相交且满足
$$ \bigcup_{i=1}^{k} B_i \subseteq \bigcup_{l=1}^{j} 3 B_{i_l} , \qquad m\Big( \bigcup_{i=1}^{k} B_i \Big) \le 3^n \sum_{l=1}^{j} m(B_{i_l}) . $$ {#eq:ldiff-vitali}
2. 设$\mathcal{F}$是$\mathbb{R}^n$中任意一族开球，其半径有界。则$\mathcal{F}$包含一个可数子族$\mathcal{G}$，其中的球两两不相交，且满足$\bigcup_{B \in \mathcal{F}} B \subseteq \bigcup_{B \in \mathcal{G}} 5B$。
:::

第1部分的证明是一种贪心选择。@alg:ldiff-vitali中说明了这一点，@fig:ldiff-vitali则展示了其应用。

::: algorithm alg:ldiff-vitali (不相交球的贪心选择)
1. 给定开球 $B_1, \dots, B_k$
2. 将它们按半径从大到小排序，开始时一个球也不选
3. 按这个顺序检查每个球：如果它不与已选的球相交，就选它
4. 输出选出的球
:::

```go file=examples/N6/maximal/maximal.go region=vitali
for _, i := range order {
    ok := true
    for _, j := range chosen {
        if balls[i].Meets(balls[j]) {
            ok = false
            break
        }
    }
    if ok {
        chosen = append(chosen, i)
    }
}
```

::: figure fig:ldiff-vitali {fig=n6-ldiff-vitali width=0.8}
平面上的十二个圆盘（灰色）。贪心选择保留了其中以强调色标出的四个圆盘，它们两两不相交。把每个所选圆盘的半径扩大三倍（虚线），就能盖住全部十二个圆盘。
:::

::: proof
在第1部分中，由第3步可知所选球两两不相交。设$B = B(x, r)$是一个未被选中的球。它与一个在它之前选中的球$B' = B(x', r')$相交，所以$r' \ge r$。对$y \in B$和一点$z \in B \cap B'$，
$$ |y - x'| \le |y - x| + |x - z| + |z - x'| < 2r + r' \le 3r' , $$
所以$B \subseteq 3B'$。每个选中的球都包含在自己的三倍球里，因此所有球的并集包含在所有三倍球的并集中。于是
$$ m\Big( \bigcup_i B_i \Big) \le \sum_l m(3 B_{i_l}) = 3^n \sum_l m(B_{i_l}) . $$
第二部分是@exr:ldiff-vitali-proof。
:::

算法把每个球与已选的球比较，所以排序后最多测试$k^2$次。半径的顺序很重要。先选中一个小球，可能挡住一个大球，而这个大球不一定在小球的三倍球里。在第2部分中，半径必须有界：对$k = 1, 2, \dots$，球$B(0, k)$两两相交，所以$\mathcal{G}$只有一个球，而$5B$有界。

::: check chk:ldiff-vitali-lemma
1. 对$\mathbb{R}$中的区间$(0, 2)$、$(1, 4)$和$(3.5, 4.5)$应用@alg:ldiff-vitali。它选哪个？检验@eq:ldiff-vitali。
2. 在$\mathbb{R}$上，给出两个区间$I \subseteq J$，使得先选$I$会使$J$不再包含于$3I$。
:::
