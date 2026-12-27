---
title: 本章小结
---

- λ-项在 α-等价意义下处理，代换避免变量被捕获（@def:lcalc-term，@prop:lcalc-substitution）。
- 一步把归约项$(\lambda x.\, M) N$收缩为$M[N/x]$。β-正规形不含归约项，而$\Omega$没有正规形（@def:lcalc-beta，@def:lcalc-normal-form，@alg:lcalc-reduce）。
- β-归约是合流的（@thm:lcalc-church-rosser），因此正规形是唯一的，而正规序能找到它们（@thm:lcalc-unique-normal-form，@thm:lcalc-standardization）。
- 丘奇数表示算术运算，前驱函数在数对上迭代（@prop:lcalc-arithmetic，@prop:lcalc-predecessor）。
- 递归是一个不动点，$\mathsf{Y} F$或$\Theta F$（@thm:lcalc-fixed-point，@prop:lcalc-y-combinator）。
- λ-可定义的函数正是部分递归函数（@thm:lcalc-equivalence）。
- 括号抽象将每一个λ项转化为$\mathsf{S}$和$\mathsf{K}$（@thm:lcalc-bracket）。

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $M \mathrel{=_\alpha} N$ | α-等价，即相差有界变量名称的相等 | @sec:lcalc-terms |
| $M \to_\beta N$ | 一次 β-归约 | @sec:lcalc-beta |
| $M \twoheadrightarrow_\beta N$ | 零步或多步的 β-归约 | @sec:lcalc-beta |
| $M \mathrel{=_\beta} N$ | β-转换，包含β归约的最小等价关系 | @sec:lcalc-beta |
| $\Omega$ | 项 $(\lambda x.\, x x)(\lambda x.\, x x)$，它只能归约到自身 | @sec:lcalc-beta |
| $M \Rightarrow N$ | λ-项的并行归约，一次收缩任意一组归约项 | @sec:lcalc-church-rosser |
| $c_n$ | 数$n$的丘奇数，即项$\lambda f x.\, f^n x$ | @sec:lcalc-numerals |
| $\mathsf{Y}$ | Curry的不动点组合子 $\lambda f.\, (\lambda x.\, f (x x))(\lambda x.\, f (x x))$ | @sec:lcalc-fixed-points |
| $\Theta$ | 图灵的固定点组合子 $A A$，带有 $A = \lambda x f.\, f (x x f)$ | @sec:lcalc-fixed-points |
| $\mathsf{S}$ | 组合子$\lambda x y z.\, x z (y z)$ | @sec:lcalc-combinators |
| $\mathsf{K}$ | 组合子$\lambda x y.\, x$ | @sec:lcalc-combinators |
