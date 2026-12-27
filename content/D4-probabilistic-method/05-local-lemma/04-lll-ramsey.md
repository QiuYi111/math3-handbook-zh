---
title: Ramsey 数与等差数列
---

对$K_n$的边随机着色，为每个含$k$个顶点的集合给出一个事件。两个这样的事件仅在$K_n$中的某条边上相交，当且仅当对应的两个$k$元集共享两个顶点，而这种情况很少见。J. Spencer 在1977年利用这一点，改进了拉姆齐数的下界[@spencer1977]。

## 对角拉姆齐数

::: theorem thm:lll-ramsey (斯宾塞关于$R(k, k)$的界限) {lean="none: rests on the local lemma, and Ramsey numbers are not in Mathlib"}
设$k \ge 3$和$n \ge k$。若
$$ e \Big( \binom{k}{2} \binom{n}{k - 2} + 1 \Big) 2^{1 - \binom{k}{2}} \le 1 , $$ {#eq:lll-ramsey}
那么$R(k, k) > n$。因此，当$k \to \infty$时，有$R(k, k) \ge \big( \sqrt{2}/e + o(1) \big) \, k \, 2^{k/2}$。
:::

::: proof
把$K_n$的每条边独立且均匀地染成红或蓝。对于含$k$个顶点的集合$S$，设$A_S$为$S$内的$\binom{k}{2}$条边同色的事件。则$\mathbb{P}(A_S) = 2^{1 - \binom{k}{2}}$。事件$A_S$由$S$内的边的颜色决定，而两个集合$S$和$T$相交于一条边，当且仅当$|S \cap T| \ge 2$。满足$|S \cap T| \ge 2$的集合$T \ne S$必包含一对$S$和另外$k - 2$个顶点，所以这样的集合至多有$\binom{k}{2} \binom{n}{k-2}$个。由@lem:lll-variables和@cor:lll-symmetric，@eq:lll-ramsey给出$K_n$的一种着色，其中不含单色$K_k$，所以由@def:ramsey-number得$R(k, k) > n$。

对于渐近界，先固定$c < \sqrt{2}/e$，并设$n = \lfloor c \, k \, 2^{k/2} \rfloor$。我们使用$\binom{k}{2} \le k^2/2$、$\binom{n}{k-2} \le n^{k-2}/(k-2)!$和$m! \ge (m/e)^m$。于是$n^{k-2} \le c^{k-2} k^{k-2} 2^{k(k-2)/2}$，且 2 的指数相加为$k(k-2)/2 + 1 - k(k-1)/2 = 1 - k/2$。所以
$$ e \binom{k}{2} \binom{n}{k-2} 2^{1 - \binom{k}{2}} \le e \, k^2 \, (ce)^{k-2} \Big( \frac{k}{k-2} \Big)^{k-2} 2^{-k/2} \le \frac{e^3}{2} \, k^2 \Big( \frac{ce}{\sqrt{2}} \Big)^{k-2} , $$
因为$(1 + 2/(k-2))^{k-2} \le e^2$。由于$ce/\sqrt{2} < 1$，右边趋于0。项$e \, 2^{1 - \binom{k}{2}}$也趋于0。所以@eq:lll-ramsey对所有足够大的$k$成立，且$R(k, k) > n \ge c \, k \, 2^{k/2} - 1$。
:::

第一矩给出$R(k, k) > (1 + o(1)) \, k \, 2^{k/2}/(e \sqrt{2})$（@prop:fmm-ramsey-sharper），删除法给出$(1 + o(1)) \, k \, 2^{k/2}/e$（@cor:altr-ramsey-asymptotic）。局部引理比第一矩多出一个因子 2，比删除法多出因子$\sqrt{2}$。上界$\binom{2k-2}{k-1}$（@thm:ramsey-upper-bound）要大指数倍，所以这个因子相对于两者之间的差距很小。

::: example ex:lll-ramsey-twenty ($k = 20$的界限)
对于$k = 20$，与给定一个20元集至少共享两个顶点的其他20元集的精确数量是
$$ d = \sum_{i=2}^{19} \binom{20}{i} \binom{n - 20}{20 - i} . $$
把$d$代入@eq:lll-symmetric，最大的$n$是7753。第一矩@eq:fmm-ramsey-mean给出5817，删除界@eq:altr-ramsey-deletion给出$R(20, 20) > 7446$。对于$k = 10$，局部引理、第一矩和删除法分别给出104、100和115，其中删除法最好。@fig:lll-ramsey表明，对于$17 \le k \le 100$，局部引理给出的界最好。
:::

::: figure fig:lll-ramsey {fig=d4-lll-ramsey width=1}
三个下界 $n < R(k, k)$ 对 $4 \le k \le 100$ 除以 $k \, 2^{k/2}$：一阶矩（@eq:fmm-ramsey-mean）、删除（@eq:altr-ramsey-deletion）和局部引理。局部引理使用恰好与其他 $k$ 集共享两个或更多顶点的 $d$ 个数。虚线表示极限 $1/(e\sqrt{2}) \approx 0.260$、$1/e \approx 0.368$ 和 $\sqrt{2}/e \approx 0.520$。局部引理给出了 $17 \le k \le 100$ 的最大下界，而在 $k = 100$ 处，比值分别为 0.267、0.370 和 0.478。
:::

## R(3, k) 的数值

对于$R(3, k)$，两种不良事件的规模不同：三角形有3条边，一个$k$-集有$\binom{k}{2}$。一般引理赋予它们不同的权重。第二章通过删除（@prop:altr-r3k）证明了$R(3, k) > \frac{1}{300} (k/\ln k)^{3/2}$。局部引理将指数提升到2。

::: proposition prop:lll-r3k (关于$R(3, k)$的局部引理) {lean="none: rests on the local lemma"}
对每一个整数 $n \ge 3$，$R(3, \lceil 20 \sqrt{n} \ln n \rceil) > n$。因此，$R(3, k) > k^2/(1700 \ln^2 k)$对每一个 $k \ge 2$ 成立，其中 $k^2/(1700 \ln^2 k) \ge 3$。
:::

::: proof
设 $k = \lceil 20 \sqrt{n} \ln n \rceil$。若 $k \ge n$，则将 $K_n$的一条边染成红色，其余边染成蓝色。不存在红色三角形，也不存在蓝色 $K_k$，因为 $k \ge n$且有一条边是红色。所以设 $k < n$。

以概率$p = 1/(5 \sqrt{n})$独立地将$K_n$的每条边染成红色。对于一个包含3个顶点的集合$T$，设$A_T$为事件：$T$构成一个红色三角形。对于一个包含$k$个顶点的集合$S$，设$B_S$为事件：集合$S$内的所有边都是蓝色。则
$$ \mathbb{P}(A_T) = p^3 , \qquad \mathbb{P}(B_S) = (1 - p)^{\binom{k}{2}} \le e^{-p \binom{k}{2}} . $$
若两个事件对应的集合共享两个或更多顶点，就把这两个事件连接起来；由@lem:lll-variables，这是一个事件依赖图。事件$A_T$的$A_{T'}$型邻居少于$3n$个，$B_S$型邻居至多有$N = \binom{n}{k}$个。与$S$共享两个或三个顶点的三角形，要么有两个顶点在$S$中、第三个在外部，要么三个顶点都在$S$中。所以事件$B_S$的$A_T$型邻居至多有$\binom{k}{2}(n - k) + \binom{k}{3} \le \binom{k}{2} n < k^2 n/2$个，$B_{S'}$型邻居至多有$N$个。

给每个$A_T$赋权$y = 5p^3$，给每个$B_S$赋权$z = 1/N$。由于$k < n$，我们有$N \ge n \ge 3$，因此$(1 - z)^N \ge 1/4$。由伯努利不等式得$(1 - y)^{3n} \ge 1 - 15 p^3 n = 1 - \frac{3}{25 \sqrt{n}} \ge \frac{4}{5}$。所以@eq:lll-general对$A_T$的条件成立：
$$ y (1 - y)^{3n} (1 - z)^N \ge 5p^3 \cdot \frac{4}{5} \cdot \frac{1}{4} = p^3 . $$
对于$B_S$，我们用$1 - y \ge e^{-2y}$（对$0 \le y \le 1/2$成立）和$N \le n^k$：
$$ z (1 - y)^{k^2 n/2} (1 - z)^N \ge \frac{1}{4} \, n^{-k} e^{-y k^2 n} = \frac{1}{4} \exp\Big( -k \ln n - \frac{k^2}{25 \sqrt{n}} \Big) . $$
当……成立时，它至少为$e^{-p \binom{k}{2}} = \exp\big( -k(k - 1)/(10 \sqrt{n}) \big)$
$$ \frac{k(k - 1)}{10 \sqrt{n}} - \frac{k^2}{25 \sqrt{n}} \ge k \ln n + \ln 4 , \quad \text{that is} \quad \frac{3k/50 - 1/10}{\sqrt{n}} \ge \ln n + \frac{\ln 4}{k} . $$
由于$k \ge 20 \sqrt{n} \ln n$，项$(3k/50)/\sqrt{n}$至少为$1.2 \ln n$。对于$n \ge 3$，我们有$k \ge 39$和$0.2 \ln n \ge 0.21 > 1/(10 \sqrt{n}) + \ln 4/k$。因此不等式成立，且@thm:lll-general给出一种无红色三角形和无蓝色$K_k$的着色。故$R(3, k) > n$。

为得到结论，设$X = k^2/(1700 \ln^2 k) \ge 3$和$n = \lfloor X \rfloor \ge 3$。因为$X \le k^2$，有$\ln n \le 2 \ln k$，且
$$ 20 \sqrt{n} \ln n \le 20 \cdot \frac{k}{\sqrt{1700} \ln k} \cdot 2 \ln k = \frac{40 k}{\sqrt{1700}} < k . $$
所以$k' = \lceil 20 \sqrt{n} \ln n \rceil \le k$。不含蓝色$K_{k'}$的着色也不含蓝色$K_k$，所以$R(3, k) \ge R(3, k') > n$，且$R(3, k) \ge n + 1 > X$。
:::

常数 1700 远非最优，而$R(3, k)$的真实阶是$k^2/\ln k$[@alon2016]。这个证明说明了通用引理为什么有用：对所有事件用一个对称界$p$，就必须同时覆盖三角形事件，而三角形事件数量多、概率高。

## 范德瓦尔登数

记$W(k)$为最小的$n$，使$[n] = \{1, \dots, n\}$的任意二着色都包含单色的$k$项等差数列。这样的数由@thm:van-der-waerden存在。

::: proposition prop:lll-van-der-waerden ($W(k)$的一个下界) {lean="none: rests on the local lemma"}
对于每一个 $k \ge 2$，
$$ W(k) > \Big\lfloor \frac{2^{k - 1} (k - 1)}{e k^2} \Big\rfloor . $$
:::

::: proof
设$n$为右边的整数；若$n = 0$，则无需证明。把$[n]$独立且均匀地染成两色；对每个$k$项等差数列$P \subseteq [n]$，令$A_P$为$P$是单色的事件，于是$\mathbb{P}(A_P) = 2^{1 - k}$。位于$[n]$中的等差数列$a, a + r, \dots, a + (k - 1) r$满足$r \le (n - 1)/(k - 1)$。固定的数$x$对每个$r$至多是至多一个数列的第$t$项，所以$x$至多属于$k(n - 1)/(k - 1)$个数列。$P$的$k$项至多属于$k^2 (n - 1)/(k - 1)$个数列，其中$P$个是固定的。由@lem:lll-variables，把相交的等差数列连接起来的图是一个事件依赖图，且$d + 1 < k^2 n/(k - 1)$。于是
$$ e \, 2^{1 - k} (d + 1) < \frac{e k^2 n}{2^{k - 1} (k - 1)} \le 1 , $$
且由@cor:lll-symmetric，$[n]$有一种着色，其中不含单色的$k$项等差数列。
:::

界限增长速度如同 $2^k/(2ek)$。一阶矩方法给出一个量级为 $2^{k/2} \sqrt{k}$（@chk:lll-ramsey）的上界。当 $k$ 较小时，一阶矩更优：平均少于一个单色等差数列的最大 $n$ 在 $k = 10$ 情况下为 100，而在 @prop:lll-van-der-waerden 情况下为 16。局部引理在 $k = 18$ 之后占优势；当 $k = 20$ 时，两个上界分别为 4473 和 9161。对于 $k = 4$，该命题给出 0，而 $W(4) = 35$（@fig:lll-vdw）。

::: figure fig:lll-vdw {fig=d4-lll-vdw width=1}
一种用两种颜色对 $[34]$ 的着色，其中不含单色的四项等差数列，该着色排成两行，每行 17 个数。给 1 指定第一种颜色，并优先尝试第一种颜色时，回溯搜索找到的第一个着色就是它。同样的搜索找不到 $[35]$ 的这种着色，因此 $W(4) = 35$。
:::

::: check chk:lll-ramsey
1. 为什么@thm:lll-ramsey对$k = 4$没有给出任何结果？
2. 在@prop:lll-r3k的证明中，为什么$B_S$的权重远小于$A_T$？
3. 证明在$[n]$中$k$项等差数列的个数少于$n^2/(2(k - 1))$，并由一阶矩推得$W(k) > \sqrt{(k - 1) \, 2^{k}}$。
:::
