---
title: 本章小结
---

- 朴素的概括原理“每个性质都定义一个集合”是错误的。罗素集合 $\{x : x \notin x\}$ 导致矛盾，而康托尔关于所有集合的集合的悖论是同样的论证。公理只允许在已存在的集合 $A$ 内部使用 $\{x \in A : \varphi(x)\}$。
- 集合论的语言只有 $\in$ 和 $=$（@def:zfc-formula）。类是只有一个自由变元的公式（@def:zfc-class）。没有集合与它有相同元素的类叫真类，例如 $\mathbf{V}$ 或罗素类。
- 外延公理和分离公理给出唯一的空集（@prop:zfc-empty-unique）；对非空 $\mathcal{F}$ 还得到 $A \cap B$、$A \setminus B$ 和 $\bigcap \mathcal{F}$（@prop:zfc-intersection-set）。没有集合包含所有集合（@thm:zfc-no-universal-set）。
- 配对、并集和幂集公理给出 $\{a, b\}$、$\bigcup A$、$A \cup B$ 和 $\mathcal{P}(A)$。无穷公理给出一个归纳集（@def:zfc-inductive），从而给出 $\omega$。
- 替换公理说，集合在类函数下的像是集合（@def:zfc-replacement）。借助 $\emptyset$ 它证明分离公理，借助幂集它证明配对（@prop:zfc-replacement-separation，@prop:zfc-pairing-from-replacement）。
- 基础公理说，每个非空集合都有 $\in$-极小元（@def:zfc-foundation）。所以没有集合是自身的成员，也没有环 $a \in b \in a$（@thm:zfc-no-self-member）。选择公理为每个由非空集合组成的集合给出一个选择函数（@def:zfc-choice）。ZF 和 ZFC 是 @def:zfc-zfc 的列表。
- 有限可承继集合就是各阶段 $H_0 = \emptyset$、$H_{n+1} = \mathcal{P}(H_n)$ 中的集合（@def:zfc-hereditarily-finite）。阿克曼映射 $d$，其中 $d(n) = \{d(i) : \text{bit } i \text{ of } n \text{ is } 1\}$，是从 $\mathbb{N}$ 到 $\mathrm{HF}$ 的双射（@thm:zfc-ackermann），而 @alg:zfc-ackermann 和 @alg:zfc-hf-ops 用编码进行计算。除无穷公理外，每条公理都在 $\mathrm{HF}$ 中成立（@thm:zfc-hf-model）。
- 在Mathlib中，类型`ZFSet`以定理的形式满足公理：`ZFSet.ext`、`ZFSet.mem_pair`、`ZFSet.mem_sUnion`、`ZFSet.mem_powerset`、`ZFSet.mem_sep`、`ZFSet.omega_succ`和`ZFSet.regularity`。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathbf{V}$ | 所有集合的类 | @sec:zfc-language |
| $\{x \in A : \varphi(x)\}$ | $A$中满足$\varphi$的元素构成的集合 | @sec:zfc-separation |
| $\bigcap \mathcal{F}$ | 一个非空集合族的交集 | @sec:zfc-separation |
| $\bigcup A$ | $A$中所有元素的并集 | @sec:zfc-pairing-union |
| $\mathcal{P}(A)$ | $A$的幂集 | @sec:zfc-pairing-union |
| $S(x)$ | 后继 $x \cup \{x\}$ | @sec:zfc-infinity-replacement |
| $\omega$ | 最小归纳集 | @sec:zfc-infinity-replacement |
| $F[A]$ | 集合 $A$ 在类函数 $F$ 作用下的像 | @sec:zfc-infinity-replacement |
| $H_n$ | 有限传承集合的第$n$层 | @sec:zfc-hereditarily-finite |
| $\mathrm{HF}$ | 有限传承集合类 | @sec:zfc-hereditarily-finite |
| $d(n)$ | 具有阿克曼码的集合 $n$ | @sec:zfc-hereditarily-finite |
| $c(x)$ | 一个有限集的阿克曼码 | @sec:zfc-hereditarily-finite |
