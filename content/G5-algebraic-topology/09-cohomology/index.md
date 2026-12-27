---
title: 上同调与万有系数定理
---

在图的每条边上标一个数，使每个三角形周围的数相加都等于$0$。边上的每个数是否等于它两端点处两个值的差？在圆盘上，答案是肯定的。在圆环面上则可能不是，因为有孔洞（@fig:coh-opening）。空间各链上的这类函数给出空间的上同调群，这正是本章的主题。

::: figure fig:coh-opening {fig=g5-coh-opening width=0.7}
圆环面$\mathcal{K}$的十二条边上的函数$f$。每条边都从较小的顶点指向较大的顶点。绕着六个三角形，各数相加等于$0$，每当一条边的方向与其箭头相反时，就带上符号$-1$。绕着内侧三角形$3, 4, 5$，各数相加等于$-1$。
:::

上同调与同调一样建立在相同的链上，只是所用的函子是$\operatorname{Hom}(\cdot, G)$。万有系数定理由$\operatorname{Hom}(H_n(X), G)$和$\operatorname{Ext}(H_{n-1}(X), G)$计算出$H^n(X; G)$。次数为$1$的类是一个到圆周的映射，第10章将把这些类相乘，构成一个环。

第9.1节至第9.3节介绍余链、张量积、$\operatorname{Ext}$和$\operatorname{Tor}$。第9.4节定义奇异上同调，第9.5节证明万有系数定理，第9.6节计算实例。第9.7节对到圆周的映射进行分类，第9.8节将其与F6联系起来。

## 目标

学完本章后，你可以：

- 由转置的边界矩阵计算余链、余边界和单纯上同调；
- 计算有限生成阿贝尔群的张量积、$\operatorname{Hom}$、$\operatorname{Ext}$和$\operatorname{Tor}$；
- 定义奇异上同调，并运用它的长正合序列、切除性质和Mayer-Vietoris序列；
- 叙述并证明上同调和同调的万有系数定理，并用它们在不同系数之间转换；
- 手算以及用Go包`cohomology`计算球面、曲面、射影空间和透镜空间的上同调；
- 用$H^1(X; \mathbb{Z})$按同伦分类描述CW复形到圆周的映射。

## 预备知识

你需要第6章的链复形和奇异同调（@def:shom-chain-complex、@prop:shom-prism、@thm:shom-hurewicz、@prop:shom-rp2）。第7章的长正合序列、小链和Mayer-Vietoris序列（@thm:exc-long-exact、@prop:exc-small-chains、@thm:exc-mayer-vietoris），以及第8章的细胞同调（@thm:cell-cellular-singular）。第2章至第4章的闭路绕数、极大树和提升准则（@def:fgrp-loop-degree、@thm:svk-graph-free、@thm:covr-lifting-criterion）。A2部分的张量积（@def:tp-tensor-product）和Zorn引理（@thm:fld-zorn）。A3和A4部分的自由阿贝尔群、结构定理（@thm:fab-structure）、分裂正合序列（@thm:modh-split）和Smith标准形（@thm:snf-smith）。
