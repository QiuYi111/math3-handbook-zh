---
title: 本章小结
---

- Lean建立在类型上，而不是集合上。类型是一类对象的统称，而`Set α`是`α`上谓词的类型；集合上的运算就是命题上的运算。
- 每个类型都生活在一个宇宙`Type u`中，并且`Type u : Type (u + 1)`（@def:stl-universe-level）。这些宇宙相当于ZFC中的真类。
- `Cardinal.{u}`是`Type u`对等价关系取商（@prop:stl-cardinal-quotient），`Ordinal.{u}`是良序对同构关系取商（@prop:stl-ordinal-quotient）。两者都生活在`Type (u + 1)`中。
- Burali-Forti悖论变成：`not_small_ordinal`，即`Ordinal.{u}`不与任何`Type u`的类型等价（@prop:stl-not-small）。
- 选择公理是Lean的一个公理。和`propext`、`Quot.sound`一起，它是`#print axioms`为Mathlib的大部分内容列出的三个公理之一，并且它给出排中律。
- 一个预设是其子节点由某种类型索引的树（@def:stl-pre-set）。它对扩展相等的商结构（`ZFSet`）是ZFC公理体系的一个模型，并且Mathlib证明了每个公理（@thm:stl-zfset-axioms）。
- Mathlib证明了$\kappa \cdot \kappa = \kappa$、柯尼希定理和$2^{\aleph_0} \ne \aleph_\omega$（@thm:stl-milestone）；最后一个证明只用了四行。
