---
title: 本章小结
---

- Lean 4 的内核只占 Lean 代码的约百分之一，每个声明都必须通过它（@fig:lkern-opening）。
- 核表达式有十二种构造子，声明中不得有元变量，也不得有自由变量（@def:lkern-expression、@fig:lkern-expr）。环境有八种常量，定义带有一个含其高度的提示（@def:lkern-environment）。
- 弱头范式使用 β-、ζ-、ι-、投影和 δ-步，以及字面量上的算术运算（@def:lkern-whnf）。定义相等性的检查有十一步（@def:lkern-defeq、@fig:lkern-defeq），其中包括对结构使用 η 和证明无关性（@prop:lkern-eta-structure、@prop:lkern-proof-irrelevance），并且按高度展开（@fig:lkern-lazy）。
- `Nat`和`String`的字面量代表构造子的项，内核以二进制方式对它们进行计算（@prop:lkern-nat-literals）。
- 商是四个常量，带有一条计算规则；而`Quot.sound`是一条没有规则的公理，在集合模型中成立（@def:lkern-quot、@fig:lkern-quot、@thm:lkern-quot-sound）。函数外延性由它推出（@thm:lkern-funext）。
- 选择、`propext`与函数扩展性推出排中律（@thm:lkern-diaconescu，@fig:lkern-diaconescu），而`Classical.em`是这个证明（@prop:lkern-em-classical）。
- `#print axioms` 打印经使用链得到的公理（@def:lkern-axiom-dependency、@prop:lkern-print-axioms），这些公理对该声明已经足够（@thm:lkern-axiom-closure、@fig:lkern-axioms）。Go 程序读取导出内容（@alg:lkern-export、@fig:lkern-export），计算相同的列表（@alg:lkern-axioms），并检查一个片段（@alg:lkern-check）。
- 仍然受信任的是：内核的代码，`native_decide` 及其公理（@prop:lkern-native-decide），`sorryAx`，绕开内核的路径，编译器与硬件（@fig:lkern-trust），以及类型理论（@thm:lkern-carneiro）。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathrm{bvar}\,i$ | de Bruijn 索引为 $i$ 的绑定变量 | @sec:lkern-expressions |
| $\mathrm{Sort}\,u$ | 层级为 $u$ 的宇宙类型 | @sec:lkern-expressions |
| $\mathrm{proj}\,S\,i\,t$ | 结构$S$ 的项 $t$ 的第 $i$ 个字段 | @sec:lkern-expressions |
| $\mathrm{regular}\,h$ | 高度为 $h$ 的声明中的提示 | @sec:lkern-expressions |
| $t \equiv s$ | $t$ 和$s$ 是定义相等的 | @sec:lkern-checking |
| $\mathrm{Quot}\,r$ | 类型按关系$r$ 取商 | @sec:lkern-quotients |
| $\mathrm{Quot.mk}\,r\,a$ | $a$ 在$\mathrm{Quot}\,r$ 中的等价类 | @sec:lkern-quotients |
| $\mathrm{choose}\,h$ | 选择公理为$h : \exists x,\ P\,x$ 给出的元素 | @sec:lkern-axioms |
| $D(d)$ | 声明$d$ 的公理 | @sec:lkern-print-axioms |
