---
title: 补充阅读
---

## 历史

A. van der Sluis于1969年证明对角缩放几乎是最优的[@vandersluis1969]。J. A. Meijerink和H. A. van der Vorst于1977年证明M矩阵的不完全因式分解存在，他们对使用IC(0)的CG的测试使CG作为一种迭代法重新受到重视[@meijerink1977】。I. Gustafsson于1978年在Dupont、Kendall和Rachford（1968）的对角补偿工作的基础上，引入了修正不完全Cholesky因式分解，并证明了阶$h^{-1}$[@gustafsson1978; @dupont1968]。O. Axelsson的著作汇集了分裂与不完全因式分解的理论[@axelsson1994]。

Y. Saad于1993年引入了灵活的GMRES[@saad1993]，他的书给出了ILUT和填充层次的标准形式[@saad2003]。M. J. Grote和T. Huckle于1997年用自适应模式使稀疏近似逆变得实用[@grote1997]。M. F. Murphy、G. H. Golub和A. J. Wathen于2000年求出了@thm:pcd-saddle-three的三个特征值[@murphy2000]。M. Benzi于2002年综述了这一领域[@benzi2002]，Benzi、Golub和J. Liesen于2005年综述了鞍点问题[@benzigolubliesen2005]。

## 延伸方向

C10数值偏微分方程构造了本章提到的预条件子：多网格，其$\kappa$与$h$无关；以及带粗空间的区域分解。在那里，通过比较二次型，证明了有限元矩阵上@thm:pcd-equivalence的谱等价。在C4优化中，预条件CG用于求解大问题的牛顿系统，而@sec:pcd-saddle的鞍点系统是等式约束二次规划的最优性条件。

## 其他书籍

Saad [@saad2003]完整地给出了不完全因式分解及Krylov方法及其预条件形式。Axelsson [@axelsson1994]证明了MIC和SSOR的界。Greenbaum [@greenbaum1997]在Krylov方法理论中讨论预条件子，Varga [@varga2000]给出了M矩阵和正则分裂的理论。Golub和Van Loan [@golubvanloan2013]给出了简要介绍和大量参考文献。
