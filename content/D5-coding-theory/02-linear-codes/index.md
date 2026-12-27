---
title: 线性码与伴随式解码
---

一个用于 200 位消息的码有 $2^{200}$ 个码字，超过 $10^{60}$ 个词。没有存储器能存下这样的列表。本章改为存一个矩阵。图中的码有 16 个码字，其中四个码字（即 $G$ 的行）就足以写出其余所有码字（@fig:lcod-opening）。

::: figure fig:lcod-opening {fig=d5-lcod-opening width=1}
消息 $m = 1011$ 乘以矩阵 $G$，得到 [7,4] 汉明码的码字 $0110011$。该乘积把 $G$ 中 $m$ 为 1 的那些行相加，这里就是第 1、3 和第 4 行。
:::

这个想法之所以可行，是因为码字构成一个子空间，而由 200 个向量组成的一组基描述了其中的 $2^{200}$ 个码字。同样的线性代数给出了第二个矩阵，用来检验一个词是否属于该码。它作用在接收词上的值，即伴随式，只取决于错误，因此用一张伴随式表就可以代替对全部码字的搜索。

## 目标

学完本章后，你可以：

- 把线性码存为生成矩阵或校验矩阵，并能在两者之间互相转换；
- 从码字的权重或校验矩阵的列读出最小距离；
- 计算码的对偶，并识别自对偶码；
- 用伴随式和陪集首解码，并证明这样能得到最近码字；
- 计算线性码的个数，并使用一个随机的线性码；
- 解释信息集解码是如何工作的，以及为什么错误多时它很慢。

## 预备知识

第一章中你需要汉明距离与权重（@def:chan-weight）、最小距离（@def:chan-min-distance）、最近码字解码（@def:chan-nearest）、@thm:chan-correct-detect和球的体积（@thm:chan-ball-volume）。一道练习题用到二进制对称信道（@prop:chan-ml-nearest）。A1 中你需要子空间、基、维数、行化简、矩阵的零空间和秩，以及汉明码（@eq:hamming-matrix，@alg:hamming）。A2 中你需要对偶空间（@thm:dual-annihilator-dimension）、非退化型（@def:form-nondegenerate）和商空间（@thm:quo-dimension）。

A3中你需要陪集划分（@prop:cos-cosets-partition）和轨道-稳定子定理（@thm:act-orbit-stabilizer），A5中你需要含$q$个元素的域（@thm:ffld-existence）。D1中你需要有限概率、期望的线性性（@thm:linearity-expectation-finite）和马尔可夫不等式（@prop:dp-markov）。D2中你需要高斯二项系数（@thm:qan-subspace-count）和一般线性群的阶（@thm:qan-gl-order）。
