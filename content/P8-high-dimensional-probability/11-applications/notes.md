---
title: 补充阅读
---

## 历史

Mark Rudelson 于1999年证明，对于有界的各向同性向量，量级为$n \log n$的样本就足够了[@rudelson1999]。Nikhil Srivastava 和 Roman Vershynin 在矩满足弱条件时去掉了对数项[@srivastavavershynin2013]。Vladimir Koltchinskii 和 Karim Lounici 对高斯向量证明了有效秩下的上界和下界[@koltchinskiilounici2017]。

压缩感知大约始于2005年。Emmanuel Candès、Justin Romberg 和 Terence Tao 从少量随机傅里叶系数中恢复了稀疏信号[@candesrombergtao2006]，David Donoho 则为这一领域命名[@donoho2006]。受限等距性质源自 Candès 和 Tao 的一篇论文[@candestao2005]。对@thm:aps-isometry的证明在对所有支撑集取并界，这遵循 Richard Baraniuk 及其合作者的工作[@baraniuk2008]。

Gordon 于1988年提出了他的逃逸定理[@gordon1988]。Rudelson 和 Vershynin 将它用于稀疏向量[@rudelsonvershynin2008]，Mihailo Stojnic 得到了界@eq:aps-width-tau[@stojnic2009]。Venkat Chandrasekaran、Benjamin Recht、Pablo Parrilo 和 Alan Willsky 用下降锥处理了所有范数[@chandrasekaran2012]。精确的转变是2014年的一个定理[@amelunxen2014]。

## 后续内容

第12章证明@thm:aps-effective-rank，并把等距性质推广到任意集合上的随机矩阵。C6 使用图像和信号的恢复定理。P15 从含噪声的数据估计协方差矩阵和稀疏向量，C26 用大型矩阵的随机速写来进行计算。P9 求出当$n/N$趋于某个数时$\Sigma_N$所有特征值的极限分布。

## 参考书

本章大部分内容见Vershynin书的第4、5、9和10章@vershynin2018。Martin Wainwright书的第6至8章从统计学角度讨论协方差矩阵、稀疏线性模型和主成分分析@wainwright2019。

## 兰兰

Mathlib 中没有向量的子高斯范数，没有矩阵 Bernstein 不等式，也没有受限等距性质[@mathlib2026]。命题@prop:aps-kernel的证明只需要紧集上的连续函数和范数的规则。计划以新名称将其加入 Mathlib，而@exr:aps-lean-unique是其中的一半。
