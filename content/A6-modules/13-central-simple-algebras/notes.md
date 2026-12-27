---
title: 补充阅读
---

## 历史

哈密顿于1843年发现四元数，并于1844年进行了描述 [@hamilton1844]。弗罗贝尼乌斯于1878年证明了$\mathbb{R}$、$\mathbb{C}$和$\mathbb{H}$是仅有的实除代数 [@frobenius1878]，即@thm:csa-frobenius。韦德伯恩于1905年证明了@thm:csa-little-wedderburn[@wedderburn1905]。迪克森在同一年给出了证明。在@sec:csa-little-wedderburn中通过类方程给出的证明来自威特1931年的工作 [@witt1931]。

斯科伦于1927年证明了@thm:csa-skolem-noether[@skolem1927]，诺特在1933年通过用模研究代数的方法再次发现了它[@noether1933]。布劳尔于1929年定义了代数类群[@brauer1929]，并研究了它们的分裂域，如@exr:csa-brauer1929所示。1932年，布劳尔、哈塞和诺特证明了每个数域上的中心除代数都是循环的[@brauerhassenoether1932]，阿尔伯特在与哈塞的合作工作中也得出相同结论。

## 它去了哪里

A10 用伽罗瓦上同调计算$\operatorname{Br}(L/k) \cong H^2(G, L^\times)$，T6 求出局部域和全局域的布劳尔群。A8 使用@thm:csa-little-wedderburn和@thm:csa-skolem-noether来研究非代数闭域上的表示。第14章表明布劳尔等价即莫里塔等价：$A$和$M_n(A)$具有相同的模。

在 Mathlib [@mathlib2026] 中，`QuaternionAlgebra R a b c`具有$i^2 = a + bi$和$j^2 = c$，因此$(a, b)_k$是`ℍ[k, a, 0, b]`，记作`ℍ[k, a, b]`。`Quaternion.normSq`是`ℍ[R]`的范数，是@eq:csa-norm中的$a = b = -1$情形，而`Quaternion.instDivisionRing`使`ℍ[R]`成为有序域上的除环。`Algebra.IsCentral`和`IsSimpleRing`推出@def:csa-central-simple，且`Subalgebra.centralizer`是@def:csa-centralizer。`IsBrauerEquivalent`是@def:csa-brauer-equivalence，而`BrauerGroup K`是类的集合，仍缺少@thm:csa-brauer-group的群运算。实例`littleWedderburn`是@thm:csa-little-wedderburn。在 Mathlib 中搜索未发现斯科伦–诺特定理、双重中心化定理或弗罗贝尼乌斯定理。

## 其他书籍

@lam2001第五章讨论除环：韦德伯恩小定理、四元数代数与循环代数，以及最大子域与斯科伦–诺特定理和双重中心化定理。
