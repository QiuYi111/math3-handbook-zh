---
title: 塞尔默群及其障碍
---

@alg:tdsc-rank的下降最后给出两个界：$f \leq r \leq s$。下界来自找到的点，上界来自通过所有局部检验的覆盖。本节介绍上界对应的集合，以及两个界之间的差距。

## 塞尔默群

以下始终设$E$为@eq:tdsc-full-two，其根为整数；设$S$为整除$(e_1 - e_2)(e_1 - e_3)(e_2 - e_3)$的素数集合，如@sec:tdsc-candidates所示。

::: definition def:tdsc-selmer (2-塞尔默群)
**Selmer 群**$S^{(2)}(E/\mathbb{Q})$是平方自由整数对的集合$(d_1, d_2)$，其中每一对的覆盖$C_{d_1, d_2}$都可局部求解。
:::

有三个事实使$S^{(2)}(E/\mathbb{Q})$可以计算。第一，它是一个群。由$\mathbb{Q}_p$上的@prop:tdsc-covering-point可知，一对整数属于$S^{(2)}(E/\mathbb{Q})$，当且仅当它是$\delta$在$E(\mathbb{R})$上以及在每个$E(\mathbb{Q}_p)$上的像。每个像都是群，因为@thm:tdsc-descent-hom的证明在$\mathbb{R}$和$\mathbb{Q}_p$上都成立。第二，它是有限的，因为由$\mathbb{Q}_p$上的@thm:tdsc-image-finite可知，其中的对都在候选之列。第三，只需检验$S \cup \{2\}$中的素数，依据是@sec:tdsc-local中引用的事实。因此，@alg:tdsc-grid能准确算出$S^{(2)}(E/\mathbb{Q})$。

令$|S^{(2)}(E/\mathbb{Q})| = 2^{s + 2}$。数$s$叫做*Selmer 秩*，是@alg:tdsc-rank给出的上界。当$E_6$时，Selmer 群就是@prop:tdsc-n6中八个对的集合，并且$s = 1$。

## Tate–Shafarevich 群

$C_{d_1, d_2}$上的有理点，是同时在$\mathbb{R}$上和每个$\mathbb{Q}_p$上都有坐标的点。所以$\delta(E(\mathbb{Q}))$包含于$S^{(2)}(E/\mathbb{Q})$，该商测度的是通过所有检验但没有有理点的覆盖。

::: definition def:tdsc-sha (Tate–Shafarevich 群的 2-部分)
商$S^{(2)}(E/\mathbb{Q})/\delta(E(\mathbb{Q}))$记作 Ш$[2]$。它是$E$的 **Tate–Shafarevich 群** Ш 的 2-挠部分。
:::

完整的群 Ш 用伽罗瓦上同调定义，适用于每条曲线和每个$n$，T16 构造了它。本章只需要 Ш$[2]$。对于形如@eq:tdsc-full-two的曲线，上面的定义与一般定义一致 [@silverman2009，第 X 章]。

::: theorem thm:tdsc-selmer-sequence (Selmer序列)
设$E$为@eq:tdsc-full-two，根为整数，秩为$r$。映射$\delta$与商映射构成正合列

$0 \to E(\mathbb{Q})/2E(\mathbb{Q}) \to S^{(2)}(E/\mathbb{Q}) \to$ Ш$[2]$ $\to 0$,

而$|S^{(2)}(E/\mathbb{Q})|$等于$2^{r + 2}$乘以 Ш$[2]$的阶。$S^{(2)}(E/\mathbb{Q})$中的一对映到 Ш$[2]$的非平凡元素，当且仅当它的覆盖可局部求解且没有有理点。
:::

::: proof
如上所示，$\delta$的像包含于$S^{(2)}(E/\mathbb{Q})$中。由@thm:tdsc-descent-hom可知，$\delta$的核是$2E(\mathbb{Q})$，所以$\delta$在$E(\mathbb{Q})/2E(\mathbb{Q})$上诱导出单射。到 Ш$[2]$的商映射是满射，由@def:tdsc-sha可知其核是$\delta(E(\mathbb{Q}))$。所以这个序列正合。

计数可得，$|S^{(2)}(E/\mathbb{Q})|$等于$|E(\mathbb{Q})/2E(\mathbb{Q})|$乘以 Ш$[2]$的阶，再由@thm:tdsc-rank-formula得$|E(\mathbb{Q})/2E(\mathbb{Q})| = 2^{r+2}$。$S^{(2)}(E/\mathbb{Q})$中的一对映到 Ш$[2]$的单位元，当且仅当它属于$\delta(E(\mathbb{Q}))$。由@prop:tdsc-covering-point可知，这恰好发生在它的覆盖有有理点时。
:::

@fig:tdsc-selmer-sequence画出了这个序列。Ш$[2]$中的非平凡元素是一个不满足哈塞原理的覆盖。勒让德定理说明二次曲线不会出现这种情况，而亏格 1 的曲线则可能。

::: figure fig:tdsc-selmer-sequence {fig=t4-tdsc-selmer-sequence width=0.95}
Selmer 序列由三个盒子组成。左盒装的是$\delta(E(\mathbb{Q}))$，即$E(\mathbb{Q})/2E(\mathbb{Q})$的一个副本，也就是有理点所到的那些对。中盒装的是 Selmer 群，即通过所有局部检验的对。右盒装的是 Ш$[2]$，即没有有理点的局部可解覆盖，按左盒取商。每个盒子下方标出$E_{17}$时它的大小。
:::

## 50 以内的同余数

@alg:tdsc-rank中的程序对所有 31 个平方自由的$n \leq 50$运行在$E_n$上。其中 11 个——$n = 1$、2、3、10、11、19、26、33、35、42 和 43——的 Selmer 秩为 0。所以这些曲线的秩为 0，这些$n$不是同余数。

其余20个数的塞尔默秩为1，除了$n = 17$、34和41，其秩为2。在搜索界限$B = 100$下，该程序为除四个之外的所有数找到了足够的点，因此$f = s$。这四个缺失的数是$n = 17$、23、37和47，它们属于两种类型。

- 对于$n = 23$，37 和 47 这些点存在但超出范围。对于$n = 23$，配对$(1, 2)$被$x = 42025/289$击中，伴有$u = 205/17$。对于$n = 37$，配对$(-1, -1)$被$x = -1764/21025$击中，而对于$n = 47$，配对$(1, 2)$被$x = 16851025/261121$击中。
- 当$n = 17$时，任何搜索都不可能成功。第 11 章用 Tunnell 定理证明 17 不是同余数，所以$E_{17}$的秩为 0。它的 Selmer 群有 16 对，因此 Ш$[2]$的阶为 4。

所以当$n = 17$时，曲线$E_{17}$有十二个局部可解但没有有理点的覆盖。Lind 在 1940 年、Reichardt 在 1942 年各自独立地找到了一条更早的亏格 1 曲线，即四次曲线$2w^2 = u^4 - 17v^4$，它也有这种失败。

## 塞尔默的三次曲线

Selmer 给出了一个有同样失败的平面三次曲线 [@selmer1951]。

::: proposition prop:tdsc-selmer-cubic (塞尔默的三次曲线)
$\mathbb{P}^2$中的曲线$3x^3 + 4y^3 + 5z^3 = 0$，对每个素数$p$都有$\mathbb{R}$上的点和$\mathbb{Q}_p$上的点，但没有$\mathbb{Q}$上的点。
:::

实点在@fig:tdsc-selmer-cubic中很容易看出：每条直线$x = c$都与曲线相交，因为三次实多项式在$y$中必有根。当素数$p$不整除 60 时，仿照第 6 章的方法计数模$p$的点，再用 Hensel 提升，就得到一个$p$-进点。2、3、5 这三个情形可直接检验。没有有理点的证明要对三次曲线$x^3 + y^3 + 60z^3 = 0$做下降，这超出了本章范围。

::: figure fig:tdsc-selmer-cubic {fig=t4-tdsc-selmer-cubic width=0.7}
Selmer 三次曲线$3x^3 + 4y^3 + 5 = 0$的实点，画在平面$z = 1$中。这条曲线是一支，渐近于直线$3x^3 + 4y^3 = 0$，不经过任何有理点。
:::

## 秩为何难以确定

下降给出秩的上界$s$，搜索给出下界$f$。当$f = s$时，秩就确定了。当$f < s$时，要么漏掉了一个点，要么 Ш$[2]$非平凡，而下降无法判断是哪一种。更细的下降，如按 4 或 8 下降，可以进一步分割 Ш$[2]$，但每次都可能留下新的缺口。

目前还不知道有任何算法能计算$\mathbb{Q}$上每条椭圆曲线的秩。如果每条曲线的 Ш 都有限（这是一个猜想），那么交替搜索和进一步下降总会终止。第 12 章中的 Birch 与 Swinnerton-Dyer 猜想，用$E$的$L$-函数预测秩和 Ш 的阶。

::: check chk:tdsc-selmer
1. 如果$|S^{(2)}(E/\mathbb{Q})| = 32$，并且搜索找到一个点$P$，且$\delta(P)$不在$\delta(E(\mathbb{Q})_{\mathrm{tors}})$中，那么可能的秩是多少？
2. 为什么$\delta$的像总是包含在塞尔默群中？
3. 验证$3x^3 + 4y^3 + 5z^3 = 0$在满足$z = 1$和$x = 0$时有实点。
:::
