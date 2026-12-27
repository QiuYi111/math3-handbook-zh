---
title: 度量化定理
---

一个度量给出一个拓扑：开集是开球的并集。本章提出相反的问题：给定一个拓扑空间，是否存在一个度量，其开球能给出该拓扑？那么开集就必须具备度量的所有特征。每个点都有一个可数的邻域基，由嵌套的开球构成，如@fig:metz-opening所示，且不相交的闭集有不相交的邻域。

::: figure fig:metz-opening {fig=g1-metz-opening width=0.9}
(a) 在度量空间中，开球$B(x, 2^{-n})$构成$x$处的可数邻域基，且每个包含$x$的开集$U$都包含其中一个开球。(b) 索根弗雷直线在每个点处都有可数基$[x, x + 2^{-n})$，但其拓扑不能由任何度量给出。
:::

第1节列出可度量化空间必须具有的性质，并展示不满足这些性质的空间。第2节证明乌尔逊定理：正则的第二可数空间是可度量化的。第3节讨论乘积。第4节和第5节超越可数基。它们引入局部有限族和仿紧空间，证明 A. H. Stone 定理：度量空间是仿紧的，并陈述刻画可度量化空间的 Nagata-Smirnov 定理。

## 目标

学完本章后，你可以：

- 说出一个可度量化空间具有哪些性质，并用这些性质证明某个空间是不可度量化的；
- 通过把空间嵌入立方体$[0, 1]^{\mathbb{N}}$来证明乌尔逊度量化定理；
- 为可数个度量空间的乘积写出一个度量，并证明不可数个度量空间的乘积是不可度量化的；
- 证明仿紧 Hausdorff 空间是正规的，并证明度量空间是仿紧的；
- 叙述 Nagata-Smirnov、Bing 和 Smirnov 度量化定理，并用长直线说明为什么仿紧性是必要的。

## 预备知识

从N3部分需要度量空间、度量空间中的紧致性以及希尔伯特立方体（@thm:cpt-sequential-equivalence，@def:cpt-hilbert-cube）。从第6章需要可数性与分离公理（@def:sax-first-countable，@def:sax-second-countable，@def:sax-regular，@def:sax-normal，@thm:sax-second-countable，@thm:sax-lindelof-normal，@thm:sax-metric-normal）。从第7章和第9章需要乌尔逊引理、嵌入立方体以及吉洪诺夫定理（@thm:ury-urysohn，@thm:ury-cube-embedding，@thm:tych-tychonoff）。
