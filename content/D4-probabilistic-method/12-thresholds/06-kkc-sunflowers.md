---
title: 向日葵
---

@sec:kkc-park-pham的证明思路最早出现在另一个问题中，即 Erdős 和 Rado 的向日葵问题。2019 年，Alweiss、Lovett、Wu 和 Zhang 在六十年后首次取得重大进展[@alweiss2021]。他们的工具是一条关于扩散族的引理，Frankston、Kahn、Narayanan 和 Park 以及 Park 和 Pham 的证明都由它发展而来。

::: definition def:kkc-sunflower (向日葵)
设$r \ge 1$。由$r$个不同集合$S_1, \dots, S_r$构成的集族称为有$r$个花瓣的**向日葵**，如果所有两两交集$S_i \cap S_j$（$i \ne j$）都是同一个集合$K$。集合$K$称为*核*，集合$S_i \setminus K$称为*花瓣*。
:::

::: lean def:kkc-sunflower
:::

向日葵的花瓣两两不相交，因为同时落在两个花瓣中的点也在它们的交集中，从而在$K$中。反之，若不同的集合都含$K$，且它们在$K$外的部分两两不相交，则这些集合构成向日葵。两两不相交的集合构成核为空的向日葵。一个集合是只有一个花瓣的向日葵，任意两个不同的集合构成有两个花瓣的向日葵。@fig:kkc-sunflower给出了一个例子。

::: figure fig:kkc-sunflower {fig=d4-kkc-sunflower width=0.5}
一个有$3$个花瓣的向日葵。集合$S_1$、$S_2$和$S_3$各有$4$个点。中心两个较大的点构成核$K$，三个集合都含有它。每个集合的另外两个点构成它的花瓣，各花瓣互不相交。
:::

## Erdős 和 Rado 的界

::: theorem thm:kkc-erdos-rado (Erdős 和 Rado)
设$w \ge 0$且$r \ge 1$。由超过$w! \, (r - 1)^w$个不同集合构成的集族，若每个集合的大小为$w$，则含有一个有$r$个花瓣的向日葵。
:::

::: proof
当$r = 1$时，任何一个成员都是向日葵。设$r \ge 2$，并对$w$作归纳。当$w = 0$时，大小为$0$的集合只有$\emptyset$，所以由不同集合构成的大小为$0$的集族至多有$1 = 0! \, (r - 1)^0$个成员，无需证明。

设$w \ge 1$，设$\mathcal{A}$是由超过$w! \, (r - 1)^w$个大小为$w$的不同集合构成的集族。选取一个极大的子族$D_1, \dots, D_k$，其成员两两不交。若$k \ge r$，则$D_1, \dots, D_r$是核为空的向日葵。否则$k \le r - 1$，并集$U = D_1 \cup \dots \cup D_k$至多有$w (r - 1)$个点。$\mathcal{A}$的每个成员都与$U$相交，否则它可以加入这个两两不交的子族。所以某个点$x \in U$属于超过
$$ \frac{w! \, (r - 1)^w}{w (r - 1)} = (w - 1)! \, (r - 1)^{w-1} $$
个$\mathcal{A}$的成员。从这些成员中去掉$x$。所得集合互不相同，大小为$w - 1$，个数超过$(w - 1)! (r - 1)^{w-1}$。由归纳假设，其中$r$个构成向日葵，核为$K$。再把$x$加回去，就得到$\mathcal{A}$中$r$个不同的成员，它们两两的交集都是$K \cup \{x\}$。
:::

::: lean thm:kkc-erdos-rado
:::

该界不可能低于$(r - 1)^w$。取$w$个互不相交的块，每块有$r - 1$个点，以及$(r - 1)^w$个在每个块中各取一个点的集合。假设其中有$r$个构成一个向日葵。它们彼此不同，因此在某个块$B$中，它们并非全都选取同一个点。如果其中两个在$B$中选取了同一个点，那么该点将位于核中，于是它们将全都选取它。所以这$r$个集合在只有$r - 1$个点的$B$中选取了$r$个不同的点。因此该族不含有$r$瓣的向日葵。Erdős 和 Rado 猜想$C_r^w$个集合就足够，其中常数$C_r$仅依赖于$r$[@erdosrado1960]。这就是*向日葵猜想*。OpenAI 于 2026 年 11 月 24 日的一篇预印本声称证明了这个猜想，并针对此处给出的陈述给出了 Lean 形式化证明 [@openai2026b]。撰写本文时该预印本尚未经过同行评审，本章不使用它。该预印本留下了一个未解决的问题：是否存在一个$C_r$可以具有$r$阶。

## 寻找向日葵

程序可以通过搜索在小型集族中找到向日葵。它先固定向日葵的前两个成员，从而确定核，再依次加入成员。

::: algorithm alg:kkc-sunflower (寻找一朵有$r \ge 2$瓣的向日葵)
1. 将家族中的集合排序，并去除重复的集合。
2. 对于每一对成员$a < b$：将$K = a \cap b$和所选列表都设为$(a, b)$
3. 在最后选定的成员之后扩展列表，加入成员$c$，使得$K \subseteq c$且$c \setminus K$避开已选的花瓣；当不存在这样的$c$时，跳回。 # wait
4. 当列表有$r$个成员时，停止列出；如果每一对都失败，则报告不存在。
:::

```go file=examples/D4/thresholds/thresholds.go region=sunflower
var pick []uint32
var grow func(start int, kernel, petals uint32) bool
grow = func(start int, kernel, petals uint32) bool {
    if len(pick) == r {
        return true
    }
    for k := start; k < len(fam); k++ {
        c := fam[k]
        if c&kernel == kernel && c&petals == 0 { // c meets each chosen set in the kernel
            pick = append(pick, c)
            if grow(k+1, kernel, petals|c&^kernel) {
                return true
            }
            pick = pick[:len(pick)-1]
        }
    }
    return false
}
for i, a := range fam {
    for j := i + 1; j < len(fam); j++ {
        b := fam[j]
        kernel := a & b
        pick = []uint32{a, b}
        if grow(j+1, kernel, (a|b)&^kernel) {
            return pick
        }
    }
}
```

搜索已完成。如果$S_1 < \dots < S_r$按排序顺序构成太阳花，那么这一对$(S_1, S_2)$给出它的核，而步骤3可按顺序选取$S_3, \dots, S_r$。其时间复杂度约为$|\mathcal{A}|^r$，因此适用于小型家族。测试会检查给定家族上的搜索过程，并验证三角形的三条边不包含具有$3$个花瓣的太阳花。它们还检查@thm:kkc-erdos-rado在$w = 2$和$r = 3$时为$100$，其中$9 > 2! \cdot 2^2$是随机家族中集合对的数量。

## 散射族与更好的界

@thm:kkc-erdos-rado的证明丢失了因子$w!$，因为每一步只能说明某个点属于许多成员。Alweiss、Lovett、Wu 和 Zhang 用二分法代替了这一步。要么存在非空集合$T$，它属于很大一部分成员，于是证明转向由更小集合组成的族$\{ S \setminus T : T \subseteq S \in \mathcal{A} \}$，如上所述；要么不存在这样的$T$，此时$\mathcal{A}$在@def:kkc-spread的意义下是散射的。在第二种情形下，将基础集随机分成$r$个分布相同的部分。散射引理表明，当族足够散射时，每一部分包含$\mathcal{A}$中一个成员的概率大于$1 - 1/r$。因此以正概率所有$r$个部分都包含一个成员，而这$r$个成员互不相交：这是一个核为空的太阳花。

散射引理的最精确形式如下。若一个由大小为$w$的集合组成的族是$\tau$-散射的，则对一个足够大的常数$C$，密度为$C \tau \ln w$的随机集合包含一个成员的概率接近$1$。若以概率$1/2$代替接近$1$的概率，这就是@cor:kkc-fknp，而@lem:kkc-fragment的证明是同一种计数的更精确形式。

::: theorem thm:kkc-alwz (Alweiss、Lovett、Wu 和 Zhang 的定理) {lean="none: a cited result, stated without proof in the book"}
存在常数$C$，使得对所有$r \ge 2$和$w \ge 3$，任何由超过$(C r^3 \ln w \ln \ln w)^w$个互不相同、大小为$w$的集合组成的族都包含一个具有$r$个花瓣的太阳花[@alweiss2021]。
:::

A. Rao 给出了一个简短证明，界为$(C r \ln (r w))^w$[@rao2020]，T. Bell、S. Chueluecha 和 L. Warnke 将其改进为$(C r \ln w)^w$[@bellchueluecha2021]。太阳花猜想要求去掉因子$\ln w$。@fig:kkc-sunflower-bounds比较了这些界的增长速度。

::: figure fig:kkc-sunflower-bounds {fig=d4-kkc-sunflower-bounds width=1}
具有$r = 3$个花瓣的太阳花的上界，以集合数量的$w$次根表示（对数坐标轴）。陡峭曲线是$(w!)^{1/w} (r - 1)$，来自@thm:kkc-erdos-rado，它按$w$增长。平直线$r - 1$是下界例子。虚线$r^3 \ln w \ln \ln w$和点线$r \ln w$分别是@thm:kkc-alwz的形式以及 Bell、Chueluecha 和 Warnke 的界在$C = 1$时的形式。它们的常数不是显式的，所以这两条曲线只表示关于$w$的增长。取$C = 1$时，虚线在$4 \le w \le 386$时位于陡峭曲线上方，从$w = 387$起位于其下方。
:::

::: check chk:kkc-sunflowers
1. 集合族$\{1, 2, 3\}$、$\{1, 4, 5\}$、$\{1, 6, 7\}$、$\{2, 4, 6\}$包含具有$3$个花瓣的太阳花吗？
2. 在@thm:kkc-erdos-rado的归纳步骤中，为什么去掉$x$后这些集合互不相同？
3. 对于$w = 1$，@thm:kkc-erdos-rado说的是什么？这个界是最优的吗？
:::
