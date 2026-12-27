---
title: 补充阅读
---

## 历史

韦伊于1912年证明，膜的特征值与其面积成正比，通过平方项[@weyl1912]进行夹逼，从而回答了物理学家关于腔体内辐射的问题。卡莱曼于1934年给出了首个塔伯型证明，借助格林函数[@carleman1934]；路径@sec:trid-weyl将这一思想与卡拉马塔1931年的定理[@karamata1931]联系起来。卡克1966年的论文[@kac1966]使问题@sec:trid-opening广为人知。戈登、韦伯和沃尔珀特于1992年通过两个不全等但具有相同特征值的平面区域给出了答案[@gordonwebbwolpert1992]。

兰兰于1951年证明了他的不等式[@fan1951]。本和小金独立地于1961年发现了他们的原理[@birman1961; @schwinger1961]。$\int |V|^{3/2}$的界由罗森布鲁姆于1972年、利布于1976年以及克维克于1977年分别用三种不同的方法证明了[@rozenblum1972; @lieb1976; @cwikel1977]。贝雷津于1972年证明了$\sum_k (\lambda - \lambda_k)_+$的界[@berezin1972]，李和姚于1983年通过傅里叶变换给出了简明证明[@liyau1983]。伊夫里于1980年找到了韦伊定律的第二项[@ivrii1980]。波利亚于1954年提出了他的猜想，并于1961年证明了对可平面铺砖的区域成立[@polya1961]。菲隆诺夫、列维廷、波尔特洛维奇和舍尔于2023年证明了该猜想对圆盘、平面扇形以及任意维度球体上的狄利克雷问题成立，部分步骤经计算机验证[@filonovlevitinpolterovichsher2023]。

## 它去了哪里

N13 发展了复插值，这是@thm:trid-kss背后的工具，以及 Schatten 类的插值。T11 在塞尔伯格迹公式中遇到了另一种类型的迹，该公式将紧致双曲面上的热迹表示为它的闭测地线长度之和。

## 其他书籍

Simon [@simon2005]，第1至4章，完整地讨论了Schatten类、迹和算子$f(x) g(-i\nabla)$。Reed和Simon [@reedsimon1978] 在第XIII章15节给出了Weyl定理，在第XIII章3节给出了Birman-Schwinger界。Frank、Laptev和Weidl [@franklaptevweidl2022]，第3和第4章，讨论了Berezin-Li-Yau不等式以及带有显式常数的Cwikel-Lieb-Rozenblum界。Lieb和Loss [@liebloss2001]，第12章，使用了Birman-Schwinger原理。

## 数学库

Mathlib [@mathlib2026] 包含有限维空间上线性映射的迹，`LinearMap.IsSymmetric.trace_eq_sum_eigenvalues` 在 @exr:trid-lean-trace 中被使用，以及有限维内积空间之间线性映射的奇异值，`LinearMap.singularValues`。它在无限维情况下没有 Schatten 类，没有 Karamata 定理，也没有 Weyl 定律。
