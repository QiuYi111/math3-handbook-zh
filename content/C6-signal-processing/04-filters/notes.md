---
title: 补充阅读
---

## 历史

Remez 在 1934 年描述了用于多项式最佳一致逼近的点交换过程[@remez1934]。Parks 和 McClellan 在 1972 年使用交换法设计线性相位滤波器，频带端点预先固定[@parksmcclellan1972]。Kaiser 和 Schafer 在 1980 年研究了 Kaiser 窗在频谱中的应用[@kaiserschafer1980]。

Wiener 在第二次世界大战期间撰写了关于时间序列预测与平滑的著作，该书于 1949 年出版[@wiener1949]。Widrow 和 Hoff 在 1960 年提出@alg:fltr-lms规则，用于一种学习分类模式的机器[@widrowhoff1960]。

## 本章内容去向

第五章研究带反馈的滤波器。它们用少得多的乘法达到同样的衰减，但没有线性相位。第五章还对频谱进行因式分解，这是因果维纳滤波器所需的一步。第七章使用一对滤波器，一个低通、一个高通，无损耗地分割信号。第八章将维纳滤波器用于模糊图像，第九章用一种非线性规则去除噪声。

## 其他书籍

[@oppenheimschafer2010第7章]介绍了本章的设计方法，并配有例题。[@golubvanloan2013第4.7节]介绍了Toeplitz系统的快速方法。

Mathlib 有我们证明所用的工具，但没有滤波器。`Polynomial.card_roots'`限制了多项式的零点个数，并在@thm:fltr-alternation中给出唯一性。`IsCompact.exists_isMinOn`给出最佳逼近的存在性，而`Matrix.PosDef`是$Q$在@prop:fltr-least-squares中的性质[@mathlib2026]。我们在 Mathlib 中没有找到交替定理，也没有类似@thm:fltr-causal-gap的陈述和维纳滤波器。本章的 Lean 模块是`Math3/C6/Ch04Filters.lean`。
