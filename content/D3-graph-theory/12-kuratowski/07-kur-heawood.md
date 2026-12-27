---
title: 曲面上的图
---

非平面图仍可能在别的曲面上画出无交叉的画法，例如在环面上。对于这类曲面上的着色，P. J. 希伍德在1890年找到了一个上界 [@heawood1890]。除克莱因瓶之外，在所有闭曲面上这个上界都恰好是正确答案；在克莱因瓶上它给出7，但实际上6种颜色就够了。对于球面，这个上界就是四色定理，而他的论证并不能证明它。本节用一个组合对象——旋转系统——来描述曲面上的画法，除定义外不需要任何拓扑知识。

## 旋转系统

在平面上画一个图，观察顶点$v$处各边的逆时针顺序。每个顶点的这种顺序已经确定了所有的面。沿一条边从$u$走到$v$，然后在$v$处转向在$v$的顺序中排在$vu$之后的那条边。这样的走法绕着一个面行走，且该面在走法的右侧。

::: definition def:kur-rotation-system (旋转系统)
图$G$的一个**旋转系统**，是指为每个顶点$v$选取邻集$N(v)$的一个循环顺序。一个[标箭]{.idx}是带方向的边，对边$uv$记作$(u, v)$。在$(u, v)$之后的标箭是$(v, w)$，其中$w$在$v$的循环顺序中紧接在$u$之后。**面走**是在这条规则下的标箭圈。我们用$f$表示面走的个数。
:::

::: lean def:kur-rotation-system
:::

这条规则是标箭的一个置换：在$(v, w)$之前的标箭是$(u, v)$，其中$u$在$v$处排在$w$之前。因此每个标箭恰好属于一个面走。@alg:kur-faces遵循这条规则。

::: algorithm alg:kur-faces (面追踪)
输入：一个图的旋转系统。

1. 将所有箭头标记为未使用
2. 对每个未使用的标箭$d$：从$d$出发按规则走，直到回到$d$，把沿途的标箭标记为已使用，并将它们作为一条面走输出
:::

函数`Faces`在`examples/D3/planarity`中存储了每个邻居在循环顺序中的位置，因此每一步的平均时间是常数：

```go file=examples/D3/planarity/planarity.go region=faces
used := make([]map[int]bool, n)
for v := range used {
    used[v] = make(map[int]bool)
}
var faces [][][2]int
for u := range r {
    for _, v := range r[u] {
        if used[u][v] {
            continue
        }
        var face [][2]int
        for a, b := u, v; !used[a][b]; {
            used[a][b] = true
            face = append(face, [2]int{a, b})
            w := r[b][(pos[b][a]+1)%len(r[b])] // the neighbour after a around b
            a, b = b, w
        }
        faces = append(faces, face)
    }
}
```

取$K_4$，顶点为$0, 1, 2, 3$。顺序$0: (1, 2, 3)$、$1: (0, 3, 2)$、$2: (0, 1, 3)$、$3: (0, 2, 1)$来自一个平面画法，它们给出4条长度为3的面走。如果每个顶点改为按递增顺序列出邻点，则从$(0, 1)$出发的面走是$(0,1), (1,2), (2,3), (3,0)$，其余8个标箭构成一条长度为8的面走。因此对这个旋转系统有$f = 2$。

## 亏格

平面中连通图的画法由欧拉公式得面数为$n - m + f = 2$。对其他旋转系统，$n - m + f$更小，并且以2为步长递减。

::: theorem thm:kur-genus-integer (旋转系统的欧拉不等式) {lean="none: needs rotation systems and counts of faces; the proof is long"}
对于一个连通图的旋转系统，$2 - n + m - f$是偶数且至少为0。
:::

::: proof
我们把孤立顶点算作它自己的面走，并证明$\Phi = n - m + f - 2c$是偶数且至多为0，其中$c$是连通分支的个数。对连通图，这就是结论。从旋转系统中删去一条边$uv$，即从$u$的顺序中删去$v$，从$v$的顺序中删去$u$。设$d = (u, v)$，$d' = (v, u)$。于是$d$之前的标箭改为指向$d'$之后的标箭，$d'$之前的标箭改为指向$d$之后的标箭，其余步骤不变。

如果$d$和$d'$位于两个不同的面走，这两条走合并为一条，且$f$减少1。这里$uv$不是桥，因为沿桥离开的走必须沿同一桥返回。所以$\Phi$不变。如果$d$和$d'$位于同一条走$d, A, d', B$中，它会分裂为两条走$A$和$B$，且$f$增加1。然后$\Phi$增加2，或在$uv$是桥时保持不变，且$c$增加1。当所有边都消失时，$\Phi = n - 0 + n - 2n = 0$成立。因此$\Phi$最初是偶数，且最多为0。
:::

::: definition def:kur-genus (亏格)
连通图旋转系统的**亏格**为$g = (2 - n + m - f)/2$。连通图$G$的亏格$\gamma(G)$是它的所有旋转系统的亏格的最小值。
:::

::: lean def:kur-genus
:::

给亏格为$g$的旋转系统的每条面走粘上一个多边形。结果是一个闭曲面，即一个带$g$个柄的球面，图无交叉地画在它上面。亏格为0的旋转系统就是平面中的画法，连通图是平面图当且仅当$\gamma(G) = 0$。我们不从拓扑学证明这些事实。G. 贡蒂耶的四色定理形式化证明直接把方程$n - m + f = 2$本身作为平面图的定义 [@gonthier2008]，第8节会再回到这一点。

$K_4$采用递增顺序的旋转系统具有$g = (2 - 4 + 6 - 2)/2 = 1$，因此它位于环面上。`examples/D3/planarity`中的测试遍历了$K_5$、$K_{3,3}$和彼得森图的所有旋转系统，并发现它们的亏格都是1。

@prop:planar-edge-bound中的界可以推广到所有曲面。在有$n \ge 3$个顶点的简单图中，每条面走的长度至少为3。因此$3f \le 2m$，而$n - m + 2m/3 \ge 2 - 2g$给出
$$ m \le 3(n - 2 + 2g) . $$ {#eq:kur-genus-edges}
因此对每个这样的图有$\gamma(G) \ge (m - 3n + 6)/6$。

## 希伍德界

对一个整数$g \ge 0$，数
$$ H(g) = \left\lfloor \frac{7 + \sqrt{1 + 48 g}}{2} \right\rfloor $$ {#eq:kur-heawood}
是$g$的**希伍德数**。于是$H(0) = 4$、$H(1) = 7$、$H(2) = 8$、$H(3) = 9$。数$h = H(g)$是满足$(h - 3)(h - 4) \le 12 g$的最大整数。

::: theorem thm:kur-heawood (希伍德定理) {lean="none: needs graphs on surfaces and Euler's formula for them"}
设$g \ge 1$，$G$是一个图，其每个连通分支的亏格都至多为$g$。则$\chi(G) \le H(g)$。
:::

::: proof
设$h = \chi(G)$，并假设$h \ge 8$；否则$h \le 7 = H(1) \le H(g)$。$G$的某个分支图的色数为$h$，并含有一个$h$-临界子图$G'$，它是连通的。将该分支图亏格至多为$g$的一个旋转系统限制到$G'$上。由@thm:kur-genus-integer的证明可知，删去边和顶点不会使$\Phi$减小，所以限制后的系统亏格至多为$g$。由@thm:vcol-critical-degree，$G'$的每个顶点的度数至少为$h - 1$。取$G'$和@eq:kur-genus-edges分别为$n$和$m$，
$$ (h - 1)\, n \le 2m \le 6n - 12 + 12 g , \qquad \text{so} \qquad h - 7 \le \frac{12 g - 12}{n} \le \frac{12 g - 12}{h} , $$
因为$n \ge h$且$12 g - 12 \ge 0$。因此$h^2 - 7h + 12 \le 12 g$，即$(h - 3)(h - 4) \le 12 g$，从而$h \le H(g)$。
:::

当$g = 0$时，最后一步失效，因为$12 g - 12 < 0$，而且界$H(0) = 4$就是四色定理。所以，在具有$g$个环柄的球面中，只有情形$g = 0$是海伍德论证得不出正确结论的情形。

::: corollary cor:kur-k7-torus (环面上的七种颜色) {lean="none: needs graphs on the torus; the drawing of K_7 is explicit but long"}
环面上的图都是7-可染色的，而且$K_7$画在环面上。
:::

::: proof
第一个结论就是@thm:kur-heawood取$H(1) = 7$的情形。至于第二个断言，取顶点$0, \dots, 6$，对每个$i$按模7取循环顺序$i + 1, i + 5, i + 4, i + 6, i + 2, i + 3$。@alg:kur-faces给出14条面行走，长度都是3，并且$g = (2 - 7 + 21 - 14)/2 = 1$。
:::

@fig:kur-torus把这个旋转系统画在一个对边粘合的正方形上，这个正方形就是环面。所以，7是环面的确切答案。G. 林格尔和 J. W. T. 扬斯在1968年完成了完全图亏格的计算[@ringel1968]。

::: theorem thm:kur-ringel-youngs ($K_n$的亏格) {lean="none: needs graphs on surfaces; the proof is very long"}
对于$n \ge 3$，$\gamma(K_n) = \lceil (n - 3)(n - 4)/12 \rceil$。
:::

取$h = H(g)$，则$(h - 3)(h - 4) \le 12 g$，于是$K_h$的亏格至多为$g$，需要$h$种颜色。因此$H(g)$对每个$g \ge 1$都是精确的，如@fig:kur-heawood所示。

::: figure fig:kur-torus {fig=d3-kur-torus width=0.55}
$K_7$画在环面上。正方形的对边粘合。顶点$i$位于点$(i/7, 3i/7)$，按模1计算。边沿$(1, 3)/7$、$(2, -1)/7$和$(3, 2)/7$三个方向延伸，14个面都是三角形。每两个顶点都相邻，所以需要7种颜色。
:::

::: figure fig:kur-heawood {fig=d3-kur-heawood width=0.7}
$H(g)$是关于$g = 0, 1, \dots, 10$（点）的希伍德数，它位于曲线$(7 + \sqrt{1 + 48g})/2$的下方。当$g \ge 1$时，它等于亏格为$g$的图的最大色数。在$g = 0$处，界4需要四色定理。
:::

::: check chk:kur-heawood
1. 计算 $H(4)$ 和 $H(5)$。
2. 使用@eq:kur-genus-edges证明$K_8$不在环面上。
3. 一个连通图有10个顶点和20条边，它的一个旋转系统有8条面行走。它的亏格是多少？
:::
