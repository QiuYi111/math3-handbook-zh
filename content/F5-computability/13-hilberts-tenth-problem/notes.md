---
title: 补充阅读
---

## 历史

希尔伯特把这一问题列为1900年问题清单中的第十个@hilbert1902b。戴维斯于1953年给出了他的正规形式，并猜想递归可枚举集都是丢番图集@davis1953。罗宾逊在1952年研究了指数增长@robinson1952，普特南找到了处理正值的技巧@putnam1960。戴维斯、普特南和罗宾逊在1961年证明了递归可枚举集是指数丢番图集@davisputnamrobinson1961，马蒂亚谢维奇在1970年完成了证明@matiyasevich1970。本章的证明来自戴维斯1973年的阐述，其中用佩尔序列代替了斐波那契数@davis1973。琼斯、佐藤、和田和 Wiens 构造了素数多项式@jones1976，琼斯构造了通用方程@jones1982，琼斯和马蒂亚谢维奇给出了用寄存器机的证明@jonesmatiyasevich1984。

## 后续内容

第14章讨论计算需要多长时间。截至2026年12月，在$\mathbb{Q}$上尚无经同行评议的解（@sec:mrdp-link-t1）；而在整数环上，这一问题已于2024年解决。

## 其他书籍

@matiyasevich1993是马蒂亚谢维奇本人关于这一问题的著作，其中包含许多改进。@mathlib2026包含`Dioph`与`Dioph.ex_dioph`，佩尔序列`Pell.xn`和`Pell.yn`及其关系`Pell.pell_eq`，它们的丢番图定义`Dioph.xn_dioph`和`Dioph.pell_dioph`，以及马蒂亚谢维奇的引理`Pell.matiyasevic`。它把`Pell.eq_pow_of_pell`和`Dioph.pow_dioph`作为指数运算是丢番图集的证明。它没有@thm:mrdp-mrdp。
