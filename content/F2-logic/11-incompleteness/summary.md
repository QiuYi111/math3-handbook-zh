---
title: 本章小结
---

- 哥德尔编码用质数的幂，给$\mathcal{L}_A$的每个符号、公式和推导编一个数（@def:inc-godel-number）。编码是单射（@prop:inc-coding-injective），程序可以编码和解码（@alg:inc-encode、@alg:inc-decode），并且能通过编码检查推导（@prop:inc-derivation-check）。
- 哥德尔的$\beta$函数只用$+$和$\cdot$两个数来编码一个有限序列（@def:inc-beta、@thm:inc-beta、@alg:inc-beta）。有了它，公式就能定义由递归给出的函数。
- 公式在$\mathsf{Q}$中表示一个函数，是指$\mathsf{Q}$能证明它的每一个值（@def:inc-representable）。每个可计算函数和每个可判定集合都是可表示的（@prop:inc-representability，此处陈述，证明见F5）。
- 对角引理指出：对每个$\psi(y)$，都有句子$\sigma$满足$\mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$（@thm:inc-diagonal）。
- $\mathfrak{N}$中的真在$\mathfrak{N}$中不可定义（@thm:inc-tarski）。
- 第一个不完全性定理：一个包含$\mathsf{Q}$且公理集可判定的理论如果一致，就证明不了它的句子$G_T$；这个句子是真的。这个理论如果是$\omega$-一致的，也不能否证它（@thm:inc-first）。改用罗瑟句子时，只需一致性（@cor:inc-rosser）。
- 第二不完全性定理：满足可导出性条件（@prop:inc-derivability-conditions）时，一个包含$\mathsf{PA}$且公理集可判定的一致理论证明不了$\mathrm{Con}_T$（@thm:inc-second）。
- 在包含$\mathsf{Q}$的一致理论中，可证性是不可判定的；$\mathcal{L}_A$中的有效性也不可判定（@cor:inc-church）。
