---
title: 补充阅读
---

## 历史

Burnside 在1904年证明了@thm:bpq-burnside：他用特征方法指出，素数幂大小的类排除了单群的存在[@burnside1904]。他1911年的第二版书中包含了特征理论及这一证明[@burnside1911]。Frobenius 在1901年证明了@thm:bpq-frobenius-kernel，适用于除单位元外没有元素固定两个符号的传递群[@frobenius1901]。Burnside 定理不用特征的证明直到六十多年后才出现，来自 Goldschmidt [@goldschmidt1970]、Bender [@bender1972]和 Matsuyama [@matsuyama1973]。Feit 和 Thompson 在1963年证明了每个奇数阶群都可解[@feitthompson1963]。

## 延伸去向

第八章构建对称群的特征，其值都是整数。特征值取整数这一点在块理论中再次出现，其中特征值模一个素数约化。A15 用特征再次证明 Frobenius 定理，并用群论工具进一步研究 Frobenius 群。

在 Mathlib [@mathlib2026] 中，代数整数是满足`IsIntegral ℤ`的元素，并且`IsIntegral.add`和`IsIntegral.mul`给出@thm:bpq-ring。`Representation.isIntegral_character`等价于@prop:bpq-character-values。可解群定义为`IsSolvable`，非平凡$p$-群的中心由`IsPGroup.center_nontrivial`处理。@thm:bpq-degree-divides、@thm:bpq-class-lemma、@thm:bpq-burnside和@thm:bpq-frobenius-kernel尚未在 Mathlib 中。

## 其他书籍

[@serre1977，第6.5节]用@exr:bpq-tate的张量幂证明特征的度整除群的阶和中心的指数。[@isaacs1976，第3章和第7章]证明 Burnside 定理和 Frobenius 定理，并更多讨论整性。[@jamesliebeck2001，第22章和第31章]证明度的整除性和 Burnside 定理，并给出许多实例表格。
