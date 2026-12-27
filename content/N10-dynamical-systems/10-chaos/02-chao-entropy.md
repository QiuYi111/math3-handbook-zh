---
title: 拓扑熵
---

假设我们用一台分辨不出距离小于 $\varepsilon$ 的两点的仪器，观察 $f$ 的一条轨道 $n$ 步。我们能分辨出多少条轨道？对于倍增映射 $D$，@fig:chao-separated表明，在分辨率 $\frac14$ 下，$16$ 个点 $j/16$ 经过 $3$ 步后都能被区分开，尽管其中有些点的距离小于 $\frac14$。每走一步，小距离就加倍，所以每多走一步，可区分的轨道数就翻倍。拓扑熵就是这种增长的速率。

::: figure fig:chao-separated {fig=n10-chao-separated panels=1 width=0.8}
点 $j/16$、$0 \le j \le 15$ 在圆上经倍增映射作用，圆在 $0$ 处剪开。第 $i$ 行显示 $D^i(j/16)$，其中 $i = 0, 1, 2$。任意两点都在某一行中相距至少 $\frac14$，因此它们构成一个 $(3, \frac14)$-分离集；两行不够。点对 $0$、$\frac1{16}$ 在第 $2$ 行达到距离 $\frac14$，即括号中的值。
:::

设$f \colon X \to X$是紧度量空间的连续映射。对$n \ge 1$令
$$ d_n(x, y) = \max_{0 \le i < n} d(f^i(x), f^i(y)) , $$ {#eq:chao-bowen-metric}
前 $n$ 步中两条轨道之间的最大距离。这是 $X$ 上的一个度量，并且与 $d$ 给出相同的拓扑，因为每个 $f^i$ 都是连续的。

::: definition def:chao-separated (分离集与生成集)
设 $n \ge 1$ 和 $\varepsilon > 0$。一个集合 $E \subseteq X$ 是 $(n, \varepsilon)$-**分离集**，如果 $d_n(x, y) \ge \varepsilon$ 对所有 $x \ne y$ 在 $E$ 成立。一个集合 $F \subseteq X$ 是 $(n, \varepsilon)$-**生成集**，如果对每个 $x \in X$，存在一个 $y \in F$ 使得 $d_n(x, y) < \varepsilon$ 成立。设 $s(n, \varepsilon)$ 为一个 $(n, \varepsilon)$-分离集的最大点数，$r(n, \varepsilon)$ 为一个 $(n, \varepsilon)$-生成集的最小点数。
:::

这两个数都有限，因为对 $d_n$ 而言 $X$ 是紧的。不能再添加任何点的分离集是生成集；分离集中的两个点不可能都与同一点距离小于 $\frac\varepsilon2$。所以
$$ r(n, \varepsilon) \le s(n, \varepsilon) \le r(n, \tfrac\varepsilon2) . $$ {#eq:chao-r-s}

::: definition def:chao-entropy (拓扑熵)
设
$$ h(f, \varepsilon) = \limsup_{n \to \infty} \frac1n \log s(n, \varepsilon) . $$
它不会随着$\varepsilon$的减小而减小。$f$的**拓扑熵**是$h(f) = \lim_{\varepsilon \to 0} h(f, \varepsilon) = \sup_{\varepsilon > 0} h(f, \varepsilon)$，这是一个位于$[0, \infty]$中的数。
:::

由@eq:chao-r-s，把 $s(n, \varepsilon)$ 换成 $r(n, \varepsilon)$ 得到相同的极限。上界通常用生成集证明，下界用分离集证明，如下例。

::: example ex:chao-doubling-entropy (二倍映射)
在圆上，距离为 $d(x, y) = \min(|x - y|, 1 - |x - y|)$ 时，倍增映射使每个小于 $\frac14$ 的距离加倍。两点 $j 2^{-n-1} \ne k 2^{-n-1}$ 的距离至少为 $2^{-n-1}$，最多加倍 $n - 1$ 次后达到 $\frac14$ 或更大。因此这 $2^{n+1}$ 个点构成 $(n, \frac14)$-分离集，如@fig:chao-separated中 $n = 3$ 的情形，故 $h(D) \ge \log 2$。反之，设 $\varepsilon \le \frac14$。若 $d(x, y) < \varepsilon 2^{1-n}$，则对所有 $i < n$ 有 $d(D^i x, D^i y) = 2^i d(x, y) < \varepsilon$。因此点 $k \varepsilon 2^{1-n}$ 构成 $(n, \varepsilon)$-生成集，$r(n, \varepsilon) \le 2^{n-1}/\varepsilon + 1$，且 $h(D) = \log 2$。
:::

熵仅取决于拓扑结构。原因在于，它在半共轭下不会增长，而具有相同拓扑的不同度量会给出一个共轭，即恒等映射。

::: theorem thm:chao-entropy-conjugacy (熵与半共轭)
设$f \colon X \to X$和$g \colon Y \to Y$是紧度量空间的连续映射，设$\varphi$是从$f$到$g$的半共轭映射。则$h(g) \le h(f)$。若$\varphi$是共轭映射，则$h(g) = h(f)$。
:::

::: proof
设 $\varepsilon > 0$。映射 $\varphi$ 一致连续，所以存在 $\eta > 0$，使得当 $d(x, x') < \eta$ 时 $d(\varphi(x), \varphi(x')) < \varepsilon$。设 $F$ 是 $f$ 的 $(n, \eta)$-生成集。每个 $y \in Y$ 都是某个 $x$ 的 $\varphi(x)$，且存在 $x' \in F$，使得对 $i < n$ 有 $d(f^i x, f^i x') < \eta$。于是
$$ d(g^i(\varphi(x)), g^i(\varphi(x'))) = d(\varphi(f^i x), \varphi(f^i x')) < \varepsilon \qquad (0 \le i < n) . $$
因此 $\varphi(F)$ 是 $g$ 的 $(n, \varepsilon)$-生成集，且 $r_g(n, \varepsilon) \le r_f(n, \eta)$。结合@eq:chao-r-s得 $s_g(n, 2\varepsilon) \le r_g(n, \varepsilon) \le r_f(n, \eta) \le s_f(n, \eta)$，所以对每个 $\varepsilon$ 有 $h(g, 2\varepsilon) \le h(f, \eta) \le h(f)$。对于共轭，对 $\varphi^{-1}$ 同样论证。
:::

所以逻辑斯蒂映射$L$的熵等于帐篷映射的熵，由@prop:orb-tent-logistic可知。等距变换处于另一极端。

::: proposition prop:chao-rotation (旋转的熵为零)
每一个紧度量空间的等距变换都有熵 $0$。特别地，圆上的每一个旋转 $R_\alpha$都有 $h(R_\alpha) = 0$。
:::

::: proof
对于一个等距变换 $d_n = d$，所以 $s(n, \varepsilon) = s(1, \varepsilon)$对所有 $n$成立，且 $\frac1n \log s(n, \varepsilon) \to 0$。
:::

无理旋转有稠密轨道，熵却为 $0$：正熵需要分离，而旋转不能分离任何点。

对于符号动力系统，熵是第8章计算的词的增长速率。

::: theorem thm:chao-sft-entropy (有限型子移位的熵)
设$A$是一个不可约的$N \times N$矩阵，元素为$0$和$1$，佩龙根为$\lambda$。移位$\Sigma_A$的熵为$\log \lambda$。特别地，由$N$个符号构成的全移位，其熵为$\log N$。
:::

::: proof
设$W_m$为长度为$m$的允许词的个数。$A$的每一行都有一个$1$，所以每个允许词都能延拓成$\Sigma_A$中的一个点。固定$k \ge 1$，令$\varepsilon = 2^{-(k-1)}$。由@prop:symb-cylinders知，若两点在某一位$i < k$上不同，则$d \ge \varepsilon$；若两点在所有位置$i \le k$上都相同，则$d < \varepsilon$。

在每个长度为$n + k - 1$的允许圆柱中选取一个$\Sigma_A$中的点。其中两个点在某一位$j < n + k - 1$处不同，取$i = \max(0, j - k + 1) \le n - 1$时，点$\sigma^i(s)$和点$\sigma^i(t)$在该位$j - i < k$处不同。所以这些点是$(n, \varepsilon)$-分离的，从而$s(n, \varepsilon) \ge W_{n + k - 1}$。在每个长度为$n + k$的允许圆柱中选取一个点，同理可得一个$(n, \varepsilon)$-覆盖集，所以$r(n, \varepsilon) \le W_{n + k}$。由@eq:symb-growth，对每个固定的$m$都有$\frac1n \log W_{n + m} \to \log \lambda$，所以对每个这样的$\varepsilon$都有$h(\sigma, \varepsilon) = \log \lambda$。
:::

对于@ex:symb-golden-mean中的黄金均值移位，熵为$\log \frac{1 + \sqrt5}{2} = 0.4812$。由$2$个符号构成的全移位，其熵为$\log 2$；其二进制数字给出从它到加倍映射的半共轭，这与@ex:chao-doubling-entropy和@thm:chao-entropy-conjugacy一致。同样地，猫映射的马尔可夫分割（本章未构造）给出$h(f_A) = \log \lambda = 0.9624$，其中$\lambda = \frac{3 + \sqrt5}{2}$[@adler1970]。

::: check chk:chao-entropy
1. 证明$d_n(x, y) \le d_{n+1}(x, y)$，并推出$s(n, \varepsilon) \le s(n + 1, \varepsilon)$。
2. 求$f(x) = x/2$在$[0, 1]$上对应的$h(f)$。
3. 由$3$个符号构成的全移位的熵是多少？由$\Sigma_3$个符号构成的子移位中，若符号$2$从不在自身之后出现，其熵是多少？
:::
