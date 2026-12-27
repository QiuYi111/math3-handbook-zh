---
title: 链接：概率也有同样的需要
---

本节将本章与P1的第一章进行对比，并列出本卷证明了P1中的一些结论。后续章节不依赖于此部分内容。

## 概率需要相同的 {#sec:riem-probability link=P1}

P1 在@sec:riem-vitali上把公平转盘时遇到的障碍写成$[0, 1)$。@sec:ps-vitali用维塔利集（@def:ps-vitali-set）表明，在$[0, 1)$的所有子集上不存在具有这些性质的概率（@thm:no-uniform-all-subsets）。证明就是@thm:riem-vitali在圆@fig:riem-vitali-circle上的证明，只是用总质量$1$代替了界限$1$和$3$。

P1 得出了与@sec:riem-plan相同的结论：均匀概率只在博雷尔集上定义，而@thm:uniform-interval-exists说明它存在且唯一。P1 直接引用了这一结论和另外几个结果；这些结果都在拥有相应工具的章节的链接部分给出了证明。

1. 第三章证明了@thm:uniform-interval-exists：勒贝格测度在$[0, 1]$的博雷尔集上是均匀概率。
2. 第二章证明：分布函数确定$\mathbb{R}$上的一个概率（@thm:rv-uniqueness），联合分布函数确定联合分布（@thm:jd-joint-cdf-determines）；并证明了 P1 第7章关于分组的论断。
3. 第七章构造了无限次抛硬币（@thm:cp-coin-tossing）和具有任意给定分布的独立序列，并证明了尾部公式$\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$，以及概率的分层公式@eq:riem-layer-cake。
4. 第五和第六章证明了@thm:exp-general-agrees以及期望的单调收敛性。
5. 第九章通过拉东-尼科迪姆定理证明了@thm:conditional-expectation-exists。
6. 第七和第八章证明了强大数定律（@thm:strong-law）。

概率是总质量为$1$的测度，因此链接部分只是翻译：事件是可测集，随机变量是可测函数，期望是积分。

::: check chk:riem-probability
1. 为什么圆上的证明只需要界限$1$，而直线上@thm:riem-vitali的证明却需要$1$和$3$两个界限？
2. 写出随机变量$X$的尾部公式，该变量以概率$\frac13$分别取值$1$、$2$和$3$；然后验证该公式。
:::
