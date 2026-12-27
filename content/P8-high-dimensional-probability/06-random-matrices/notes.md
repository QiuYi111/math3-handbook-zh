---
title: 补充阅读
---

## 历史

D. L. Hanson 和 F. T. Wright 在1971年证明了他们的不等式，其中的系数满足：在范数 [@hansonwright1971] 下，各系数的绝对值相互比较。带有$\lVert A \rVert$的形式及通过解耦所做的证明遵循 Mark Rudelson 和 Roman Vershynin [@rudelsonvershynin2013]。Chandler Davis 和 William Kahan 在1970年界定了整组特征值的特征向量的旋转 [@daviskahan1970]。网络中的分组模型出自 Paul Holland、Kathryn Laskey 和 Samuel Leinhardt 的一篇论文 [@holland1983]。

János Komlós 在1967年证明，具有$0$和$1$元素的随机矩阵很少是奇异的 [@komlos1967]。Alan Edelman 在1988年找到了高斯矩阵最小奇异值和条件数的分布律 [@edelman1988]。证明@thm:rmn-smallest所用的随机方向是 Arvind Sankar、Daniel Spielman 和 Shang-Hua Teng 的想法 [@sankar2006]，他们研究了带有小高斯扰动的固定矩阵。

## 后续安排

第七章使用方差，因此也处理边数较少的网络。第八章证明高斯界中的常数$1$，第十一章用@thm:rmn-two-sided估计协方差矩阵。卷 P9 求出所有奇异值的极限分布律。

## 其他书籍

Vershynin 的书第4章和第6章讨论同样的主题 [@vershynin2018]；Kenneth Davidson 和 Stanislaw Szarek 的综述讨论高斯情形 [@davidsonszarek2001]。

## 兰兰

Mathlib 有以闭球为定义方式的覆盖数`Metric.coveringNumber`和打包数`Metric.packingNumber`[@mathlib2026]。@lem:rmn-net-norm计划作为一个新的 tie，而@exr:rmn-lean-net已有其主要步骤。
