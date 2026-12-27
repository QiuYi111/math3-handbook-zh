---
title: 补充阅读
---

## 历史

帕维尔·乌尔逊于1924年证明，具有可数基的正规空间可嵌入希尔伯特立方体，但该论文于1925年发表，此时他已去世 [@urysohn1925a]。安德雷·吉洪诺夫于1926年指出，具有可数基的正则空间是正规的，因此只需正则性即可 [@tychonoff1926]。让·迪厄多内于1944年定义了仿紧空间，并证明了仿紧豪斯多夫空间是正规的 [@dieudonne1944]。A. H. Stone 于1948年证明每个度量空间都是仿紧的 [@stone1948para]。他的证明较长，玛丽·埃伦·鲁丁于1969年在一篇一页的短文中给出了第4节的简洁证明 [@rudin1969]。

三位数学家在短时间内解决了广义度量化问题。永田纯一于1950年[@nagata1950]、尤里·斯米尔诺夫于1951年[@smirnov1951dokl]各自证明了具有σ-局部有限基的定理，而 R. H. Bing 于1951年[@bing1951]证明了具有σ-离散基的定理。Bing 的论文还定义了@exr:metz-bing-paper中的集体正规空间。斯米尔诺夫于1951年在关于度量化问题的综述中证明了这个局部定理 [@smirnov1951]。

## 本章在全书中的位置

@thm:metz-countable-product中的度量使$\mathbb{N}^{\mathbb{N}}$成为一个完备度量空间，即描述集合论中的贝尔空间；第11章研究完备度量。在G4流形中，流形可通过@exr:metz-manifold度量化，而仿紧空间上的单位分解能把流形上的局部构造拼接成整体构造，例如黎曼度量。长线表明，流形定义中的第二可数性并非形式上的要求。在泛函分析中，无限维巴拿赫空间的弱拓扑是不可度量化的。在可分空间的对偶空间的单位球上，弱-$*$拓扑是可度量化的，这通过第2节中使用的嵌入方式实现。

## 其他书籍

[@munkres2000，第4章和第6章] 证明了乌尔逊度量化定理、Nagata-Smirnov 定理、斯通定理和斯米尔诺夫定理，所用的正则空间和仿紧空间的定义与本书相同。[@engelking1989，第4.4节和第5.1节] 包含了本章的度量化定理和完整证明，以及仿紧空间理论；在该书中，仿紧空间按定义是豪斯多夫的。在 Mathlib 中，可度量化空间是`TopologicalSpace.MetrizableSpace`，乌尔逊度量化定理是`TopologicalSpace.metrizableSpace_of_t3_secondCountable`，它把空间嵌入到有界序列空间中，仿紧性是`ParacompactSpace`[@mathlib2026]。斯通定理是实例`Metric.instParacompactSpace`，局部有限性是`LocallyFinite`，而@lem:metz-closure-union是`LocallyFinite.closure_iUnion`。
