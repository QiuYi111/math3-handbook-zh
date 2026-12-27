---
title: 补充阅读
---

## 历史

G. H. Hardy 和 S. Ramanujan 于 1917 年证明，几乎每个整数$n$都有大约$\ln \ln n$个素因子 [@hardyramanujan1917]。他们的证明计算了具有给定素因子个数的整数。P. Turán 于 1934 年给出了@sec:smm-hardy-ramanujan的证明 [@turan1934]。他估计了平方和$(\omega(n) - \ln \ln N)^2$。该证明所需的$1/p$之和可追溯到 F. Mertens 1874 年的工作 [@mertens1874]。P. Erdős 和 M. Kac 于 1940 年证明了@prop:smm-erdos-kac的正态分布律 [@erdoskac1940]。

R. E. A. C. Paley 和 A. Zygmund 于 1932 年证明了关于随机函数级数的不等式 [@paleyzygmund1932]。关于@sec:smm-subset-sums中互不相同的子集和的界由 P. Erdős 和 L. Moser 于 1955 年给出，Erdős 曾问能否去掉因子$\sqrt{k}$。J. H. Conway 和 R. K. Guy 于 1968 年找到了@sec:smm-subset-sums中的这些集合。我们用切比雪夫不等式给出的证明参照 [@alon2016, 第 4 章]。

P. Erdős 和 A. Rényi 于 1960 年找到了$K_4$以及其他平衡图的副本阈值 [@erdosrenyi1960]。B. Bollobás 于 1981 年找到了所有固定图的阈值，其中用到了@sec:smm-limits所述的图的最稠密部分。D. W. Matula 在 20 世纪 70 年代初发现$G(n, 1/2)$的团数只取少数几个值。G. R. Grimmett 和 C. J. H. McDiarmid 于 1975 年证明它约为$2 \log_2 n$，而 B. Bollobás 和 P. Erdős 于 1976 年证明了二点集中性 [@bollobaserdos1976]。

## 后续内容

第 4 章利用$H$的最稠密部分（@sec:smm-limits）和二阶矩法，求出任意固定图$H$在$G(n, p)$中的阈值。第 9 章证明 Janson 不等式和泊松极限。这些结果给出了二阶矩法无法给出的、关于$\mathbb{P}(X = 0)$的指数级小上界，如@exr:smm-binomial-zero所示。P1 完整讨论了方差、切比雪夫不等式和中心极限定理。

## 其他书籍

[@alon2016, 第 4 章] 讨论了二阶矩法，涉及素因子个数、互不相同的子集和、阈值以及团数。[@jansonluczakrucinski2000, 第 3 章] 讨论了小子图的阈值，包括不平衡图。[@hardy2008, 第 22 章] 给出了$\omega(n)$和$\Omega(n)$的正规阶以及 Mertens 定理。
