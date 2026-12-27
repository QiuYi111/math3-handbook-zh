---
title: 映射作为张量
---

列$w$与行$a^{\mathsf T}$的外积$w a^{\mathsf T}$是线性映射$v \mapsto (a^{\mathsf T} v) w$，而行是线性泛函。本节说明每个线性映射都是这种乘积之和，并把迹和复合看作张量上的运算。

## 由张量得到的线性映射

设$V$和$W$是$F$上的向量空间，$V^{*}$是$V$的对偶空间（@def:dual-space）。对于$\alpha \in V^{*}$和$w \in W$，映射$v \mapsto \alpha(v) w$是从$V$到$W$的线性映射；当$\alpha \ne 0$和$w \ne 0$时，它的像是过$w$的直线。它关于数对$(\alpha, w)$是双线性的。由泛性质，存在唯一的线性映射
$$ \Phi : V^{*} \otimes W \to \operatorname{Hom}(V, W), \qquad \Phi(\alpha \otimes w)(v) = \alpha(v)\, w. $$ {#eq:tp-hom-map}

::: theorem thm:tp-hom (线性映射是张量。)
如果$V$和$W$是有限维的，则@eq:tp-hom-map的映射$\Phi$是同构$V^{*} \otimes W \cong \operatorname{Hom}(V, W)$。
:::

::: proof
设$e_1, \dots, e_n$是$V$的一个基，其对偶基为$\varepsilon_1, \dots, \varepsilon_n$（@thm:dual-basis），$f_1, \dots, f_m$是$W$的一个基。由@thm:tp-basis，张量$\varepsilon_j \otimes f_i$构成$V^{*} \otimes W$的一个基。映射$\Phi(\varepsilon_j \otimes f_i)$把$e_j$送到$f_i$，把其余的$e_k$送到 0，所以它的矩阵是矩阵$E_{ij}$，只在位置$(i, j)$处有一个 1。这$mn$个矩阵构成$m \times n$矩阵空间的一个基，所以映射$\Phi(\varepsilon_j \otimes f_i)$构成$\operatorname{Hom}(V, W)$的一个基。把基送到基的线性映射是同构。
:::

::: lean thm:tp-hom
:::

证明还说明了如何反过来做。在两个基下矩阵为$[a_{ij}]$的映射$T$是
$$ T = \Phi\Bigl(\sum_{i, j} a_{ij}\, \varepsilon_j \otimes f_i\Bigr). $$ {#eq:tp-hom-coordinates}

该定理在无限维情形下不成立。映射$\Phi$仍然是单射，但有限和$\sum_k \alpha_k \otimes w_k$给出的映射，其像位于$w_k$的张成空间中，是一个有限秩的映射。$F[x]$上的恒等映射具有无限秩，因此不在$\Phi$的像中。

$V^{*} \otimes W$中张量的秩现在对映射有了意义。张量$\sum_{k=1}^{r} \alpha_k \otimes w_k$给出的映射，其像位于$w_1, \dots, w_r$的张成空间中。由@prop:tp-rank-matrix和@eq:tp-hom-coordinates，$\Phi^{-1}(T)$的张量秩是$T$的矩阵的秩，也就是$T$的秩。所以秩为$r$的映射是$r$个秩为 1 的映射之和，
$$ T v = \alpha_1(v) w_1 + \dots + \alpha_r(v) w_r, $$
而且更少的项不行。对于实矩阵，A1（@thm:svd）中的奇异值分解$A = \sum_k \sigma_k u_k v_k^{\mathsf T}$就是这种和，其中$u_k$和$v_k$是标准正交的。

## 收缩

$V^{*} \otimes V$中的张量有一个泛函槽和一个向量槽，泛函可以作用在这个向量上。双线性映射$(\alpha, v) \mapsto \alpha(v)$给出了$V^{*} \otimes V$上的一个线性映射。

::: definition def:tp-contraction (收缩)
$V^{*} \otimes V$的**张量收缩**是线性映射$c : V^{*} \otimes V \to F$，其中$c(\alpha \otimes v) = \alpha(v)$。更一般地，在包含$V^{*}$和$V$的多个因子的张量积中，收缩这两个因子就是把$c$作用在它们上，其他因子不变。
:::

::: lean def:tp-contraction
:::

对于$V$上的算子$T$，按@thm:tp-hom看作张量，收缩给出一个熟悉的数。

::: proposition prop:tp-trace-contraction (迹是一种收缩)
设$V$是有限维的，$T \in \operatorname{End}(V)$。则$\operatorname{tr} T = c(\Phi^{-1}(T))$。
:::

::: proof
选取$V$的一个基$e_1, \dots, e_n$，并设$[a_{ij}]$是$T$的矩阵。由@eq:tp-hom-coordinates，取$f_i = e_i$、$\Phi^{-1}(T) = \sum_{i, j} a_{ij}\, \varepsilon_j \otimes e_i$，得
$$ c\Bigl(\sum_{i, j} a_{ij}\, \varepsilon_j \otimes e_i\Bigr) = \sum_{i, j} a_{ij}\, \varepsilon_j(e_i) = \sum_i a_{ii} = \operatorname{tr} T. $$
:::

::: lean prop:tp-trace-contraction
:::

收缩$c$和映射$\Phi$都不依赖于基，所以这给出了不依赖于基的选择的算子迹。在 A1 中，这种无关性需要规则$\operatorname{tr}(AB) = \operatorname{tr}(BA)$（@prop:similar-trace）。

映射的复合也是一种收缩。取$\alpha \otimes w \in V^{*} \otimes W$和$\gamma \otimes u \in W^{*} \otimes U$。则
$$ \Phi(\gamma \otimes u) \circ \Phi(\alpha \otimes w) \colon v \mapsto \gamma(\alpha(v) w)\, u = \gamma(w)\, \alpha(v)\, u, $$
所以复合是$\Phi(\gamma(w)\, \alpha \otimes u)$。第二个映射的泛函$\gamma$作用在了第一个映射的向量$w$上。由线性性，复合是对$V^{*} \otimes W \otimes W^{*} \otimes U$中中间的因子$W$和$W^{*}$作收缩。

在坐标中，收缩是对重复下标的求和：$\operatorname{tr} A = \sum_i a_{ii}$和$(AB)_{ik} = \sum_j a_{ij} b_{jk}$。@fig:tp-contraction用图示展示了同样的运算，即量子物理和机器学习中采用的画法。张量是一个盒子，每个槽位有一根线，收缩就是把两根线连起来。

::: figure fig:tp-contraction {fig=a2-tp-contraction width=1}
张量作为盒子与线。(a) 映射$T : V \to W$作为$V^{*} \otimes W$中的张量，有一根$V$线进来，一根$W$线出去。(b) 复合$ST$：$T$的$W$线接到$S$上，它把$T$的$W$槽与$S$的$W^{*}$槽收缩起来。(c) $T \in \operatorname{End}(V)$的迹：出线接到入线上，不留自由线，结果是一个数。
:::

图 (c) 给出了$\operatorname{tr}(ST) = \operatorname{tr}(TS)$对$S : W \to V$和$T : V \to W$的证明：两者都是穿过两个盒子的闭合回路，只是从不同起点读起。@exr:tp-trace-cyclic要求用符号写出同样的证明。

::: check chk:tp-hom
1. 对于$V = W = F^2$并使用标准基，$\Phi(\varepsilon_1 \otimes e_2 + \varepsilon_2 \otimes e_2)$是哪个矩阵？
2. 求 $c\bigl((\varepsilon_1 + 2\varepsilon_2) \otimes (3e_1 - e_2)\bigr)$。
3. 对于$V = F^n$，$\Phi^{-1}(I_n)$在$V^{*} \otimes V$中的秩是多少？
:::
