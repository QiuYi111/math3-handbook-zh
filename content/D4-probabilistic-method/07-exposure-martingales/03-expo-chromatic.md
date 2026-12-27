---
title: 染色数只取少数几个值
---

色数是顶点利普希茨的，因此@cor:expo-graph-lipschitz的第2部分给出了均值周围一个大小为$\sqrt{n}$的窗口。对于稀疏图，Shamir 和 Spencer@shamirspencer1987找到了一个小得多的窗口。他们把该推论应用到了破坏少色染色的顶点个数上。

## 鞅的路径

@fig:expo-paths展示了$\chi$在六个顶点上的顶点暴露鞅。路径从均值出发，每一步揭示一个新顶点与先前各顶点之间的配对。

::: figure fig:expo-paths {fig=d4-expo-paths width=1}
$G(6, 1/2)$的色数的顶点暴露鞅$Y_1, \dots, Y_6$，沿20个抽样图（种子11）。均值是精确的，取遍$[6]$上的全部$2^{15}$个图。每条路径都从$\mathbb{E}\chi = 98513/32768 \approx 3.01$出发，每一步至多移动1。对4、11和5个图，路径分别终止于2、3和4。
:::

某种搜索求出了一个60个顶点的图的色数。

::: algorithm alg:expo-chromatic-exact (精确的染色数)
1. 设$b = n$，因为$n$种颜色总是够用；令$\mathrm{place}(0)$表示尚未有顶点染色；这里$\mathrm{place}(u)$使用$u$种颜色，执行步骤2到4
2. 如果每个顶点都有一个颜色，则$b = u$并返回
3. 选一个未着色的顶点$v$，使其已着色的邻点所显示的颜色种类最多
4. 对每种颜色$c = 1, \dots, \min(u + 1, b - 1)$，若$v$没有邻点使用它：给$v$涂上颜色$c$，执行$\mathrm{place}(\max(u, c))$，并去掉$v$的颜色
5. 返回 $b$
:::

一种新的颜色始终是颜色$u + 1$，因此搜索不会尝试仅颜色名称不同的着色方案。每条分支在需要$b$种颜色时停止，因此最后找到的着色方案使用最少的颜色数。

```go file=examples/D4/martingale/martingale.go region=chromatic
// ChromaticNumber gives the least number of colors of a proper coloring of g, for at most MaxChromatic vertices.
// It colors next the vertex that sees the most colors, tries the colors in order, and stops a branch that uses as
// many colors as the best coloring found so far.
func ChromaticNumber(g Graph) (int, error) {
    if g.N < 0 || g.N > MaxChromatic {
        return 0, ErrSize
    }
    color := make([]int, g.N) // 0 means not colored yet
    best := g.N
    var place func(done, used int)
    place = func(done, used int) {
        if done == g.N {
            best = used
            return
        }
        v, seen := -1, -1
        for w := 0; w < g.N; w++ {
            if color[w] != 0 {
                continue
            }
            var mask uint64
            for u := 0; u < g.N; u++ {
                if color[u] != 0 && g.HasEdge(u, w) {
                    mask |= 1 << uint(color[u])
                }
            }
            if s := bits.OnesCount64(mask); s > seen {
                v, seen = w, s
            }
        }
        for c := 1; c <= used+1 && c < best; c++ {
            free := true
            for u := 0; u < g.N; u++ {
                if color[u] == c && g.HasEdge(u, v) {
                    free = false
                    break
                }
            }
            if free {
                color[v] = c
                place(done+1, max(used, c))
                color[v] = 0
            }
        }
    }
    place(0, 0)
    return best, nil
}
```

测验`TestChromaticEdgeLipschitz`在100个图$G(20, 1/2)$（种子为7）中随机更换一对元素，并验证$\chi$的变化不超过1。`TestChromaticKnown`检验空图、路径、环$C_7$、完全图$K_7$以及彼得森图。

## 小集合是三染色的

在稀疏随机图中，少量顶点所张成的子图只有少数边。一个需要四种颜色的图必有一个部分是稠密的，因此少量顶点最多需要三种颜色。

::: lemma lem:expo-three-colorable (小集合是3可着色的)`; the proof is long"}
设$\alpha > 5/6$和$c > 0$为固定值，且设$p = n^{-\alpha}$。则以高概率，$G(n, p)$的任意至多$c \sqrt{n}$个顶点所构成的子图是3可着色的。
:::

::: proof
假设某个集合$S$满足$|S| \le c \sqrt{n}$，且它张成的图不可3染色。选取极小的$T \subseteq S$，使$G[T]$不可3染色，并令$t = |T|$。每个顶点$v$在$T$中至少有3个邻点在$T$中。否则，根据$T$的极小性，$G[T \setminus \{v\}]$可以用3种颜色染色；再给$v$一种其至多两个邻点都没有用的颜色。所以$G[T]$至少有$3t/2$条边。另外$t \ge 4$，因为至多3个顶点的图都是3可着色的。

设$m = \lceil 3t/2 \rceil$。一个包含$t$个顶点的顶点集，其至少包含$m$条边的概率至多为$\binom{\binom{t}{2}}{m} p^m$。在$\binom{a}{m} \le (ea/m)^m$和$\binom{t}{2} \le t^2/2$下，这至多为$(e t^2 p/(2m))^m \le (etp/3)^m$。对于$t \le c\sqrt{n}$，当$n$足够大时有$etp/3 \le ec n^{1/2 - \alpha}/3 < 1$，因此$(etp/3)^m \le (etp/3)^{3t/2}$。由并集界（P1，@thm:union-bound），
$$ \mathbb{P}(\text{some } S \text{ fails}) \le \sum_{t=4}^{\lfloor c\sqrt{n} \rfloor} \binom{n}{t} \Big( \frac{etp}{3} \Big)^{3t/2} \le \sum_{t=4}^{\lfloor c\sqrt{n} \rfloor} \Big( \frac{en}{t} \Big)^t \Big( \frac{etp}{3} \Big)^{3t/2} . $$
$t$次幂的底数为
$$ \frac{e^{5/2}}{3^{3/2}} \, n \, t^{1/2} \, p^{3/2} \le \frac{e^{5/2} c^{1/2}}{3^{3/2}} \, n^{5/4 - 3\alpha/2} = q . $$
由于$\alpha > 5/6$，指数$5/4 - 3\alpha/2$为负，且$q \to 0$。该和至多为$\sum_{t \ge 4} q^t = q^4/(1 - q)$，它趋于0。
:::

## 沙米尔与斯宾塞定理

::: theorem thm:expo-shamir-spencer (稀疏图的四个值) {lean="none: rests on lem:expo-three-colorable and martingale concentration"}
设$\alpha > 5/6$为固定值，且设$p = n^{-\alpha}$。则存在整数$u = u(n)$，使得
$$ \mathbb{P}\big( u \le \chi(G(n, p)) \le u + 3 \big) \to 1 \qquad \text{as } n \to \infty . $$
:::

::: proof
设 $G = G(n, p)$，固定 $\varepsilon$ 与 $0 < \varepsilon < 1$。设 $u = u(n, \varepsilon)$ 为满足 $\mathbb{P}(\chi(G) \le u) > \varepsilon$ 的最小整数。则 $\mathbb{P}(\chi(G) \le u - 1) \le \varepsilon$，因此 $\mathbb{P}(\chi(G) \ge u) \ge 1 - \varepsilon$。

设$Y(H)$为图$H$中顶点集$S$的最小大小，使得$H - S$可用$u$种颜色染色。则$Y$是顶点利普希茨的。若$H$与$H'$在除顶点$v$外处处一致，且$S$对$H$成立，则$H' - (S \cup \{v\})$是$H - S$的子图，所以$S \cup \{v\}$对$H'$成立，$Y(H') \le Y(H) + 1$。

设 $\lambda = \sqrt{\ln(1/\varepsilon)/2}$，使得 $e^{-2\lambda^2} = \varepsilon$，且设 $w = \lambda \sqrt{n - 1}$。假设 $\mathbb{E}Y \ge w$。则@cor:expo-graph-lipschitz的第2部分的下尾给出
$$ \mathbb{P}(\chi(G) \le u) = \mathbb{P}(Y = 0) \le \mathbb{P}(Y - \mathbb{E}Y \le -w) \le \varepsilon , $$
这与$u$的选取矛盾。所以$\mathbb{E}Y < w$，而上尾给出$\mathbb{P}(Y \ge 2w) \le \mathbb{P}(Y - \mathbb{E}Y \ge w) \le \varepsilon$。

所以以至少$1 - \varepsilon$的概率，存在一个顶点数少于$2w \le 2\lambda \sqrt{n}$的集合$S$，使$G - S$可用$u$种颜色染色。由@lem:expo-three-colorable取$c = 2\lambda$，以高概率，每个这样的$S$都张成3可着色的图。再给$S$用三种新颜色，就得到$G$的一种$u + 3$色染色。因此
$$ \mathbb{P}\big( u(n, \varepsilon) \le \chi(G) \le u(n, \varepsilon) + 3 \big) \ge 1 - 2\varepsilon - o(1) . $$

还需去掉$\varepsilon$。对于$j \ge 2$，选取$n_j$，使得上面取$\varepsilon = 1/j$时的概率对所有$n \ge n_j$至少为$1 - 3/j$，且满足$n_2 < n_3 < \cdots$。对于$n_j \le n < n_{j+1}$，令$u(n) = u(n, 1/j)$；对于$n < n_2$，令$u(n) = 1$。对于$n \ge n_j$，该概率至少为$1 - 3/j$，因此趋于1。
:::

证明过程从未找出$u$。它只说明$\chi$的分布大部分质量集中在四个连续整数上。Shamir 和 Spencer 证明的是五个值，四个值的形式见@alon2016。T. Łuczak 对$\alpha > 5/6$证明了两个连续值@luczak1991，N. Alon 和 M. Krivelevich 将其推广到所有$\alpha > 1/2$@alonkrivelevich1997。Shamir 和 Spencer 还证明了每个$\alpha > 1/2$的取值个数有界（@exr:expo-bounded-values）。

::: check chk:expo-chromatic
1. 在@thm:expo-shamir-spencer的证明中，为何是$\mathbb{P}(Y = 0) = \mathbb{P}(\chi(G) \le u)$？
2. 对于$\varepsilon = 0.01$，求$\lambda$以及@lem:expo-three-colorable中证明所用的常数$c$。
3. 为什么@lem:expo-three-colorable对$p = 1/2$不成立？
:::
