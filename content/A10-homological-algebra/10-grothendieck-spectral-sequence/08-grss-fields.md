---
title: 域的塔
---

## 域的塔的Brauer群 {#sec:grss-link-fields link=A5}

设$k \subseteq L \subseteq M$是域，且$M/k$和$L/k$是有限Galois扩张。令$G = \operatorname{Gal}(M/k)$和$N = \operatorname{Gal}(M/L)$。则$N$在$G$中正规，且$Q = G/N$等于$\operatorname{Gal}(L/k)$。群$G$作用在$A = M^\times$上，且$A^N = L^\times$。由@thm:grco-hilbert-90，群$H^1(N, M^\times)$等于$0$。这是该页的第$q = 1$行，所以@cor:grss-inflation-restriction中$n = 2$的情形。回忆：$\operatorname{Br}(L/k)$是Brauer群$\operatorname{Br}(k)$中在$L$上变为平凡的类构成的子群，并且由@thm:grco-brauer，它等于$H^2(Q, L^\times)$。

::: proposition prop:grss-brauer (域塔中的Brauer群) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
有一个正合序列
$$ 0 \to \operatorname{Br}(L/k) \to \operatorname{Br}(M/k) \to \operatorname{Br}(M/L)^Q \xrightarrow{\ d_3\ } H^3(Q, L^\times) \to H^3(G, M^\times) . $$ {#eq:grss-brauer}
第一个映射是包含映射，第二个映射把$B$的类送到$B \otimes_k L$的类。元素$x \in Q$如下作用在$\operatorname{Br}(M/L)$上：它把$B$的类送到同一个环$B$的类，在这个环中，$a \in L$现在的作与$x^{-1}(a)$原先的作用相同。
:::

::: proof
该正合序列是当$n = 2$时的@eq:grss-inflation-restriction，其前三项为@thm:grco-brauer。第一个映射是膨胀。第六章末尾我们看到，膨胀余循环的交叉积的类，就是该余循环的交叉积的类，所以这个映射就是包含映射。第二个映射是限制映射，而@exr:grss-brauer-maps表明它是$[B] \mapsto [B \otimes_k L]$。
:::

前两处的正合性不足为奇：在$k$上、在$L$上变为平凡的类，按定义就是$\operatorname{Br}(L/k)$中的类。新的内容是第三处。在$L$上的哪些类来自$k$？它们必须在$\operatorname{Gal}(L/k)$下不变，而越迁$d_3$是逆命题的唯一障碍。

::: example ex:grss-cyclic-tower (底层的循环情形)
设$Q = \operatorname{Gal}(L/k)$是循环群。由周期$2$和Hilbert定理90，$H^3(Q, L^\times) \cong H^1(Q, L^\times) = 0$。因此，$\operatorname{Br}(M/L)^Q$中的每个类都是某个$k$上的中心单代数$B$对应的$B \otimes_k L$的类。对$L = \mathbb{Q}(i)$和$k = \mathbb{Q}$，这说明：在$\mathbb{Q}(i)$上、被$\mathbb{Q}$的Galois扩张$M$分裂的类，恰好当复共轭固定它时来自$\mathbb{Q}$。
:::

::: check chk:grss-fields
1. 设$k$是有限域。若已知$H^2(C_n, M^\times) = k^\times/N(M^\times) = 0$，则@eq:grss-brauer说明什么？
2. 设度数$[M : L]$和$[L : k]$互素。用@prop:grss-coprime证明$d_3 = 0$在@eq:grss-brauer中。
:::
