---
title: 补充阅读
---

## 历史

Hilbert于1890年在其关于形式理想及其不变量的论文中证明了合冲定理[@hilbert1890]。以@eq:exto-hilbert-series表示的级数因他而得名。Künneth于1923年求出了流形乘积的贝蒂数[@kunneth1923]，1924年求出了其挠[@kunneth1924]。Baer于1934年研究了阿贝尔群的扩张类及其加法[@baer1934]。

Eilenberg与Mac Lane于1942年将拓扑学与扩张联系起来。他们命名了群$\operatorname{Ext}$，并证明了上同调的广泛系数定理[@eilenbergmaclane1942]。Cartan与Eilenberg的著作把这两个函子推广为任意环上的导出函子，其中还包含多项式环的整体维数[@cartaneilenberg1956】。Yoneda不用分解描述$\operatorname{Ext}^n$[@yoneda1954]。复形@sec:exto-koszul因Koszul关于李代数的工作而得名[@koszul1950]，而@thm:exto-cyclic-test归功于Auslander[@auslander1955]。另见[@weibel1999]。

## 后续去向

第六章研究$R = \mathbb{Z}[G]$，第七章研究包络代数。$\operatorname{Ext}^1$和$\operatorname{Ext}^2$分别对群的扩张与代数的扩张进行分类。第八章为每一种环的变化给出一个谱序列。在第十二章，$\operatorname{Ext}^n(A, B)$中的一个元素变成一个映射$A \to B[n]$，Yoneda积变为复合运算。Koszul复形在交换代数中再次出现，其上同调测度模的深度。

在Mathlib [@mathlib2026] 中，`CategoryTheory.Abelian.Ext` 在每个阿贝尔范畴中通过导出范畴里的态射来定义，`CategoryTheory.ShortComplex.ShortExact.extClass` 是一个扩张的类。

## 其他书籍 {#sec:exto-other-books}

Weibel [@weibel1994, 第3章和第4章] 包含所有这些定理。Mac Lane [@maclane1963, 第III章] 从扩张开始，仔细处理长扩张的符号。Eisenbud [@eisenbud1995] 把自由分解应用于几何。

先比较类的符号。许多书使用不带符号的上链。它们的扩张的余循环是@lem:exto-class的$h$，而不是$-h$；对于长度为$n$的扩张，差别是一个符号$\varepsilon_n$，见@eq:exto-epsilon。
