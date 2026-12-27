---
title: 本章小结
---

- 证明助手知道类型和项。为了证明CH的独立性，必须把公式、推导和理论ZFC定义为数据，并从类型构建模型。
- 一个集合可以是一棵带索引类型的树，两棵树作为集合可以相等（@def:fpax-pset）。宇宙扮演不可达基数的角色。
- “独立”是指$\varphi$没有推导，$\neg \varphi$也没有推导（@def:fpax-independence-statement）。
- 在布尔值模型中，每个公式在$\mathbb{B}$中都有一个值（@def:fpax-boolean-valued-model）。相等定律成立（@prop:fpax-bvm-equality），有限代数可以计算（@alg:fpax-values）。当且仅当$e(p)$低于值（@prop:fpax-forcing-values）时，条件$p$迫使$\varphi$。
- 导出保持值的下界（@thm:fpax-boolean-soundness），并且每条 ZFC 公理的值都是$1$（@thm:fpax-bvm-zfc）。因此，如果 ZFC 是一致的（@cor:fpax-independence），那么只要句子$1$的值不是这个值，就说明 ZFC 不能证明这个句子。
- 具有ccc的代数保持所有基数的值$1$（@prop:fpax-cardinals）。$2^{\omega_2 \times \omega}$的正则开代数使CH的值为$0$（@thm:fpax-cohen）。
- Lean 3 的证明使用布尔值。Isabelle/ZF 的证明使用可数传递模型和 22 次替换公理实例。
- 2026年12月25日，我们没有发现$\mathbf{L}$中 GCH 的机器证明，也没有发现伊斯顿定理、马丁公理的模型或斯科特定理的机器证明。

## 符号

| 符号 | 含义 | 章节 |
| --- | --- | --- |
| $\mathcal{U}$ | 类型的宇宙 | @sec:fpax-sets |
| $(x_i)_{i : \alpha}$ | 指标类型为$\alpha$、分支为$x_i$的树 | @sec:fpax-sets |
| $\Gamma \vdash \varphi$ | 可由$\Gamma$导出$\varphi$ | @sec:fpax-syntax |
| $x \Rightarrow y$ | 布尔代数的元素 $\neg x \vee y$ | @sec:fpax-boolean |
| $\mathbf{V}^{\mathbb{B}}$ | 所有$\mathbb{B}$-名的类 | @sec:fpax-boolean |
| $\lVert \varphi \rVert$ | 布尔值模型中$\varphi$的值 | @sec:fpax-boolean |
| $\sigma^e$ | $\sigma$的$\mathbb{P}$-名，也就是一个$\mathbb{B}$-名 | @sec:fpax-boolean |
| $\check{x}$ | 集合$x$的$\mathbb{B}$-名 | @sec:fpax-bvm-zfc |
| $U_{\alpha, n}$ | 第$\alpha$行第$n$列为$1$的表格组成的集合 | @sec:fpax-cohen |
